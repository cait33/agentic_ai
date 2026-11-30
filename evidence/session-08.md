# Session 08 - 30/11/2026

Deliver the CR-02 change request (HP-V2 shipping rules) for HansePack (`client-02-quotation`), execute the R-02 controlled experiment comparing F-BASE and F-NEW on the same machine, complete customer handover (`HANDOVER.md`) while keeping Nordwerk `v1.0` untouched, and reconcile full S6–S8 project costs and third-customer architectural decisions.

## Tasks/Responsibilities

| Task | Person | What |
| ---- | ------ | ---- |
| 1 | Francisco | Write CR-02 change issue with impact analysis and Factory brief (`docs/customer-02/brief-t8.md`); run R-02 with F-NEW on the same machine as baseline + gate review |
| 1 | Rafael | Verify F-BASE/Q-BASE baseline and tag `HP-V1`; run CR-02 through the Factory as a real run (no `--verify-only`) |
| 1 | Fatih | Write V2 product tests prior to CR-02 run (Q01–Q14 under HP-V2 with Q06/Q10/Q11 explicit, lines/discounts unchanged, E01–E10) |
| 2 | Daniil | Implement F-NEW (agent permitted to add one new test file under `tests/`), tag it, write a short ADR; perform gate review of CR-02 run and explain Q06/Q10/Q11 |
| 2 | Rafael | Perform security review of the new F-NEW file-creation permission |
| 2 | Fatih | Write deterministic mocked Factory tests for F-NEW; build R-02 before/after comparison table |
| 3 | Caitlin | `evidence/session-08.md`, verify Nordwerk `v1.0` unchanged; perform human UI/JSON review of HP-V2; write `HANDOVER.md` |
| 3 | Rafael | Tag `HP-V2` release and verify fresh checkout startup/tests without Factory/LLM |
| 3 | Fatih | Run final regression suite on `HP-V2` |
| 4 | Francisco | Reconcile S6–S8 costs, conduct customer demo, and answer which Factory investment to retain for a third customer |
| 4 | Daniil | Answer with evidence which Nordwerk capability was actually reused and what work remained customer-specific |

Only existing roles (`organization/roles.yaml`) were used; no new agents or roles.
Merged without a second review: `[list PRs/branches or "none"]`; direct pushes to `main`: `[list commits or "none"]`. Reviewed by a second person: `[list PRs and reviewers]`.


## Repositories and commits

| | Repository | From | To |
|---|---|---|---|
| Factory | https://github.com/cait33/agentic_ai | `d1fe574` (end of s7) | `TODO` (end of s8) |
| HansePack product | https://github.com/franciscotbatista99/client-02-quotation | `3ef8387` (end of s7) | `TODO` (end of s8) |
| Nordwerk product (frozen) | https://github.com/franciscotbatista99/client-01-website | tag `v1.0` → `f1575ad` | unchanged |


## Baseline freeze (`HP-V1`), F-NEW capability & security review

### Baseline verified & tagged:

Q-BASE / HP-V1 (client-02-quotation): 3ef83876d663b4ffb7222655c54fe7e4271973c2 (pushed HP-V1 tag)
F-BASE (agentic_ai): 9a6e0ca5951729b77ef35f47d2a6b047027f2d91

### Security Review – F-NEW (`allowed_test_paths` permission)

- **Reviewed range:** `F-BASE` (`9a6e0ca`) .. `F-NEW` (`807f19e`)
- **Files reviewed:** `src/factory/project.py`, `src/agents/backend_api_engineer.py`, `src/agents/customer_workflow.py`
- **Decision:** **Approved** (least-privilege controls are enforced deterministically; minor residual risks documented below).

