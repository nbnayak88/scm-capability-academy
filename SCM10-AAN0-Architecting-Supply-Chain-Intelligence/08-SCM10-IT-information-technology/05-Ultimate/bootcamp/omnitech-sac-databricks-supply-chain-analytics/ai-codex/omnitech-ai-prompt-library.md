# OmniTech AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OTS-A02). Answers typed questions from governed data, showing the query used.

### PR-OTS-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniTech. Use case: Natural Language Question Answerer (AIU-OTS-01). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniTech. Use case: Natural Language Question Answerer (AIU-OTS-01). Using only the approved inputs below, draft the output for customer devices and spare parts for the component risk view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniTech. Use case: Natural Language Question Answerer (AIU-OTS-01). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniTech. Use case: Natural Language Question Answerer (AIU-OTS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniTech. Use case: Natural Language Question Answerer (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OTS-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OTS-A03). Explains KPI changes with the main drivers.

### PR-OTS-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniTech. Use case: KPI Narrator (AIU-OTS-02). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniTech. Use case: KPI Narrator (AIU-OTS-02). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the spares service analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniTech. Use case: KPI Narrator (AIU-OTS-02). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniTech. Use case: KPI Narrator (AIU-OTS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniTech. Use case: KPI Narrator (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OTS-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OTS-A01). Predicts orders at risk of late delivery.

### PR-OTS-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the hardware availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OTS-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OTS-R05). Predicts items likely to run out.

### PR-OTS-016 Explain

```
Role: you assist the Data Scientist at OmniTech. Use case: Stock-Out Risk Predictor (AIU-OTS-04). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Data Scientist at OmniTech. Use case: Stock-Out Risk Predictor (AIU-OTS-04). Using only the approved inputs below, draft the output for customer devices and spare parts for the component risk view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Data Scientist at OmniTech. Use case: Stock-Out Risk Predictor (AIU-OTS-04). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Data Scientist at OmniTech. Use case: Stock-Out Risk Predictor (AIU-OTS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Data Scientist at OmniTech. Use case: Stock-Out Risk Predictor (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OTS-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OTS-R04). Finds unusual values in loaded data.

### PR-OTS-021 Explain

```
Role: you assist the Data Engineer at OmniTech. Use case: Anomaly Finder (AIU-OTS-05). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Data Engineer at OmniTech. Use case: Anomaly Finder (AIU-OTS-05). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the spares service analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Data Engineer at OmniTech. Use case: Anomaly Finder (AIU-OTS-05). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Data Engineer at OmniTech. Use case: Anomaly Finder (AIU-OTS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Data Engineer at OmniTech. Use case: Anomaly Finder (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OTS-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OTS-R07). Finds reports using different formulas for the same measure.

### PR-OTS-026 Explain

```
Role: you assist the Data Governance Lead at OmniTech. Use case: Definition Conflict Finder (AIU-OTS-06). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Data Governance Lead at OmniTech. Use case: Definition Conflict Finder (AIU-OTS-06). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the hardware availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Data Governance Lead at OmniTech. Use case: Definition Conflict Finder (AIU-OTS-06). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniTech. Use case: Definition Conflict Finder (AIU-OTS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Data Governance Lead at OmniTech. Use case: Definition Conflict Finder (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OTS-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OTS-R06). Compares saved scenarios and summarises differences.

### PR-OTS-031 Explain

```
Role: you assist the Planning Analyst at OmniTech. Use case: Scenario Comparer (AIU-OTS-07). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Planning Analyst at OmniTech. Use case: Scenario Comparer (AIU-OTS-07). Using only the approved inputs below, draft the output for customer devices and spare parts for the component risk view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Planning Analyst at OmniTech. Use case: Scenario Comparer (AIU-OTS-07). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Planning Analyst at OmniTech. Use case: Scenario Comparer (AIU-OTS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Planning Analyst at OmniTech. Use case: Scenario Comparer (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OTS-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OTS-R01). Finds unused dashboards for retirement.

### PR-OTS-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniTech. Use case: Dashboard Usage Watcher (AIU-OTS-08). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniTech. Use case: Dashboard Usage Watcher (AIU-OTS-08). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the spares service analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniTech. Use case: Dashboard Usage Watcher (AIU-OTS-08). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniTech. Use case: Dashboard Usage Watcher (AIU-OTS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniTech. Use case: Dashboard Usage Watcher (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OTS-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OTS-R08). Lists users whose access no longer matches their role.

### PR-OTS-041 Explain

```
Role: you assist the Analytics Security Lead at OmniTech. Use case: Access Review Assistant (AIU-OTS-09). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Analytics Security Lead at OmniTech. Use case: Access Review Assistant (AIU-OTS-09). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the hardware availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Analytics Security Lead at OmniTech. Use case: Access Review Assistant (AIU-OTS-09). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniTech. Use case: Access Review Assistant (AIU-OTS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniTech. Use case: Access Review Assistant (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OTS-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OTS-R11). Explains likely causes of failed loads.

### PR-OTS-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniTech. Use case: Pipeline Failure Explainer (AIU-OTS-10). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniTech. Use case: Pipeline Failure Explainer (AIU-OTS-10). Using only the approved inputs below, draft the output for customer devices and spare parts for the component risk view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniTech. Use case: Pipeline Failure Explainer (AIU-OTS-10). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniTech. Use case: Pipeline Failure Explainer (AIU-OTS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniTech. Use case: Pipeline Failure Explainer (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OTS-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OTS-R09). Flags definition changes without approval.

### PR-OTS-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniTech. Use case: Definition Change Watcher (AIU-OTS-11). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniTech. Use case: Definition Change Watcher (AIU-OTS-11). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the spares service analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniTech. Use case: Definition Change Watcher (AIU-OTS-11). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniTech. Use case: Definition Change Watcher (AIU-OTS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniTech. Use case: Definition Change Watcher (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OTS-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Model Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Model Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the hardware availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Model Fairness Auditor (AIU-OTS-12). Check the draft below against customer confidentiality, export control data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Model Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Model Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
