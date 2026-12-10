# OmniWorks AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OW-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OW-001 Explain

```
Role: you assist the Slotting Analyst at OmniWorks. Use case: Slotting Optimiser (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Slotting Analyst at OmniWorks. Use case: Slotting Optimiser (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the export packing. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Slotting Analyst at OmniWorks. Use case: Slotting Optimiser (AIU-OW-01). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniWorks. Use case: Slotting Optimiser (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Slotting Analyst at OmniWorks. Use case: Slotting Optimiser (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OW-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OW-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OW-006 Explain

```
Role: you assist the Warehouse Manager at OmniWorks. Use case: Labour Forecaster (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the Warehouse Manager at OmniWorks. Use case: Labour Forecaster (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts dispatch. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the Warehouse Manager at OmniWorks. Use case: Labour Forecaster (AIU-OW-02). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniWorks. Use case: Labour Forecaster (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the Warehouse Manager at OmniWorks. Use case: Labour Forecaster (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OW-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OW-R03). Proposes waves that meet carrier cut-offs.

### PR-OW-011 Explain

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Wave Planner (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Wave Planner (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine kit picking. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Wave Planner (AIU-OW-03). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Wave Planner (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Wave Planner (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OW-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OW-R02). Flags receipts that differ from the notice.

### PR-OW-016 Explain

```
Role: you assist the Inbound Supervisor at OmniWorks. Use case: Receipt Difference Flagger (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Inbound Supervisor at OmniWorks. Use case: Receipt Difference Flagger (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the export packing. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Inbound Supervisor at OmniWorks. Use case: Receipt Difference Flagger (AIU-OW-04). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniWorks. Use case: Receipt Difference Flagger (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniWorks. Use case: Receipt Difference Flagger (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OW-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OW-R05). Suggests likely reasons for count differences from move history.

### PR-OW-021 Explain

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Count Difference Explainer (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Count Difference Explainer (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts dispatch. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Count Difference Explainer (AIU-OW-05). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Count Difference Explainer (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Count Difference Explainer (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OW-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OW-R03). Suggests replenishment before busy waves.

### PR-OW-026 Explain

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Replenishment Advisor (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Replenishment Advisor (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine kit picking. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Replenishment Advisor (AIU-OW-06). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Replenishment Advisor (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniWorks. Use case: Replenishment Advisor (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OW-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OW-R04). Suggests the right carton for each order.

### PR-OW-031 Explain

```
Role: you assist the Warehouse Operator at OmniWorks. Use case: Carton Size Advisor (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Warehouse Operator at OmniWorks. Use case: Carton Size Advisor (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the export packing. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Warehouse Operator at OmniWorks. Use case: Carton Size Advisor (AIU-OW-07). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniWorks. Use case: Carton Size Advisor (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Warehouse Operator at OmniWorks. Use case: Carton Size Advisor (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OW-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OW-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OW-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniWorks. Use case: Shift Summary Writer (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniWorks. Use case: Shift Summary Writer (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts dispatch. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniWorks. Use case: Shift Summary Writer (AIU-OW-08). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniWorks. Use case: Shift Summary Writer (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniWorks. Use case: Shift Summary Writer (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OW-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OW-R05). Flags stock close to expiry.

### PR-OW-041 Explain

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Expiry Watcher (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Expiry Watcher (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine kit picking. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Expiry Watcher (AIU-OW-09). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Expiry Watcher (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Inventory Controller at OmniWorks. Use case: Expiry Watcher (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OW-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OW-R09). Finds repeated stock adjustments by user or bin.

### PR-OW-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniWorks. Use case: Adjustment Pattern Watcher (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniWorks. Use case: Adjustment Pattern Watcher (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the export packing. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniWorks. Use case: Adjustment Pattern Watcher (AIU-OW-10). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniWorks. Use case: Adjustment Pattern Watcher (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniWorks. Use case: Adjustment Pattern Watcher (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OW-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OW-R07). Checks putaway proposals against hazard rules.

### PR-OW-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniWorks. Use case: Hazard Storage Checker (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniWorks. Use case: Hazard Storage Checker (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts dispatch. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniWorks. Use case: Hazard Storage Checker (AIU-OW-11). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniWorks. Use case: Hazard Storage Checker (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniWorks. Use case: Hazard Storage Checker (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OW-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Task Allocation Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Task Allocation Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine kit picking. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Task Allocation Fairness Auditor (AIU-OW-12). Check the draft below against kit completeness before release, serial tracking of parts and export packing standards. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Task Allocation Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Task Allocation Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
