# OmniHealth AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OHS-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OHS-001 Explain

```
Role: you assist the Slotting Analyst at OmniHealth. Use case: Slotting Optimiser (AIU-OHS-01). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Slotting Analyst at OmniHealth. Use case: Slotting Optimiser (AIU-OHS-01). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the controlled drug issue. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Slotting Analyst at OmniHealth. Use case: Slotting Optimiser (AIU-OHS-01). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniHealth. Use case: Slotting Optimiser (AIU-OHS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Slotting Analyst at OmniHealth. Use case: Slotting Optimiser (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OHS-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OHS-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OHS-006 Explain

```
Role: you assist the Warehouse Manager at OmniHealth. Use case: Labour Forecaster (AIU-OHS-02). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the Warehouse Manager at OmniHealth. Use case: Labour Forecaster (AIU-OHS-02). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit picking. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the Warehouse Manager at OmniHealth. Use case: Labour Forecaster (AIU-OHS-02). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniHealth. Use case: Labour Forecaster (AIU-OHS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the Warehouse Manager at OmniHealth. Use case: Labour Forecaster (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OHS-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OHS-R03). Proposes waves that meet carrier cut-offs.

### PR-OHS-011 Explain

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Wave Planner (AIU-OHS-03). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Wave Planner (AIU-OHS-03). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the ward medicine replenishment. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Wave Planner (AIU-OHS-03). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Wave Planner (AIU-OHS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Wave Planner (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OHS-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OHS-R02). Flags receipts that differ from the notice.

### PR-OHS-016 Explain

```
Role: you assist the Inbound Supervisor at OmniHealth. Use case: Receipt Difference Flagger (AIU-OHS-04). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Inbound Supervisor at OmniHealth. Use case: Receipt Difference Flagger (AIU-OHS-04). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the controlled drug issue. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Inbound Supervisor at OmniHealth. Use case: Receipt Difference Flagger (AIU-OHS-04). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniHealth. Use case: Receipt Difference Flagger (AIU-OHS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniHealth. Use case: Receipt Difference Flagger (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OHS-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OHS-R05). Suggests likely reasons for count differences from move history.

### PR-OHS-021 Explain

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Count Difference Explainer (AIU-OHS-05). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Count Difference Explainer (AIU-OHS-05). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit picking. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Count Difference Explainer (AIU-OHS-05). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Count Difference Explainer (AIU-OHS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Count Difference Explainer (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OHS-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OHS-R03). Suggests replenishment before busy waves.

### PR-OHS-026 Explain

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Replenishment Advisor (AIU-OHS-06). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Replenishment Advisor (AIU-OHS-06). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the ward medicine replenishment. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Replenishment Advisor (AIU-OHS-06). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Replenishment Advisor (AIU-OHS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniHealth. Use case: Replenishment Advisor (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OHS-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OHS-R04). Suggests the right carton for each order.

### PR-OHS-031 Explain

```
Role: you assist the Warehouse Operator at OmniHealth. Use case: Carton Size Advisor (AIU-OHS-07). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Warehouse Operator at OmniHealth. Use case: Carton Size Advisor (AIU-OHS-07). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the controlled drug issue. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Warehouse Operator at OmniHealth. Use case: Carton Size Advisor (AIU-OHS-07). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniHealth. Use case: Carton Size Advisor (AIU-OHS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Warehouse Operator at OmniHealth. Use case: Carton Size Advisor (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OHS-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OHS-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OHS-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniHealth. Use case: Shift Summary Writer (AIU-OHS-08). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniHealth. Use case: Shift Summary Writer (AIU-OHS-08). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit picking. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniHealth. Use case: Shift Summary Writer (AIU-OHS-08). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniHealth. Use case: Shift Summary Writer (AIU-OHS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniHealth. Use case: Shift Summary Writer (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OHS-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OHS-R05). Flags stock close to expiry.

### PR-OHS-041 Explain

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Expiry Watcher (AIU-OHS-09). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Expiry Watcher (AIU-OHS-09). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the ward medicine replenishment. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Expiry Watcher (AIU-OHS-09). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Expiry Watcher (AIU-OHS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Inventory Controller at OmniHealth. Use case: Expiry Watcher (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OHS-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OHS-R09). Finds repeated stock adjustments by user or bin.

### PR-OHS-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniHealth. Use case: Adjustment Pattern Watcher (AIU-OHS-10). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniHealth. Use case: Adjustment Pattern Watcher (AIU-OHS-10). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the controlled drug issue. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniHealth. Use case: Adjustment Pattern Watcher (AIU-OHS-10). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniHealth. Use case: Adjustment Pattern Watcher (AIU-OHS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniHealth. Use case: Adjustment Pattern Watcher (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OHS-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OHS-R07). Checks putaway proposals against hazard rules.

### PR-OHS-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniHealth. Use case: Hazard Storage Checker (AIU-OHS-11). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniHealth. Use case: Hazard Storage Checker (AIU-OHS-11). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit picking. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniHealth. Use case: Hazard Storage Checker (AIU-OHS-11). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniHealth. Use case: Hazard Storage Checker (AIU-OHS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniHealth. Use case: Hazard Storage Checker (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OHS-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Task Allocation Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Task Allocation Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the ward medicine replenishment. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Task Allocation Fairness Auditor (AIU-OHS-12). Check the draft below against controlled drug rules, cold chain storage and full batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Task Allocation Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Task Allocation Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
