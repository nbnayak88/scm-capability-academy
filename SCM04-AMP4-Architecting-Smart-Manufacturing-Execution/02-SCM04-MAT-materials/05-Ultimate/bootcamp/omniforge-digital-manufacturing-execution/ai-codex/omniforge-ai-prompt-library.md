# OmniForge AI prompt library (SCM04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Visual Defect Detector (Recommend)

Owner: AI Visual Inspection Owner (OMF-A01). Flags likely defects from camera images with a confidence score.

### PR-OMF-001 Explain

```
Role: you assist the AI Visual Inspection Owner at OmniForge. Use case: Visual Defect Detector (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the AI Visual Inspection Owner at OmniForge. Use case: Visual Defect Detector (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker production order. Mark anything you are unsure of.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the AI Visual Inspection Owner at OmniForge. Use case: Visual Defect Detector (AIU-OMF-01). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the AI Visual Inspection Owner at OmniForge. Use case: Visual Defect Detector (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the AI Visual Inspection Owner at OmniForge. Use case: Visual Defect Detector (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

## AIU-OMF-02 Downtime Predictor (Monitor)

Owner: Maintenance Lead (OMF-R07). Predicts likely machine failures from sensor patterns.

### PR-OMF-006 Explain

```
Role: you assist the Maintenance Lead at OmniForge. Use case: Downtime Predictor (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Maintenance Lead at OmniForge. Use case: Downtime Predictor (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagging order. Mark anything you are unsure of.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Maintenance Lead at OmniForge. Use case: Downtime Predictor (AIU-OMF-02). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Maintenance Lead at OmniForge. Use case: Downtime Predictor (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Maintenance Lead at OmniForge. Use case: Downtime Predictor (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

## AIU-OMF-03 Order Sequence Advisor (Recommend)

Owner: Production Supervisor (OMF-R02). Proposes an order sequence that reduces changeovers.

### PR-OMF-011 Explain

```
Role: you assist the Production Supervisor at OmniForge. Use case: Order Sequence Advisor (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Production Supervisor at OmniForge. Use case: Order Sequence Advisor (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement grinding order. Mark anything you are unsure of.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Production Supervisor at OmniForge. Use case: Order Sequence Advisor (AIU-OMF-03). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Production Supervisor at OmniForge. Use case: Order Sequence Advisor (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Production Supervisor at OmniForge. Use case: Order Sequence Advisor (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

## AIU-OMF-04 Work Instruction Assistant (Draft)

Owner: Process Engineer (OMF-R04). Drafts clear work instructions from routing data.

### PR-OMF-016 Explain

```
Role: you assist the Process Engineer at OmniForge. Use case: Work Instruction Assistant (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Process Engineer at OmniForge. Use case: Work Instruction Assistant (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker production order. Mark anything you are unsure of.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Process Engineer at OmniForge. Use case: Work Instruction Assistant (AIU-OMF-04). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Process Engineer at OmniForge. Use case: Work Instruction Assistant (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Process Engineer at OmniForge. Use case: Work Instruction Assistant (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

## AIU-OMF-05 Consumption Variance Finder (Monitor)

Owner: Manufacturing Data Steward (OMF-R08). Flags consumption that differs from the bill of materials.

### PR-OMF-021 Explain

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Consumption Variance Finder (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Consumption Variance Finder (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagging order. Mark anything you are unsure of.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Consumption Variance Finder (AIU-OMF-05). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Consumption Variance Finder (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Consumption Variance Finder (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OMF-06 Shift Handover Summariser (Draft)

Owner: AI Shop Floor Insight Steward (OMF-A03). Drafts a shift handover with open orders, issues and downtime.

### PR-OMF-026 Explain

```
Role: you assist the AI Shop Floor Insight Steward at OmniForge. Use case: Shift Handover Summariser (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the AI Shop Floor Insight Steward at OmniForge. Use case: Shift Handover Summariser (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement grinding order. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the AI Shop Floor Insight Steward at OmniForge. Use case: Shift Handover Summariser (AIU-OMF-06). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the AI Shop Floor Insight Steward at OmniForge. Use case: Shift Handover Summariser (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the AI Shop Floor Insight Steward at OmniForge. Use case: Shift Handover Summariser (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

## AIU-OMF-07 Root Cause Helper (Recommend)

Owner: Continuous Improvement Lead (OMF-R12). Suggests likely causes for repeated defects from past data.

### PR-OMF-031 Explain

```
Role: you assist the Continuous Improvement Lead at OmniForge. Use case: Root Cause Helper (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Continuous Improvement Lead at OmniForge. Use case: Root Cause Helper (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker production order. Mark anything you are unsure of.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Continuous Improvement Lead at OmniForge. Use case: Root Cause Helper (AIU-OMF-07). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Continuous Improvement Lead at OmniForge. Use case: Root Cause Helper (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Continuous Improvement Lead at OmniForge. Use case: Root Cause Helper (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

## AIU-OMF-08 Genealogy Gap Checker (Monitor)

Owner: Manufacturing Data Steward (OMF-R08). Finds orders with missing genealogy links.

### PR-OMF-036 Explain

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Genealogy Gap Checker (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Genealogy Gap Checker (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagging order. Mark anything you are unsure of.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Genealogy Gap Checker (AIU-OMF-08). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Genealogy Gap Checker (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniForge. Use case: Genealogy Gap Checker (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OMF-09 Operator Qualification Checker (Monitor)

Owner: Production Supervisor (OMF-R02). Checks operators are qualified before a step starts.

### PR-OMF-041 Explain

```
Role: you assist the Production Supervisor at OmniForge. Use case: Operator Qualification Checker (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Production Supervisor at OmniForge. Use case: Operator Qualification Checker (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement grinding order. Mark anything you are unsure of.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Production Supervisor at OmniForge. Use case: Operator Qualification Checker (AIU-OMF-09). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Production Supervisor at OmniForge. Use case: Operator Qualification Checker (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Production Supervisor at OmniForge. Use case: Operator Qualification Checker (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

## AIU-OMF-10 OEE Narrator (Draft)

Owner: Plant Manager (OMF-R01). Explains OEE changes in plain words with the main causes.

### PR-OMF-046 Explain

```
Role: you assist the Plant Manager at OmniForge. Use case: OEE Narrator (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Plant Manager at OmniForge. Use case: OEE Narrator (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker production order. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Plant Manager at OmniForge. Use case: OEE Narrator (AIU-OMF-10). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Plant Manager at OmniForge. Use case: OEE Narrator (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Plant Manager at OmniForge. Use case: OEE Narrator (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

## AIU-OMF-11 Override Pattern Watcher (Monitor)

Owner: Manufacturing Controls Analyst (OMF-R09). Finds repeated overrides by line or shift.

### PR-OMF-051 Explain

```
Role: you assist the Manufacturing Controls Analyst at OmniForge. Use case: Override Pattern Watcher (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Manufacturing Controls Analyst at OmniForge. Use case: Override Pattern Watcher (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagging order. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Manufacturing Controls Analyst at OmniForge. Use case: Override Pattern Watcher (AIU-OMF-11). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Manufacturing Controls Analyst at OmniForge. Use case: Override Pattern Watcher (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Manufacturing Controls Analyst at OmniForge. Use case: Override Pattern Watcher (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

## AIU-OMF-12 Inspection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether visual inspection performs equally across lines and lighting.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Inspection Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Inspection Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement grinding order. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Inspection Fairness Auditor (AIU-OMF-12). Check the draft below against cement strength standards, dust and emission limits and release by the plant chemist. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Inspection Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Inspection Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
