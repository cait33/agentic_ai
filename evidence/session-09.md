# Session 09 – Customer 03 HarborFlow

**Team:** 2 | **Session/date:** 14/12/2026 | **Freeze (Europe/Berlin):** TODO

## 1. Product and Factory identity

- Product repository: https://github.com/franciscotbatista99/client-03-harborflow, input SHA `6936a04`, delivered SHA `TODO`, Git worktree clean `yes`.
- Factory repository: https://github.com/cait33/agentic_ai, input SHA `d786827`, output SHA `94e2ae0`, clean worktree `yes`.
- Previous customer 01 / 02 freeze commits: f1575ad / 9a8c1f2; evidence they remain unchanged (checked by Caitlin, 10:58):
    01: commit SHA unchanged
        From a fresh checkout:
            Manual test using python -m http.server 8000 --directory site - both pages load and are unchanged
            Product tests using python -m pytest tests -q - 44 passed in 0.18s
    02: commit SHA unchanged
        From a fresh checkout:
            Manual test using python -m quotation.web - page loads and calculates correctly, is unchanged
            Product tests using python -m pytest - 201 passed in 2.10s
- Customer issue and explicit acceptance criteria: `https://github.com/franciscotbatista99/client-03-harborflow/issues/1`, `HF-V1`.

## 2. Real agent/human chain

| Real workflow/run ID | Provider + model + settings | Structured capability → capability | Tool actions | Product diff/commit | Human intervention |
|---|---|---|---|---|---|
| `...` | `...` | `...` | `...` | `...` | `...` |

- Unsuccessful attempts, loops, retry bounds, warnings and unknowns: `...`.
- No inference from mocked tests that a live LLM worked: `...`.

## 3. Independent checks and gate

