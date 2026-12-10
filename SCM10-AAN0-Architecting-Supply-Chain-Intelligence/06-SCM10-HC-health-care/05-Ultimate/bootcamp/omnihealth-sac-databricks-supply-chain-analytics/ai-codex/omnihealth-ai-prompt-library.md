# OmniHealth AI prompt library (SCM10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Natural Language Question Answerer (Recommend)

Owner: AI Natural Language Query Reviewer (OHS-A02). Answers typed questions from governed data, showing the query used.

### PR-OHS-001 Explain

```
Role: you assist the AI Natural Language Query Reviewer at OmniHealth. Use case: Natural Language Question Answerer (AIU-OHS-01). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the AI Natural Language Query Reviewer at OmniHealth. Use case: Natural Language Question Answerer (AIU-OHS-01). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the expiry and waste view. Mark anything you are unsure of.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the AI Natural Language Query Reviewer at OmniHealth. Use case: Natural Language Question Answerer (AIU-OHS-01). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the AI Natural Language Query Reviewer at OmniHealth. Use case: Natural Language Question Answerer (AIU-OHS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the AI Natural Language Query Reviewer at OmniHealth. Use case: Natural Language Question Answerer (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. The user checks the source.

Human check: AI Natural Language Query Reviewer reviews the output before any use.

## AIU-OHS-02 KPI Narrator (Draft)

Owner: AI Analytics Insight Steward (OHS-A03). Explains KPI changes with the main drivers.

### PR-OHS-006 Explain

```
Role: you assist the AI Analytics Insight Steward at OmniHealth. Use case: KPI Narrator (AIU-OHS-02). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Analytics Insight Steward at OmniHealth. Use case: KPI Narrator (AIU-OHS-02). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit analytics. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Analytics Insight Steward at OmniHealth. Use case: KPI Narrator (AIU-OHS-02). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Analytics Insight Steward at OmniHealth. Use case: KPI Narrator (AIU-OHS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Analytics Insight Steward at OmniHealth. Use case: KPI Narrator (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses governed data only.

Human check: AI Analytics Insight Steward reviews the output before any use.

## AIU-OHS-03 Late Delivery Predictor (Monitor)

Owner: AI Prediction Model Owner (OHS-A01). Predicts orders at risk of late delivery.

### PR-OHS-011 Explain

```
Role: you assist the AI Prediction Model Owner at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the AI Prediction Model Owner at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the medicine availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the AI Prediction Model Owner at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the AI Prediction Model Owner at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the AI Prediction Model Owner at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. Planners decide.

Human check: AI Prediction Model Owner reviews the output before any use.

## AIU-OHS-04 Stock-Out Risk Predictor (Monitor)

Owner: Data Scientist (OHS-R05). Predicts items likely to run out.

### PR-OHS-016 Explain

```
Role: you assist the Data Scientist at OmniHealth. Use case: Stock-Out Risk Predictor (AIU-OHS-04). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Data Scientist at OmniHealth. Use case: Stock-Out Risk Predictor (AIU-OHS-04). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the expiry and waste view. Mark anything you are unsure of.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Data Scientist at OmniHealth. Use case: Stock-Out Risk Predictor (AIU-OHS-04). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Data Scientist at OmniHealth. Use case: Stock-Out Risk Predictor (AIU-OHS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Data Scientist at OmniHealth. Use case: Stock-Out Risk Predictor (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. Planners decide.

Human check: Data Scientist reviews the output before any use.

## AIU-OHS-05 Anomaly Finder (Monitor)

Owner: Data Engineer (OHS-R04). Finds unusual values in loaded data.

### PR-OHS-021 Explain

```
Role: you assist the Data Engineer at OmniHealth. Use case: Anomaly Finder (AIU-OHS-05). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Data Engineer at OmniHealth. Use case: Anomaly Finder (AIU-OHS-05). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit analytics. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Data Engineer at OmniHealth. Use case: Anomaly Finder (AIU-OHS-05). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Data Engineer at OmniHealth. Use case: Anomaly Finder (AIU-OHS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Data Engineer at OmniHealth. Use case: Anomaly Finder (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Data Engineer reviews the output before any use.

## AIU-OHS-06 Definition Conflict Finder (Monitor)

Owner: Data Governance Lead (OHS-R07). Finds reports using different formulas for the same measure.

### PR-OHS-026 Explain

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: Definition Conflict Finder (AIU-OHS-06). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: Definition Conflict Finder (AIU-OHS-06). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the medicine availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: Definition Conflict Finder (AIU-OHS-06). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: Definition Conflict Finder (AIU-OHS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: Definition Conflict Finder (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a report. Reports only.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OHS-07 Scenario Comparer (Draft)

Owner: Planning Analyst (OHS-R06). Compares saved scenarios and summarises differences.

### PR-OHS-031 Explain

```
Role: you assist the Planning Analyst at OmniHealth. Use case: Scenario Comparer (AIU-OHS-07). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Planning Analyst at OmniHealth. Use case: Scenario Comparer (AIU-OHS-07). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the expiry and waste view. Mark anything you are unsure of.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Planning Analyst at OmniHealth. Use case: Scenario Comparer (AIU-OHS-07). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Planning Analyst at OmniHealth. Use case: Scenario Comparer (AIU-OHS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Planning Analyst at OmniHealth. Use case: Scenario Comparer (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a plan. The analyst checks.

Human check: Planning Analyst reviews the output before any use.

## AIU-OHS-08 Dashboard Usage Watcher (Monitor)

Owner: Head of Supply Chain Analytics (OHS-R01). Finds unused dashboards for retirement.

### PR-OHS-036 Explain

```
Role: you assist the Head of Supply Chain Analytics at OmniHealth. Use case: Dashboard Usage Watcher (AIU-OHS-08). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Head of Supply Chain Analytics at OmniHealth. Use case: Dashboard Usage Watcher (AIU-OHS-08). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit analytics. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Head of Supply Chain Analytics at OmniHealth. Use case: Dashboard Usage Watcher (AIU-OHS-08). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Head of Supply Chain Analytics at OmniHealth. Use case: Dashboard Usage Watcher (AIU-OHS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Head of Supply Chain Analytics at OmniHealth. Use case: Dashboard Usage Watcher (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. Reports only.

Human check: Head of Supply Chain Analytics reviews the output before any use.

## AIU-OHS-09 Access Review Assistant (Recommend)

Owner: Analytics Security Lead (OHS-R08). Lists users whose access no longer matches their role.

### PR-OHS-041 Explain

```
Role: you assist the Analytics Security Lead at OmniHealth. Use case: Access Review Assistant (AIU-OHS-09). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Analytics Security Lead at OmniHealth. Use case: Access Review Assistant (AIU-OHS-09). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the medicine availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Analytics Security Lead at OmniHealth. Use case: Access Review Assistant (AIU-OHS-09). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Analytics Security Lead at OmniHealth. Use case: Access Review Assistant (AIU-OHS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Analytics Security Lead at OmniHealth. Use case: Access Review Assistant (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The lead decides.

Human check: Analytics Security Lead reviews the output before any use.

## AIU-OHS-10 Pipeline Failure Explainer (Draft)

Owner: Data Platform Integration Lead (OHS-R11). Explains likely causes of failed loads.

### PR-OHS-046 Explain

```
Role: you assist the Data Platform Integration Lead at OmniHealth. Use case: Pipeline Failure Explainer (AIU-OHS-10). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Data Platform Integration Lead at OmniHealth. Use case: Pipeline Failure Explainer (AIU-OHS-10). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the expiry and waste view. Mark anything you are unsure of.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Data Platform Integration Lead at OmniHealth. Use case: Pipeline Failure Explainer (AIU-OHS-10). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Data Platform Integration Lead at OmniHealth. Use case: Pipeline Failure Explainer (AIU-OHS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Data Platform Integration Lead at OmniHealth. Use case: Pipeline Failure Explainer (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a pipeline. The engineer fixes.

Human check: Data Platform Integration Lead reviews the output before any use.

## AIU-OHS-11 Definition Change Watcher (Monitor)

Owner: Analytics Controls Analyst (OHS-R09). Flags definition changes without approval.

### PR-OHS-051 Explain

```
Role: you assist the Analytics Controls Analyst at OmniHealth. Use case: Definition Change Watcher (AIU-OHS-11). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Analytics Controls Analyst at OmniHealth. Use case: Definition Change Watcher (AIU-OHS-11). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit analytics. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Analytics Controls Analyst at OmniHealth. Use case: Definition Change Watcher (AIU-OHS-11). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Analytics Controls Analyst at OmniHealth. Use case: Definition Change Watcher (AIU-OHS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Analytics Controls Analyst at OmniHealth. Use case: Definition Change Watcher (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Analytics Controls Analyst reviews the output before any use.

## AIU-OHS-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether predictions are less accurate for some regions or customers.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the medicine availability dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Check the draft below against patient data protection, clinical data rules and access by role. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
