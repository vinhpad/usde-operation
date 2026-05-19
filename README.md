# USDe Operation — `AssetPriceObserved` Crawler & Analytics

Notebook để crawl event `AssetPriceObserved` từ contract trên **Hyperliquid EVM**, lưu vào SQLite, và phân tích giá USDe quan sát được trên-chain (peg deviation, VWAP, volume theo ngày, breakdown theo `action`...).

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

## Yêu cầu

- Python 3.10+
- Dependencies:
  ```bash
  pip install web3 eth-utils tqdm pandas matplotlib jupyter
  ```

## Cách dùng

Mở notebook và chạy lần lượt các cell:

```bash
jupyter notebook crawl_asset_price_observed.ipynb
```

### 1. Cấu hình
Cell `Config` đã hardcode RPC, contract, vault, asset filter và `DB_PATH = asset_price_observed.db`. Có thể tweak:

- `BATCH_BLOCKS` (cửa sổ `eth_getLogs`, tự co lại khi gặp rate limit / range error)
- `REQ_SLEEP_SEC`, `MAX_RETRIES`
- `ASSET_DECIMALS`, `PRICE_DECIMALS` (mặc định cả hai = 18)

### 2. Khởi tạo SQLite
Cell `SQLite setup` tự tạo schema (`events`, `crawl_state`, `block_ts`) + index, và migrate các DB cũ có `block_timestamp = NULL`.

### 3. (Optional) Seed từ tx hash đã biết
Cell `Seed from known tx hashes` cho phép paste sẵn các tx hash đã chứa event `AssetPriceObserved` của (vault, asset) đang theo dõi. Notebook sẽ fetch receipt, decode log khớp filter, insert, và advance `crawl_state.last_block_done` lên block lớn nhất — vòng crawl sau đó chỉ scan từ block đó trở đi.

### 4. Crawl
Cell `Crawl loop` chạy resumable crawl từ `crawl_state.last_block_done + 1` đến `latest`. Đặc tính:

- Tự shrink batch khi gặp lỗi `rate limit`/`range`/`too many`/`timeout`/`429`.
- `block_timestamp` được ghi **inline** trong cùng INSERT để DB luôn self-contained.
- Commit theo từng batch → bền với Ctrl-C, resume tiếp khi chạy lại.

### 5. Analytics
Các cell phía dưới load toàn bộ events từ SQLite vào DataFrame và tính:

- Thống kê tổng (`count`, `mean`, `median`, `min`, `max`, `std`, `first`, `last`, `vwap`)
- Breakdown theo `action`
- Aggregates theo ngày (`n`, `mean/min/max price`, `assets`, `notional`)
- 3 biểu đồ: price per-event vs daily mean, daily volume, scatter price theo action
- Peg-deviation summary so với 1.0 (bps trung bình, % above/below peg, % within 10bps)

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

## Output

- `asset_price_observed.db` — SQLite, có thể query bằng bất kỳ client nào:
  ```bash
  sqlite3 asset_price_observed.db \
    "SELECT datetime(block_timestamp, 'unixepoch'), action, asset_price
     FROM events ORDER BY block_number DESC LIMIT 20;"
  ```

## Ghi chú

- `assets` và `asset_price` lưu nguyên dạng `uint256` (decimal string) để tránh mất precision; chỉ scale bằng `Decimal` lúc analytics.
- Nếu đổi sang asset khác có decimals khác, sửa `ASSET_DECIMALS` / `PRICE_DECIMALS`.
- Public RPC Hyperliquid có rate limit khá chặt — nếu crawl span lớn, đặt `BATCH_BLOCKS` thấp (~500–1000) ngay từ đầu để đỡ phải retry.
