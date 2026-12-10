# OmniCapital AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OCF-A02). Answers typed questions from governed data, showing the query used.

### PR-OCF-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniCapital. Use case: Natural Language Question Answerer (AIU-OCF-01). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniCapital. Use case: Natural Language Question Answerer (AIU-OCF-01). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the supplier risk view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniCapital. Use case: Natural Language Question Answerer (AIU-OCF-01). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniCapital. Use case: Natural Language Question Answerer (AIU-OCF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniCapital. Use case: Natural Language Question Answerer (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OCF-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OCF-A03). Explains KPI changes with the main drivers.

### PR-OCF-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniCapital. Use case: KPI Narrator (AIU-OCF-02). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniCapital. Use case: KPI Narrator (AIU-OCF-02). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniCapital. Use case: KPI Narrator (AIU-OCF-02). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniCapital. Use case: KPI Narrator (AIU-OCF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniCapital. Use case: KPI Narrator (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OCF-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OCF-A01). Predicts orders at risk of late delivery.

### PR-OCF-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card supply dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OCF-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OCF-R05). Predicts items likely to run out.

### PR-OCF-016 Explain

```
Role: you assist the Data Scientist at OmniCapital. Use case: Stock-Out Risk Predictor (AIU-OCF-04). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Data Scientist at OmniCapital. Use case: Stock-Out Risk Predictor (AIU-OCF-04). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the supplier risk view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Data Scientist at OmniCapital. Use case: Stock-Out Risk Predictor (AIU-OCF-04). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Data Scientist at OmniCapital. Use case: Stock-Out Risk Predictor (AIU-OCF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Data Scientist at OmniCapital. Use case: Stock-Out Risk Predictor (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OCF-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OCF-R04). Finds unusual values in loaded data.

### PR-OCF-021 Explain

```
Role: you assist the Data Engineer at OmniCapital. Use case: Anomaly Finder (AIU-OCF-05). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Data Engineer at OmniCapital. Use case: Anomaly Finder (AIU-OCF-05). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Data Engineer at OmniCapital. Use case: Anomaly Finder (AIU-OCF-05). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Data Engineer at OmniCapital. Use case: Anomaly Finder (AIU-OCF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Data Engineer at OmniCapital. Use case: Anomaly Finder (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OCF-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OCF-R07). Finds reports using different formulas for the same measure.

### PR-OCF-026 Explain

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: Definition Conflict Finder (AIU-OCF-06). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: Definition Conflict Finder (AIU-OCF-06). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card supply dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: Definition Conflict Finder (AIU-OCF-06). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: Definition Conflict Finder (AIU-OCF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: Definition Conflict Finder (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OCF-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OCF-R06). Compares saved scenarios and summarises differences.

### PR-OCF-031 Explain

```
Role: you assist the Planning Analyst at OmniCapital. Use case: Scenario Comparer (AIU-OCF-07). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Planning Analyst at OmniCapital. Use case: Scenario Comparer (AIU-OCF-07). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the supplier risk view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Planning Analyst at OmniCapital. Use case: Scenario Comparer (AIU-OCF-07). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Planning Analyst at OmniCapital. Use case: Scenario Comparer (AIU-OCF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Planning Analyst at OmniCapital. Use case: Scenario Comparer (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OCF-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OCF-R01). Finds unused dashboards for retirement.

### PR-OCF-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniCapital. Use case: Dashboard Usage Watcher (AIU-OCF-08). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniCapital. Use case: Dashboard Usage Watcher (AIU-OCF-08). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniCapital. Use case: Dashboard Usage Watcher (AIU-OCF-08). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniCapital. Use case: Dashboard Usage Watcher (AIU-OCF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniCapital. Use case: Dashboard Usage Watcher (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OCF-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OCF-R08). Lists users whose access no longer matches their role.

### PR-OCF-041 Explain

```
Role: you assist the Analytics Security Lead at OmniCapital. Use case: Access Review Assistant (AIU-OCF-09). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Analytics Security Lead at OmniCapital. Use case: Access Review Assistant (AIU-OCF-09). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card supply dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Analytics Security Lead at OmniCapital. Use case: Access Review Assistant (AIU-OCF-09). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniCapital. Use case: Access Review Assistant (AIU-OCF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniCapital. Use case: Access Review Assistant (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OCF-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OCF-R11). Explains likely causes of failed loads.

### PR-OCF-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniCapital. Use case: Pipeline Failure Explainer (AIU-OCF-10). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniCapital. Use case: Pipeline Failure Explainer (AIU-OCF-10). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the supplier risk view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniCapital. Use case: Pipeline Failure Explainer (AIU-OCF-10). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniCapital. Use case: Pipeline Failure Explainer (AIU-OCF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniCapital. Use case: Pipeline Failure Explainer (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OCF-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OCF-R09). Flags definition changes without approval.

### PR-OCF-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniCapital. Use case: Definition Change Watcher (AIU-OCF-11). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniCapital. Use case: Definition Change Watcher (AIU-OCF-11). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniCapital. Use case: Definition Change Watcher (AIU-OCF-11). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniCapital. Use case: Definition Change Watcher (AIU-OCF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniCapital. Use case: Definition Change Watcher (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OCF-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card supply dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Check the draft below against customer data protection, regulator reporting rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
