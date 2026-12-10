# OmniForge AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OMF-A02). Answers typed questions from governed data, showing the query used.

### PR-OMF-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniForge. Use case: Natural Language Question Answerer (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniForge. Use case: Natural Language Question Answerer (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the fuel cost view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniForge. Use case: Natural Language Question Answerer (AIU-OMF-01). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniForge. Use case: Natural Language Question Answerer (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniForge. Use case: Natural Language Question Answerer (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OMF-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OMF-A03). Explains KPI changes with the main drivers.

### PR-OMF-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniForge. Use case: KPI Narrator (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniForge. Use case: KPI Narrator (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dispatch performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniForge. Use case: KPI Narrator (AIU-OMF-02). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniForge. Use case: KPI Narrator (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniForge. Use case: KPI Narrator (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OMF-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OMF-A01). Predicts orders at risk of late delivery.

### PR-OMF-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the plant output dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OMF-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OMF-R05). Predicts items likely to run out.

### PR-OMF-016 Explain

```
Role: you assist the Data Scientist at OmniForge. Use case: Stock-Out Risk Predictor (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Data Scientist at OmniForge. Use case: Stock-Out Risk Predictor (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the fuel cost view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Data Scientist at OmniForge. Use case: Stock-Out Risk Predictor (AIU-OMF-04). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Data Scientist at OmniForge. Use case: Stock-Out Risk Predictor (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Data Scientist at OmniForge. Use case: Stock-Out Risk Predictor (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OMF-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OMF-R04). Finds unusual values in loaded data.

### PR-OMF-021 Explain

```
Role: you assist the Data Engineer at OmniForge. Use case: Anomaly Finder (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Data Engineer at OmniForge. Use case: Anomaly Finder (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dispatch performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Data Engineer at OmniForge. Use case: Anomaly Finder (AIU-OMF-05). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Data Engineer at OmniForge. Use case: Anomaly Finder (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Data Engineer at OmniForge. Use case: Anomaly Finder (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OMF-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OMF-R07). Finds reports using different formulas for the same measure.

### PR-OMF-026 Explain

```
Role: you assist the Data Governance Lead at OmniForge. Use case: Definition Conflict Finder (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Data Governance Lead at OmniForge. Use case: Definition Conflict Finder (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the plant output dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Data Governance Lead at OmniForge. Use case: Definition Conflict Finder (AIU-OMF-06). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniForge. Use case: Definition Conflict Finder (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Data Governance Lead at OmniForge. Use case: Definition Conflict Finder (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OMF-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OMF-R06). Compares saved scenarios and summarises differences.

### PR-OMF-031 Explain

```
Role: you assist the Planning Analyst at OmniForge. Use case: Scenario Comparer (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Planning Analyst at OmniForge. Use case: Scenario Comparer (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the fuel cost view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Planning Analyst at OmniForge. Use case: Scenario Comparer (AIU-OMF-07). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Planning Analyst at OmniForge. Use case: Scenario Comparer (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Planning Analyst at OmniForge. Use case: Scenario Comparer (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OMF-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OMF-R01). Finds unused dashboards for retirement.

### PR-OMF-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniForge. Use case: Dashboard Usage Watcher (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniForge. Use case: Dashboard Usage Watcher (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dispatch performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniForge. Use case: Dashboard Usage Watcher (AIU-OMF-08). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniForge. Use case: Dashboard Usage Watcher (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniForge. Use case: Dashboard Usage Watcher (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OMF-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OMF-R08). Lists users whose access no longer matches their role.

### PR-OMF-041 Explain

```
Role: you assist the Analytics Security Lead at OmniForge. Use case: Access Review Assistant (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Analytics Security Lead at OmniForge. Use case: Access Review Assistant (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the plant output dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Analytics Security Lead at OmniForge. Use case: Access Review Assistant (AIU-OMF-09). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniForge. Use case: Access Review Assistant (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniForge. Use case: Access Review Assistant (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OMF-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OMF-R11). Explains likely causes of failed loads.

### PR-OMF-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniForge. Use case: Pipeline Failure Explainer (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniForge. Use case: Pipeline Failure Explainer (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the fuel cost view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniForge. Use case: Pipeline Failure Explainer (AIU-OMF-10). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniForge. Use case: Pipeline Failure Explainer (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniForge. Use case: Pipeline Failure Explainer (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OMF-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OMF-R09). Flags definition changes without approval.

### PR-OMF-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniForge. Use case: Definition Change Watcher (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniForge. Use case: Definition Change Watcher (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dispatch performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniForge. Use case: Definition Change Watcher (AIU-OMF-11). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniForge. Use case: Definition Change Watcher (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniForge. Use case: Definition Change Watcher (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OMF-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the plant output dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Check the draft below against regional pricing confidentiality, plant data ownership and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
