# OmniSpace AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OSP-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OSP-001 Explain

```
Role: you assist the Slotting Analyst at OmniSpace. Use case: Slotting Optimiser (AIU-OSP-01). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Slotting Analyst at OmniSpace. Use case: Slotting Optimiser (AIU-OSP-01). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares store. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Slotting Analyst at OmniSpace. Use case: Slotting Optimiser (AIU-OSP-01). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniSpace. Use case: Slotting Optimiser (AIU-OSP-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Slotting Analyst at OmniSpace. Use case: Slotting Optimiser (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OSP-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OSP-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OSP-006 Explain

```
Role: you assist the Warehouse Manager at OmniSpace. Use case: Labour Forecaster (AIU-OSP-02). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Warehouse Manager at OmniSpace. Use case: Labour Forecaster (AIU-OSP-02). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out stock dispatch. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Warehouse Manager at OmniSpace. Use case: Labour Forecaster (AIU-OSP-02). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniSpace. Use case: Labour Forecaster (AIU-OSP-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Warehouse Manager at OmniSpace. Use case: Labour Forecaster (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OSP-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OSP-R03). Proposes waves that meet carrier cut-offs.

### PR-OSP-011 Explain

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Wave Planner (AIU-OSP-03). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Wave Planner (AIU-OSP-03). Using only the approved inputs below, draft the output for construction materials for new developments for the construction material yard. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Wave Planner (AIU-OSP-03). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Wave Planner (AIU-OSP-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Wave Planner (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OSP-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OSP-R02). Flags receipts that differ from the notice.

### PR-OSP-016 Explain

```
Role: you assist the Inbound Supervisor at OmniSpace. Use case: Receipt Difference Flagger (AIU-OSP-04). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Inbound Supervisor at OmniSpace. Use case: Receipt Difference Flagger (AIU-OSP-04). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares store. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Inbound Supervisor at OmniSpace. Use case: Receipt Difference Flagger (AIU-OSP-04). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniSpace. Use case: Receipt Difference Flagger (AIU-OSP-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniSpace. Use case: Receipt Difference Flagger (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OSP-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OSP-R05). Suggests likely reasons for count differences from move history.

### PR-OSP-021 Explain

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Count Difference Explainer (AIU-OSP-05). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Count Difference Explainer (AIU-OSP-05). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out stock dispatch. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Count Difference Explainer (AIU-OSP-05). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Count Difference Explainer (AIU-OSP-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Count Difference Explainer (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OSP-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OSP-R03). Suggests replenishment before busy waves.

### PR-OSP-026 Explain

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Replenishment Advisor (AIU-OSP-06). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Replenishment Advisor (AIU-OSP-06). Using only the approved inputs below, draft the output for construction materials for new developments for the construction material yard. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Replenishment Advisor (AIU-OSP-06). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Replenishment Advisor (AIU-OSP-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniSpace. Use case: Replenishment Advisor (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OSP-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OSP-R04). Suggests the right carton for each order.

### PR-OSP-031 Explain

```
Role: you assist the Warehouse Operator at OmniSpace. Use case: Carton Size Advisor (AIU-OSP-07). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Warehouse Operator at OmniSpace. Use case: Carton Size Advisor (AIU-OSP-07). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares store. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Warehouse Operator at OmniSpace. Use case: Carton Size Advisor (AIU-OSP-07). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniSpace. Use case: Carton Size Advisor (AIU-OSP-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Warehouse Operator at OmniSpace. Use case: Carton Size Advisor (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OSP-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OSP-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OSP-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniSpace. Use case: Shift Summary Writer (AIU-OSP-08). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniSpace. Use case: Shift Summary Writer (AIU-OSP-08). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out stock dispatch. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniSpace. Use case: Shift Summary Writer (AIU-OSP-08). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniSpace. Use case: Shift Summary Writer (AIU-OSP-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniSpace. Use case: Shift Summary Writer (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OSP-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OSP-R05). Flags stock close to expiry.

### PR-OSP-041 Explain

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Expiry Watcher (AIU-OSP-09). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Expiry Watcher (AIU-OSP-09). Using only the approved inputs below, draft the output for construction materials for new developments for the construction material yard. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Expiry Watcher (AIU-OSP-09). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Expiry Watcher (AIU-OSP-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Inventory Controller at OmniSpace. Use case: Expiry Watcher (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OSP-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OSP-R09). Finds repeated stock adjustments by user or bin.

### PR-OSP-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniSpace. Use case: Adjustment Pattern Watcher (AIU-OSP-10). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniSpace. Use case: Adjustment Pattern Watcher (AIU-OSP-10). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares store. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniSpace. Use case: Adjustment Pattern Watcher (AIU-OSP-10). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniSpace. Use case: Adjustment Pattern Watcher (AIU-OSP-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniSpace. Use case: Adjustment Pattern Watcher (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OSP-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OSP-R07). Checks putaway proposals against hazard rules.

### PR-OSP-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniSpace. Use case: Hazard Storage Checker (AIU-OSP-11). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniSpace. Use case: Hazard Storage Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out stock dispatch. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniSpace. Use case: Hazard Storage Checker (AIU-OSP-11). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniSpace. Use case: Hazard Storage Checker (AIU-OSP-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniSpace. Use case: Hazard Storage Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OSP-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Task Allocation Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Task Allocation Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction materials for new developments for the construction material yard. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Task Allocation Fairness Auditor (AIU-OSP-12). Check the draft below against secure yard storage, site delivery slots and damage checks before issue. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Task Allocation Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Task Allocation Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
