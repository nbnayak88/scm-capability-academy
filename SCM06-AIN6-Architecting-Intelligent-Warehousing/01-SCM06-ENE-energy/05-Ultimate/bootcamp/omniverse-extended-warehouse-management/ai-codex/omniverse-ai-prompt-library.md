# OmniVerse AI prompt library (SCM06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Slotting Optimiser (Recommend)

Owner: Slotting Analyst (OVE-R06). Proposes bin moves that shorten pick walks, with the gain shown.

### PR-OVE-001 Explain

```
Role: you assist the Slotting Analyst at OmniVerse. Use case: Slotting Optimiser (AIU-OVE-01). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Slotting Analyst at OmniVerse. Use case: Slotting Optimiser (AIU-OVE-01). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the packaged fuel dispatch. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Slotting Analyst at OmniVerse. Use case: Slotting Optimiser (AIU-OVE-01). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Slotting Analyst at OmniVerse. Use case: Slotting Optimiser (AIU-OVE-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Slotting Analyst at OmniVerse. Use case: Slotting Optimiser (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The analyst approves each move.

Human check: Slotting Analyst reviews the output before any use.

## AIU-OVE-02 Labour Forecaster (Recommend)

Owner: Warehouse Manager (OVE-R01). Forecasts labour needed per shift from orders and receipts.

### PR-OVE-006 Explain

```
Role: you assist the Warehouse Manager at OmniVerse. Use case: Labour Forecaster (AIU-OVE-02). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the Warehouse Manager at OmniVerse. Use case: Labour Forecaster (AIU-OVE-02). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the spare parts issue to rigs. Mark anything you are unsure of.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the Warehouse Manager at OmniVerse. Use case: Labour Forecaster (AIU-OVE-02). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the Warehouse Manager at OmniVerse. Use case: Labour Forecaster (AIU-OVE-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the Warehouse Manager at OmniVerse. Use case: Labour Forecaster (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change rosters. The manager decides.

Human check: Warehouse Manager reviews the output before any use.

## AIU-OVE-03 Wave Planner (Recommend)

Owner: Outbound Supervisor (OVE-R03). Proposes waves that meet carrier cut-offs.

### PR-OVE-011 Explain

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Wave Planner (AIU-OVE-03). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Wave Planner (AIU-OVE-03). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the lubricant drum dispatch. Mark anything you are unsure of.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Wave Planner (AIU-OVE-03). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Wave Planner (AIU-OVE-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Wave Planner (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a wave. The supervisor releases.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OVE-04 Receipt Difference Flagger (Monitor)

Owner: Inbound Supervisor (OVE-R02). Flags receipts that differ from the notice.

### PR-OVE-016 Explain

```
Role: you assist the Inbound Supervisor at OmniVerse. Use case: Receipt Difference Flagger (AIU-OVE-04). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Inbound Supervisor at OmniVerse. Use case: Receipt Difference Flagger (AIU-OVE-04). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the packaged fuel dispatch. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Inbound Supervisor at OmniVerse. Use case: Receipt Difference Flagger (AIU-OVE-04). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Inbound Supervisor at OmniVerse. Use case: Receipt Difference Flagger (AIU-OVE-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Inbound Supervisor at OmniVerse. Use case: Receipt Difference Flagger (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Alerts only.

Human check: Inbound Supervisor reviews the output before any use.

## AIU-OVE-05 Count Difference Explainer (Draft)

Owner: Inventory Controller (OVE-R05). Suggests likely reasons for count differences from move history.

### PR-OVE-021 Explain

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Count Difference Explainer (AIU-OVE-05). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Count Difference Explainer (AIU-OVE-05). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the spare parts issue to rigs. Mark anything you are unsure of.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Count Difference Explainer (AIU-OVE-05). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Count Difference Explainer (AIU-OVE-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Count Difference Explainer (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a difference. The controller approves.

Human check: Inventory Controller reviews the output before any use.

## AIU-OVE-06 Replenishment Advisor (Recommend)

Owner: Outbound Supervisor (OVE-R03). Suggests replenishment before busy waves.

### PR-OVE-026 Explain

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Replenishment Advisor (AIU-OVE-06). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Replenishment Advisor (AIU-OVE-06). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the lubricant drum dispatch. Mark anything you are unsure of.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Replenishment Advisor (AIU-OVE-06). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Replenishment Advisor (AIU-OVE-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Outbound Supervisor at OmniVerse. Use case: Replenishment Advisor (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: move stock. The supervisor confirms.

Human check: Outbound Supervisor reviews the output before any use.

## AIU-OVE-07 Carton Size Advisor (Recommend)

Owner: Warehouse Operator (OVE-R04). Suggests the right carton for each order.

### PR-OVE-031 Explain

```
Role: you assist the Warehouse Operator at OmniVerse. Use case: Carton Size Advisor (AIU-OVE-07). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Warehouse Operator at OmniVerse. Use case: Carton Size Advisor (AIU-OVE-07). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the packaged fuel dispatch. Mark anything you are unsure of.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Warehouse Operator at OmniVerse. Use case: Carton Size Advisor (AIU-OVE-07). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Warehouse Operator at OmniVerse. Use case: Carton Size Advisor (AIU-OVE-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Warehouse Operator at OmniVerse. Use case: Carton Size Advisor (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a carton. The operator decides.

Human check: Warehouse Operator reviews the output before any use.

## AIU-OVE-08 Shift Summary Writer (Draft)

Owner: AI Warehouse Insight Steward (OVE-A03). Drafts a shift summary with volumes, backlogs and issues.

### PR-OVE-036 Explain

```
Role: you assist the AI Warehouse Insight Steward at OmniVerse. Use case: Shift Summary Writer (AIU-OVE-08). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the AI Warehouse Insight Steward at OmniVerse. Use case: Shift Summary Writer (AIU-OVE-08). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the spare parts issue to rigs. Mark anything you are unsure of.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the AI Warehouse Insight Steward at OmniVerse. Use case: Shift Summary Writer (AIU-OVE-08). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the AI Warehouse Insight Steward at OmniVerse. Use case: Shift Summary Writer (AIU-OVE-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the AI Warehouse Insight Steward at OmniVerse. Use case: Shift Summary Writer (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. A person checks.

Human check: AI Warehouse Insight Steward reviews the output before any use.

## AIU-OVE-09 Expiry Watcher (Monitor)

Owner: Inventory Controller (OVE-R05). Flags stock close to expiry.

### PR-OVE-041 Explain

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Expiry Watcher (AIU-OVE-09). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Expiry Watcher (AIU-OVE-09). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the lubricant drum dispatch. Mark anything you are unsure of.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Expiry Watcher (AIU-OVE-09). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Expiry Watcher (AIU-OVE-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Inventory Controller at OmniVerse. Use case: Expiry Watcher (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap stock. Reports only.

Human check: Inventory Controller reviews the output before any use.

## AIU-OVE-10 Adjustment Pattern Watcher (Monitor)

Owner: Warehouse Controls Analyst (OVE-R09). Finds repeated stock adjustments by user or bin.

### PR-OVE-046 Explain

```
Role: you assist the Warehouse Controls Analyst at OmniVerse. Use case: Adjustment Pattern Watcher (AIU-OVE-10). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Warehouse Controls Analyst at OmniVerse. Use case: Adjustment Pattern Watcher (AIU-OVE-10). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the packaged fuel dispatch. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Warehouse Controls Analyst at OmniVerse. Use case: Adjustment Pattern Watcher (AIU-OVE-10). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Warehouse Controls Analyst at OmniVerse. Use case: Adjustment Pattern Watcher (AIU-OVE-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Warehouse Controls Analyst at OmniVerse. Use case: Adjustment Pattern Watcher (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Warehouse Controls Analyst reviews the output before any use.

## AIU-OVE-11 Hazard Storage Checker (Monitor)

Owner: Hazardous Goods Coordinator (OVE-R07). Checks putaway proposals against hazard rules.

### PR-OVE-051 Explain

```
Role: you assist the Hazardous Goods Coordinator at OmniVerse. Use case: Hazard Storage Checker (AIU-OVE-11). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Hazardous Goods Coordinator at OmniVerse. Use case: Hazard Storage Checker (AIU-OVE-11). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the spare parts issue to rigs. Mark anything you are unsure of.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Hazardous Goods Coordinator at OmniVerse. Use case: Hazard Storage Checker (AIU-OVE-11). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Hazardous Goods Coordinator at OmniVerse. Use case: Hazard Storage Checker (AIU-OVE-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Hazardous Goods Coordinator at OmniVerse. Use case: Hazard Storage Checker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve putaway. Blocks and alerts.

Human check: Hazardous Goods Coordinator reviews the output before any use.

## AIU-OVE-12 Task Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether task allocation loads some people or shifts unfairly.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Task Allocation Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Task Allocation Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the lubricant drum dispatch. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Task Allocation Fairness Auditor (AIU-OVE-12). Check the draft below against hazardous storage separation, fire safety limits and permit-controlled issue of critical spares. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Task Allocation Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Task Allocation Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
