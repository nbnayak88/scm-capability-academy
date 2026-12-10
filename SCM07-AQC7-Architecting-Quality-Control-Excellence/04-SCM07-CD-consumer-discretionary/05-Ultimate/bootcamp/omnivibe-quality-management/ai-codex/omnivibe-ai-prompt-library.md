# OmniVibe AI prompt library (SCM07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Drift Detector (Monitor)

Owner: Quality Engineer (OVC-R02). Finds results drifting towards a limit before they break it.

### PR-OVC-001 Explain

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Drift Detector (AIU-OVC-01). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Drift Detector (AIU-OVC-01). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the final product audit. Mark anything you are unsure of.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Drift Detector (AIU-OVC-01). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Drift Detector (AIU-OVC-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Drift Detector (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

## AIU-OVC-02 Defect Predictor (Monitor)

Owner: AI Defect Prediction Owner (OVC-A01). Predicts likely defects from process data.

### PR-OVC-006 Explain

```
Role: you assist the AI Defect Prediction Owner at OmniVibe. Use case: Defect Predictor (AIU-OVC-02). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the AI Defect Prediction Owner at OmniVibe. Use case: Defect Predictor (AIU-OVC-02). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics safety test. Mark anything you are unsure of.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the AI Defect Prediction Owner at OmniVibe. Use case: Defect Predictor (AIU-OVC-02). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the AI Defect Prediction Owner at OmniVibe. Use case: Defect Predictor (AIU-OVC-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the AI Defect Prediction Owner at OmniVibe. Use case: Defect Predictor (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

## AIU-OVC-03 Complaint Classifier (Recommend)

Owner: Customer Complaints Lead (OVC-R06). Suggests a category and severity for each complaint.

### PR-OVC-011 Explain

```
Role: you assist the Customer Complaints Lead at OmniVibe. Use case: Complaint Classifier (AIU-OVC-03). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Customer Complaints Lead at OmniVibe. Use case: Complaint Classifier (AIU-OVC-03). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the incoming fabric inspection. Mark anything you are unsure of.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Customer Complaints Lead at OmniVibe. Use case: Complaint Classifier (AIU-OVC-03). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Customer Complaints Lead at OmniVibe. Use case: Complaint Classifier (AIU-OVC-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Customer Complaints Lead at OmniVibe. Use case: Complaint Classifier (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

## AIU-OVC-04 Root Cause Helper (Recommend)

Owner: Quality Engineer (OVC-R02). Suggests likely causes from past notifications.

### PR-OVC-016 Explain

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Root Cause Helper (AIU-OVC-04). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Root Cause Helper (AIU-OVC-04). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the final product audit. Mark anything you are unsure of.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Root Cause Helper (AIU-OVC-04). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Root Cause Helper (AIU-OVC-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Root Cause Helper (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

## AIU-OVC-05 Sampling Advisor (Recommend)

Owner: Quality Engineer (OVC-R02). Proposes sampling levels from supplier history.

### PR-OVC-021 Explain

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Sampling Advisor (AIU-OVC-05). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Sampling Advisor (AIU-OVC-05). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics safety test. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Sampling Advisor (AIU-OVC-05). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Sampling Advisor (AIU-OVC-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Quality Engineer at OmniVibe. Use case: Sampling Advisor (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

## AIU-OVC-06 Certificate Checker (Monitor)

Owner: Supplier Quality Engineer (OVC-R05). Compares supplier certificates with agreed values.

### PR-OVC-026 Explain

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Certificate Checker (AIU-OVC-06). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Certificate Checker (AIU-OVC-06). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the incoming fabric inspection. Mark anything you are unsure of.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Certificate Checker (AIU-OVC-06). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Certificate Checker (AIU-OVC-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Certificate Checker (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OVC-07 Supplier Scorecard Writer (Draft)

Owner: Supplier Quality Engineer (OVC-R05). Drafts a supplier quality scorecard.

### PR-OVC-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Supplier Scorecard Writer (AIU-OVC-07). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Supplier Scorecard Writer (AIU-OVC-07). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the final product audit. Mark anything you are unsure of.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Supplier Scorecard Writer (AIU-OVC-07). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Supplier Scorecard Writer (AIU-OVC-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Supplier Scorecard Writer (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OVC-08 Audit Pack Drafter (Draft)

Owner: Internal Auditor (OVC-R08). Drafts an audit evidence pack from records.

### PR-OVC-036 Explain

```
Role: you assist the Internal Auditor at OmniVibe. Use case: Audit Pack Drafter (AIU-OVC-08). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Internal Auditor at OmniVibe. Use case: Audit Pack Drafter (AIU-OVC-08). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics safety test. Mark anything you are unsure of.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Internal Auditor at OmniVibe. Use case: Audit Pack Drafter (AIU-OVC-08). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Internal Auditor at OmniVibe. Use case: Audit Pack Drafter (AIU-OVC-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Internal Auditor at OmniVibe. Use case: Audit Pack Drafter (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

## AIU-OVC-09 Open Lot Watcher (Monitor)

Owner: Quality Data Steward (OVC-R07). Lists lots waiting too long for a decision.

### PR-OVC-041 Explain

```
Role: you assist the Quality Data Steward at OmniVibe. Use case: Open Lot Watcher (AIU-OVC-09). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Quality Data Steward at OmniVibe. Use case: Open Lot Watcher (AIU-OVC-09). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the incoming fabric inspection. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Quality Data Steward at OmniVibe. Use case: Open Lot Watcher (AIU-OVC-09). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Quality Data Steward at OmniVibe. Use case: Open Lot Watcher (AIU-OVC-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Quality Data Steward at OmniVibe. Use case: Open Lot Watcher (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

## AIU-OVC-10 Quality Summary Writer (Draft)

Owner: AI Quality Insight Steward (OVC-A03). Drafts a monthly quality summary with trends.

### PR-OVC-046 Explain

```
Role: you assist the AI Quality Insight Steward at OmniVibe. Use case: Quality Summary Writer (AIU-OVC-10). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the AI Quality Insight Steward at OmniVibe. Use case: Quality Summary Writer (AIU-OVC-10). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the final product audit. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the AI Quality Insight Steward at OmniVibe. Use case: Quality Summary Writer (AIU-OVC-10). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the AI Quality Insight Steward at OmniVibe. Use case: Quality Summary Writer (AIU-OVC-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the AI Quality Insight Steward at OmniVibe. Use case: Quality Summary Writer (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

## AIU-OVC-11 Result Change Watcher (Monitor)

Owner: Quality Controls Analyst (OVC-R09). Flags changed results after entry.

### PR-OVC-051 Explain

```
Role: you assist the Quality Controls Analyst at OmniVibe. Use case: Result Change Watcher (AIU-OVC-11). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the Quality Controls Analyst at OmniVibe. Use case: Result Change Watcher (AIU-OVC-11). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics safety test. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the Quality Controls Analyst at OmniVibe. Use case: Result Change Watcher (AIU-OVC-11). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the Quality Controls Analyst at OmniVibe. Use case: Result Change Watcher (AIU-OVC-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the Quality Controls Analyst at OmniVibe. Use case: Result Change Watcher (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

## AIU-OVC-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether scoring penalises small suppliers without cause.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Scoring Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Scoring Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the incoming fabric inspection. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Scoring Fairness Auditor (AIU-OVC-12). Check the draft below against product safety standards, chemical limits in materials and final audit before shipment. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Scoring Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Scoring Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
