# OmniForge AI prompt library (SCM02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Forecast Model Selector (Recommend)

Owner: Statistical Forecasting Analyst (OMF-R03). Compares forecast models on held-back data and proposes the best one, with its error.

### PR-OMF-001 Explain

```
Role: you assist the Statistical Forecasting Analyst at OmniForge. Use case: Forecast Model Selector (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Statistical Forecasting Analyst at OmniForge. Use case: Forecast Model Selector (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the monsoon season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Statistical Forecasting Analyst at OmniForge. Use case: Forecast Model Selector (AIU-OMF-01). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Statistical Forecasting Analyst at OmniForge. Use case: Forecast Model Selector (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Statistical Forecasting Analyst at OmniForge. Use case: Forecast Model Selector (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

## AIU-OMF-02 Outlier History Flagger (Monitor)

Owner: Demand Data Steward (OMF-R08). Flags spikes and gaps in history with a suggested reason.

### PR-OMF-006 Explain

```
Role: you assist the Demand Data Steward at OmniForge. Use case: Outlier History Flagger (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Demand Data Steward at OmniForge. Use case: Outlier History Flagger (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bulk customer demand forecast for infrastructure projects. Mark anything you are unsure of.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Demand Data Steward at OmniForge. Use case: Outlier History Flagger (AIU-OMF-02). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Demand Data Steward at OmniForge. Use case: Outlier History Flagger (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Demand Data Steward at OmniForge. Use case: Outlier History Flagger (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OMF-03 Demand Sensing Assistant (Recommend)

Owner: AI Demand Signal Reviewer (OMF-A02). Proposes a short-term adjustment from recent orders and shipments, with the signal used.

### PR-OMF-011 Explain

```
Role: you assist the AI Demand Signal Reviewer at OmniForge. Use case: Demand Sensing Assistant (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the AI Demand Signal Reviewer at OmniForge. Use case: Demand Sensing Assistant (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly cement demand forecast by region. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the AI Demand Signal Reviewer at OmniForge. Use case: Demand Sensing Assistant (AIU-OMF-03). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the AI Demand Signal Reviewer at OmniForge. Use case: Demand Sensing Assistant (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the AI Demand Signal Reviewer at OmniForge. Use case: Demand Sensing Assistant (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

## AIU-OMF-04 Promotion Uplift Estimator (Recommend)

Owner: Promotions and Events Planner (OMF-R05). Estimates promotion uplift from similar past promotions, with the references used.

### PR-OMF-016 Explain

```
Role: you assist the Promotions and Events Planner at OmniForge. Use case: Promotion Uplift Estimator (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Promotions and Events Planner at OmniForge. Use case: Promotion Uplift Estimator (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the monsoon season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Promotions and Events Planner at OmniForge. Use case: Promotion Uplift Estimator (AIU-OMF-04). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Promotions and Events Planner at OmniForge. Use case: Promotion Uplift Estimator (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Promotions and Events Planner at OmniForge. Use case: Promotion Uplift Estimator (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

## AIU-OMF-05 New Product Analogue Finder (Recommend)

Owner: New Product Demand Planner (OMF-R06). Suggests like-for-like products for a launch and shows why they match.

### PR-OMF-021 Explain

```
Role: you assist the New Product Demand Planner at OmniForge. Use case: New Product Analogue Finder (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the New Product Demand Planner at OmniForge. Use case: New Product Analogue Finder (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bulk customer demand forecast for infrastructure projects. Mark anything you are unsure of.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the New Product Demand Planner at OmniForge. Use case: New Product Analogue Finder (AIU-OMF-05). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the New Product Demand Planner at OmniForge. Use case: New Product Analogue Finder (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the New Product Demand Planner at OmniForge. Use case: New Product Analogue Finder (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

## AIU-OMF-06 Override Value Tracker (Monitor)

Owner: Demand Controls Analyst (OMF-R09). Measures whether each override made the forecast better or worse over time.

### PR-OMF-026 Explain

```
Role: you assist the Demand Controls Analyst at OmniForge. Use case: Override Value Tracker (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Demand Controls Analyst at OmniForge. Use case: Override Value Tracker (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly cement demand forecast by region. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Demand Controls Analyst at OmniForge. Use case: Override Value Tracker (AIU-OMF-06). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Demand Controls Analyst at OmniForge. Use case: Override Value Tracker (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Demand Controls Analyst at OmniForge. Use case: Override Value Tracker (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

## AIU-OMF-07 Consensus Meeting Pack Drafter (Draft)

Owner: Head of Demand Planning (OMF-R01). Drafts the demand review pack with the biggest changes and open questions.

### PR-OMF-031 Explain

```
Role: you assist the Head of Demand Planning at OmniForge. Use case: Consensus Meeting Pack Drafter (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Head of Demand Planning at OmniForge. Use case: Consensus Meeting Pack Drafter (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the monsoon season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Head of Demand Planning at OmniForge. Use case: Consensus Meeting Pack Drafter (AIU-OMF-07). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Head of Demand Planning at OmniForge. Use case: Consensus Meeting Pack Drafter (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Head of Demand Planning at OmniForge. Use case: Consensus Meeting Pack Drafter (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

## AIU-OMF-08 Accuracy Narrator (Draft)

Owner: AI Demand Insight Steward (OMF-A03). Drafts a monthly reading of accuracy and bias with the products that drive the error.

### PR-OMF-036 Explain

```
Role: you assist the AI Demand Insight Steward at OmniForge. Use case: Accuracy Narrator (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the AI Demand Insight Steward at OmniForge. Use case: Accuracy Narrator (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bulk customer demand forecast for infrastructure projects. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the AI Demand Insight Steward at OmniForge. Use case: Accuracy Narrator (AIU-OMF-08). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the AI Demand Insight Steward at OmniForge. Use case: Accuracy Narrator (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the AI Demand Insight Steward at OmniForge. Use case: Accuracy Narrator (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

## AIU-OMF-09 Customer Forecast Comparator (Recommend)

Owner: Customer Collaboration Manager (OMF-R07). Lines up customer forecasts with ours and flags large gaps.

### PR-OMF-041 Explain

```
Role: you assist the Customer Collaboration Manager at OmniForge. Use case: Customer Forecast Comparator (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Customer Collaboration Manager at OmniForge. Use case: Customer Forecast Comparator (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly cement demand forecast by region. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Customer Collaboration Manager at OmniForge. Use case: Customer Forecast Comparator (AIU-OMF-09). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Customer Collaboration Manager at OmniForge. Use case: Customer Forecast Comparator (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Customer Collaboration Manager at OmniForge. Use case: Customer Forecast Comparator (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

## AIU-OMF-10 Demand Change Explainer (Draft)

Owner: Supply Planning Liaison (OMF-R12). Drafts a plain explanation of why the released demand changed.

### PR-OMF-046 Explain

```
Role: you assist the Supply Planning Liaison at OmniForge. Use case: Demand Change Explainer (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Supply Planning Liaison at OmniForge. Use case: Demand Change Explainer (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the monsoon season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Supply Planning Liaison at OmniForge. Use case: Demand Change Explainer (AIU-OMF-10). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Supply Planning Liaison at OmniForge. Use case: Demand Change Explainer (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Supply Planning Liaison at OmniForge. Use case: Demand Change Explainer (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

## AIU-OMF-11 History Completeness Checker (Monitor)

Owner: Demand Data Steward (OMF-R08). Checks history for missing periods and broken hierarchies before a run.

### PR-OMF-051 Explain

```
Role: you assist the Demand Data Steward at OmniForge. Use case: History Completeness Checker (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Demand Data Steward at OmniForge. Use case: History Completeness Checker (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bulk customer demand forecast for infrastructure projects. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Demand Data Steward at OmniForge. Use case: History Completeness Checker (AIU-OMF-11). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Demand Data Steward at OmniForge. Use case: History Completeness Checker (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Demand Data Steward at OmniForge. Use case: History Completeness Checker (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OMF-12 Forecast Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether models under-forecast small customers or regions more than others.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Forecast Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Forecast Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly cement demand forecast by region. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Forecast Fairness Auditor (AIU-OMF-12). Check the draft below against regional dispatch limits, project-backed forecasts for bulk customers and forecast sign-off by the regional sales heads. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Forecast Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Forecast Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
