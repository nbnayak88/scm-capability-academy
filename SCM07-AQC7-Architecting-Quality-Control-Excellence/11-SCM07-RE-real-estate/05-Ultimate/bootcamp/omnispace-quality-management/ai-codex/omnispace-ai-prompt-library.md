# OmniSpace AI prompt library (SCM07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Drift Detector (Monitor)

Owner: Quality Engineer (OSP-R02). Finds results drifting towards a limit before they break it.

### PR-OSP-001 Explain

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Drift Detector (AIU-OSP-01). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Drift Detector (AIU-OSP-01). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the handover snagging inspection. Mark anything you are unsure of.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Drift Detector (AIU-OSP-01). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Drift Detector (AIU-OSP-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Drift Detector (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

## AIU-OSP-02 Defect Predictor (Monitor)

Owner: AI Defect Prediction Owner (OSP-A01). Predicts likely defects from process data.

### PR-OSP-006 Explain

```
Role: you assist the AI Defect Prediction Owner at OmniSpace. Use case: Defect Predictor (AIU-OSP-02). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Defect Prediction Owner at OmniSpace. Use case: Defect Predictor (AIU-OSP-02). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fire door check. Mark anything you are unsure of.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Defect Prediction Owner at OmniSpace. Use case: Defect Predictor (AIU-OSP-02). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Defect Prediction Owner at OmniSpace. Use case: Defect Predictor (AIU-OSP-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Defect Prediction Owner at OmniSpace. Use case: Defect Predictor (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

## AIU-OSP-03 Complaint Classifier (Recommend)

Owner: Customer Complaints Lead (OSP-R06). Suggests a category and severity for each complaint.

### PR-OSP-011 Explain

```
Role: you assist the Customer Complaints Lead at OmniSpace. Use case: Complaint Classifier (AIU-OSP-03). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Customer Complaints Lead at OmniSpace. Use case: Complaint Classifier (AIU-OSP-03). Using only the approved inputs below, draft the output for construction materials for new developments for the concrete strength test. Mark anything you are unsure of.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Customer Complaints Lead at OmniSpace. Use case: Complaint Classifier (AIU-OSP-03). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Customer Complaints Lead at OmniSpace. Use case: Complaint Classifier (AIU-OSP-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Customer Complaints Lead at OmniSpace. Use case: Complaint Classifier (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

## AIU-OSP-04 Root Cause Helper (Recommend)

Owner: Quality Engineer (OSP-R02). Suggests likely causes from past notifications.

### PR-OSP-016 Explain

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Root Cause Helper (AIU-OSP-04). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Root Cause Helper (AIU-OSP-04). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the handover snagging inspection. Mark anything you are unsure of.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Root Cause Helper (AIU-OSP-04). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Root Cause Helper (AIU-OSP-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Root Cause Helper (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

## AIU-OSP-05 Sampling Advisor (Recommend)

Owner: Quality Engineer (OSP-R02). Proposes sampling levels from supplier history.

### PR-OSP-021 Explain

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Sampling Advisor (AIU-OSP-05). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Sampling Advisor (AIU-OSP-05). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fire door check. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Sampling Advisor (AIU-OSP-05). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Sampling Advisor (AIU-OSP-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Quality Engineer at OmniSpace. Use case: Sampling Advisor (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

## AIU-OSP-06 Certificate Checker (Monitor)

Owner: Supplier Quality Engineer (OSP-R05). Compares supplier certificates with agreed values.

### PR-OSP-026 Explain

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Certificate Checker (AIU-OSP-06). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Certificate Checker (AIU-OSP-06). Using only the approved inputs below, draft the output for construction materials for new developments for the concrete strength test. Mark anything you are unsure of.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Certificate Checker (AIU-OSP-06). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Certificate Checker (AIU-OSP-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Certificate Checker (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OSP-07 Supplier Scorecard Writer (Draft)

Owner: Supplier Quality Engineer (OSP-R05). Drafts a supplier quality scorecard.

### PR-OSP-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Supplier Scorecard Writer (AIU-OSP-07). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Supplier Scorecard Writer (AIU-OSP-07). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the handover snagging inspection. Mark anything you are unsure of.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Supplier Scorecard Writer (AIU-OSP-07). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Supplier Scorecard Writer (AIU-OSP-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Supplier Scorecard Writer (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OSP-08 Audit Pack Drafter (Draft)

Owner: Internal Auditor (OSP-R08). Drafts an audit evidence pack from records.

### PR-OSP-036 Explain

```
Role: you assist the Internal Auditor at OmniSpace. Use case: Audit Pack Drafter (AIU-OSP-08). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Internal Auditor at OmniSpace. Use case: Audit Pack Drafter (AIU-OSP-08). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fire door check. Mark anything you are unsure of.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Internal Auditor at OmniSpace. Use case: Audit Pack Drafter (AIU-OSP-08). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Internal Auditor at OmniSpace. Use case: Audit Pack Drafter (AIU-OSP-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Internal Auditor at OmniSpace. Use case: Audit Pack Drafter (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

## AIU-OSP-09 Open Lot Watcher (Monitor)

Owner: Quality Data Steward (OSP-R07). Lists lots waiting too long for a decision.

### PR-OSP-041 Explain

```
Role: you assist the Quality Data Steward at OmniSpace. Use case: Open Lot Watcher (AIU-OSP-09). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Quality Data Steward at OmniSpace. Use case: Open Lot Watcher (AIU-OSP-09). Using only the approved inputs below, draft the output for construction materials for new developments for the concrete strength test. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Quality Data Steward at OmniSpace. Use case: Open Lot Watcher (AIU-OSP-09). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Quality Data Steward at OmniSpace. Use case: Open Lot Watcher (AIU-OSP-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Quality Data Steward at OmniSpace. Use case: Open Lot Watcher (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

## AIU-OSP-10 Quality Summary Writer (Draft)

Owner: AI Quality Insight Steward (OSP-A03). Drafts a monthly quality summary with trends.

### PR-OSP-046 Explain

```
Role: you assist the AI Quality Insight Steward at OmniSpace. Use case: Quality Summary Writer (AIU-OSP-10). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the AI Quality Insight Steward at OmniSpace. Use case: Quality Summary Writer (AIU-OSP-10). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the handover snagging inspection. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the AI Quality Insight Steward at OmniSpace. Use case: Quality Summary Writer (AIU-OSP-10). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the AI Quality Insight Steward at OmniSpace. Use case: Quality Summary Writer (AIU-OSP-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the AI Quality Insight Steward at OmniSpace. Use case: Quality Summary Writer (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

## AIU-OSP-11 Result Change Watcher (Monitor)

Owner: Quality Controls Analyst (OSP-R09). Flags changed results after entry.

### PR-OSP-051 Explain

```
Role: you assist the Quality Controls Analyst at OmniSpace. Use case: Result Change Watcher (AIU-OSP-11). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Quality Controls Analyst at OmniSpace. Use case: Result Change Watcher (AIU-OSP-11). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fire door check. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Quality Controls Analyst at OmniSpace. Use case: Result Change Watcher (AIU-OSP-11). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Quality Controls Analyst at OmniSpace. Use case: Result Change Watcher (AIU-OSP-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Quality Controls Analyst at OmniSpace. Use case: Result Change Watcher (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

## AIU-OSP-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether scoring penalises small suppliers without cause.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction materials for new developments for the concrete strength test. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Check the draft below against building codes, fire safety certification and handover inspection sign-off. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
