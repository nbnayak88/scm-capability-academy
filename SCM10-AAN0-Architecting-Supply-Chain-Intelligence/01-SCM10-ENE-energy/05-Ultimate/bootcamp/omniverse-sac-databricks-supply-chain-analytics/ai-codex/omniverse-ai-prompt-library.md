# OmniVerse AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OVE-A02). Answers typed questions from governed data, showing the query used.

### PR-OVE-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniVerse. Use case: Natural Language Question Answerer (AIU-OVE-01). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniVerse. Use case: Natural Language Question Answerer (AIU-OVE-01). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the fuel delivery performance view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniVerse. Use case: Natural Language Question Answerer (AIU-OVE-01). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniVerse. Use case: Natural Language Question Answerer (AIU-OVE-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniVerse. Use case: Natural Language Question Answerer (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OVE-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OVE-A03). Explains KPI changes with the main drivers.

### PR-OVE-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniVerse. Use case: KPI Narrator (AIU-OVE-02). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniVerse. Use case: KPI Narrator (AIU-OVE-02). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the refinery throughput analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniVerse. Use case: KPI Narrator (AIU-OVE-02). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniVerse. Use case: KPI Narrator (AIU-OVE-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniVerse. Use case: KPI Narrator (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OVE-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OVE-A01). Predicts orders at risk of late delivery.

### PR-OVE-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the depot stock dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OVE-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OVE-R05). Predicts items likely to run out.

### PR-OVE-016 Explain

```
Role: you assist the Data Scientist at OmniVerse. Use case: Stock-Out Risk Predictor (AIU-OVE-04). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Data Scientist at OmniVerse. Use case: Stock-Out Risk Predictor (AIU-OVE-04). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the fuel delivery performance view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Data Scientist at OmniVerse. Use case: Stock-Out Risk Predictor (AIU-OVE-04). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Data Scientist at OmniVerse. Use case: Stock-Out Risk Predictor (AIU-OVE-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Data Scientist at OmniVerse. Use case: Stock-Out Risk Predictor (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OVE-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OVE-R04). Finds unusual values in loaded data.

### PR-OVE-021 Explain

```
Role: you assist the Data Engineer at OmniVerse. Use case: Anomaly Finder (AIU-OVE-05). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Data Engineer at OmniVerse. Use case: Anomaly Finder (AIU-OVE-05). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the refinery throughput analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Data Engineer at OmniVerse. Use case: Anomaly Finder (AIU-OVE-05). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Data Engineer at OmniVerse. Use case: Anomaly Finder (AIU-OVE-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Data Engineer at OmniVerse. Use case: Anomaly Finder (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OVE-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OVE-R07). Finds reports using different formulas for the same measure.

### PR-OVE-026 Explain

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: Definition Conflict Finder (AIU-OVE-06). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: Definition Conflict Finder (AIU-OVE-06). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the depot stock dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: Definition Conflict Finder (AIU-OVE-06). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: Definition Conflict Finder (AIU-OVE-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: Definition Conflict Finder (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OVE-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OVE-R06). Compares saved scenarios and summarises differences.

### PR-OVE-031 Explain

```
Role: you assist the Planning Analyst at OmniVerse. Use case: Scenario Comparer (AIU-OVE-07). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Planning Analyst at OmniVerse. Use case: Scenario Comparer (AIU-OVE-07). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the fuel delivery performance view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Planning Analyst at OmniVerse. Use case: Scenario Comparer (AIU-OVE-07). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Planning Analyst at OmniVerse. Use case: Scenario Comparer (AIU-OVE-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Planning Analyst at OmniVerse. Use case: Scenario Comparer (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OVE-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OVE-R01). Finds unused dashboards for retirement.

### PR-OVE-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniVerse. Use case: Dashboard Usage Watcher (AIU-OVE-08). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniVerse. Use case: Dashboard Usage Watcher (AIU-OVE-08). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the refinery throughput analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniVerse. Use case: Dashboard Usage Watcher (AIU-OVE-08). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniVerse. Use case: Dashboard Usage Watcher (AIU-OVE-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniVerse. Use case: Dashboard Usage Watcher (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OVE-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OVE-R08). Lists users whose access no longer matches their role.

### PR-OVE-041 Explain

```
Role: you assist the Analytics Security Lead at OmniVerse. Use case: Access Review Assistant (AIU-OVE-09). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Analytics Security Lead at OmniVerse. Use case: Access Review Assistant (AIU-OVE-09). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the depot stock dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Analytics Security Lead at OmniVerse. Use case: Access Review Assistant (AIU-OVE-09). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniVerse. Use case: Access Review Assistant (AIU-OVE-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniVerse. Use case: Access Review Assistant (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OVE-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OVE-R11). Explains likely causes of failed loads.

### PR-OVE-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniVerse. Use case: Pipeline Failure Explainer (AIU-OVE-10). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniVerse. Use case: Pipeline Failure Explainer (AIU-OVE-10). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the fuel delivery performance view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniVerse. Use case: Pipeline Failure Explainer (AIU-OVE-10). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniVerse. Use case: Pipeline Failure Explainer (AIU-OVE-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniVerse. Use case: Pipeline Failure Explainer (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OVE-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OVE-R09). Flags definition changes without approval.

### PR-OVE-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniVerse. Use case: Definition Change Watcher (AIU-OVE-11). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniVerse. Use case: Definition Change Watcher (AIU-OVE-11). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the refinery throughput analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniVerse. Use case: Definition Change Watcher (AIU-OVE-11). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniVerse. Use case: Definition Change Watcher (AIU-OVE-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniVerse. Use case: Definition Change Watcher (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OVE-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the depot stock dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Check the draft below against commercially sensitive trading data rules, safety data protection and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
