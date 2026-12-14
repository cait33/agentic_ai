# HarborFlow Import & Exception Verification — Test Record
| 14/12/2026 | 14:22 | d40aeed

## Manual Test
| **Environment** | Local FastAPI / Uvicorn (`http://127.0.0.1:8000`) |
| **Test Interface** | Browser Swagger UI (`/docs`) |

Verifying via manual review that the CSV and JSONL importer file accurately parses uploaded files and rejects invalid records by reproducing the expected order states and exceptions in `public_expected_HF_V1.json`.

| Step | Endpoint | Input Dataset | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Orders Import** | `POST /api/v1/import/orders/file` | `harborflow_orders.csv`<br>*(30 records: 10 `NORD`, 10 `ELBE`, 10 `HANSA`)* | `accepted: 30`<br>`duplicates: 0`<br>`rejected: []` | `accepted: 30`<br>`duplicates: 0`<br>`rejected: []` | **PASS** |
| **Valid Events Import** | `POST /api/v1/import/events/file` | `carrier_events.jsonl`<br>*(35 lines: 29 normal, 3 older out-of-order, 3 exact duplicates)* | `accepted: 32`<br>`duplicates: 3`<br>`rejected: []` | `accepted: 32`<br>`duplicates: 3`<br>`rejected: []` | **PASS** |
| **3. Invalid Events Import** | `POST /api/v1/import/events/file` | `invalid_events.jsonl`<br>*(10 deliberately invalid records)* | `accepted: 0`<br>`duplicates: 0`<br>`len(rejected) == 10` | `accepted: 0`<br>`duplicates: 0`<br>`len(rejected) == 10` | **PASS** |
| **State & Exception Verification** | `GET /api/v1/orders`<br>`GET /api/v1/exceptions` | `customer_id`:<br>`NORD`, `ELBE`, `HANSA` | Order states and exceptions match `public_expected_HF_V1.json` | All states and exceptions match `public_expected_HF_V1.json` | **PASS** |

## Product Tests
63 passed, 1 warning in 3.95s