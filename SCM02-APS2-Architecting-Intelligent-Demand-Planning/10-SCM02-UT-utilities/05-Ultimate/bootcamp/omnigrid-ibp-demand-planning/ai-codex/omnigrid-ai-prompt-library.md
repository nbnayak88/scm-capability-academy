# OmniGrid AI prompt library (SCM02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Forecast Model Selector (Recommend)

Owner: Statistical Forecasting Analyst (OGU-R03). Compares forecast models on held-back data and proposes the best one, with its error.

### PR-OGU-001 Explain

```
Role: you assist the Statistical Forecasting Analyst at OmniGrid. Use case: Forecast Model Selector (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Statistical Forecasting Analyst at OmniGrid. Use case: Forecast Model Selector (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season demand outlook for spares. Mark anything you are unsure of.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Statistical Forecasting Analyst at OmniGrid. Use case: Forecast Model Selector (AIU-OGU-01). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Statistical Forecasting Analyst at OmniGrid. Use case: Forecast Model Selector (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Statistical Forecasting Analyst at OmniGrid. Use case: Forecast Model Selector (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

## AIU-OGU-02 Outlier History Flagger (Monitor)

Owner: Demand Data Steward (OGU-R08). Flags spikes and gaps in history with a suggested reason.

### PR-OGU-006 Explain

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: Outlier History Flagger (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: Outlier History Flagger (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter demand forecast for the rollout. Mark anything you are unsure of.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: Outlier History Flagger (AIU-OGU-02). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: Outlier History Flagger (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: Outlier History Flagger (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OGU-03 Demand Sensing Assistant (Recommend)

Owner: AI Demand Signal Reviewer (OGU-A02). Proposes a short-term adjustment from recent orders and shipments, with the signal used.

### PR-OGU-011 Explain

```
Role: you assist the AI Demand Signal Reviewer at OmniGrid. Use case: Demand Sensing Assistant (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the AI Demand Signal Reviewer at OmniGrid. Use case: Demand Sensing Assistant (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials demand forecast for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the AI Demand Signal Reviewer at OmniGrid. Use case: Demand Sensing Assistant (AIU-OGU-03). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the AI Demand Signal Reviewer at OmniGrid. Use case: Demand Sensing Assistant (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the AI Demand Signal Reviewer at OmniGrid. Use case: Demand Sensing Assistant (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

## AIU-OGU-04 Promotion Uplift Estimator (Recommend)

Owner: Promotions and Events Planner (OGU-R05). Estimates promotion uplift from similar past promotions, with the references used.

### PR-OGU-016 Explain

```
Role: you assist the Promotions and Events Planner at OmniGrid. Use case: Promotion Uplift Estimator (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Promotions and Events Planner at OmniGrid. Use case: Promotion Uplift Estimator (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season demand outlook for spares. Mark anything you are unsure of.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Promotions and Events Planner at OmniGrid. Use case: Promotion Uplift Estimator (AIU-OGU-04). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Promotions and Events Planner at OmniGrid. Use case: Promotion Uplift Estimator (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Promotions and Events Planner at OmniGrid. Use case: Promotion Uplift Estimator (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

## AIU-OGU-05 New Product Analogue Finder (Recommend)

Owner: New Product Demand Planner (OGU-R06). Suggests like-for-like products for a launch and shows why they match.

### PR-OGU-021 Explain

```
Role: you assist the New Product Demand Planner at OmniGrid. Use case: New Product Analogue Finder (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the New Product Demand Planner at OmniGrid. Use case: New Product Analogue Finder (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter demand forecast for the rollout. Mark anything you are unsure of.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the New Product Demand Planner at OmniGrid. Use case: New Product Analogue Finder (AIU-OGU-05). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the New Product Demand Planner at OmniGrid. Use case: New Product Analogue Finder (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the New Product Demand Planner at OmniGrid. Use case: New Product Analogue Finder (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

## AIU-OGU-06 Override Value Tracker (Monitor)

Owner: Demand Controls Analyst (OGU-R09). Measures whether each override made the forecast better or worse over time.

### PR-OGU-026 Explain

```
Role: you assist the Demand Controls Analyst at OmniGrid. Use case: Override Value Tracker (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Demand Controls Analyst at OmniGrid. Use case: Override Value Tracker (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials demand forecast for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Demand Controls Analyst at OmniGrid. Use case: Override Value Tracker (AIU-OGU-06). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Demand Controls Analyst at OmniGrid. Use case: Override Value Tracker (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Demand Controls Analyst at OmniGrid. Use case: Override Value Tracker (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

## AIU-OGU-07 Consensus Meeting Pack Drafter (Draft)

Owner: Head of Demand Planning (OGU-R01). Drafts the demand review pack with the biggest changes and open questions.

### PR-OGU-031 Explain

```
Role: you assist the Head of Demand Planning at OmniGrid. Use case: Consensus Meeting Pack Drafter (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Head of Demand Planning at OmniGrid. Use case: Consensus Meeting Pack Drafter (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season demand outlook for spares. Mark anything you are unsure of.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Head of Demand Planning at OmniGrid. Use case: Consensus Meeting Pack Drafter (AIU-OGU-07). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Head of Demand Planning at OmniGrid. Use case: Consensus Meeting Pack Drafter (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Head of Demand Planning at OmniGrid. Use case: Consensus Meeting Pack Drafter (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

## AIU-OGU-08 Accuracy Narrator (Draft)

Owner: AI Demand Insight Steward (OGU-A03). Drafts a monthly reading of accuracy and bias with the products that drive the error.

### PR-OGU-036 Explain

```
Role: you assist the AI Demand Insight Steward at OmniGrid. Use case: Accuracy Narrator (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the AI Demand Insight Steward at OmniGrid. Use case: Accuracy Narrator (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter demand forecast for the rollout. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the AI Demand Insight Steward at OmniGrid. Use case: Accuracy Narrator (AIU-OGU-08). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the AI Demand Insight Steward at OmniGrid. Use case: Accuracy Narrator (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the AI Demand Insight Steward at OmniGrid. Use case: Accuracy Narrator (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

## AIU-OGU-09 Customer Forecast Comparator (Recommend)

Owner: Customer Collaboration Manager (OGU-R07). Lines up customer forecasts with ours and flags large gaps.

### PR-OGU-041 Explain

```
Role: you assist the Customer Collaboration Manager at OmniGrid. Use case: Customer Forecast Comparator (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Customer Collaboration Manager at OmniGrid. Use case: Customer Forecast Comparator (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials demand forecast for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Customer Collaboration Manager at OmniGrid. Use case: Customer Forecast Comparator (AIU-OGU-09). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Customer Collaboration Manager at OmniGrid. Use case: Customer Forecast Comparator (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Customer Collaboration Manager at OmniGrid. Use case: Customer Forecast Comparator (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

## AIU-OGU-10 Demand Change Explainer (Draft)

Owner: Supply Planning Liaison (OGU-R12). Drafts a plain explanation of why the released demand changed.

### PR-OGU-046 Explain

```
Role: you assist the Supply Planning Liaison at OmniGrid. Use case: Demand Change Explainer (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Supply Planning Liaison at OmniGrid. Use case: Demand Change Explainer (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season demand outlook for spares. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Supply Planning Liaison at OmniGrid. Use case: Demand Change Explainer (AIU-OGU-10). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Supply Planning Liaison at OmniGrid. Use case: Demand Change Explainer (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Supply Planning Liaison at OmniGrid. Use case: Demand Change Explainer (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

## AIU-OGU-11 History Completeness Checker (Monitor)

Owner: Demand Data Steward (OGU-R08). Checks history for missing periods and broken hierarchies before a run.

### PR-OGU-051 Explain

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: History Completeness Checker (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: History Completeness Checker (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter demand forecast for the rollout. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: History Completeness Checker (AIU-OGU-11). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: History Completeness Checker (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Demand Data Steward at OmniGrid. Use case: History Completeness Checker (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OGU-12 Forecast Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether models under-forecast small customers or regions more than others.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Forecast Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Forecast Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials demand forecast for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Forecast Fairness Auditor (AIU-OGU-12). Check the draft below against capital-plan-backed forecasts, storm-season demand floors and forecast sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Forecast Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Forecast Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
