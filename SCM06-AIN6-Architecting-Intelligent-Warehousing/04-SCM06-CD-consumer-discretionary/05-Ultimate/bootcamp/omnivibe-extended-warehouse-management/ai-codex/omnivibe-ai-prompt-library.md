# OmniVibe AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OVC-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OVC-001 Explain

```
Role: you assist the Slotting Analyst at OmniVibe. Use case: Slotting Optimiser (AIU-OVC-01). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Slotting Analyst at OmniVibe. Use case: Slotting Optimiser (AIU-OVC-01). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the returns processing. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Slotting Analyst at OmniVibe. Use case: Slotting Optimiser (AIU-OVC-01). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniVibe. Use case: Slotting Optimiser (AIU-OVC-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Slotting Analyst at OmniVibe. Use case: Slotting Optimiser (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OVC-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OVC-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OVC-006 Explain

```
Role: you assist the Warehouse Manager at OmniVibe. Use case: Labour Forecaster (AIU-OVC-02). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the Warehouse Manager at OmniVibe. Use case: Labour Forecaster (AIU-OVC-02). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online order pick and pack. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the Warehouse Manager at OmniVibe. Use case: Labour Forecaster (AIU-OVC-02). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniVibe. Use case: Labour Forecaster (AIU-OVC-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the Warehouse Manager at OmniVibe. Use case: Labour Forecaster (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OVC-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OVC-R03). Proposes waves that meet carrier cut-offs.

### PR-OVC-011 Explain

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Wave Planner (AIU-OVC-03). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Wave Planner (AIU-OVC-03). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment pick. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Wave Planner (AIU-OVC-03). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Wave Planner (AIU-OVC-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Wave Planner (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OVC-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OVC-R02). Flags receipts that differ from the notice.

### PR-OVC-016 Explain

```
Role: you assist the Inbound Supervisor at OmniVibe. Use case: Receipt Difference Flagger (AIU-OVC-04). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Inbound Supervisor at OmniVibe. Use case: Receipt Difference Flagger (AIU-OVC-04). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the returns processing. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Inbound Supervisor at OmniVibe. Use case: Receipt Difference Flagger (AIU-OVC-04). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniVibe. Use case: Receipt Difference Flagger (AIU-OVC-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniVibe. Use case: Receipt Difference Flagger (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OVC-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OVC-R05). Suggests likely reasons for count differences from move history.

### PR-OVC-021 Explain

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Count Difference Explainer (AIU-OVC-05). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Count Difference Explainer (AIU-OVC-05). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online order pick and pack. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Count Difference Explainer (AIU-OVC-05). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Count Difference Explainer (AIU-OVC-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Count Difference Explainer (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OVC-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OVC-R03). Suggests replenishment before busy waves.

### PR-OVC-026 Explain

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Replenishment Advisor (AIU-OVC-06). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Replenishment Advisor (AIU-OVC-06). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment pick. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Replenishment Advisor (AIU-OVC-06). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Replenishment Advisor (AIU-OVC-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniVibe. Use case: Replenishment Advisor (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OVC-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OVC-R04). Suggests the right carton for each order.

### PR-OVC-031 Explain

```
Role: you assist the Warehouse Operator at OmniVibe. Use case: Carton Size Advisor (AIU-OVC-07). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Warehouse Operator at OmniVibe. Use case: Carton Size Advisor (AIU-OVC-07). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the returns processing. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Warehouse Operator at OmniVibe. Use case: Carton Size Advisor (AIU-OVC-07). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniVibe. Use case: Carton Size Advisor (AIU-OVC-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Warehouse Operator at OmniVibe. Use case: Carton Size Advisor (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OVC-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OVC-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OVC-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniVibe. Use case: Shift Summary Writer (AIU-OVC-08). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniVibe. Use case: Shift Summary Writer (AIU-OVC-08). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online order pick and pack. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniVibe. Use case: Shift Summary Writer (AIU-OVC-08). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniVibe. Use case: Shift Summary Writer (AIU-OVC-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniVibe. Use case: Shift Summary Writer (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OVC-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OVC-R05). Flags stock close to expiry.

### PR-OVC-041 Explain

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Expiry Watcher (AIU-OVC-09). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Expiry Watcher (AIU-OVC-09). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment pick. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Expiry Watcher (AIU-OVC-09). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Expiry Watcher (AIU-OVC-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Inventory Controller at OmniVibe. Use case: Expiry Watcher (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OVC-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OVC-R09). Finds repeated stock adjustments by user or bin.

### PR-OVC-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniVibe. Use case: Adjustment Pattern Watcher (AIU-OVC-10). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniVibe. Use case: Adjustment Pattern Watcher (AIU-OVC-10). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the returns processing. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniVibe. Use case: Adjustment Pattern Watcher (AIU-OVC-10). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniVibe. Use case: Adjustment Pattern Watcher (AIU-OVC-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniVibe. Use case: Adjustment Pattern Watcher (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OVC-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OVC-R07). Checks putaway proposals against hazard rules.

### PR-OVC-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniVibe. Use case: Hazard Storage Checker (AIU-OVC-11). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniVibe. Use case: Hazard Storage Checker (AIU-OVC-11). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online order pick and pack. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniVibe. Use case: Hazard Storage Checker (AIU-OVC-11). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniVibe. Use case: Hazard Storage Checker (AIU-OVC-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniVibe. Use case: Hazard Storage Checker (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OVC-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Task Allocation Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Task Allocation Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment pick. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Task Allocation Fairness Auditor (AIU-OVC-12). Check the draft below against store cut-off times, online delivery promises and returns grading before restock. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Task Allocation Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Task Allocation Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
