# USDe Operation — `AssetPriceObserved` Crawler & Analytics

Crawl event `AssetPriceObserved` từ contract trên **Hyperliquid EVM**, lưu vào SQLite,
và phân tích giá USDe quan sát được on-chain (price được **cap tại peg = 1.0**).

## Target

- **Chain:** Hyperliquid EVM (`chain_id = 999`)
- **RPC:** (public fallback: `https://rpc.hyperliquid.xyz/evm`)
- **Contract:** `0xBc3D56F903be66dd0F979bD3B9543aa84865d2fc`
- **Vault filter:** `0x808383C3CaCBD6681230a012F39590adB2593396`
- **Asset filter:** `0x5d3a1Ff2b6BAb83b63cd9AD0787074081a52ef34` (USDe, 18 decimals)
- **Deploy block:** `34,955,902`

Event signature:

```solidity
event AssetPriceObserved(
    address indexed vault,
    address indexed asset,
    uint8   indexed action,     // 0 = deposit
    uint256 assets,
    uint256 assetPrice
);
```

## Files

- `crawl_asset_price_observed.ipynb` — luồng chính: crawl + analytics (min/max/avg, weighted-avg)
- `requirements.txt` — dependencies
- `asset_price_observed.db` — SQLite output (tạo tự động khi chạy)

## Yêu cầu môi trường

- **Python 3.10+** (notebook đã chạy ổn trên 3.10; tương thích tới 3.13)
- Các package trong `requirements.txt`:
  - Core: `web3`, `eth-utils`, `pandas`, `tqdm`
  - Jupyter: `jupyterlab`, `ipykernel`, `ipywidgets`
  - Optional (plot mở rộng): `matplotlib`
- Mạng tới RPC Hyperliquid EVM

> `os`, `sqlite3`, `time`, `datetime`, `decimal` là stdlib — không cần cài.
> `ipywidgets` cần thiết để progress bar `tqdm.auto` chạy trong Jupyter (nếu không sẽ
> thấy warning `IProgress not found`).

## Setup

> Pin Python **3.10.12** (đúng version notebook đã chạy ổn).

### Cách 1 — `uv` (khuyến nghị)

```bash
# cài uv (one-time): https://docs.astral.sh/uv/
curl -LsSf https://astral.sh/uv/install.sh | sh

uv venv --python 3.10.12 .venv        # uv tự tải CPython 3.10.12 nếu chưa có
source .venv/bin/activate
uv pip install -r requirements.txt

# đăng ký kernel để Jupyter thấy venv này
python -m ipykernel install --user --name usde-operation --display-name "Python (usde-operation 3.10.12)"

uv run jupyter lab crawl_asset_price_observed.ipynb
```

### Cách 2 — venv + pip (cần sẵn Python 3.10.12 trên máy)

```bash
python3.10 -m venv .venv
source .venv/bin/activate              # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m ipykernel install --user --name usde-operation --display-name "Python (usde-operation 3.10.12)"

jupyter lab crawl_asset_price_observed.ipynb
```

Trong Jupyter → `Kernel → Change kernel → Python (usde-operation 3.10.12)`.

## Quickstart

Mở `crawl_asset_price_observed.ipynb` và chạy 3 cell:

```python
init()        # 1. config RPC + DB, resolve điểm resume
fetching()    # 2. crawl từ last block → head
overview()    # 3. rows/time, min/max/avg price, bảng events, crawl_state, weighted-avg
```

(Optional) Seed DB từ các tx hash đã biết **trước** khi `fetching()` để bỏ qua phần
block không cần scan:

```python
seed_from_tx_hashes([
    "0xc33dc041389d6e148a831412c5445e4f8a8eefad0f05c2fabcdc6171b5a0e608",
])
```

## Public API

| Function | Mục đích |
| --- | --- |
| `init()` | Gọi cả `init_config()` + `init_db()` — entrypoint khi mới mở notebook |
| `init_config()` | Connect RPC, chuẩn bị topics + contract handle |
| `init_db()` | Mở SQLite, tạo schema, migrate DB cũ, resolve `RESUME_FROM` |
| `seed_from_tx_hashes(tx_hashes, *, verbose=True)` | Pre-populate DB từ tx hash đã biết, đẩy `crawl_state` lên |
| `fetching(*, verbose_events=False)` | Resumable crawl từ `last_block_done + 1` → head, commit theo batch |
| `load_events()` | Load events từ SQLite → `pandas.DataFrame` (thêm cột `price`, `assets_h`, `notional`) |
| `price_stats(df)` | min / max / mean của price (đã cap tại 1.0) |
| `list_deposit()` | Chỉ các event deposit (`action = 0`), gọn cột |
| `weightedAveragePrice()` | Σ(price·assets) / Σ(assets) trên deposits, dùng raw uint |
| `overview()` | Tổng hợp 1 phát: rows + time range, price stats, bảng events, `crawl_state`, weighted-avg |
| `close()` | Đóng SQLite handle |

Các knob (RPC, contract addresses, `BATCH_BLOCKS`, `DEPLOY_BLOCK`, decimals…) là
module-level constants ở đầu cell function definitions — sửa trực tiếp ở đó **trước** khi `init()`.

## Crawl behaviour

- Tự **shrink** `BATCH_BLOCKS` khi gặp lỗi `rate limit / range / too many / timeout / 429 / exceed`,
  rồi **expand** lại (×2) khi ổn.
- `block_timestamp` ghi **inline** trong cùng INSERT → DB luôn self-contained
  (block timestamp cache thêm ở bảng `block_ts`).
- Commit theo từng batch → bền với Ctrl-C; gọi `fetching()` lại sẽ resume tiếp.
- `seed_from_tx_hashes()` đẩy `crawl_state.last_block_done` lên block lớn nhất trong seed
  → `fetching()` chỉ scan từ đó trở đi.
- INSERT dùng `INSERT OR IGNORE` trên PK `(tx_hash, log_index)` → idempotent, chạy lại không nhân bản.

## Giá & peg cap

- DB lưu **raw `uint256`** của `assets` / `asset_price` dưới dạng decimal string → không mất precision.
- Lúc analytics, `asset_price` được **cap tại peg = 1.0** (`PRICE_CAP_UINT = 10**18`): mọi observed
  price > 1 bị kéo về 1 cho cột `price` / `notional`. Raw uint trong DB giữ nguyên.
- `weightedAveragePrice()` tính trên raw uint (đã cap), trả về float đã scale.

## Schema SQLite

```sql
events (
    block_number    INTEGER,
    block_hash      TEXT,
    block_timestamp INTEGER,          -- unix seconds, inline
    tx_hash         TEXT,
    log_index       INTEGER,
    vault           TEXT,
    asset           TEXT,
    action          INTEGER,          -- 0 = deposit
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

- Nếu đổi sang asset khác có decimals khác, sửa `ASSET_DECIMALS` / `PRICE_DECIMALS` trong cell function definitions.
- Public RPC Hyperliquid rate limit khá chặt — nếu crawl span lớn, hạ `BATCH_BLOCKS` xuống ~500–1000 ngay từ đầu để đỡ retry.
- `extended_analytics.ipynb` (median, vwap, daily aggregates, charts, peg deviation) chưa có trong repo;
  các stats cốt lõi đã có sẵn inline qua `overview()` / `weightedAveragePrice()` / `list_deposit()`.
```