- Product command and result (Fatih, 13:17): `python -m pytest tests -q` in client-03-harborflow at `c52d93c` → **63 passed** ([product-pytest.txt](session-09/product-pytest.txt)). Before the run the same 61 HF-V1 tests (product PR #2, written from `public_expected_HF_V1.json`) were red on the `rules.py` stub `b60169b`: 51 failed / 12 passed (product CI #5/#6). Note: `rules.py` on `c52d93c` was written by a human (`47d77af`, Rafael), not by an agent run.
- Factory command and result (Fatih, 13:17): `python -m pytest tests/factory -q` at `c40945c` → **94 passed** ([factory-pytest.txt](session-09/factory-pytest.txt)), incl. 15 HarborFlow tests (PR #84): write area of product 03 from `allowed_write_paths`, no writes to client-01/client-02/data/tests, no HansePack context in a HarborFlow prompt, shipped `harborflow-03.json` separated (A3).
- Black-box / independent reference evidence: public smoke test `03_TOOLS/public_blackbox` against a fresh in-memory server (port 8040) on `c52d93c` → **2 passed** ([public-smoke.txt](session-09/public-smoke.txt)). Independent reference: all expected values in the product tests come from the unchanged customer file `public_expected_HF_V1.json` (SHA-256 checked by `test_hf_ac01_customer_data_unchanged`), never from agent output.
- Intentionally invalid input/fault, expected RED result, actual: (1) Factory test `test_harborflow_gate.py` injects "90 min = warning" into `harborflow/rules.py` and runs the real QA (pytest against `public_expected_HF_V1.json`): expected RED, actual 3× `changes_requested`, `not_released` even though the human clicks approved, `HF_AC05` failed; after correction → `released` (A4). (2) Product: all 10 records of `invalid_events.jsonl` rejected without state change, cross-customer reference → `unknown_order`, untrusted `note` treated as data (HF-AC06) – green on `c52d93c`.
- Gate reject/approve/recovery linked to actual SHA: `...`.

## 4. Human oversight / customer status

- Reviewer and timestamp (timezone): `...`.
- Exact product SHA reviewed: `...`.
- Tests/diff/UI/audit actually checked: `...`.
- Residual warnings with resolution or explicit no-go reasoning: `...`.
- Technical team decision (`released` / `blocked` / `no-go`): `...`.
- Instructor's customer acceptance (`pending` / `accepted` / `rejected`): `...`.

## 5. Measurement and cost

- **Ledger:** [`costs/usage.csv`](../costs/usage.csv), rows dated 2026-12-14 (task IDs `CUST-003`, `FACTORY-S9`).
- **CI runs (1 credit each, failures included; checked on GitHub Actions at 12:31):**
  - Factory `cait33/agentic_ai`: CI #189–#201 → 13 runs, 0 failed (#201 in progress at 12:31). After 12:31: [TBD 14:30].
  - Product `client-03-harborflow`: CI #1–#6 → 6 runs, 4 failed (#1, #2, #5, #6: HF tests red on the `rules.py` stub, expected), 2 passed (#3, #4). After 12:31: [TBD 14:30].
- **Agent calls (from traces):**
  - PO runs `d100a9d7` (1.4576) and `735703b2` (1.4110).
  - Factory runs `f4877a0f` (2.7191), `f297facd` (0.0006), `84a2c394` (1.9564), `0c81b721` (0.0280).
  - Total: 4 LLM calls, 7.57 credits.
- **Human hours recorded so far:** Francisco 1.05 h, Rafael 2.0 h, Fatih 1.7 h = 4.75 h (475 credits). Daniil, Caitlin: [TBD].
- **Unknown costs and known partial sum:** Daniil and Caitlin hours (`unknown` until recorded); CI runs after 12:31 ([TBD]). Known partial sum at 13:20: 475 human + 7.57 agent + 19 CI = **501.57 credits (partial, not a complete total)**.
- **Project-switch measurement (C1):** start commits Factory `9d3905c` (10:09) and product `6936a04` (10:33); result commits [TBD at freeze]. Iterations: 2 PO runs (run 1 changes requested), 4 Factory runs (`f4877a0f` blocked by `quotation/` write path, `f297facd` error, `84a2c394` invalid output → `rules.py` implemented manually, `0c81b721` verify-only released).
- **Baseline/experiment:** not due in S9.
- **Reuse vs new client-specific effort:** [Daniil].

### Session 09 actuals (as of 12:54; rows in `costs/usage.csv`)

| Category | Who | Quantity | Credits |
|---|---|---|---|
| Customer delivery `CUST-003`: S9 analysis, product repo + collaborators, customer issue #1, Factory brief `brief-t9.md`, 2 PO runs | Francisco | 0.8 h | 80.00 |
| Review `CUST-003`: PO runs 1+2 (changes requested → accepted), PR with evidence | Francisco | 0.25 h | 25.00 |
| Customer delivery `CUST-003`: product repo setup (fixtures, CI, FastAPI skeleton, HF-V1 stub), `rules.py` (47d77af) | Rafael | 1.0 h | 100.00 |
| Factory development `FACTORY-S9`: write-path guard, run 84a2c394, A3 security check | Rafael | 1.0 h | 100.00 |
| Customer delivery `CUST-003`: HF-V1 product tests (product PR #2) + CI fix (product PR #3) | Fatih | 0.9 h | 90.00 |
| Factory development `FACTORY-S9`: HarborFlow Factory tests A3/A4 (PR #84) | Fatih | 0.5 h | 50.00 |
| Customer delivery `CUST-003`: final regression `c52d93c` (63 passed) + Factory `c40945c` (94 passed) + public smoke test (2 passed), PR #87 | Fatih | 0.3 h | 30.00 |
| Review `FACTORY-S9`: Confirmed with a fresh checkout that Client 1 and 2 products are unchanged | Caitlin | 0.3 h | 30.00 |
| Customer delivery `CUST-003`: Built CSV and JSONL import tool | Caitlin | 1.25 h | 125.00 |
| Review `CUST-003`: Manually tested import tool | Caitlin | 0.3 h | 30.00 |
| Agents `CUST-003`: PO runs `d100a9d7` + `735703b2` | – | 2 LLM calls | 2.87 |
| Agents `CUST-003`: Factory runs `f4877a0f`, `f297facd`, `84a2c394`, `0c81b721` | – | 2 LLM calls | 4.70 |
| CI: Factory #189–#201 + product #1–#6 (until 12:31) | – | 19 runs | 19.00 |

### Budget S9–S12 (C4)

| Session | Planned scope | Budget (credits) |
|---|---|---|
| S9 | Project switch to HarborFlow, HF-V1 vertical slice | 1,200 |
| S10 | Persistence, browser UI, human decisions + audit, release candidate | 1,200 |
| S11 | CR-03 / HF-V2 and Factory experiment | 1,000 |
| S12 | Unknown partner change, blind acceptance, Factory Passport (incl. reserve) | 1,300 |
| **Total** | | **4,700** |

Basis: S6–S8 averaged about 940 credits per session, and more than 95 % of it was human time. Agent calls cost under 1 %. The bottleneck is human review and coordination: today two parallel versions of `harborflow-03.json`, `backend_api_engineer.py` and `session-09.md` caused merge conflicts. The main risk is that the small model (`qwen3:4b`) returned empty or invalid code (`84a2c394`), which leads to manual rework. Credits are a course abstraction; no cash ROI is claimed.
