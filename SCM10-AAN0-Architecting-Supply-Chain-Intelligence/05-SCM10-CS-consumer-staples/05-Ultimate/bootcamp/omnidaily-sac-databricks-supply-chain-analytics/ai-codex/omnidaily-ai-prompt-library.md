# OmniDaily AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (ODG-A02). Answers typed questions from governed data, showing the query used.

### PR-ODG-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniDaily. Use case: Natural Language Question Answerer (AIU-ODG-01). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniDaily. Use case: Natural Language Question Answerer (AIU-ODG-01). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion effectiveness view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniDaily. Use case: Natural Language Question Answerer (AIU-ODG-01). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniDaily. Use case: Natural Language Question Answerer (AIU-ODG-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniDaily. Use case: Natural Language Question Answerer (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-ODG-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (ODG-A03). Explains KPI changes with the main drivers.

### PR-ODG-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniDaily. Use case: KPI Narrator (AIU-ODG-02). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniDaily. Use case: KPI Narrator (AIU-ODG-02). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste and freshness analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniDaily. Use case: KPI Narrator (AIU-ODG-02). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniDaily. Use case: KPI Narrator (AIU-ODG-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniDaily. Use case: KPI Narrator (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-ODG-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (ODG-A01). Predicts orders at risk of late delivery.

### PR-ODG-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniDaily. Use case: Late Delivery Predictor (AIU-ODG-03). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniDaily. Use case: Late Delivery Predictor (AIU-ODG-03). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer service dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniDaily. Use case: Late Delivery Predictor (AIU-ODG-03). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniDaily. Use case: Late Delivery Predictor (AIU-ODG-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniDaily. Use case: Late Delivery Predictor (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-ODG-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (ODG-R05). Predicts items likely to run out.

### PR-ODG-016 Explain

```
Role: you assist the Data Scientist at OmniDaily. Use case: Stock-Out Risk Predictor (AIU-ODG-04). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Data Scientist at OmniDaily. Use case: Stock-Out Risk Predictor (AIU-ODG-04). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion effectiveness view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Data Scientist at OmniDaily. Use case: Stock-Out Risk Predictor (AIU-ODG-04). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Data Scientist at OmniDaily. Use case: Stock-Out Risk Predictor (AIU-ODG-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Data Scientist at OmniDaily. Use case: Stock-Out Risk Predictor (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-ODG-05 Anomaly Finder (Monitor)

Owner: Data Engineer (ODG-R04). Finds unusual values in loaded data.

### PR-ODG-021 Explain

```
Role: you assist the Data Engineer at OmniDaily. Use case: Anomaly Finder (AIU-ODG-05). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Data Engineer at OmniDaily. Use case: Anomaly Finder (AIU-ODG-05). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste and freshness analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Data Engineer at OmniDaily. Use case: Anomaly Finder (AIU-ODG-05). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Data Engineer at OmniDaily. Use case: Anomaly Finder (AIU-ODG-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Data Engineer at OmniDaily. Use case: Anomaly Finder (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-ODG-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (ODG-R07). Finds reports using different formulas for the same measure.

### PR-ODG-026 Explain

```
Role: you assist the Data Governance Lead at OmniDaily. Use case: Definition Conflict Finder (AIU-ODG-06). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Data Governance Lead at OmniDaily. Use case: Definition Conflict Finder (AIU-ODG-06). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer service dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Data Governance Lead at OmniDaily. Use case: Definition Conflict Finder (AIU-ODG-06). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniDaily. Use case: Definition Conflict Finder (AIU-ODG-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Data Governance Lead at OmniDaily. Use case: Definition Conflict Finder (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-ODG-07 Scenario Comparer (Draft)

Owner: Planning Analyst (ODG-R06). Compares saved scenarios and summarises differences.

### PR-ODG-031 Explain

```
Role: you assist the Planning Analyst at OmniDaily. Use case: Scenario Comparer (AIU-ODG-07). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Planning Analyst at OmniDaily. Use case: Scenario Comparer (AIU-ODG-07). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion effectiveness view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Planning Analyst at OmniDaily. Use case: Scenario Comparer (AIU-ODG-07). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Planning Analyst at OmniDaily. Use case: Scenario Comparer (AIU-ODG-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Planning Analyst at OmniDaily. Use case: Scenario Comparer (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-ODG-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (ODG-R01). Finds unused dashboards for retirement.

### PR-ODG-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniDaily. Use case: Dashboard Usage Watcher (AIU-ODG-08). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniDaily. Use case: Dashboard Usage Watcher (AIU-ODG-08). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste and freshness analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniDaily. Use case: Dashboard Usage Watcher (AIU-ODG-08). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniDaily. Use case: Dashboard Usage Watcher (AIU-ODG-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniDaily. Use case: Dashboard Usage Watcher (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-ODG-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (ODG-R08). Lists users whose access no longer matches their role.

### PR-ODG-041 Explain

```
Role: you assist the Analytics Security Lead at OmniDaily. Use case: Access Review Assistant (AIU-ODG-09). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Analytics Security Lead at OmniDaily. Use case: Access Review Assistant (AIU-ODG-09). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer service dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Analytics Security Lead at OmniDaily. Use case: Access Review Assistant (AIU-ODG-09). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniDaily. Use case: Access Review Assistant (AIU-ODG-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniDaily. Use case: Access Review Assistant (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-ODG-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (ODG-R11). Explains likely causes of failed loads.

### PR-ODG-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniDaily. Use case: Pipeline Failure Explainer (AIU-ODG-10). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniDaily. Use case: Pipeline Failure Explainer (AIU-ODG-10). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion effectiveness view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniDaily. Use case: Pipeline Failure Explainer (AIU-ODG-10). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniDaily. Use case: Pipeline Failure Explainer (AIU-ODG-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniDaily. Use case: Pipeline Failure Explainer (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-ODG-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (ODG-R09). Flags definition changes without approval.

### PR-ODG-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniDaily. Use case: Definition Change Watcher (AIU-ODG-11). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniDaily. Use case: Definition Change Watcher (AIU-ODG-11). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste and freshness analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniDaily. Use case: Definition Change Watcher (AIU-ODG-11). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniDaily. Use case: Definition Change Watcher (AIU-ODG-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniDaily. Use case: Definition Change Watcher (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-ODG-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Model Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Model Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer service dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Model Fairness Auditor (AIU-ODG-12). Check the draft below against retailer data sharing terms, food safety records and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Model Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Model Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
