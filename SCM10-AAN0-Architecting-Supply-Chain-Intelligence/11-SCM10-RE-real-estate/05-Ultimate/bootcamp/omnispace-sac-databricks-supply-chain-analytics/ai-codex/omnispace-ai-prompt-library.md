# OmniSpace AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OSP-A02). Answers typed questions from governed data, showing the query used.

### PR-OSP-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniSpace. Use case: Natural Language Question Answerer (AIU-OSP-01). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniSpace. Use case: Natural Language Question Answerer (AIU-OSP-01). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the development supply view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniSpace. Use case: Natural Language Question Answerer (AIU-OSP-01). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniSpace. Use case: Natural Language Question Answerer (AIU-OSP-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniSpace. Use case: Natural Language Question Answerer (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OSP-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OSP-A03). Explains KPI changes with the main drivers.

### PR-OSP-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniSpace. Use case: KPI Narrator (AIU-OSP-02). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniSpace. Use case: KPI Narrator (AIU-OSP-02). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the facilities spares analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniSpace. Use case: KPI Narrator (AIU-OSP-02). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniSpace. Use case: KPI Narrator (AIU-OSP-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniSpace. Use case: KPI Narrator (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OSP-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OSP-A01). Predicts orders at risk of late delivery.

### PR-OSP-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Using only the approved inputs below, draft the output for construction materials for new developments for the materials delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OSP-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OSP-R05). Predicts items likely to run out.

### PR-OSP-016 Explain

```
Role: you assist the Data Scientist at OmniSpace. Use case: Stock-Out Risk Predictor (AIU-OSP-04). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Data Scientist at OmniSpace. Use case: Stock-Out Risk Predictor (AIU-OSP-04). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the development supply view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Data Scientist at OmniSpace. Use case: Stock-Out Risk Predictor (AIU-OSP-04). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Data Scientist at OmniSpace. Use case: Stock-Out Risk Predictor (AIU-OSP-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Data Scientist at OmniSpace. Use case: Stock-Out Risk Predictor (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OSP-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OSP-R04). Finds unusual values in loaded data.

### PR-OSP-021 Explain

```
Role: you assist the Data Engineer at OmniSpace. Use case: Anomaly Finder (AIU-OSP-05). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Data Engineer at OmniSpace. Use case: Anomaly Finder (AIU-OSP-05). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the facilities spares analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Data Engineer at OmniSpace. Use case: Anomaly Finder (AIU-OSP-05). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Data Engineer at OmniSpace. Use case: Anomaly Finder (AIU-OSP-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Data Engineer at OmniSpace. Use case: Anomaly Finder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OSP-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OSP-R07). Finds reports using different formulas for the same measure.

### PR-OSP-026 Explain

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: Definition Conflict Finder (AIU-OSP-06). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: Definition Conflict Finder (AIU-OSP-06). Using only the approved inputs below, draft the output for construction materials for new developments for the materials delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: Definition Conflict Finder (AIU-OSP-06). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: Definition Conflict Finder (AIU-OSP-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: Definition Conflict Finder (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OSP-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OSP-R06). Compares saved scenarios and summarises differences.

### PR-OSP-031 Explain

```
Role: you assist the Planning Analyst at OmniSpace. Use case: Scenario Comparer (AIU-OSP-07). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Planning Analyst at OmniSpace. Use case: Scenario Comparer (AIU-OSP-07). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the development supply view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Planning Analyst at OmniSpace. Use case: Scenario Comparer (AIU-OSP-07). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Planning Analyst at OmniSpace. Use case: Scenario Comparer (AIU-OSP-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Planning Analyst at OmniSpace. Use case: Scenario Comparer (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OSP-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OSP-R01). Finds unused dashboards for retirement.

### PR-OSP-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniSpace. Use case: Dashboard Usage Watcher (AIU-OSP-08). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniSpace. Use case: Dashboard Usage Watcher (AIU-OSP-08). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the facilities spares analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniSpace. Use case: Dashboard Usage Watcher (AIU-OSP-08). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniSpace. Use case: Dashboard Usage Watcher (AIU-OSP-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniSpace. Use case: Dashboard Usage Watcher (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OSP-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OSP-R08). Lists users whose access no longer matches their role.

### PR-OSP-041 Explain

```
Role: you assist the Analytics Security Lead at OmniSpace. Use case: Access Review Assistant (AIU-OSP-09). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Analytics Security Lead at OmniSpace. Use case: Access Review Assistant (AIU-OSP-09). Using only the approved inputs below, draft the output for construction materials for new developments for the materials delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Analytics Security Lead at OmniSpace. Use case: Access Review Assistant (AIU-OSP-09). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniSpace. Use case: Access Review Assistant (AIU-OSP-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniSpace. Use case: Access Review Assistant (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OSP-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OSP-R11). Explains likely causes of failed loads.

### PR-OSP-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniSpace. Use case: Pipeline Failure Explainer (AIU-OSP-10). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniSpace. Use case: Pipeline Failure Explainer (AIU-OSP-10). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the development supply view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniSpace. Use case: Pipeline Failure Explainer (AIU-OSP-10). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniSpace. Use case: Pipeline Failure Explainer (AIU-OSP-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniSpace. Use case: Pipeline Failure Explainer (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OSP-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OSP-R09). Flags definition changes without approval.

### PR-OSP-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniSpace. Use case: Definition Change Watcher (AIU-OSP-11). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniSpace. Use case: Definition Change Watcher (AIU-OSP-11). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the facilities spares analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniSpace. Use case: Definition Change Watcher (AIU-OSP-11). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniSpace. Use case: Definition Change Watcher (AIU-OSP-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniSpace. Use case: Definition Change Watcher (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OSP-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction materials for new developments for the materials delivery dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Check the draft below against tenant confidentiality, contractor data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
