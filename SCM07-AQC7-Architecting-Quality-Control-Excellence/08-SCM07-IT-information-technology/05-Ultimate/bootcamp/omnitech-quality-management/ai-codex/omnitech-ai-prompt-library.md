# OmniTech AI prompt library (SCM07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Drift Detector (Monitor)

Owner: Quality Engineer (OTS-R02). Finds results drifting towards a limit before they break it.

### PR-OTS-001 Explain

```
Role: you assist the Quality Engineer at OmniTech. Use case: Drift Detector (AIU-OTS-01). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Quality Engineer at OmniTech. Use case: Drift Detector (AIU-OTS-01). Using only the approved inputs below, draft the output for customer devices and spare parts for the refurbished device check. Mark anything you are unsure of.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Quality Engineer at OmniTech. Use case: Drift Detector (AIU-OTS-01). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Quality Engineer at OmniTech. Use case: Drift Detector (AIU-OTS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Quality Engineer at OmniTech. Use case: Drift Detector (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

## AIU-OTS-02 Defect Predictor (Monitor)

Owner: AI Defect Prediction Owner (OTS-A01). Predicts likely defects from process data.

### PR-OTS-006 Explain

```
Role: you assist the AI Defect Prediction Owner at OmniTech. Use case: Defect Predictor (AIU-OTS-02). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Defect Prediction Owner at OmniTech. Use case: Defect Predictor (AIU-OTS-02). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the server burn-in test. Mark anything you are unsure of.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Defect Prediction Owner at OmniTech. Use case: Defect Predictor (AIU-OTS-02). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Defect Prediction Owner at OmniTech. Use case: Defect Predictor (AIU-OTS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Defect Prediction Owner at OmniTech. Use case: Defect Predictor (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

## AIU-OTS-03 Complaint Classifier (Recommend)

Owner: Customer Complaints Lead (OTS-R06). Suggests a category and severity for each complaint.

### PR-OTS-011 Explain

```
Role: you assist the Customer Complaints Lead at OmniTech. Use case: Complaint Classifier (AIU-OTS-03). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Customer Complaints Lead at OmniTech. Use case: Complaint Classifier (AIU-OTS-03). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the incoming component test. Mark anything you are unsure of.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Customer Complaints Lead at OmniTech. Use case: Complaint Classifier (AIU-OTS-03). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Customer Complaints Lead at OmniTech. Use case: Complaint Classifier (AIU-OTS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Customer Complaints Lead at OmniTech. Use case: Complaint Classifier (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

## AIU-OTS-04 Root Cause Helper (Recommend)

Owner: Quality Engineer (OTS-R02). Suggests likely causes from past notifications.

### PR-OTS-016 Explain

```
Role: you assist the Quality Engineer at OmniTech. Use case: Root Cause Helper (AIU-OTS-04). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Quality Engineer at OmniTech. Use case: Root Cause Helper (AIU-OTS-04). Using only the approved inputs below, draft the output for customer devices and spare parts for the refurbished device check. Mark anything you are unsure of.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Quality Engineer at OmniTech. Use case: Root Cause Helper (AIU-OTS-04). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Quality Engineer at OmniTech. Use case: Root Cause Helper (AIU-OTS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Quality Engineer at OmniTech. Use case: Root Cause Helper (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

## AIU-OTS-05 Sampling Advisor (Recommend)

Owner: Quality Engineer (OTS-R02). Proposes sampling levels from supplier history.

### PR-OTS-021 Explain

```
Role: you assist the Quality Engineer at OmniTech. Use case: Sampling Advisor (AIU-OTS-05). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Quality Engineer at OmniTech. Use case: Sampling Advisor (AIU-OTS-05). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the server burn-in test. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Quality Engineer at OmniTech. Use case: Sampling Advisor (AIU-OTS-05). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Quality Engineer at OmniTech. Use case: Sampling Advisor (AIU-OTS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Quality Engineer at OmniTech. Use case: Sampling Advisor (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

## AIU-OTS-06 Certificate Checker (Monitor)

Owner: Supplier Quality Engineer (OTS-R05). Compares supplier certificates with agreed values.

### PR-OTS-026 Explain

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Certificate Checker (AIU-OTS-06). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Certificate Checker (AIU-OTS-06). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the incoming component test. Mark anything you are unsure of.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Certificate Checker (AIU-OTS-06). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Certificate Checker (AIU-OTS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Certificate Checker (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OTS-07 Supplier Scorecard Writer (Draft)

Owner: Supplier Quality Engineer (OTS-R05). Drafts a supplier quality scorecard.

### PR-OTS-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Supplier Scorecard Writer (AIU-OTS-07). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Supplier Scorecard Writer (AIU-OTS-07). Using only the approved inputs below, draft the output for customer devices and spare parts for the refurbished device check. Mark anything you are unsure of.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Supplier Scorecard Writer (AIU-OTS-07). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Supplier Scorecard Writer (AIU-OTS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Supplier Scorecard Writer (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OTS-08 Audit Pack Drafter (Draft)

Owner: Internal Auditor (OTS-R08). Drafts an audit evidence pack from records.

### PR-OTS-036 Explain

```
Role: you assist the Internal Auditor at OmniTech. Use case: Audit Pack Drafter (AIU-OTS-08). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Internal Auditor at OmniTech. Use case: Audit Pack Drafter (AIU-OTS-08). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the server burn-in test. Mark anything you are unsure of.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Internal Auditor at OmniTech. Use case: Audit Pack Drafter (AIU-OTS-08). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Internal Auditor at OmniTech. Use case: Audit Pack Drafter (AIU-OTS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Internal Auditor at OmniTech. Use case: Audit Pack Drafter (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

## AIU-OTS-09 Open Lot Watcher (Monitor)

Owner: Quality Data Steward (OTS-R07). Lists lots waiting too long for a decision.

### PR-OTS-041 Explain

```
Role: you assist the Quality Data Steward at OmniTech. Use case: Open Lot Watcher (AIU-OTS-09). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Quality Data Steward at OmniTech. Use case: Open Lot Watcher (AIU-OTS-09). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the incoming component test. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Quality Data Steward at OmniTech. Use case: Open Lot Watcher (AIU-OTS-09). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Quality Data Steward at OmniTech. Use case: Open Lot Watcher (AIU-OTS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Quality Data Steward at OmniTech. Use case: Open Lot Watcher (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

## AIU-OTS-10 Quality Summary Writer (Draft)

Owner: AI Quality Insight Steward (OTS-A03). Drafts a monthly quality summary with trends.

### PR-OTS-046 Explain

```
Role: you assist the AI Quality Insight Steward at OmniTech. Use case: Quality Summary Writer (AIU-OTS-10). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the AI Quality Insight Steward at OmniTech. Use case: Quality Summary Writer (AIU-OTS-10). Using only the approved inputs below, draft the output for customer devices and spare parts for the refurbished device check. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the AI Quality Insight Steward at OmniTech. Use case: Quality Summary Writer (AIU-OTS-10). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the AI Quality Insight Steward at OmniTech. Use case: Quality Summary Writer (AIU-OTS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the AI Quality Insight Steward at OmniTech. Use case: Quality Summary Writer (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

## AIU-OTS-11 Result Change Watcher (Monitor)

Owner: Quality Controls Analyst (OTS-R09). Flags changed results after entry.

### PR-OTS-051 Explain

```
Role: you assist the Quality Controls Analyst at OmniTech. Use case: Result Change Watcher (AIU-OTS-11). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Quality Controls Analyst at OmniTech. Use case: Result Change Watcher (AIU-OTS-11). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the server burn-in test. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Quality Controls Analyst at OmniTech. Use case: Result Change Watcher (AIU-OTS-11). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Quality Controls Analyst at OmniTech. Use case: Result Change Watcher (AIU-OTS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Quality Controls Analyst at OmniTech. Use case: Result Change Watcher (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

## AIU-OTS-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether scoring penalises small suppliers without cause.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the incoming component test. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Check the draft below against component authenticity checks, burn-in records and data wiping certificates. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
