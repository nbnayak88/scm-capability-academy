# OmniSpace AI prompt library (SCM04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Visual Defect Detector (Recommend)

Owner: AI Visual Inspection Owner (OSP-A01). Flags likely defects from camera images with a confidence score.

### PR-OSP-001 Explain

```
Role: you assist the AI Visual Inspection Owner at OmniSpace. Use case: Visual Defect Detector (AIU-OSP-01). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the AI Visual Inspection Owner at OmniSpace. Use case: Visual Defect Detector (AIU-OSP-01). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facade panel order. Mark anything you are unsure of.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the AI Visual Inspection Owner at OmniSpace. Use case: Visual Defect Detector (AIU-OSP-01). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the AI Visual Inspection Owner at OmniSpace. Use case: Visual Defect Detector (AIU-OSP-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the AI Visual Inspection Owner at OmniSpace. Use case: Visual Defect Detector (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

## AIU-OSP-02 Downtime Predictor (Monitor)

Owner: Maintenance Lead (OSP-R07). Predicts likely machine failures from sensor patterns.

### PR-OSP-006 Explain

```
Role: you assist the Maintenance Lead at OmniSpace. Use case: Downtime Predictor (AIU-OSP-02). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Maintenance Lead at OmniSpace. Use case: Downtime Predictor (AIU-OSP-02). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out joinery order. Mark anything you are unsure of.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Maintenance Lead at OmniSpace. Use case: Downtime Predictor (AIU-OSP-02). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Maintenance Lead at OmniSpace. Use case: Downtime Predictor (AIU-OSP-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Maintenance Lead at OmniSpace. Use case: Downtime Predictor (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

## AIU-OSP-03 Order Sequence Advisor (Recommend)

Owner: Production Supervisor (OSP-R02). Proposes an order sequence that reduces changeovers.

### PR-OSP-011 Explain

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Order Sequence Advisor (AIU-OSP-03). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Order Sequence Advisor (AIU-OSP-03). Using only the approved inputs below, draft the output for construction materials for new developments for the prefabricated module order. Mark anything you are unsure of.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Order Sequence Advisor (AIU-OSP-03). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Order Sequence Advisor (AIU-OSP-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Order Sequence Advisor (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

## AIU-OSP-04 Work Instruction Assistant (Draft)

Owner: Process Engineer (OSP-R04). Drafts clear work instructions from routing data.

### PR-OSP-016 Explain

```
Role: you assist the Process Engineer at OmniSpace. Use case: Work Instruction Assistant (AIU-OSP-04). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Process Engineer at OmniSpace. Use case: Work Instruction Assistant (AIU-OSP-04). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facade panel order. Mark anything you are unsure of.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Process Engineer at OmniSpace. Use case: Work Instruction Assistant (AIU-OSP-04). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Process Engineer at OmniSpace. Use case: Work Instruction Assistant (AIU-OSP-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Process Engineer at OmniSpace. Use case: Work Instruction Assistant (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

## AIU-OSP-05 Consumption Variance Finder (Monitor)

Owner: Manufacturing Data Steward (OSP-R08). Flags consumption that differs from the bill of materials.

### PR-OSP-021 Explain

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Consumption Variance Finder (AIU-OSP-05). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Consumption Variance Finder (AIU-OSP-05). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out joinery order. Mark anything you are unsure of.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Consumption Variance Finder (AIU-OSP-05). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Consumption Variance Finder (AIU-OSP-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Consumption Variance Finder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OSP-06 Shift Handover Summariser (Draft)

Owner: AI Shop Floor Insight Steward (OSP-A03). Drafts a shift handover with open orders, issues and downtime.

### PR-OSP-026 Explain

```
Role: you assist the AI Shop Floor Insight Steward at OmniSpace. Use case: Shift Handover Summariser (AIU-OSP-06). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the AI Shop Floor Insight Steward at OmniSpace. Use case: Shift Handover Summariser (AIU-OSP-06). Using only the approved inputs below, draft the output for construction materials for new developments for the prefabricated module order. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the AI Shop Floor Insight Steward at OmniSpace. Use case: Shift Handover Summariser (AIU-OSP-06). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the AI Shop Floor Insight Steward at OmniSpace. Use case: Shift Handover Summariser (AIU-OSP-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the AI Shop Floor Insight Steward at OmniSpace. Use case: Shift Handover Summariser (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

## AIU-OSP-07 Root Cause Helper (Recommend)

Owner: Continuous Improvement Lead (OSP-R12). Suggests likely causes for repeated defects from past data.

### PR-OSP-031 Explain

```
Role: you assist the Continuous Improvement Lead at OmniSpace. Use case: Root Cause Helper (AIU-OSP-07). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Continuous Improvement Lead at OmniSpace. Use case: Root Cause Helper (AIU-OSP-07). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facade panel order. Mark anything you are unsure of.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Continuous Improvement Lead at OmniSpace. Use case: Root Cause Helper (AIU-OSP-07). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Continuous Improvement Lead at OmniSpace. Use case: Root Cause Helper (AIU-OSP-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Continuous Improvement Lead at OmniSpace. Use case: Root Cause Helper (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

## AIU-OSP-08 Genealogy Gap Checker (Monitor)

Owner: Manufacturing Data Steward (OSP-R08). Finds orders with missing genealogy links.

### PR-OSP-036 Explain

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Genealogy Gap Checker (AIU-OSP-08). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Genealogy Gap Checker (AIU-OSP-08). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out joinery order. Mark anything you are unsure of.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Genealogy Gap Checker (AIU-OSP-08). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Genealogy Gap Checker (AIU-OSP-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniSpace. Use case: Genealogy Gap Checker (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OSP-09 Operator Qualification Checker (Monitor)

Owner: Production Supervisor (OSP-R02). Checks operators are qualified before a step starts.

### PR-OSP-041 Explain

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Operator Qualification Checker (AIU-OSP-09). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Operator Qualification Checker (AIU-OSP-09). Using only the approved inputs below, draft the output for construction materials for new developments for the prefabricated module order. Mark anything you are unsure of.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Operator Qualification Checker (AIU-OSP-09). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Operator Qualification Checker (AIU-OSP-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Production Supervisor at OmniSpace. Use case: Operator Qualification Checker (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

## AIU-OSP-10 OEE Narrator (Draft)

Owner: Plant Manager (OSP-R01). Explains OEE changes in plain words with the main causes.

### PR-OSP-046 Explain

```
Role: you assist the Plant Manager at OmniSpace. Use case: OEE Narrator (AIU-OSP-10). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Plant Manager at OmniSpace. Use case: OEE Narrator (AIU-OSP-10). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facade panel order. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Plant Manager at OmniSpace. Use case: OEE Narrator (AIU-OSP-10). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Plant Manager at OmniSpace. Use case: OEE Narrator (AIU-OSP-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Plant Manager at OmniSpace. Use case: OEE Narrator (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

## AIU-OSP-11 Override Pattern Watcher (Monitor)

Owner: Manufacturing Controls Analyst (OSP-R09). Finds repeated overrides by line or shift.

### PR-OSP-051 Explain

```
Role: you assist the Manufacturing Controls Analyst at OmniSpace. Use case: Override Pattern Watcher (AIU-OSP-11). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Manufacturing Controls Analyst at OmniSpace. Use case: Override Pattern Watcher (AIU-OSP-11). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out joinery order. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Manufacturing Controls Analyst at OmniSpace. Use case: Override Pattern Watcher (AIU-OSP-11). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Manufacturing Controls Analyst at OmniSpace. Use case: Override Pattern Watcher (AIU-OSP-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Manufacturing Controls Analyst at OmniSpace. Use case: Override Pattern Watcher (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

## AIU-OSP-12 Inspection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether visual inspection performs equally across lines and lighting.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Inspection Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Inspection Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction materials for new developments for the prefabricated module order. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Inspection Fairness Auditor (AIU-OSP-12). Check the draft below against building codes, fire ratings and inspection before installation. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Inspection Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Inspection Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