#### Verified Controls
1. **Opt-in least privilege:** `allowed_test_paths` defaults to `[]` in `ProjectConfig`. Projects that do not explicitly enable it (including Nordwerk and standard runs) raise `PermissionError` if the agent attempts to write a test file.
2. **Project isolation & path traversal protection:** Config validation (`_normalise_dirs`) rejects absolute paths and `..` segments. At write time, `ProjectConfig.product_test_file()` resolves the target path against `product_path.resolve()`, verifies `relative_to(root)`, and enforces prefix matching against `allowed_test_paths`. Cross-repo writes (e.g., to `client-01-website`) are blocked.
3. **Immutability of existing tests:** `target.exists()` raises `FileExistsError`, preventing the agent from modifying, weakening, or deleting existing business/acceptance tests (`Q01–Q14`, `E01–E10`, `HP-AC*`).
4. **Filename restriction (`test_*.py`):** Enforcing `target.name.startswith("test_") and target.suffix == ".py"` blocks writing `conftest.py` or arbitrary helper modules, preventing pytest fixture/hook hijacking.
5. **Static AST validation:** `write_new_test_file()` runs `_validate_ast_safety()` on generated test code before touching disk, applying the same import/call restrictions used for product code.
6. **Auditability:** `manifest.json` records `allowed_test_paths`, `generated_test_file`, and `generated_test_sha256` for every run.

#### Residual Risks & Minor Observations
1. **Per-call vs. per-run file limit:** `PythonImplementerOutput` limits the agent to at most 1 test file *per LLM call*, not per workflow run. Across correction rounds (`max_correction_rounds`), reusing the same filename triggers `FileExistsError`, while choosing a new name could leave more than one generated test file on disk. *Mitigation:* Human Gate inspects `git status` / `git diff` before merge.
2. **Generated test execution:** Generated tests are executed by the QA agent via `pytest`. *Mitigation:* AST safety filter blocks dangerous imports/builtins, existing tests cannot be altered, and Human Gate remains mandatory.
3. **Partial write order:** `write_new_test_file()` executes before `write_python_module()`; if module write fails, the newly created test file is not automatically rolled back. *Mitigation:* Run is marked `rejected` and never released; reviewer checks `git status`.


## CR-02 Execution & Release (`CUST-002` / `quotation-02-t8`)

