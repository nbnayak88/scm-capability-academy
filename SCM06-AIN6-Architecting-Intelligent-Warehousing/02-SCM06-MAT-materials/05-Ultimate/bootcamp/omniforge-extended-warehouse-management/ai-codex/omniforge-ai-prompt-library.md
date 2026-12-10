# OmniForge AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OMF-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OMF-001 Explain

```
Role: you assist the Slotting Analyst at OmniForge. Use case: Slotting Optimiser (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Slotting Analyst at OmniForge. Use case: Slotting Optimiser (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the bulk additive storage. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Slotting Analyst at OmniForge. Use case: Slotting Optimiser (AIU-OMF-01). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniForge. Use case: Slotting Optimiser (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Slotting Analyst at OmniForge. Use case: Slotting Optimiser (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OMF-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OMF-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OMF-006 Explain

```
Role: you assist the Warehouse Manager at OmniForge. Use case: Labour Forecaster (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Warehouse Manager at OmniForge. Use case: Labour Forecaster (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the plant spare parts issue. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Warehouse Manager at OmniForge. Use case: Labour Forecaster (AIU-OMF-02). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniForge. Use case: Labour Forecaster (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Warehouse Manager at OmniForge. Use case: Labour Forecaster (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OMF-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OMF-R03). Proposes waves that meet carrier cut-offs.

### PR-OMF-011 Explain

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Wave Planner (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Wave Planner (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bagged cement dispatch. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Wave Planner (AIU-OMF-03). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Wave Planner (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Wave Planner (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OMF-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OMF-R02). Flags receipts that differ from the notice.

### PR-OMF-016 Explain

```
Role: you assist the Inbound Supervisor at OmniForge. Use case: Receipt Difference Flagger (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Inbound Supervisor at OmniForge. Use case: Receipt Difference Flagger (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the bulk additive storage. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Inbound Supervisor at OmniForge. Use case: Receipt Difference Flagger (AIU-OMF-04). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniForge. Use case: Receipt Difference Flagger (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniForge. Use case: Receipt Difference Flagger (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OMF-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OMF-R05). Suggests likely reasons for count differences from move history.

### PR-OMF-021 Explain

```
Role: you assist the Inventory Controller at OmniForge. Use case: Count Difference Explainer (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Inventory Controller at OmniForge. Use case: Count Difference Explainer (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the plant spare parts issue. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Inventory Controller at OmniForge. Use case: Count Difference Explainer (AIU-OMF-05). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Inventory Controller at OmniForge. Use case: Count Difference Explainer (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Inventory Controller at OmniForge. Use case: Count Difference Explainer (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OMF-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OMF-R03). Suggests replenishment before busy waves.

### PR-OMF-026 Explain

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Replenishment Advisor (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Replenishment Advisor (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bagged cement dispatch. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Replenishment Advisor (AIU-OMF-06). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Replenishment Advisor (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniForge. Use case: Replenishment Advisor (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OMF-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OMF-R04). Suggests the right carton for each order.

### PR-OMF-031 Explain

```
Role: you assist the Warehouse Operator at OmniForge. Use case: Carton Size Advisor (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Warehouse Operator at OmniForge. Use case: Carton Size Advisor (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the bulk additive storage. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Warehouse Operator at OmniForge. Use case: Carton Size Advisor (AIU-OMF-07). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniForge. Use case: Carton Size Advisor (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Warehouse Operator at OmniForge. Use case: Carton Size Advisor (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OMF-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OMF-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OMF-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniForge. Use case: Shift Summary Writer (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniForge. Use case: Shift Summary Writer (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the plant spare parts issue. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniForge. Use case: Shift Summary Writer (AIU-OMF-08). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniForge. Use case: Shift Summary Writer (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniForge. Use case: Shift Summary Writer (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OMF-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OMF-R05). Flags stock close to expiry.

### PR-OMF-041 Explain

```
Role: you assist the Inventory Controller at OmniForge. Use case: Expiry Watcher (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Inventory Controller at OmniForge. Use case: Expiry Watcher (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bagged cement dispatch. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Inventory Controller at OmniForge. Use case: Expiry Watcher (AIU-OMF-09). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Inventory Controller at OmniForge. Use case: Expiry Watcher (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Inventory Controller at OmniForge. Use case: Expiry Watcher (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OMF-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OMF-R09). Finds repeated stock adjustments by user or bin.

### PR-OMF-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniForge. Use case: Adjustment Pattern Watcher (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniForge. Use case: Adjustment Pattern Watcher (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the bulk additive storage. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniForge. Use case: Adjustment Pattern Watcher (AIU-OMF-10). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniForge. Use case: Adjustment Pattern Watcher (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniForge. Use case: Adjustment Pattern Watcher (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OMF-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OMF-R07). Checks putaway proposals against hazard rules.

### PR-OMF-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniForge. Use case: Hazard Storage Checker (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniForge. Use case: Hazard Storage Checker (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the plant spare parts issue. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniForge. Use case: Hazard Storage Checker (AIU-OMF-11). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniForge. Use case: Hazard Storage Checker (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniForge. Use case: Hazard Storage Checker (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OMF-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Task Allocation Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Task Allocation Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bagged cement dispatch. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Task Allocation Fairness Auditor (AIU-OMF-12). Check the draft below against dry storage for bagged cement, first-in-first-out by age and controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Task Allocation Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Task Allocation Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
