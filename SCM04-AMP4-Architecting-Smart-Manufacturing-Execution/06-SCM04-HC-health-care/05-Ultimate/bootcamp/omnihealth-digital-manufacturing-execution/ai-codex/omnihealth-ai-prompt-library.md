# OmniHealth AI prompt library (SCM04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Visual Defect Detector (Recommend)

Owner: AI Visual Inspection Owner (OHS-A01). Flags likely defects from camera images with a confidence score.

### PR-OHS-001 Explain

```
Role: you assist the AI Visual Inspection Owner at OmniHealth. Use case: Visual Defect Detector (AIU-OHS-01). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the AI Visual Inspection Owner at OmniHealth. Use case: Visual Defect Detector (AIU-OHS-01). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the device repair order. Mark anything you are unsure of.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the AI Visual Inspection Owner at OmniHealth. Use case: Visual Defect Detector (AIU-OHS-01). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the AI Visual Inspection Owner at OmniHealth. Use case: Visual Defect Detector (AIU-OHS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the AI Visual Inspection Owner at OmniHealth. Use case: Visual Defect Detector (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: scrap a unit. The inspector confirms each flag.

Human check: AI Visual Inspection Owner reviews the output before any use.

## AIU-OHS-02 Downtime Predictor (Monitor)

Owner: Maintenance Lead (OHS-R07). Predicts likely machine failures from sensor patterns.

### PR-OHS-006 Explain

```
Role: you assist the Maintenance Lead at OmniHealth. Use case: Downtime Predictor (AIU-OHS-02). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the Maintenance Lead at OmniHealth. Use case: Downtime Predictor (AIU-OHS-02). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the compounding order. Mark anything you are unsure of.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the Maintenance Lead at OmniHealth. Use case: Downtime Predictor (AIU-OHS-02). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the Maintenance Lead at OmniHealth. Use case: Downtime Predictor (AIU-OHS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the Maintenance Lead at OmniHealth. Use case: Downtime Predictor (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a machine. Alerts only; maintenance decides.

Human check: Maintenance Lead reviews the output before any use.

## AIU-OHS-03 Order Sequence Advisor (Recommend)

Owner: Production Supervisor (OHS-R02). Proposes an order sequence that reduces changeovers.

### PR-OHS-011 Explain

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Order Sequence Advisor (AIU-OHS-03). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Order Sequence Advisor (AIU-OHS-03). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the sterile kit assembly order. Mark anything you are unsure of.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Order Sequence Advisor (AIU-OHS-03). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Order Sequence Advisor (AIU-OHS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Order Sequence Advisor (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release orders. The supervisor accepts the sequence.

Human check: Production Supervisor reviews the output before any use.

## AIU-OHS-04 Work Instruction Assistant (Draft)

Owner: Process Engineer (OHS-R04). Drafts clear work instructions from routing data.

### PR-OHS-016 Explain

```
Role: you assist the Process Engineer at OmniHealth. Use case: Work Instruction Assistant (AIU-OHS-04). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Process Engineer at OmniHealth. Use case: Work Instruction Assistant (AIU-OHS-04). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the device repair order. Mark anything you are unsure of.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Process Engineer at OmniHealth. Use case: Work Instruction Assistant (AIU-OHS-04). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Process Engineer at OmniHealth. Use case: Work Instruction Assistant (AIU-OHS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Process Engineer at OmniHealth. Use case: Work Instruction Assistant (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a routing. The engineer approves before use.

Human check: Process Engineer reviews the output before any use.

## AIU-OHS-05 Consumption Variance Finder (Monitor)

Owner: Manufacturing Data Steward (OHS-R08). Flags consumption that differs from the bill of materials.

### PR-OHS-021 Explain

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Consumption Variance Finder (AIU-OHS-05). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Consumption Variance Finder (AIU-OHS-05). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the compounding order. Mark anything you are unsure of.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Consumption Variance Finder (AIU-OHS-05). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Consumption Variance Finder (AIU-OHS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Consumption Variance Finder (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the bill. Reports only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OHS-06 Shift Handover Summariser (Draft)

Owner: AI Shop Floor Insight Steward (OHS-A03). Drafts a shift handover with open orders, issues and downtime.

### PR-OHS-026 Explain

```
Role: you assist the AI Shop Floor Insight Steward at OmniHealth. Use case: Shift Handover Summariser (AIU-OHS-06). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the AI Shop Floor Insight Steward at OmniHealth. Use case: Shift Handover Summariser (AIU-OHS-06). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the sterile kit assembly order. Mark anything you are unsure of.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the AI Shop Floor Insight Steward at OmniHealth. Use case: Shift Handover Summariser (AIU-OHS-06). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the AI Shop Floor Insight Steward at OmniHealth. Use case: Shift Handover Summariser (AIU-OHS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the AI Shop Floor Insight Steward at OmniHealth. Use case: Shift Handover Summariser (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. The supervisor checks before handover.

Human check: AI Shop Floor Insight Steward reviews the output before any use.

## AIU-OHS-07 Root Cause Helper (Recommend)

Owner: Continuous Improvement Lead (OHS-R12). Suggests likely causes for repeated defects from past data.

### PR-OHS-031 Explain

```
Role: you assist the Continuous Improvement Lead at OmniHealth. Use case: Root Cause Helper (AIU-OHS-07). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Continuous Improvement Lead at OmniHealth. Use case: Root Cause Helper (AIU-OHS-07). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the device repair order. Mark anything you are unsure of.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Continuous Improvement Lead at OmniHealth. Use case: Root Cause Helper (AIU-OHS-07). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Continuous Improvement Lead at OmniHealth. Use case: Root Cause Helper (AIU-OHS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Continuous Improvement Lead at OmniHealth. Use case: Root Cause Helper (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a non-conformance. The engineer decides the cause.

Human check: Continuous Improvement Lead reviews the output before any use.

## AIU-OHS-08 Genealogy Gap Checker (Monitor)

Owner: Manufacturing Data Steward (OHS-R08). Finds orders with missing genealogy links.

### PR-OHS-036 Explain

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Genealogy Gap Checker (AIU-OHS-08). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Genealogy Gap Checker (AIU-OHS-08). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the compounding order. Mark anything you are unsure of.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Genealogy Gap Checker (AIU-OHS-08). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Genealogy Gap Checker (AIU-OHS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Manufacturing Data Steward at OmniHealth. Use case: Genealogy Gap Checker (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an order. Alerts only.

Human check: Manufacturing Data Steward reviews the output before any use.

## AIU-OHS-09 Operator Qualification Checker (Monitor)

Owner: Production Supervisor (OHS-R02). Checks operators are qualified before a step starts.

### PR-OHS-041 Explain

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Operator Qualification Checker (AIU-OHS-09). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Operator Qualification Checker (AIU-OHS-09). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the sterile kit assembly order. Mark anything you are unsure of.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Operator Qualification Checker (AIU-OHS-09). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Operator Qualification Checker (AIU-OHS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Production Supervisor at OmniHealth. Use case: Operator Qualification Checker (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign an operator. Blocks and alerts; the supervisor assigns.

Human check: Production Supervisor reviews the output before any use.

## AIU-OHS-10 OEE Narrator (Draft)

Owner: Plant Manager (OHS-R01). Explains OEE changes in plain words with the main causes.

### PR-OHS-046 Explain

```
Role: you assist the Plant Manager at OmniHealth. Use case: OEE Narrator (AIU-OHS-10). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Plant Manager at OmniHealth. Use case: OEE Narrator (AIU-OHS-10). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the device repair order. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Plant Manager at OmniHealth. Use case: OEE Narrator (AIU-OHS-10). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Plant Manager at OmniHealth. Use case: OEE Narrator (AIU-OHS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Plant Manager at OmniHealth. Use case: OEE Narrator (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: Plant Manager reviews the output before any use.

## AIU-OHS-11 Override Pattern Watcher (Monitor)

Owner: Manufacturing Controls Analyst (OHS-R09). Finds repeated overrides by line or shift.

### PR-OHS-051 Explain

```
Role: you assist the Manufacturing Controls Analyst at OmniHealth. Use case: Override Pattern Watcher (AIU-OHS-11). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Manufacturing Controls Analyst at OmniHealth. Use case: Override Pattern Watcher (AIU-OHS-11). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the compounding order. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Manufacturing Controls Analyst at OmniHealth. Use case: Override Pattern Watcher (AIU-OHS-11). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Manufacturing Controls Analyst at OmniHealth. Use case: Override Pattern Watcher (AIU-OHS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Manufacturing Controls Analyst at OmniHealth. Use case: Override Pattern Watcher (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Manufacturing Controls Analyst reviews the output before any use.

## AIU-OHS-12 Inspection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether visual inspection performs equally across lines and lighting.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Inspection Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Inspection Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the sterile kit assembly order. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Inspection Fairness Auditor (AIU-OHS-12). Check the draft below against sterility standards, full traceability of every item and release by the responsible pharmacist. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Inspection Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Inspection Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
