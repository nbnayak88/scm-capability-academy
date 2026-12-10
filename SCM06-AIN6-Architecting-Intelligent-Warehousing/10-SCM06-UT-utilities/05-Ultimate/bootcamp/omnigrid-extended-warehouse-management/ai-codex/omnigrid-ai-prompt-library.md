# OmniGrid AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OGU-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OGU-001 Explain

```
Role: you assist the Slotting Analyst at OmniGrid. Use case: Slotting Optimiser (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Slotting Analyst at OmniGrid. Use case: Slotting Optimiser (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable drum storage. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Slotting Analyst at OmniGrid. Use case: Slotting Optimiser (AIU-OGU-01). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniGrid. Use case: Slotting Optimiser (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Slotting Analyst at OmniGrid. Use case: Slotting Optimiser (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OGU-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OGU-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OGU-006 Explain

```
Role: you assist the Warehouse Manager at OmniGrid. Use case: Labour Forecaster (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the Warehouse Manager at OmniGrid. Use case: Labour Forecaster (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm spares depot. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the Warehouse Manager at OmniGrid. Use case: Labour Forecaster (AIU-OGU-02). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniGrid. Use case: Labour Forecaster (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the Warehouse Manager at OmniGrid. Use case: Labour Forecaster (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OGU-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OGU-R03). Proposes waves that meet carrier cut-offs.

### PR-OGU-011 Explain

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Wave Planner (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Wave Planner (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter issue to installers. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Wave Planner (AIU-OGU-03). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Wave Planner (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Wave Planner (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OGU-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OGU-R02). Flags receipts that differ from the notice.

### PR-OGU-016 Explain

```
Role: you assist the Inbound Supervisor at OmniGrid. Use case: Receipt Difference Flagger (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Inbound Supervisor at OmniGrid. Use case: Receipt Difference Flagger (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable drum storage. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Inbound Supervisor at OmniGrid. Use case: Receipt Difference Flagger (AIU-OGU-04). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniGrid. Use case: Receipt Difference Flagger (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniGrid. Use case: Receipt Difference Flagger (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OGU-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OGU-R05). Suggests likely reasons for count differences from move history.

### PR-OGU-021 Explain

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Count Difference Explainer (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Count Difference Explainer (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm spares depot. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Count Difference Explainer (AIU-OGU-05). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Count Difference Explainer (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Count Difference Explainer (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OGU-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OGU-R03). Suggests replenishment before busy waves.

### PR-OGU-026 Explain

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Replenishment Advisor (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Replenishment Advisor (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter issue to installers. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Replenishment Advisor (AIU-OGU-06). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Replenishment Advisor (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniGrid. Use case: Replenishment Advisor (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OGU-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OGU-R04). Suggests the right carton for each order.

### PR-OGU-031 Explain

```
Role: you assist the Warehouse Operator at OmniGrid. Use case: Carton Size Advisor (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Warehouse Operator at OmniGrid. Use case: Carton Size Advisor (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable drum storage. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Warehouse Operator at OmniGrid. Use case: Carton Size Advisor (AIU-OGU-07). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniGrid. Use case: Carton Size Advisor (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Warehouse Operator at OmniGrid. Use case: Carton Size Advisor (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OGU-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OGU-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OGU-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniGrid. Use case: Shift Summary Writer (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniGrid. Use case: Shift Summary Writer (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm spares depot. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniGrid. Use case: Shift Summary Writer (AIU-OGU-08). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniGrid. Use case: Shift Summary Writer (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniGrid. Use case: Shift Summary Writer (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OGU-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OGU-R05). Flags stock close to expiry.

### PR-OGU-041 Explain

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Expiry Watcher (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Expiry Watcher (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter issue to installers. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Expiry Watcher (AIU-OGU-09). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Expiry Watcher (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Inventory Controller at OmniGrid. Use case: Expiry Watcher (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OGU-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OGU-R09). Finds repeated stock adjustments by user or bin.

### PR-OGU-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniGrid. Use case: Adjustment Pattern Watcher (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniGrid. Use case: Adjustment Pattern Watcher (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable drum storage. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniGrid. Use case: Adjustment Pattern Watcher (AIU-OGU-10). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniGrid. Use case: Adjustment Pattern Watcher (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniGrid. Use case: Adjustment Pattern Watcher (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OGU-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OGU-R07). Checks putaway proposals against hazard rules.

### PR-OGU-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniGrid. Use case: Hazard Storage Checker (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniGrid. Use case: Hazard Storage Checker (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm spares depot. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniGrid. Use case: Hazard Storage Checker (AIU-OGU-11). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniGrid. Use case: Hazard Storage Checker (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniGrid. Use case: Hazard Storage Checker (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OGU-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Task Allocation Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Task Allocation Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter issue to installers. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Task Allocation Fairness Auditor (AIU-OGU-12). Check the draft below against minimum stock for critical spares, safe storage of heavy items and fast emergency issue. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Task Allocation Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Task Allocation Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
