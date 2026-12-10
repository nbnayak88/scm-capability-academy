# OmniGrid AI prompt library (SCM04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Visual Defect Detector (Recommend)

Owner: AI Visual Inspection Owner (OGU-A01). Flags likely defects from camera images with a confidence score.

### PR-OGU-001 Explain

```
Role: you assist the AI Visual Inspection Owner at OmniGrid. Use case: Visual Defect Detector (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the AI Visual Inspection Owner at OmniGrid. Use case: Visual Defect Detector (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable jointing kit order. Mark anything you are unsure of.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the AI Visual Inspection Owner at OmniGrid. Use case: Visual Defect Detector (AIU-OGU-01). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the AI Visual Inspection Owner at OmniGrid. Use case: Visual Defect Detector (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the AI Visual Inspection Owner at OmniGrid. Use case: Visual Defect Detector (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

## AIU-OGU-02 Downtime Predictor (Monitor)

Owner: Maintenance Lead (OGU-R07). Predicts likely machine failures from sensor patterns.

### PR-OGU-006 Explain

```
Role: you assist the Maintenance Lead at OmniGrid. Use case: Downtime Predictor (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the Maintenance Lead at OmniGrid. Use case: Downtime Predictor (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the transformer refurbish order. Mark anything you are unsure of.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the Maintenance Lead at OmniGrid. Use case: Downtime Predictor (AIU-OGU-02). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the Maintenance Lead at OmniGrid. Use case: Downtime Predictor (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the Maintenance Lead at OmniGrid. Use case: Downtime Predictor (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

## AIU-OGU-03 Order Sequence Advisor (Recommend)

Owner: Production Supervisor (OGU-R02). Proposes an order sequence that reduces changeovers.

### PR-OGU-011 Explain

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Order Sequence Advisor (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Order Sequence Advisor (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter assembly and test order. Mark anything you are unsure of.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Order Sequence Advisor (AIU-OGU-03). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Order Sequence Advisor (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Order Sequence Advisor (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

## AIU-OGU-04 Work Instruction Assistant (Draft)

Owner: Process Engineer (OGU-R04). Drafts clear work instructions from routing data.

### PR-OGU-016 Explain

```
Role: you assist the Process Engineer at OmniGrid. Use case: Work Instruction Assistant (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Process Engineer at OmniGrid. Use case: Work Instruction Assistant (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable jointing kit order. Mark anything you are unsure of.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Process Engineer at OmniGrid. Use case: Work Instruction Assistant (AIU-OGU-04). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Process Engineer at OmniGrid. Use case: Work Instruction Assistant (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Process Engineer at OmniGrid. Use case: Work Instruction Assistant (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

## AIU-OGU-05 Consumption Variance Finder (Monitor)

Owner: Manufacturing Data Steward (OGU-R08). Flags consumption that differs from the bill of materials.

### PR-OGU-021 Explain

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Consumption Variance Finder (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Consumption Variance Finder (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the transformer refurbish order. Mark anything you are unsure of.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Consumption Variance Finder (AIU-OGU-05). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Consumption Variance Finder (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Consumption Variance Finder (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OGU-06 Shift Handover Summariser (Draft)

Owner: AI Shop Floor Insight Steward (OGU-A03). Drafts a shift handover with open orders, issues and downtime.

### PR-OGU-026 Explain

```
Role: you assist the AI Shop Floor Insight Steward at OmniGrid. Use case: Shift Handover Summariser (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the AI Shop Floor Insight Steward at OmniGrid. Use case: Shift Handover Summariser (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter assembly and test order. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the AI Shop Floor Insight Steward at OmniGrid. Use case: Shift Handover Summariser (AIU-OGU-06). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the AI Shop Floor Insight Steward at OmniGrid. Use case: Shift Handover Summariser (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the AI Shop Floor Insight Steward at OmniGrid. Use case: Shift Handover Summariser (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

## AIU-OGU-07 Root Cause Helper (Recommend)

Owner: Continuous Improvement Lead (OGU-R12). Suggests likely causes for repeated defects from past data.

### PR-OGU-031 Explain

```
Role: you assist the Continuous Improvement Lead at OmniGrid. Use case: Root Cause Helper (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Continuous Improvement Lead at OmniGrid. Use case: Root Cause Helper (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable jointing kit order. Mark anything you are unsure of.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Continuous Improvement Lead at OmniGrid. Use case: Root Cause Helper (AIU-OGU-07). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Continuous Improvement Lead at OmniGrid. Use case: Root Cause Helper (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Continuous Improvement Lead at OmniGrid. Use case: Root Cause Helper (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

## AIU-OGU-08 Genealogy Gap Checker (Monitor)

Owner: Manufacturing Data Steward (OGU-R08). Finds orders with missing genealogy links.

### PR-OGU-036 Explain

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Genealogy Gap Checker (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Genealogy Gap Checker (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the transformer refurbish order. Mark anything you are unsure of.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Genealogy Gap Checker (AIU-OGU-08). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Genealogy Gap Checker (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniGrid. Use case: Genealogy Gap Checker (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OGU-09 Operator Qualification Checker (Monitor)

Owner: Production Supervisor (OGU-R02). Checks operators are qualified before a step starts.

### PR-OGU-041 Explain

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Operator Qualification Checker (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Operator Qualification Checker (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter assembly and test order. Mark anything you are unsure of.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Operator Qualification Checker (AIU-OGU-09). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Operator Qualification Checker (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Production Supervisor at OmniGrid. Use case: Operator Qualification Checker (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

## AIU-OGU-10 OEE Narrator (Draft)

Owner: Plant Manager (OGU-R01). Explains OEE changes in plain words with the main causes.

### PR-OGU-046 Explain

```
Role: you assist the Plant Manager at OmniGrid. Use case: OEE Narrator (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Plant Manager at OmniGrid. Use case: OEE Narrator (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the cable jointing kit order. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Plant Manager at OmniGrid. Use case: OEE Narrator (AIU-OGU-10). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Plant Manager at OmniGrid. Use case: OEE Narrator (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Plant Manager at OmniGrid. Use case: OEE Narrator (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

## AIU-OGU-11 Override Pattern Watcher (Monitor)

Owner: Manufacturing Controls Analyst (OGU-R09). Finds repeated overrides by line or shift.

### PR-OGU-051 Explain

```
Role: you assist the Manufacturing Controls Analyst at OmniGrid. Use case: Override Pattern Watcher (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Manufacturing Controls Analyst at OmniGrid. Use case: Override Pattern Watcher (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the transformer refurbish order. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Manufacturing Controls Analyst at OmniGrid. Use case: Override Pattern Watcher (AIU-OGU-11). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Manufacturing Controls Analyst at OmniGrid. Use case: Override Pattern Watcher (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Manufacturing Controls Analyst at OmniGrid. Use case: Override Pattern Watcher (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

## AIU-OGU-12 Inspection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether visual inspection performs equally across lines and lighting.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Inspection Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Inspection Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the meter assembly and test order. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Inspection Fairness Auditor (AIU-OGU-12). Check the draft below against metering accuracy standards, electrical safety tests and release by the test engineer. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Inspection Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Inspection Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
