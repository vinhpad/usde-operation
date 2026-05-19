# USDe Operation — `AssetPriceObserved` Crawler & Analytics

Crawl event `AssetPriceObserved` từ contract trên **Hyperliquid EVM**, lưu vào SQLite, và phân tích giá USDe quan sát được trên-chain.

## Target

- **Chain:** Hyperliquid EVM (`chain_id = 999`, RPC `https://rpc.hyperliquid.xyz/evm`)
- **Contract (proxy):** `0xBc3D56F903be66dd0F979bD3B9543aa84865d2fc`
- **Vault filter:** `0x808383C3CaCBD6681230a012F39590adB2593396`
- **Asset filter:** `0x5d3a1Ff2b6BAb83b63cd9AD0787074081a52ef34` (USDe, 18 decimals)
- **Deploy block:** `35,090,950`

Event signature:

```solidity
event AssetPriceObserved(
    address indexed vault,
    address indexed asset,
    uint8   indexed action,
    uint256 assets,
    uint256 assetPrice
);
```

## Files

- `crawl_asset_price_observed.ipynb` — luồng chính: crawl + min/max/avg price
- `extended_analytics.ipynb` — stats / plots chi tiết (median, vwap, action breakdown, daily aggregates, charts, peg deviation)
- `asset_price_observed.db` — SQLite output

## Quickstart

Mở `crawl_asset_price_observed.ipynb` và chạy 3 cell:

```python
init()                                # 1. config RPC + DB
fetching()                            # 2. crawl từ last block → head
price_stats(load_events())            # 3. min / max / avg price
```

Optionally, seed DB từ các tx hash đã biết **trước** khi `fetching()`:

```python
seed_from_tx_hashes([
    "0xf1600ebacdeb86878c88adb11f884cc87196a005e38cb970194f16cc1a87fefd",
    "0xacc58d5539fc09562e314d2197f856fedba8240195ed0f47dca0334b31714c0f",
])
```

Sau khi crawl xong, nếu cần stats / plot chi tiết hơn — mở `extended_analytics.ipynb`.

## Public API

| Function | Mục đích |
| --- | --- |
| `init_config()` | Connect RPC, prepare topics + contract handle |
| `init_db()` | Open SQLite, create schema, migrate cũ, resolve `RESUME_FROM` |
| `init()` | Gọi cả `init_config()` + `init_db()` — entrypoint khi mới mở notebook |
| `seed_from_tx_hashes(tx_hashes)` | Pre-populate DB từ tx hash đã biết, advance `crawl_state` |
| `fetching(verbose_events=False)` | Resumable crawl từ `last_block_done + 1` → head, commit theo batch |
| `load_events()` | Load events từ SQLite → `pandas.DataFrame` |
| `price_stats(df)` | min / max / mean của price |
| `close()` | Đóng SQLite handle |

Các knob (RPC, contract addresses, `BATCH_BLOCKS`, decimals…) là module-level constants ở đầu cell function definitions — sửa trực tiếp ở đó nếu cần trước khi `init()`.

## Dependencies

```bash
pip install web3 eth-utils tqdm pandas matplotlib jupyter
```

### (Bonus) Localize env bằng `uv`

Khuyến nghị dùng venv riêng cho repo này thay vì python local toàn cục:

```bash
# install uv (one-time): https://docs.astral.sh/uv/
curl -LsSf https://astral.sh/uv/install.sh | sh

# create + activate venv in this repo
uv venv
source .venv/bin/activate

# install deps
uv pip install web3 eth-utils tqdm pandas matplotlib jupyter ipykernel

# register kernel so Jupyter picks up this venv
python -m ipykernel install --user --name usde-operation --display-name "Python (usde-operation)"

# launch
jupyter notebook crawl_asset_price_observed.ipynb
```

Trong Jupyter → `Kernel → Change kernel → Python (usde-operation)`.

## Crawl behaviour

- Tự shrink `BATCH_BLOCKS` khi gặp lỗi `rate limit / range / too many / timeout / 429`, expand lại khi ổn.
- `block_timestamp` ghi **inline** trong cùng INSERT → DB luôn self-contained.
- Commit theo từng batch → bền với Ctrl-C, resume tiếp khi gọi `fetching()` lại.
- `seed_from_tx_hashes()` đẩy `crawl_state.last_block_done` lên block lớn nhất trong seed → `fetching()` chỉ scan từ đó trở đi.

## Schema SQLite

```sql
events (
    block_number    INTEGER,
    block_hash      TEXT,
    block_timestamp INTEGER,         -- unix seconds, inline
    tx_hash         TEXT,
    log_index       INTEGER,
    vault           TEXT,
    asset           TEXT,
    action          INTEGER,
    assets          TEXT,             -- uint256 as decimal string
    asset_price     TEXT,             -- uint256 as decimal string
    PRIMARY KEY (tx_hash, log_index)
)

crawl_state (
    contract        TEXT PRIMARY KEY,
    last_block_done INTEGER
)

block_ts (
    block_number INTEGER PRIMARY KEY,
    timestamp    INTEGER
)
```

Index trên `block_number`, `block_timestamp`, `vault`, `asset`, `action`.

## Query DB trực tiếp

```bash
sqlite3 asset_price_observed.db \
  "SELECT datetime(block_timestamp, 'unixepoch'), action, asset_price
   FROM events ORDER BY block_number DESC LIMIT 20;"
```

## Ghi chú

- `assets` và `asset_price` lưu nguyên dạng `uint256` (decimal string) để tránh mất precision; chỉ scale bằng `Decimal` lúc analytics.
- Nếu đổi sang asset khác có decimals khác, sửa `ASSET_DECIMALS` / `PRICE_DECIMALS` trong cell function definitions.
- Public RPC Hyperliquid rate limit khá chặt — nếu crawl span lớn, hạ `BATCH_BLOCKS` xuống ~500–1000 ngay từ đầu để đỡ retry.
