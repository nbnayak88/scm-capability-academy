# OmniConnect AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OCN-A02). Answers typed questions from governed data, showing the query used.

### PR-OCN-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniConnect. Use case: Natural Language Question Answerer (AIU-OCN-01). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniConnect. Use case: Natural Language Question Answerer (AIU-OCN-01). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the store stock view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniConnect. Use case: Natural Language Question Answerer (AIU-OCN-01). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniConnect. Use case: Natural Language Question Answerer (AIU-OCN-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniConnect. Use case: Natural Language Question Answerer (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OCN-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OCN-A03). Explains KPI changes with the main drivers.

### PR-OCN-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniConnect. Use case: KPI Narrator (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniConnect. Use case: KPI Narrator (AIU-OCN-02). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network rollout analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniConnect. Use case: KPI Narrator (AIU-OCN-02). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniConnect. Use case: KPI Narrator (AIU-OCN-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniConnect. Use case: KPI Narrator (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OCN-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OCN-A01). Predicts orders at risk of late delivery.

### PR-OCN-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniConnect. Use case: Late Delivery Predictor (AIU-OCN-03). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniConnect. Use case: Late Delivery Predictor (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniConnect. Use case: Late Delivery Predictor (AIU-OCN-03). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniConnect. Use case: Late Delivery Predictor (AIU-OCN-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniConnect. Use case: Late Delivery Predictor (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OCN-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OCN-R05). Predicts items likely to run out.

### PR-OCN-016 Explain

```
Role: you assist the Data Scientist at OmniConnect. Use case: Stock-Out Risk Predictor (AIU-OCN-04). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Data Scientist at OmniConnect. Use case: Stock-Out Risk Predictor (AIU-OCN-04). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the store stock view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Data Scientist at OmniConnect. Use case: Stock-Out Risk Predictor (AIU-OCN-04). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Data Scientist at OmniConnect. Use case: Stock-Out Risk Predictor (AIU-OCN-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Data Scientist at OmniConnect. Use case: Stock-Out Risk Predictor (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OCN-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OCN-R04). Finds unusual values in loaded data.

### PR-OCN-021 Explain

```
Role: you assist the Data Engineer at OmniConnect. Use case: Anomaly Finder (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Data Engineer at OmniConnect. Use case: Anomaly Finder (AIU-OCN-05). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network rollout analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Data Engineer at OmniConnect. Use case: Anomaly Finder (AIU-OCN-05). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Data Engineer at OmniConnect. Use case: Anomaly Finder (AIU-OCN-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Data Engineer at OmniConnect. Use case: Anomaly Finder (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OCN-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OCN-R07). Finds reports using different formulas for the same measure.

### PR-OCN-026 Explain

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: Definition Conflict Finder (AIU-OCN-06). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: Definition Conflict Finder (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: Definition Conflict Finder (AIU-OCN-06). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: Definition Conflict Finder (AIU-OCN-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: Definition Conflict Finder (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OCN-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OCN-R06). Compares saved scenarios and summarises differences.

### PR-OCN-031 Explain

```
Role: you assist the Planning Analyst at OmniConnect. Use case: Scenario Comparer (AIU-OCN-07). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Planning Analyst at OmniConnect. Use case: Scenario Comparer (AIU-OCN-07). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the store stock view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Planning Analyst at OmniConnect. Use case: Scenario Comparer (AIU-OCN-07). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Planning Analyst at OmniConnect. Use case: Scenario Comparer (AIU-OCN-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Planning Analyst at OmniConnect. Use case: Scenario Comparer (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OCN-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OCN-R01). Finds unused dashboards for retirement.

### PR-OCN-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniConnect. Use case: Dashboard Usage Watcher (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniConnect. Use case: Dashboard Usage Watcher (AIU-OCN-08). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network rollout analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniConnect. Use case: Dashboard Usage Watcher (AIU-OCN-08). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniConnect. Use case: Dashboard Usage Watcher (AIU-OCN-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniConnect. Use case: Dashboard Usage Watcher (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OCN-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OCN-R08). Lists users whose access no longer matches their role.

### PR-OCN-041 Explain

```
Role: you assist the Analytics Security Lead at OmniConnect. Use case: Access Review Assistant (AIU-OCN-09). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Analytics Security Lead at OmniConnect. Use case: Access Review Assistant (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Analytics Security Lead at OmniConnect. Use case: Access Review Assistant (AIU-OCN-09). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniConnect. Use case: Access Review Assistant (AIU-OCN-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniConnect. Use case: Access Review Assistant (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OCN-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OCN-R11). Explains likely causes of failed loads.

### PR-OCN-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniConnect. Use case: Pipeline Failure Explainer (AIU-OCN-10). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniConnect. Use case: Pipeline Failure Explainer (AIU-OCN-10). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the store stock view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniConnect. Use case: Pipeline Failure Explainer (AIU-OCN-10). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniConnect. Use case: Pipeline Failure Explainer (AIU-OCN-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniConnect. Use case: Pipeline Failure Explainer (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OCN-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OCN-R09). Flags definition changes without approval.

### PR-OCN-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniConnect. Use case: Definition Change Watcher (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniConnect. Use case: Definition Change Watcher (AIU-OCN-11). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network rollout analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniConnect. Use case: Definition Change Watcher (AIU-OCN-11). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniConnect. Use case: Definition Change Watcher (AIU-OCN-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniConnect. Use case: Definition Change Watcher (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OCN-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Check the draft below against subscriber data protection, launch confidentiality and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
