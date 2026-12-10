# OmniWorks AI prompt library (SCM04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Visual Defect Detector (Recommend)

Owner: AI Visual Inspection Owner (OW-A01). Flags likely defects from camera images with a confidence score.

### PR-OW-001 Explain

```
Role: you assist the AI Visual Inspection Owner at OmniWorks. Use case: Visual Defect Detector (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the AI Visual Inspection Owner at OmniWorks. Use case: Visual Defect Detector (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the test bench order. Mark anything you are unsure of.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the AI Visual Inspection Owner at OmniWorks. Use case: Visual Defect Detector (AIU-OW-01). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the AI Visual Inspection Owner at OmniWorks. Use case: Visual Defect Detector (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the AI Visual Inspection Owner at OmniWorks. Use case: Visual Defect Detector (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

## AIU-OW-02 Downtime Predictor (Monitor)

Owner: Maintenance Lead (OW-R07). Predicts likely machine failures from sensor patterns.

### PR-OW-006 Explain

```
Role: you assist the Maintenance Lead at OmniWorks. Use case: Downtime Predictor (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the Maintenance Lead at OmniWorks. Use case: Downtime Predictor (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the machining order for key parts. Mark anything you are unsure of.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the Maintenance Lead at OmniWorks. Use case: Downtime Predictor (AIU-OW-02). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the Maintenance Lead at OmniWorks. Use case: Downtime Predictor (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the Maintenance Lead at OmniWorks. Use case: Downtime Predictor (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

## AIU-OW-03 Order Sequence Advisor (Recommend)

Owner: Production Supervisor (OW-R02). Proposes an order sequence that reduces changeovers.

### PR-OW-011 Explain

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Order Sequence Advisor (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Order Sequence Advisor (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine assembly order. Mark anything you are unsure of.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Order Sequence Advisor (AIU-OW-03). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Order Sequence Advisor (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Order Sequence Advisor (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

## AIU-OW-04 Work Instruction Assistant (Draft)

Owner: Process Engineer (OW-R04). Drafts clear work instructions from routing data.

### PR-OW-016 Explain

```
Role: you assist the Process Engineer at OmniWorks. Use case: Work Instruction Assistant (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Process Engineer at OmniWorks. Use case: Work Instruction Assistant (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the test bench order. Mark anything you are unsure of.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Process Engineer at OmniWorks. Use case: Work Instruction Assistant (AIU-OW-04). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Process Engineer at OmniWorks. Use case: Work Instruction Assistant (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Process Engineer at OmniWorks. Use case: Work Instruction Assistant (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

## AIU-OW-05 Consumption Variance Finder (Monitor)

Owner: Manufacturing Data Steward (OW-R08). Flags consumption that differs from the bill of materials.

### PR-OW-021 Explain

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Consumption Variance Finder (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Consumption Variance Finder (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the machining order for key parts. Mark anything you are unsure of.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Consumption Variance Finder (AIU-OW-05). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Consumption Variance Finder (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Consumption Variance Finder (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OW-06 Shift Handover Summariser (Draft)

Owner: AI Shop Floor Insight Steward (OW-A03). Drafts a shift handover with open orders, issues and downtime.

### PR-OW-026 Explain

```
Role: you assist the AI Shop Floor Insight Steward at OmniWorks. Use case: Shift Handover Summariser (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the AI Shop Floor Insight Steward at OmniWorks. Use case: Shift Handover Summariser (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine assembly order. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the AI Shop Floor Insight Steward at OmniWorks. Use case: Shift Handover Summariser (AIU-OW-06). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the AI Shop Floor Insight Steward at OmniWorks. Use case: Shift Handover Summariser (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the AI Shop Floor Insight Steward at OmniWorks. Use case: Shift Handover Summariser (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

## AIU-OW-07 Root Cause Helper (Recommend)

Owner: Continuous Improvement Lead (OW-R12). Suggests likely causes for repeated defects from past data.

### PR-OW-031 Explain

```
Role: you assist the Continuous Improvement Lead at OmniWorks. Use case: Root Cause Helper (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Continuous Improvement Lead at OmniWorks. Use case: Root Cause Helper (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the test bench order. Mark anything you are unsure of.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Continuous Improvement Lead at OmniWorks. Use case: Root Cause Helper (AIU-OW-07). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Continuous Improvement Lead at OmniWorks. Use case: Root Cause Helper (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Continuous Improvement Lead at OmniWorks. Use case: Root Cause Helper (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

## AIU-OW-08 Genealogy Gap Checker (Monitor)

Owner: Manufacturing Data Steward (OW-R08). Finds orders with missing genealogy links.

### PR-OW-036 Explain

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Genealogy Gap Checker (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Genealogy Gap Checker (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the machining order for key parts. Mark anything you are unsure of.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Genealogy Gap Checker (AIU-OW-08). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Genealogy Gap Checker (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniWorks. Use case: Genealogy Gap Checker (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OW-09 Operator Qualification Checker (Monitor)

Owner: Production Supervisor (OW-R02). Checks operators are qualified before a step starts.

### PR-OW-041 Explain

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Operator Qualification Checker (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Operator Qualification Checker (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine assembly order. Mark anything you are unsure of.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Operator Qualification Checker (AIU-OW-09). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Operator Qualification Checker (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Production Supervisor at OmniWorks. Use case: Operator Qualification Checker (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

## AIU-OW-10 OEE Narrator (Draft)

Owner: Plant Manager (OW-R01). Explains OEE changes in plain words with the main causes.

### PR-OW-046 Explain

```
Role: you assist the Plant Manager at OmniWorks. Use case: OEE Narrator (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Plant Manager at OmniWorks. Use case: OEE Narrator (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the test bench order. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Plant Manager at OmniWorks. Use case: OEE Narrator (AIU-OW-10). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Plant Manager at OmniWorks. Use case: OEE Narrator (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Plant Manager at OmniWorks. Use case: OEE Narrator (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

## AIU-OW-11 Override Pattern Watcher (Monitor)

Owner: Manufacturing Controls Analyst (OW-R09). Finds repeated overrides by line or shift.

### PR-OW-051 Explain

```
Role: you assist the Manufacturing Controls Analyst at OmniWorks. Use case: Override Pattern Watcher (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Manufacturing Controls Analyst at OmniWorks. Use case: Override Pattern Watcher (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the machining order for key parts. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Manufacturing Controls Analyst at OmniWorks. Use case: Override Pattern Watcher (AIU-OW-11). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Manufacturing Controls Analyst at OmniWorks. Use case: Override Pattern Watcher (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Manufacturing Controls Analyst at OmniWorks. Use case: Override Pattern Watcher (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

## AIU-OW-12 Inspection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether visual inspection performs equally across lines and lighting.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Inspection Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Inspection Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine assembly order. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Inspection Fairness Auditor (AIU-OW-12). Check the draft below against safety-critical torque checks, serial genealogy for every machine and final test sign-off. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Inspection Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Inspection Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
