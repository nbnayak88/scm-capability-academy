# OmniVibe AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OVC-A02). Answers typed questions from governed data, showing the query used.

### PR-OVC-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniVibe. Use case: Natural Language Question Answerer (AIU-OVC-01). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniVibe. Use case: Natural Language Question Answerer (AIU-OVC-01). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the season sell-through view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniVibe. Use case: Natural Language Question Answerer (AIU-OVC-01). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniVibe. Use case: Natural Language Question Answerer (AIU-OVC-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniVibe. Use case: Natural Language Question Answerer (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OVC-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OVC-A03). Explains KPI changes with the main drivers.

### PR-OVC-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniVibe. Use case: KPI Narrator (AIU-OVC-02). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniVibe. Use case: KPI Narrator (AIU-OVC-02). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online fulfilment analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniVibe. Use case: KPI Narrator (AIU-OVC-02). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniVibe. Use case: KPI Narrator (AIU-OVC-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniVibe. Use case: KPI Narrator (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OVC-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OVC-A01). Predicts orders at risk of late delivery.

### PR-OVC-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniVibe. Use case: Late Delivery Predictor (AIU-OVC-03). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniVibe. Use case: Late Delivery Predictor (AIU-OVC-03). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniVibe. Use case: Late Delivery Predictor (AIU-OVC-03). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniVibe. Use case: Late Delivery Predictor (AIU-OVC-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniVibe. Use case: Late Delivery Predictor (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OVC-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OVC-R05). Predicts items likely to run out.

### PR-OVC-016 Explain

```
Role: you assist the Data Scientist at OmniVibe. Use case: Stock-Out Risk Predictor (AIU-OVC-04). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Data Scientist at OmniVibe. Use case: Stock-Out Risk Predictor (AIU-OVC-04). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the season sell-through view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Data Scientist at OmniVibe. Use case: Stock-Out Risk Predictor (AIU-OVC-04). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Data Scientist at OmniVibe. Use case: Stock-Out Risk Predictor (AIU-OVC-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Data Scientist at OmniVibe. Use case: Stock-Out Risk Predictor (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OVC-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OVC-R04). Finds unusual values in loaded data.

### PR-OVC-021 Explain

```
Role: you assist the Data Engineer at OmniVibe. Use case: Anomaly Finder (AIU-OVC-05). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Data Engineer at OmniVibe. Use case: Anomaly Finder (AIU-OVC-05). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online fulfilment analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Data Engineer at OmniVibe. Use case: Anomaly Finder (AIU-OVC-05). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Data Engineer at OmniVibe. Use case: Anomaly Finder (AIU-OVC-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Data Engineer at OmniVibe. Use case: Anomaly Finder (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OVC-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OVC-R07). Finds reports using different formulas for the same measure.

### PR-OVC-026 Explain

```
Role: you assist the Data Governance Lead at OmniVibe. Use case: Definition Conflict Finder (AIU-OVC-06). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Data Governance Lead at OmniVibe. Use case: Definition Conflict Finder (AIU-OVC-06). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Data Governance Lead at OmniVibe. Use case: Definition Conflict Finder (AIU-OVC-06). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniVibe. Use case: Definition Conflict Finder (AIU-OVC-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Data Governance Lead at OmniVibe. Use case: Definition Conflict Finder (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OVC-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OVC-R06). Compares saved scenarios and summarises differences.

### PR-OVC-031 Explain

```
Role: you assist the Planning Analyst at OmniVibe. Use case: Scenario Comparer (AIU-OVC-07). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Planning Analyst at OmniVibe. Use case: Scenario Comparer (AIU-OVC-07). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the season sell-through view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Planning Analyst at OmniVibe. Use case: Scenario Comparer (AIU-OVC-07). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Planning Analyst at OmniVibe. Use case: Scenario Comparer (AIU-OVC-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Planning Analyst at OmniVibe. Use case: Scenario Comparer (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OVC-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OVC-R01). Finds unused dashboards for retirement.

### PR-OVC-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniVibe. Use case: Dashboard Usage Watcher (AIU-OVC-08). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniVibe. Use case: Dashboard Usage Watcher (AIU-OVC-08). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online fulfilment analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniVibe. Use case: Dashboard Usage Watcher (AIU-OVC-08). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniVibe. Use case: Dashboard Usage Watcher (AIU-OVC-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniVibe. Use case: Dashboard Usage Watcher (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OVC-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OVC-R08). Lists users whose access no longer matches their role.

### PR-OVC-041 Explain

```
Role: you assist the Analytics Security Lead at OmniVibe. Use case: Access Review Assistant (AIU-OVC-09). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Analytics Security Lead at OmniVibe. Use case: Access Review Assistant (AIU-OVC-09). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Analytics Security Lead at OmniVibe. Use case: Access Review Assistant (AIU-OVC-09). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniVibe. Use case: Access Review Assistant (AIU-OVC-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniVibe. Use case: Access Review Assistant (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OVC-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OVC-R11). Explains likely causes of failed loads.

### PR-OVC-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniVibe. Use case: Pipeline Failure Explainer (AIU-OVC-10). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniVibe. Use case: Pipeline Failure Explainer (AIU-OVC-10). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the season sell-through view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniVibe. Use case: Pipeline Failure Explainer (AIU-OVC-10). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniVibe. Use case: Pipeline Failure Explainer (AIU-OVC-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniVibe. Use case: Pipeline Failure Explainer (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OVC-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OVC-R09). Flags definition changes without approval.

### PR-OVC-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniVibe. Use case: Definition Change Watcher (AIU-OVC-11). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniVibe. Use case: Definition Change Watcher (AIU-OVC-11). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online fulfilment analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniVibe. Use case: Definition Change Watcher (AIU-OVC-11). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniVibe. Use case: Definition Change Watcher (AIU-OVC-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniVibe. Use case: Definition Change Watcher (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OVC-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Model Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Model Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Model Fairness Auditor (AIU-OVC-12). Check the draft below against customer data privacy, store data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Model Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Model Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
