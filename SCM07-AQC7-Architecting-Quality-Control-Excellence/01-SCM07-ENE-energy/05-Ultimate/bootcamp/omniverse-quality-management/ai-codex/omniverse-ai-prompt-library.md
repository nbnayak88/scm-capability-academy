# OmniVerse AI prompt library (SCM07)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Drift Detector (Monitor)

Owner: Quality Engineer (OVE-R02). Finds results drifting towards a limit before they break it.

### PR-OVE-001 Explain

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Drift Detector (AIU-OVE-01). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Drift Detector (AIU-OVE-01). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the crude assay check. Mark anything you are unsure of.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Drift Detector (AIU-OVE-01). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Drift Detector (AIU-OVE-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Drift Detector (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop a line. Alerts only; the engineer decides.

Human check: Quality Engineer reviews the output before any use.

## AIU-OVE-02 Defect Predictor (Monitor)

Owner: AI Defect Prediction Owner (OVE-A01). Predicts likely defects from process data.

### PR-OVE-006 Explain

```
Role: you assist the AI Defect Prediction Owner at OmniVerse. Use case: Defect Predictor (AIU-OVE-02). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Defect Prediction Owner at OmniVerse. Use case: Defect Predictor (AIU-OVE-02). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the lubricant batch release test. Mark anything you are unsure of.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Defect Prediction Owner at OmniVerse. Use case: Defect Predictor (AIU-OVE-02). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Defect Prediction Owner at OmniVerse. Use case: Defect Predictor (AIU-OVE-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Defect Prediction Owner at OmniVerse. Use case: Defect Predictor (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject a lot. The inspector checks.

Human check: AI Defect Prediction Owner reviews the output before any use.

## AIU-OVE-03 Complaint Classifier (Recommend)

Owner: Customer Complaints Lead (OVE-R06). Suggests a category and severity for each complaint.

### PR-OVE-011 Explain

```
Role: you assist the Customer Complaints Lead at OmniVerse. Use case: Complaint Classifier (AIU-OVE-03). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Customer Complaints Lead at OmniVerse. Use case: Complaint Classifier (AIU-OVE-03). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the fuel quality test at the terminal. Mark anything you are unsure of.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Customer Complaints Lead at OmniVerse. Use case: Complaint Classifier (AIU-OVE-03). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Customer Complaints Lead at OmniVerse. Use case: Complaint Classifier (AIU-OVE-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Customer Complaints Lead at OmniVerse. Use case: Complaint Classifier (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a complaint. The lead confirms.

Human check: Customer Complaints Lead reviews the output before any use.

## AIU-OVE-04 Root Cause Helper (Recommend)

Owner: Quality Engineer (OVE-R02). Suggests likely causes from past notifications.

### PR-OVE-016 Explain

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Root Cause Helper (AIU-OVE-04). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Root Cause Helper (AIU-OVE-04). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the crude assay check. Mark anything you are unsure of.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Root Cause Helper (AIU-OVE-04). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Root Cause Helper (AIU-OVE-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Root Cause Helper (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. The engineer decides the cause.

Human check: Quality Engineer reviews the output before any use.

## AIU-OVE-05 Sampling Advisor (Recommend)

Owner: Quality Engineer (OVE-R02). Proposes sampling levels from supplier history.

### PR-OVE-021 Explain

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Sampling Advisor (AIU-OVE-05). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Sampling Advisor (AIU-OVE-05). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the lubricant batch release test. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Sampling Advisor (AIU-OVE-05). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Sampling Advisor (AIU-OVE-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Quality Engineer at OmniVerse. Use case: Sampling Advisor (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The engineer approves.

Human check: Quality Engineer reviews the output before any use.

## AIU-OVE-06 Certificate Checker (Monitor)

Owner: Supplier Quality Engineer (OVE-R05). Compares supplier certificates with agreed values.

### PR-OVE-026 Explain

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Certificate Checker (AIU-OVE-06). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Certificate Checker (AIU-OVE-06). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the fuel quality test at the terminal. Mark anything you are unsure of.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Certificate Checker (AIU-OVE-06). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Certificate Checker (AIU-OVE-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Certificate Checker (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a lot. Flags only.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OVE-07 Supplier Scorecard Writer (Draft)

Owner: Supplier Quality Engineer (OVE-R05). Drafts a supplier quality scorecard.

### PR-OVE-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Supplier Scorecard Writer (AIU-OVE-07). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Supplier Scorecard Writer (AIU-OVE-07). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the crude assay check. Mark anything you are unsure of.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Supplier Scorecard Writer (AIU-OVE-07). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Supplier Scorecard Writer (AIU-OVE-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Supplier Scorecard Writer (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a supplier. The engineer checks.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OVE-08 Audit Pack Drafter (Draft)

Owner: Internal Auditor (OVE-R08). Drafts an audit evidence pack from records.

### PR-OVE-036 Explain

```
Role: you assist the Internal Auditor at OmniVerse. Use case: Audit Pack Drafter (AIU-OVE-08). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Internal Auditor at OmniVerse. Use case: Audit Pack Drafter (AIU-OVE-08). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the lubricant batch release test. Mark anything you are unsure of.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Internal Auditor at OmniVerse. Use case: Audit Pack Drafter (AIU-OVE-08). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Internal Auditor at OmniVerse. Use case: Audit Pack Drafter (AIU-OVE-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Internal Auditor at OmniVerse. Use case: Audit Pack Drafter (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a finding. The auditor checks.

Human check: Internal Auditor reviews the output before any use.

## AIU-OVE-09 Open Lot Watcher (Monitor)

Owner: Quality Data Steward (OVE-R07). Lists lots waiting too long for a decision.

### PR-OVE-041 Explain

```
Role: you assist the Quality Data Steward at OmniVerse. Use case: Open Lot Watcher (AIU-OVE-09). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Quality Data Steward at OmniVerse. Use case: Open Lot Watcher (AIU-OVE-09). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the fuel quality test at the terminal. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Quality Data Steward at OmniVerse. Use case: Open Lot Watcher (AIU-OVE-09). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Quality Data Steward at OmniVerse. Use case: Open Lot Watcher (AIU-OVE-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Quality Data Steward at OmniVerse. Use case: Open Lot Watcher (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Reports only.

Human check: Quality Data Steward reviews the output before any use.

## AIU-OVE-10 Quality Summary Writer (Draft)

Owner: AI Quality Insight Steward (OVE-A03). Drafts a monthly quality summary with trends.

### PR-OVE-046 Explain

```
Role: you assist the AI Quality Insight Steward at OmniVerse. Use case: Quality Summary Writer (AIU-OVE-10). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the AI Quality Insight Steward at OmniVerse. Use case: Quality Summary Writer (AIU-OVE-10). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the crude assay check. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the AI Quality Insight Steward at OmniVerse. Use case: Quality Summary Writer (AIU-OVE-10). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the AI Quality Insight Steward at OmniVerse. Use case: Quality Summary Writer (AIU-OVE-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the AI Quality Insight Steward at OmniVerse. Use case: Quality Summary Writer (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Quality Insight Steward reviews the output before any use.

## AIU-OVE-11 Result Change Watcher (Monitor)

Owner: Quality Controls Analyst (OVE-R09). Flags changed results after entry.

### PR-OVE-051 Explain

```
Role: you assist the Quality Controls Analyst at OmniVerse. Use case: Result Change Watcher (AIU-OVE-11). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Quality Controls Analyst at OmniVerse. Use case: Result Change Watcher (AIU-OVE-11). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the lubricant batch release test. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Quality Controls Analyst at OmniVerse. Use case: Result Change Watcher (AIU-OVE-11). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Quality Controls Analyst at OmniVerse. Use case: Result Change Watcher (AIU-OVE-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Quality Controls Analyst at OmniVerse. Use case: Result Change Watcher (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Quality Controls Analyst reviews the output before any use.

## AIU-OVE-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether scoring penalises small suppliers without cause.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the fuel quality test at the terminal. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Check the draft below against national fuel specifications, lab sign-off for every batch and retained samples for every release. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
