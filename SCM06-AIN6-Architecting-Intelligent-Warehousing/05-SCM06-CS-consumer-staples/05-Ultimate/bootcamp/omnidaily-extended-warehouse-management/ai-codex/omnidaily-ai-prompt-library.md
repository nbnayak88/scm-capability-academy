# OmniDaily AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (ODG-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-ODG-001 Explain

```
Role: you assist the Slotting Analyst at OmniDaily. Use case: Slotting Optimiser (AIU-ODG-01). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Slotting Analyst at OmniDaily. Use case: Slotting Optimiser (AIU-ODG-01). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion display build. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Slotting Analyst at OmniDaily. Use case: Slotting Optimiser (AIU-ODG-01). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniDaily. Use case: Slotting Optimiser (AIU-ODG-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Slotting Analyst at OmniDaily. Use case: Slotting Optimiser (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-ODG-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (ODG-R01). Forecasts labour needed per shift from orders and receipts.

### PR-ODG-006 Explain

```
Role: you assist the Warehouse Manager at OmniDaily. Use case: Labour Forecaster (AIU-ODG-02). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the Warehouse Manager at OmniDaily. Use case: Labour Forecaster (AIU-ODG-02). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the retailer pallet build. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the Warehouse Manager at OmniDaily. Use case: Labour Forecaster (AIU-ODG-02). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniDaily. Use case: Labour Forecaster (AIU-ODG-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the Warehouse Manager at OmniDaily. Use case: Labour Forecaster (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-ODG-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (ODG-R03). Proposes waves that meet carrier cut-offs.

### PR-ODG-011 Explain

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Wave Planner (AIU-ODG-03). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Wave Planner (AIU-ODG-03). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the chilled order pick. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Wave Planner (AIU-ODG-03). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Wave Planner (AIU-ODG-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Wave Planner (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-ODG-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (ODG-R02). Flags receipts that differ from the notice.

### PR-ODG-016 Explain

```
Role: you assist the Inbound Supervisor at OmniDaily. Use case: Receipt Difference Flagger (AIU-ODG-04). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Inbound Supervisor at OmniDaily. Use case: Receipt Difference Flagger (AIU-ODG-04). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion display build. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Inbound Supervisor at OmniDaily. Use case: Receipt Difference Flagger (AIU-ODG-04). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniDaily. Use case: Receipt Difference Flagger (AIU-ODG-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniDaily. Use case: Receipt Difference Flagger (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-ODG-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (ODG-R05). Suggests likely reasons for count differences from move history.

### PR-ODG-021 Explain

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Count Difference Explainer (AIU-ODG-05). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Count Difference Explainer (AIU-ODG-05). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the retailer pallet build. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Count Difference Explainer (AIU-ODG-05). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Count Difference Explainer (AIU-ODG-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Count Difference Explainer (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-ODG-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (ODG-R03). Suggests replenishment before busy waves.

### PR-ODG-026 Explain

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Replenishment Advisor (AIU-ODG-06). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Replenishment Advisor (AIU-ODG-06). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the chilled order pick. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Replenishment Advisor (AIU-ODG-06). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Replenishment Advisor (AIU-ODG-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniDaily. Use case: Replenishment Advisor (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-ODG-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (ODG-R04). Suggests the right carton for each order.

### PR-ODG-031 Explain

```
Role: you assist the Warehouse Operator at OmniDaily. Use case: Carton Size Advisor (AIU-ODG-07). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Warehouse Operator at OmniDaily. Use case: Carton Size Advisor (AIU-ODG-07). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion display build. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Warehouse Operator at OmniDaily. Use case: Carton Size Advisor (AIU-ODG-07). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniDaily. Use case: Carton Size Advisor (AIU-ODG-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Warehouse Operator at OmniDaily. Use case: Carton Size Advisor (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-ODG-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (ODG-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-ODG-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniDaily. Use case: Shift Summary Writer (AIU-ODG-08). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniDaily. Use case: Shift Summary Writer (AIU-ODG-08). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the retailer pallet build. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniDaily. Use case: Shift Summary Writer (AIU-ODG-08). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniDaily. Use case: Shift Summary Writer (AIU-ODG-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniDaily. Use case: Shift Summary Writer (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-ODG-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (ODG-R05). Flags stock close to expiry.

### PR-ODG-041 Explain

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Expiry Watcher (AIU-ODG-09). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Expiry Watcher (AIU-ODG-09). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the chilled order pick. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Expiry Watcher (AIU-ODG-09). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Expiry Watcher (AIU-ODG-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Inventory Controller at OmniDaily. Use case: Expiry Watcher (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-ODG-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (ODG-R09). Finds repeated stock adjustments by user or bin.

### PR-ODG-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniDaily. Use case: Adjustment Pattern Watcher (AIU-ODG-10). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniDaily. Use case: Adjustment Pattern Watcher (AIU-ODG-10). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion display build. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniDaily. Use case: Adjustment Pattern Watcher (AIU-ODG-10). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniDaily. Use case: Adjustment Pattern Watcher (AIU-ODG-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniDaily. Use case: Adjustment Pattern Watcher (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-ODG-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (ODG-R07). Checks putaway proposals against hazard rules.

### PR-ODG-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniDaily. Use case: Hazard Storage Checker (AIU-ODG-11). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniDaily. Use case: Hazard Storage Checker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the retailer pallet build. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniDaily. Use case: Hazard Storage Checker (AIU-ODG-11). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniDaily. Use case: Hazard Storage Checker (AIU-ODG-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniDaily. Use case: Hazard Storage Checker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-ODG-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Task Allocation Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Task Allocation Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the chilled order pick. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Task Allocation Fairness Auditor (AIU-ODG-12). Check the draft below against temperature limits, first-expiry-first-out and fast batch recall. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Task Allocation Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Task Allocation Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
