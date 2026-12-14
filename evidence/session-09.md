# Session 09 Evidence — HarborFlow (HF-V1)

- **Date (UTC):** 2026-12-14
- **Project:** harborflow-03 (client-03-harborflow)
- **Reviewer:** Francisco Batista
- **Product Repository:** https://github.com/franciscotbatista99/client-03-harborflow (C:\Users\Utilizador\client-03-harborflow)
- **Product Commit:** 47d77afb4f7a4b02fa5e4c011522df036acc94d4
- **Factory Run ID:** 84a2c394-031c-4581-b2dc-72ac3560fe54
- **Factory Commit:** 1c207e3
- **Local Model:** Ollama (qwen3:4b)

## 1. Implementation & Factory Changes

- Updated src/agents/backend_api_engineer.py so harborflow/ is allowed alongside quotation/ and configured write paths.
- Implemented RULE_VERSION = "HF-V1", parse_utc_timestamp, alidate_order_record, alidate_event_record, compute_order_state, and evaluate_exception in harborflow/rules.py (committed in client-03-harborflow at 47d77afb4f7a4b02fa5e4c011522df036acc94d4).
- Recorded the run result and manual intervention in uns/harborflow-03/84a2c394-031c-4581-b2dc-72ac3560fe54/manifest.json (1c207e3).

## 2. HF-V1 Validation Results

- **Warning (30 <= delay_minutes <= 89):** Verified severity='warning' and proposed_action='request_update'.
- **Critical (delay_minutes >= 90):** Verified severity='critical' and proposed_action='notify_customer'; terminal statuses (DELIVERED, CANCELLED) return None, and priority does not alter thresholds.
- **Event Ordering & Tie-Break:** Verified effective event selection by maximum (event_time, event_id) regardless of arrival order, falling back to planned_delivery_at when eta is None.
- **Cross-Customer Isolation & Invalid Events:** Verified tenant scoping by (customer_id, order_id) (rejecting cross-customer/unknown order pairs such as ELBE on HF-NOR-002 or HF-NOR-999) alongside schema-level error codes on malformed events in data/invalid_events.jsonl.
