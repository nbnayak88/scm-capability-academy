# OmniDaily AI prompt library (SCM07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Drift Detector (Monitor)

Owner: Quality Engineer (ODG-R02). Finds results drifting towards a limit before they break it.

### PR-ODG-001 Explain

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Drift Detector (AIU-ODG-01). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Drift Detector (AIU-ODG-01). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the incoming ingredient test. Mark anything you are unsure of.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Drift Detector (AIU-ODG-01). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Drift Detector (AIU-ODG-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Drift Detector (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

## AIU-ODG-02 Defect Predictor (Monitor)

Owner: AI Defect Prediction Owner (ODG-A01). Predicts likely defects from process data.

### PR-ODG-006 Explain

```
Role: you assist the AI Defect Prediction Owner at OmniDaily. Use case: Defect Predictor (AIU-ODG-02). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Defect Prediction Owner at OmniDaily. Use case: Defect Predictor (AIU-ODG-02). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the allergen check. Mark anything you are unsure of.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Defect Prediction Owner at OmniDaily. Use case: Defect Predictor (AIU-ODG-02). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Defect Prediction Owner at OmniDaily. Use case: Defect Predictor (AIU-ODG-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Defect Prediction Owner at OmniDaily. Use case: Defect Predictor (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

## AIU-ODG-03 Complaint Classifier (Recommend)

Owner: Customer Complaints Lead (ODG-R06). Suggests a category and severity for each complaint.

### PR-ODG-011 Explain

```
Role: you assist the Customer Complaints Lead at OmniDaily. Use case: Complaint Classifier (AIU-ODG-03). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Customer Complaints Lead at OmniDaily. Use case: Complaint Classifier (AIU-ODG-03). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the micro test before release. Mark anything you are unsure of.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Customer Complaints Lead at OmniDaily. Use case: Complaint Classifier (AIU-ODG-03). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Customer Complaints Lead at OmniDaily. Use case: Complaint Classifier (AIU-ODG-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Customer Complaints Lead at OmniDaily. Use case: Complaint Classifier (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

## AIU-ODG-04 Root Cause Helper (Recommend)

Owner: Quality Engineer (ODG-R02). Suggests likely causes from past notifications.

### PR-ODG-016 Explain

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Root Cause Helper (AIU-ODG-04). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Root Cause Helper (AIU-ODG-04). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the incoming ingredient test. Mark anything you are unsure of.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Root Cause Helper (AIU-ODG-04). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Root Cause Helper (AIU-ODG-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Root Cause Helper (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

## AIU-ODG-05 Sampling Advisor (Recommend)

Owner: Quality Engineer (ODG-R02). Proposes sampling levels from supplier history.

### PR-ODG-021 Explain

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Sampling Advisor (AIU-ODG-05). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Sampling Advisor (AIU-ODG-05). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the allergen check. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Sampling Advisor (AIU-ODG-05). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Sampling Advisor (AIU-ODG-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Quality Engineer at OmniDaily. Use case: Sampling Advisor (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

## AIU-ODG-06 Certificate Checker (Monitor)

Owner: Supplier Quality Engineer (ODG-R05). Compares supplier certificates with agreed values.

### PR-ODG-026 Explain

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Certificate Checker (AIU-ODG-06). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Certificate Checker (AIU-ODG-06). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the micro test before release. Mark anything you are unsure of.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Certificate Checker (AIU-ODG-06). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Certificate Checker (AIU-ODG-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Certificate Checker (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-ODG-07 Supplier Scorecard Writer (Draft)

Owner: Supplier Quality Engineer (ODG-R05). Drafts a supplier quality scorecard.

### PR-ODG-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Supplier Scorecard Writer (AIU-ODG-07). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Supplier Scorecard Writer (AIU-ODG-07). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the incoming ingredient test. Mark anything you are unsure of.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Supplier Scorecard Writer (AIU-ODG-07). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Supplier Scorecard Writer (AIU-ODG-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Supplier Scorecard Writer (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-ODG-08 Audit Pack Drafter (Draft)

Owner: Internal Auditor (ODG-R08). Drafts an audit evidence pack from records.

### PR-ODG-036 Explain

```
Role: you assist the Internal Auditor at OmniDaily. Use case: Audit Pack Drafter (AIU-ODG-08). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Internal Auditor at OmniDaily. Use case: Audit Pack Drafter (AIU-ODG-08). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the allergen check. Mark anything you are unsure of.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Internal Auditor at OmniDaily. Use case: Audit Pack Drafter (AIU-ODG-08). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Internal Auditor at OmniDaily. Use case: Audit Pack Drafter (AIU-ODG-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Internal Auditor at OmniDaily. Use case: Audit Pack Drafter (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

## AIU-ODG-09 Open Lot Watcher (Monitor)

Owner: Quality Data Steward (ODG-R07). Lists lots waiting too long for a decision.

### PR-ODG-041 Explain

```
Role: you assist the Quality Data Steward at OmniDaily. Use case: Open Lot Watcher (AIU-ODG-09). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Quality Data Steward at OmniDaily. Use case: Open Lot Watcher (AIU-ODG-09). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the micro test before release. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Quality Data Steward at OmniDaily. Use case: Open Lot Watcher (AIU-ODG-09). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Quality Data Steward at OmniDaily. Use case: Open Lot Watcher (AIU-ODG-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Quality Data Steward at OmniDaily. Use case: Open Lot Watcher (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

## AIU-ODG-10 Quality Summary Writer (Draft)

Owner: AI Quality Insight Steward (ODG-A03). Drafts a monthly quality summary with trends.

### PR-ODG-046 Explain

```
Role: you assist the AI Quality Insight Steward at OmniDaily. Use case: Quality Summary Writer (AIU-ODG-10). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the AI Quality Insight Steward at OmniDaily. Use case: Quality Summary Writer (AIU-ODG-10). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the incoming ingredient test. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the AI Quality Insight Steward at OmniDaily. Use case: Quality Summary Writer (AIU-ODG-10). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the AI Quality Insight Steward at OmniDaily. Use case: Quality Summary Writer (AIU-ODG-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the AI Quality Insight Steward at OmniDaily. Use case: Quality Summary Writer (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

## AIU-ODG-11 Result Change Watcher (Monitor)

Owner: Quality Controls Analyst (ODG-R09). Flags changed results after entry.

### PR-ODG-051 Explain

```
Role: you assist the Quality Controls Analyst at OmniDaily. Use case: Result Change Watcher (AIU-ODG-11). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Quality Controls Analyst at OmniDaily. Use case: Result Change Watcher (AIU-ODG-11). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the allergen check. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Quality Controls Analyst at OmniDaily. Use case: Result Change Watcher (AIU-ODG-11). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Quality Controls Analyst at OmniDaily. Use case: Result Change Watcher (AIU-ODG-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Quality Controls Analyst at OmniDaily. Use case: Result Change Watcher (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

## AIU-ODG-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether scoring penalises small suppliers without cause.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the micro test before release. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Check the draft below against food safety law, positive release after micro tests and allergen labelling rules. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
