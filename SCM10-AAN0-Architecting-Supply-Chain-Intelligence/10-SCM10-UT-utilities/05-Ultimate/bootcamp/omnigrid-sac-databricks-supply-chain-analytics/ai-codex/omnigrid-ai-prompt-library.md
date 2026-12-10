# OmniGrid AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OGU-A02). Answers typed questions from governed data, showing the query used.

### PR-OGU-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniGrid. Use case: Natural Language Question Answerer (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniGrid. Use case: Natural Language Question Answerer (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the capital project supply view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniGrid. Use case: Natural Language Question Answerer (AIU-OGU-01). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniGrid. Use case: Natural Language Question Answerer (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniGrid. Use case: Natural Language Question Answerer (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OGU-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OGU-A03). Explains KPI changes with the main drivers.

### PR-OGU-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniGrid. Use case: KPI Narrator (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniGrid. Use case: KPI Narrator (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm readiness analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniGrid. Use case: KPI Narrator (AIU-OGU-02). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniGrid. Use case: KPI Narrator (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniGrid. Use case: KPI Narrator (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OGU-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OGU-A01). Predicts orders at risk of late delivery.

### PR-OGU-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniGrid. Use case: Late Delivery Predictor (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniGrid. Use case: Late Delivery Predictor (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniGrid. Use case: Late Delivery Predictor (AIU-OGU-03). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniGrid. Use case: Late Delivery Predictor (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniGrid. Use case: Late Delivery Predictor (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OGU-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OGU-R05). Predicts items likely to run out.

### PR-OGU-016 Explain

```
Role: you assist the Data Scientist at OmniGrid. Use case: Stock-Out Risk Predictor (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Data Scientist at OmniGrid. Use case: Stock-Out Risk Predictor (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the capital project supply view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Data Scientist at OmniGrid. Use case: Stock-Out Risk Predictor (AIU-OGU-04). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Data Scientist at OmniGrid. Use case: Stock-Out Risk Predictor (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Data Scientist at OmniGrid. Use case: Stock-Out Risk Predictor (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OGU-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OGU-R04). Finds unusual values in loaded data.

### PR-OGU-021 Explain

```
Role: you assist the Data Engineer at OmniGrid. Use case: Anomaly Finder (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Data Engineer at OmniGrid. Use case: Anomaly Finder (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm readiness analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Data Engineer at OmniGrid. Use case: Anomaly Finder (AIU-OGU-05). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Data Engineer at OmniGrid. Use case: Anomaly Finder (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Data Engineer at OmniGrid. Use case: Anomaly Finder (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OGU-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OGU-R07). Finds reports using different formulas for the same measure.

### PR-OGU-026 Explain

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: Definition Conflict Finder (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: Definition Conflict Finder (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: Definition Conflict Finder (AIU-OGU-06). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: Definition Conflict Finder (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: Definition Conflict Finder (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OGU-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OGU-R06). Compares saved scenarios and summarises differences.

### PR-OGU-031 Explain

```
Role: you assist the Planning Analyst at OmniGrid. Use case: Scenario Comparer (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Planning Analyst at OmniGrid. Use case: Scenario Comparer (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the capital project supply view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Planning Analyst at OmniGrid. Use case: Scenario Comparer (AIU-OGU-07). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Planning Analyst at OmniGrid. Use case: Scenario Comparer (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Planning Analyst at OmniGrid. Use case: Scenario Comparer (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OGU-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OGU-R01). Finds unused dashboards for retirement.

### PR-OGU-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniGrid. Use case: Dashboard Usage Watcher (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniGrid. Use case: Dashboard Usage Watcher (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm readiness analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniGrid. Use case: Dashboard Usage Watcher (AIU-OGU-08). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniGrid. Use case: Dashboard Usage Watcher (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniGrid. Use case: Dashboard Usage Watcher (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OGU-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OGU-R08). Lists users whose access no longer matches their role.

### PR-OGU-041 Explain

```
Role: you assist the Analytics Security Lead at OmniGrid. Use case: Access Review Assistant (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Analytics Security Lead at OmniGrid. Use case: Access Review Assistant (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Analytics Security Lead at OmniGrid. Use case: Access Review Assistant (AIU-OGU-09). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniGrid. Use case: Access Review Assistant (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniGrid. Use case: Access Review Assistant (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OGU-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OGU-R11). Explains likely causes of failed loads.

### PR-OGU-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniGrid. Use case: Pipeline Failure Explainer (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniGrid. Use case: Pipeline Failure Explainer (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the capital project supply view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniGrid. Use case: Pipeline Failure Explainer (AIU-OGU-10). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniGrid. Use case: Pipeline Failure Explainer (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniGrid. Use case: Pipeline Failure Explainer (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OGU-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OGU-R09). Flags definition changes without approval.

### PR-OGU-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniGrid. Use case: Definition Change Watcher (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniGrid. Use case: Definition Change Watcher (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the storm readiness analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniGrid. Use case: Definition Change Watcher (AIU-OGU-11). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniGrid. Use case: Definition Change Watcher (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniGrid. Use case: Definition Change Watcher (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OGU-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Check the draft below against critical infrastructure data security, regulator reporting and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
