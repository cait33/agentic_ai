# Session 09 – Customer 03 HarborFlow

**Team:** 2 | **Session/date:** 14/12/2026 | **Freeze (Europe/Berlin):** TODO

## 1. Product and Factory identity

- Product repository: https://github.com/franciscotbatista99/client-03-harborflow, input SHA `...`, delivered SHA `...`, released tag `...`, Git worktree clean `yes/no`.
- Factory repository: https://github.com/cait33/agentic_ai, input SHA `...`, output SHA `...`, configuration file `...`, clean worktree `yes/no`.
- Previous customer 01 / 02 freeze commits: f1575ad / 9a8c1f2; evidence they remain unchanged (checked by Caitlin, 10:58):
    01: commit SHA unchanged
        From a fresh checkout:
            Manual test using python -m http.server 8000 --directory site - both pages load and are unchanged
            Product tests using python -m pytest tests -q - 44 passed in 0.18s
    02: commit SHA unchanged
        From a fresh checkout:
            Manual test using python -m quotation.web - page loads and calculates correctly, is unchanged
            Product tests using python -m pytest - 201 passed in 2.10s
- Customer issue and explicit acceptance criteria: `URL`, `HF-AC...`.

## 2. Real agent/human chain

| Real workflow/run ID | Provider + model + settings | Structured capability → capability | Tool actions | Product diff/commit | Human intervention |
|---|---|---|---|---|---|
| `...` | `...` | `...` | `...` | `...` | `...` |

- Unsuccessful attempts, loops, retry bounds, warnings and unknowns: `...`.
- No inference from mocked tests that a live LLM worked: `...`.

## 3. Independent checks and gate

- Product command and result: `...`.
- Factory command and result: `...`.
- Black-box / independent reference evidence: `...`.
- Intentionally invalid input/fault (if due), expected RED result, actual: `...`.
- Gate reject/approve/recovery linked to actual SHA: `...`.

## 4. Human oversight / customer status

- Reviewer and timestamp (timezone): `...`.
- Exact product SHA reviewed: `...`.
- Tests/diff/UI/audit actually checked: `...`.
- Residual warnings with resolution or explicit no-go reasoning: `...`.
- Technical team decision (`released` / `blocked` / `no-go`): `...`.
- Instructor's customer acceptance (`pending` / `accepted` / `rejected`): `...`.

## 5. Measurement and cost

- Ledger link (all human/agent/CI, failed attempts incl.): `...`.
- Exact CI-run list and count checked against GitHub: `...`.
- Unknown cost categories and **known partial sum** (do not claim a complete total): `...`.
- Baseline/experiment input/model/criteria/quality/rework/costs (if due): `...`.
- Reuse vs new client-specific effort: `...`.

## 6. Next steps (maximum three)

1. `...`
2. `...`
3. `...`
