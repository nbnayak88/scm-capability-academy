# OmniConnect AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OCN-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OCN-001 Explain

```
Role: you assist the Slotting Analyst at OmniConnect. Use case: Slotting Optimiser (AIU-OCN-01). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Slotting Analyst at OmniConnect. Use case: Slotting Optimiser (AIU-OCN-01). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the network equipment depot. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Slotting Analyst at OmniConnect. Use case: Slotting Optimiser (AIU-OCN-01). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniConnect. Use case: Slotting Optimiser (AIU-OCN-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Slotting Analyst at OmniConnect. Use case: Slotting Optimiser (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OCN-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OCN-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OCN-006 Explain

```
Role: you assist the Warehouse Manager at OmniConnect. Use case: Labour Forecaster (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Warehouse Manager at OmniConnect. Use case: Labour Forecaster (AIU-OCN-02). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the SIM stock issue. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Warehouse Manager at OmniConnect. Use case: Labour Forecaster (AIU-OCN-02). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniConnect. Use case: Labour Forecaster (AIU-OCN-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Warehouse Manager at OmniConnect. Use case: Labour Forecaster (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OCN-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OCN-R03). Proposes waves that meet carrier cut-offs.

### PR-OCN-011 Explain

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Wave Planner (AIU-OCN-03). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Wave Planner (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch device dispatch. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Wave Planner (AIU-OCN-03). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Wave Planner (AIU-OCN-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Wave Planner (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OCN-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OCN-R02). Flags receipts that differ from the notice.

### PR-OCN-016 Explain

```
Role: you assist the Inbound Supervisor at OmniConnect. Use case: Receipt Difference Flagger (AIU-OCN-04). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Inbound Supervisor at OmniConnect. Use case: Receipt Difference Flagger (AIU-OCN-04). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the network equipment depot. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Inbound Supervisor at OmniConnect. Use case: Receipt Difference Flagger (AIU-OCN-04). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniConnect. Use case: Receipt Difference Flagger (AIU-OCN-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniConnect. Use case: Receipt Difference Flagger (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OCN-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OCN-R05). Suggests likely reasons for count differences from move history.

### PR-OCN-021 Explain

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Count Difference Explainer (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Count Difference Explainer (AIU-OCN-05). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the SIM stock issue. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Count Difference Explainer (AIU-OCN-05). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Count Difference Explainer (AIU-OCN-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Count Difference Explainer (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OCN-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OCN-R03). Suggests replenishment before busy waves.

### PR-OCN-026 Explain

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Replenishment Advisor (AIU-OCN-06). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Replenishment Advisor (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch device dispatch. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Replenishment Advisor (AIU-OCN-06). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Replenishment Advisor (AIU-OCN-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniConnect. Use case: Replenishment Advisor (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OCN-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OCN-R04). Suggests the right carton for each order.

### PR-OCN-031 Explain

```
Role: you assist the Warehouse Operator at OmniConnect. Use case: Carton Size Advisor (AIU-OCN-07). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Warehouse Operator at OmniConnect. Use case: Carton Size Advisor (AIU-OCN-07). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the network equipment depot. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Warehouse Operator at OmniConnect. Use case: Carton Size Advisor (AIU-OCN-07). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniConnect. Use case: Carton Size Advisor (AIU-OCN-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Warehouse Operator at OmniConnect. Use case: Carton Size Advisor (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OCN-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OCN-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OCN-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniConnect. Use case: Shift Summary Writer (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniConnect. Use case: Shift Summary Writer (AIU-OCN-08). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the SIM stock issue. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniConnect. Use case: Shift Summary Writer (AIU-OCN-08). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniConnect. Use case: Shift Summary Writer (AIU-OCN-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniConnect. Use case: Shift Summary Writer (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OCN-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OCN-R05). Flags stock close to expiry.

### PR-OCN-041 Explain

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Expiry Watcher (AIU-OCN-09). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Expiry Watcher (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch device dispatch. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Expiry Watcher (AIU-OCN-09). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Expiry Watcher (AIU-OCN-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Inventory Controller at OmniConnect. Use case: Expiry Watcher (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OCN-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OCN-R09). Finds repeated stock adjustments by user or bin.

### PR-OCN-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniConnect. Use case: Adjustment Pattern Watcher (AIU-OCN-10). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniConnect. Use case: Adjustment Pattern Watcher (AIU-OCN-10). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the network equipment depot. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniConnect. Use case: Adjustment Pattern Watcher (AIU-OCN-10). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniConnect. Use case: Adjustment Pattern Watcher (AIU-OCN-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniConnect. Use case: Adjustment Pattern Watcher (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OCN-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OCN-R07). Checks putaway proposals against hazard rules.

### PR-OCN-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniConnect. Use case: Hazard Storage Checker (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniConnect. Use case: Hazard Storage Checker (AIU-OCN-11). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the SIM stock issue. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniConnect. Use case: Hazard Storage Checker (AIU-OCN-11). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniConnect. Use case: Hazard Storage Checker (AIU-OCN-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniConnect. Use case: Hazard Storage Checker (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OCN-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Task Allocation Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Task Allocation Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch device dispatch. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Task Allocation Fairness Auditor (AIU-OCN-12). Check the draft below against secure storage for devices, launch embargo controls and serial tracking. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Task Allocation Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Task Allocation Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