- **Operator:** *Rafael* | **Gate Reviewer:** Daniil
- **Model:** `ollama` / `qwen3:4b` (`temperature: 0.0`)
- **Product repo (`client-02-quotation`):**
  - Baseline `Q-BASE` / `HP-V1`: `3ef83876d663b4ffb7222655c54fe7e4271973c2`
  - Input commit (with V2 tests): `3308b87c729c029e21164a3e84c617a12e951a40`
  - Result commit (`HP-V2` release, fixes #8): `5c74278d3966c407fe271ce7f85e48cafc105374`
- **Run 1 (escalated):** `6d5226f6-6243-42a7-9b63-ceb22c725d4f` — rejected at round 0 before write/QA due to AST safety block on existing CLI `import sys` (`"Blocked import in generated code: 'sys'"`); PO output cached.
- **Run 2 (released):** `85e3d10e-be19-4265-b273-1a61d0507d4a` — `round 0`, **201 passed / 0 failed** (`HP_AC01`–`HP_AC06`, `HP_AC08` all passed), PO cache hit (`1` agent call, `2.9101` credits, `195.82s` incl. gate wait).
- **Artifact SHA-256 (`quotation/pricing.py`):** `3f8217478bee4fd5455f43c08ca721569654456883ab5787f826345c43b34843`
- **Gate Review Note (Daniil):** Diff verified (shipping `1500` ct below `40000` ct goods net after discount, `0` from `40000` ct; `rule_version` updated to `HP-V2`; lines, discounts, rounding, `E01`–`E10`, and CLI unchanged). Verified edge cases: `Q06` (`45000` net -> `0` shipping, total `45000`), `Q09` (list `40000` but `36000` net -> `1500` shipping, total `37500`), `Q10` (`40000` net -> `0` shipping, total `40000`), `Q11` (`38750` net -> `1500` shipping, total `40250`).


## R-02 controlled experiment (F-BASE vs. F-NEW)

Same task R-02, same HP-V1 Q-BASE input (`3ef8387`, clean, fresh isolated copy per run), same model
`ollama / qwen3:4b` (temperature 0, json mode, max 3072 output tokens), PO cache off, same independent checks
(`tests/r02/check_r02.py`, CRLF-fixed version for all runs). Experiment results are never merged into the customer product.

| Metric | Baseline F-BASE `01b79f0c` (S7) | F-NEW run 1 `2462738c` | F-NEW run 2 `f9672685` |
|---|---|---|---|
| Machine / operator | baseline machine (Rafael's PC), Francisco | **Daniil's machine** (not the baseline machine) | baseline machine (Rafael's PC), directed by Francisco |
| Factory input | `9a6e0ca` (F-BASE, clean) | `d1fe574` **+ uncommitted F-NEW** (dirty) | `070236e` (F-NEW #69–#71, clean) |
| Test permission `allowed_test_paths` | – | `tests/` | `tests/` |
| Agent wrote a test file | no (not possible) | **no** (`test_file: null`; agent notes claim it did) | **no** (`test_file: null`) |
| R02-1…R02-6, R02-8 on agent output | passed | passed | passed |
| **R02-7** (own test for the field) on agent output | **failed** | **failed** | **failed** |
| Correction rounds | 0 | 1 (human asked for the test; round 1 still no test) | 0 |
| LLM calls | 2 | 3 | 2 |
| Agent seconds (PO + implementer + QA) | 177 s | 91 s | 91 s |
| Agent credits | 3.85 | 4.04 (+5 %) | 2.99 (−22 %) |
| Run duration incl. human wait | 554 s | 904 s | 185 s |
| Human rework for R02-7 | ≈ 5 min (Francisco, test file 9 lines, `4fda164`) | none – run used as measurement only | ≈ 3 min (13:19–13:22, Francisco, rework `3611ce1`, same test as baseline) |
| Result after rework | R02-1…8 passed, 154 product tests | – | R02-1…8 passed, 154 product tests |
| Gate | approved (Francisco) | changes_requested → approved (Daniil) | approved (Francisco, empty comment) |
| Raw data | `runs/quotation-02-r02/01b79f0c…`, `evidence/session-07/r02/` | `evidence/session-08/r02/run1-raw/`, `fnew-run1-agent-output.txt` | `runs/quotation-02-r02-fnew/f9672685…`, `fnew-run2-agent-output.txt`, `fnew-run2-after-rework.txt` |

**Result against the hypothesis** (S7: R02-7 failed → passed on agent output, rework ≈ 5 min → 0, credits ≤ +20 %):
**not confirmed.** Credits stayed within the limit (+5 % / −22 %), but in neither F-NEW run did the agent use the new
permission, so R02-7 still failed and a human had to write the same test again (≈ 3 min instead of ≈ 5 min, because the
test was already known – not an effect of F-NEW). QA stayed green without the task test, so the gate cannot see the gap.

**Limits:** only 2 F-NEW runs; run 1 ran on an uncommitted Factory and on a different machine (not comparable with the
baseline, kept as additional data). The permission was optional, and the small model (`qwen3:4b`) ignored it.
The mocked Factory tests (`tests/factory/test_f_new_test_file.py`, PR #72, 75 passed) show the mechanism itself works
and is fail-closed; the security review (Rafael) approved it. One-off improvement effort (F-NEW, tests, review) is
booked separately under `FACTORY-S8`.

**Decision proposal: adapt** – keep the safe mechanism, but make the test file mandatory when the brief requires a test
(missing → `changes_requested`); not yet measured, to be checked in the next R-02 repeat. Final keep/adapt/revert decision: team.


## Nordwerk Check

**Nordwerk frozen:** Fresh checkout of tag `v1.0` (`f1575ad`), `git status` clean, 44 passed, `index.html` + `en.html` load via `python -m http.server 8000 --directory site` (Caitlin, 13:46) – [`evidence/session-08/nordwerk-v1.0-check-s8.txt`](session-08/nordwerk-v1.0-check-s8.txt).

## Nordwerk (`client-01-website`) vs. HansePack (`client-02-quotation`): Reused vs. Customer-Specific (Task 4)

| Dimension | Reused from Nordwerk / Shared Factory | Remained Customer-Specific to HansePack (`client-02-quotation`) | Evidence                                                                                                                                                 |
|---|---|---|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Workflow & State Machine** | Same LangGraph delivery pipeline (`requirements` -> `implementation` -> `qa` with `correct_after_qa` up to `max_correction_rounds = 2` -> `human_gate`), plus `--verify-only` and `--record-result`. | Target artifact type and implementer adapter: static HTML (`site/index.html`, `web_implementer`) for Nordwerk vs. Python pricing/export modules (`quotation/pricing.py`, `quotation/export.py`, `backend_api_engineer`) for HansePack. | `src/agents/customer_workflow.py`, `projects/website-01.json`, `projects/quotation-02-r02*.json`                                                         |
| **Human Gate & Release Controls** | Same release-gate invariant: agent `approved` is recommendation-only; `released` requires human `approved`, green QA, zero `release_blockers`, and matching artifact SHA-256 before and after review. | Domain-specific gate checks: browser visual/link inspection (`N-01`–`N-03`, `http://localhost:8000`) for Nordwerk vs. `git diff`, `pytest`, `calculation_note`, and `HP-V2` threshold edge cases (`Q06`, `Q09`, `Q10`, `Q11`) for HansePack. | `cli_decision`, `make_decision`, `release_blockers` in `customer_workflow.py`; `review-*.json`                                                           |
| **Project Configuration & Isolation** | Same `ProjectConfig` loader (`projects/*.json`), isolated product checkouts/worktrees, and unified run evidence schema (`manifest.json`, `trace.jsonl`, `implementation-N.json`, `qa-round-N.json`, `review-N.json`, `logs/agent-runs.jsonl`). | Customer briefs, catalog/reference fixtures (`HansePack_Katalog.json`, `HansePack_Referenzfaelle.json`), test naming patterns (`ac\d{2}` vs. `hp_ac\d{2}`), and opt-in `allowed_test_paths: ["tests/"]` for R-02 `F-NEW`. | `src/factory/project.py`, `runs/quotation-02-r02-fnew/2462738c-c221-4ede-a0c6-ac785233e664`, `runs/quotation-02-t8/85e3d10e-be19-4265-b273-1a61d0507d4a` |
| **Business & Pricing Logic** | None — zero Nordwerk domain rules were carried over; Nordwerk stayed frozen at tag `v1.0` (`f1575ad`, clean checkout, 44 tests passing). | Catalog SKU prices, volume discount tiers, `ROUND_HALF_UP` rounding, shipping rules (`HP-V1`: 50,000 ct threshold / 1,200 ct shipping -> `HP-V2`: 40,000 ct post-discount threshold / 1,500 ct shipping), `QuoteError` (`E01`–`E10`), and JSON `calculation_note`. | `quotation/pricing.py`, `quotation/export.py`, commit `5c74278d`, `evidence/session-08/nordwerk-v1.0-check-s8.txt`                                       |

## Cost

### Plan

| Session | Planned scope | Budget (credits) |
|---|---|---|
| S8 (reserve) | CR-02 / HP-V2 shipping rule (HP-AC08), HP-AC09 release, Factory change + R-02 repeat | 600 reserve |

### Session 08 Actuals

| Category | Who | Quantity        | Credits          |
| -------- | --- |-----------------|------------------|
| Customer delivery `CUST-002`: CR-02 issue, impact analysis, brief `brief-t8.md`, demo | Francisco | `<X.XX>` h      | `<XXX.XX>`       |
| Factory development `FACTORY-S8`: F-NEW implementation (`tests/` write capability), tag, ADR | Daniil | `0.35` h        | `35.00`          |
| Review `FACTORY-S8`: security review of F-NEW permissions | Rafael | `<X.XX>` h      | `<XXX.XX>`       |
| Customer delivery `CUST-002`: HP-V2 product tests (`Q01`–`Q14`, `E01`–`E10`), CR-02 blocker analysis + CLI prep (product PR #15), final regression, tag `HP-V2` | Fatih | 1.05 h          | 105.00           |
| Factory development `FACTORY-S8`: mocked Factory tests for F-NEW (PR #72, incl. fail-closed fix), R-02 before/after table | Fatih | 1.05 h          | 105.00           |
| Customer delivery `CUST-002`: `HP-V1`/`HP-V2` tags, R-02 baseline run, fresh checkout test | Rafael | `<X.XX>` h      | `<XXX.XX>`       |
| Customer delivery `CUST-002`: `evidence/session-08.md`, time tracking, R-02 table, `HANDOVER.md`, UI/JSON & Nordwerk checks | Caitlin | `<X.XX>` h      | `<XXX.XX>`       |
| Review / Gate `CUST-002`: CR-02 gate reviews & Q06/Q10/Q11 explanation | Daniil + Francisco | `0.25` h        | `50.00`          |
| Agents `CUST-002` (R-02 F-BASE): run `<run-id-base>` (incl. any failed rounds) | – | `<N>` LLM calls | `<X.XX>`         |
| Agents `CUST-002` (R-02 F-NEW): run `<run-id-new>` (incl. any failed rounds) | – | `<N>` LLM calls | `<X.XX>`         |
| Agents `CUST-002`: failed / aborted runs in S8 (`<run-ids or "none">`) | – | `<N>` LLM calls | `<X.XX>`         |
| CI / Automated checks | – | ``              | `<0.00 or X.XX>` |
| Category | Who | Quantity | Credits |
| -------- | --- | -------- | ------- |
| Customer delivery `CUST-002`: S7 feedback correction (`ec8bbb0`), CR-02 impact analysis (issue #8), brief `brief-t8.md` + config | Francisco | 1.0 h | 100.00 |
| R-02 (separate): F-NEW run `f9672685` – gate, `check_r02`, rework, evidence | Francisco | 0.5 h | 50.00 |
| Customer delivery `CUST-002`: S6–S8 cost reconciliation, answer to question 3 | Francisco | 0.2 h | 20.00 |
| Customer delivery `CUST-002`: pre-flight, CR-02 runs, release commit `5c74278` | Rafael | 2.5 h | 250.00 |
| Review `FACTORY-S8`: security review of F-NEW | Rafael | 1.25 h | 125.00 |
| R-02 (separate): F-NEW implementation + tests, run `2462738c`, tag, ADR | Daniil | 0.35 h | 35.00 |
| Review `CUST-002`: CR-02 gate + Q06/Q10/Q11, reuse analysis | Daniil | 0.25 h | 25.00 |
| Customer delivery `CUST-002`: HP-V2 product tests, CLI prep PR #15, final regression, tag `HP-V2` | Fatih | 1.05 h | 105.00 |
| Factory development `FACTORY-S8`: mocked F-NEW tests (PR #72), R-02 table | Fatih | 1.05 h | 105.00 |
| Customer delivery `CUST-002`: `session-08.md`, UI/JSON review, `HANDOVER.md`, Nordwerk check | Caitlin | `<h>` | `<credits>` |
| Agents `CUST-002`: CR-02 runs `6d5226f6` + `d02db977` (failed, not released) + `85e3d10e` (released) | – | 4 LLM calls | 10.22 |
| Agents R-02: F-NEW runs `2462738c` + `f9672685` | – | 5 LLM calls | 7.03 |
| CI | – | `<N runs on 30 Nov>` | `<N>` |

### S6–S8 Cumulative Cost & Budget Reconciliation

| Session | Scope | Planned Budget (credits) | Human Hours | Human Credits | Agent Credits | CI Credits | Actual Total (credits) | Budget Deviation |
|---|---|---|---|---|---|---|---|---|
| S6 | Customer switch + HP-V1 core (`Q01`, `Q03`, `E01`) | – (unbudgeted) | 11.25 h | 1125.00 | 3.95 | 0.00 | 1128.95 | n/a |
| S7 | Full HP-V1 (`Q01`–`Q14`, `E01`–`E10`), Web UI, JSON export | 1600.00 | 5.55 h | 555.00 | 12.86 | 28.00 | 595.86 | −1004.14 (−62.8 %) |
| S8 | CR-02 (`HP-V2`), R-02 experiment, handover | 600.00 | `<XX.XX>` h | `<XXXX.XX>` | `<XX.XX>` | `<X.XX>` | `<XXXX.XX>` | `<+/- XXX.XX>` (`<+/- X.X%>`) |
| **Total S6–S8** | **All HansePack & Factory S6–S8 work** | **2200.00** (S7–S8) | **`<XX.XX>` h** | **`<XXXX.XX>`** | **`<XX.XX>`** | **`<X.XX>`** | **`<XXXX.XX>`** | **`<+/- XXX.XX>`** |

- **Allocation split (S6–S8):** Customer delivery & project switch (`CUST-002`): `<XXXX.XX>` credits (`<XX.XX>` h human + `<XX.XX>` agent) vs. reusable Factory engineering (`FACTORY-S6..S8`): `<XXXX.XX>` credits (`<XX.XX>` h human + `<XX.XX>` agent).
- **Methodological note:** All figures are internal engineering effort credits (`100 credits/h` + LLM token credits)