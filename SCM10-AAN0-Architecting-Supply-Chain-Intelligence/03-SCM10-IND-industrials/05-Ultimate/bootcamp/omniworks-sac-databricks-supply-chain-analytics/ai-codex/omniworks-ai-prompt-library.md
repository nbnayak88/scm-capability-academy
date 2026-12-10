# OmniWorks AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OW-A02). Answers typed questions from governed data, showing the query used.

### PR-OW-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniWorks. Use case: Natural Language Question Answerer (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniWorks. Use case: Natural Language Question Answerer (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant capacity view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniWorks. Use case: Natural Language Question Answerer (AIU-OW-01). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniWorks. Use case: Natural Language Question Answerer (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniWorks. Use case: Natural Language Question Answerer (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OW-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OW-A03). Explains KPI changes with the main drivers.

### PR-OW-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniWorks. Use case: KPI Narrator (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniWorks. Use case: KPI Narrator (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniWorks. Use case: KPI Narrator (AIU-OW-02). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniWorks. Use case: KPI Narrator (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniWorks. Use case: KPI Narrator (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OW-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OW-A01). Predicts orders at risk of late delivery.

### PR-OW-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the order delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OW-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OW-R05). Predicts items likely to run out.

### PR-OW-016 Explain

```
Role: you assist the Data Scientist at OmniWorks. Use case: Stock-Out Risk Predictor (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Data Scientist at OmniWorks. Use case: Stock-Out Risk Predictor (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant capacity view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Data Scientist at OmniWorks. Use case: Stock-Out Risk Predictor (AIU-OW-04). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Data Scientist at OmniWorks. Use case: Stock-Out Risk Predictor (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Data Scientist at OmniWorks. Use case: Stock-Out Risk Predictor (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OW-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OW-R04). Finds unusual values in loaded data.

### PR-OW-021 Explain

```
Role: you assist the Data Engineer at OmniWorks. Use case: Anomaly Finder (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Data Engineer at OmniWorks. Use case: Anomaly Finder (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Data Engineer at OmniWorks. Use case: Anomaly Finder (AIU-OW-05). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Data Engineer at OmniWorks. Use case: Anomaly Finder (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Data Engineer at OmniWorks. Use case: Anomaly Finder (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OW-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OW-R07). Finds reports using different formulas for the same measure.

### PR-OW-026 Explain

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: Definition Conflict Finder (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: Definition Conflict Finder (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the order delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: Definition Conflict Finder (AIU-OW-06). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: Definition Conflict Finder (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: Definition Conflict Finder (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OW-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OW-R06). Compares saved scenarios and summarises differences.

### PR-OW-031 Explain

```
Role: you assist the Planning Analyst at OmniWorks. Use case: Scenario Comparer (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Planning Analyst at OmniWorks. Use case: Scenario Comparer (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant capacity view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Planning Analyst at OmniWorks. Use case: Scenario Comparer (AIU-OW-07). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Planning Analyst at OmniWorks. Use case: Scenario Comparer (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Planning Analyst at OmniWorks. Use case: Scenario Comparer (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OW-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OW-R01). Finds unused dashboards for retirement.

### PR-OW-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniWorks. Use case: Dashboard Usage Watcher (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniWorks. Use case: Dashboard Usage Watcher (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniWorks. Use case: Dashboard Usage Watcher (AIU-OW-08). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniWorks. Use case: Dashboard Usage Watcher (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniWorks. Use case: Dashboard Usage Watcher (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OW-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OW-R08). Lists users whose access no longer matches their role.

### PR-OW-041 Explain

```
Role: you assist the Analytics Security Lead at OmniWorks. Use case: Access Review Assistant (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Analytics Security Lead at OmniWorks. Use case: Access Review Assistant (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the order delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Analytics Security Lead at OmniWorks. Use case: Access Review Assistant (AIU-OW-09). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniWorks. Use case: Access Review Assistant (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniWorks. Use case: Access Review Assistant (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OW-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OW-R11). Explains likely causes of failed loads.

### PR-OW-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniWorks. Use case: Pipeline Failure Explainer (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniWorks. Use case: Pipeline Failure Explainer (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant capacity view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniWorks. Use case: Pipeline Failure Explainer (AIU-OW-10). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniWorks. Use case: Pipeline Failure Explainer (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniWorks. Use case: Pipeline Failure Explainer (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OW-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OW-R09). Flags definition changes without approval.

### PR-OW-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniWorks. Use case: Definition Change Watcher (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniWorks. Use case: Definition Change Watcher (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier performance analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniWorks. Use case: Definition Change Watcher (AIU-OW-11). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniWorks. Use case: Definition Change Watcher (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniWorks. Use case: Definition Change Watcher (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OW-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the order delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Check the draft below against customer contract confidentiality, export-controlled data and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
