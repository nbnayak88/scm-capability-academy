# OmniSpace AI prompt library (SCM02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Forecast Model Selector (Recommend)

Owner: Statistical Forecasting Analyst (OSP-R03). Compares forecast models on held-back data and proposes the best one, with its error.

### PR-OSP-001 Explain

```
Role: you assist the Statistical Forecasting Analyst at OmniSpace. Use case: Forecast Model Selector (AIU-OSP-01). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Statistical Forecasting Analyst at OmniSpace. Use case: Forecast Model Selector (AIU-OSP-01). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Statistical Forecasting Analyst at OmniSpace. Use case: Forecast Model Selector (AIU-OSP-01). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Statistical Forecasting Analyst at OmniSpace. Use case: Forecast Model Selector (AIU-OSP-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Statistical Forecasting Analyst at OmniSpace. Use case: Forecast Model Selector (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

## AIU-OSP-02 Outlier History Flagger (Monitor)

Owner: Demand Data Steward (OSP-R08). Flags spikes and gaps in history with a suggested reason.

### PR-OSP-006 Explain

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: Outlier History Flagger (AIU-OSP-02). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: Outlier History Flagger (AIU-OSP-02). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out demand forecast for tenant handovers. Mark anything you are unsure of.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: Outlier History Flagger (AIU-OSP-02). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: Outlier History Flagger (AIU-OSP-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: Outlier History Flagger (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OSP-03 Demand Sensing Assistant (Recommend)

Owner: AI Demand Signal Reviewer (OSP-A02). Proposes a short-term adjustment from recent orders and shipments, with the signal used.

### PR-OSP-011 Explain

```
Role: you assist the AI Demand Signal Reviewer at OmniSpace. Use case: Demand Sensing Assistant (AIU-OSP-03). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the AI Demand Signal Reviewer at OmniSpace. Use case: Demand Sensing Assistant (AIU-OSP-03). Using only the approved inputs below, draft the output for construction materials for new developments for the materials demand forecast for the development pipeline. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the AI Demand Signal Reviewer at OmniSpace. Use case: Demand Sensing Assistant (AIU-OSP-03). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the AI Demand Signal Reviewer at OmniSpace. Use case: Demand Sensing Assistant (AIU-OSP-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the AI Demand Signal Reviewer at OmniSpace. Use case: Demand Sensing Assistant (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

## AIU-OSP-04 Promotion Uplift Estimator (Recommend)

Owner: Promotions and Events Planner (OSP-R05). Estimates promotion uplift from similar past promotions, with the references used.

### PR-OSP-016 Explain

```
Role: you assist the Promotions and Events Planner at OmniSpace. Use case: Promotion Uplift Estimator (AIU-OSP-04). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Promotions and Events Planner at OmniSpace. Use case: Promotion Uplift Estimator (AIU-OSP-04). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Promotions and Events Planner at OmniSpace. Use case: Promotion Uplift Estimator (AIU-OSP-04). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Promotions and Events Planner at OmniSpace. Use case: Promotion Uplift Estimator (AIU-OSP-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Promotions and Events Planner at OmniSpace. Use case: Promotion Uplift Estimator (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

## AIU-OSP-05 New Product Analogue Finder (Recommend)

Owner: New Product Demand Planner (OSP-R06). Suggests like-for-like products for a launch and shows why they match.

### PR-OSP-021 Explain

```
Role: you assist the New Product Demand Planner at OmniSpace. Use case: New Product Analogue Finder (AIU-OSP-05). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the New Product Demand Planner at OmniSpace. Use case: New Product Analogue Finder (AIU-OSP-05). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out demand forecast for tenant handovers. Mark anything you are unsure of.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the New Product Demand Planner at OmniSpace. Use case: New Product Analogue Finder (AIU-OSP-05). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the New Product Demand Planner at OmniSpace. Use case: New Product Analogue Finder (AIU-OSP-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the New Product Demand Planner at OmniSpace. Use case: New Product Analogue Finder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

## AIU-OSP-06 Override Value Tracker (Monitor)

Owner: Demand Controls Analyst (OSP-R09). Measures whether each override made the forecast better or worse over time.

### PR-OSP-026 Explain

```
Role: you assist the Demand Controls Analyst at OmniSpace. Use case: Override Value Tracker (AIU-OSP-06). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Demand Controls Analyst at OmniSpace. Use case: Override Value Tracker (AIU-OSP-06). Using only the approved inputs below, draft the output for construction materials for new developments for the materials demand forecast for the development pipeline. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Demand Controls Analyst at OmniSpace. Use case: Override Value Tracker (AIU-OSP-06). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Demand Controls Analyst at OmniSpace. Use case: Override Value Tracker (AIU-OSP-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Demand Controls Analyst at OmniSpace. Use case: Override Value Tracker (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

## AIU-OSP-07 Consensus Meeting Pack Drafter (Draft)

Owner: Head of Demand Planning (OSP-R01). Drafts the demand review pack with the biggest changes and open questions.

### PR-OSP-031 Explain

```
Role: you assist the Head of Demand Planning at OmniSpace. Use case: Consensus Meeting Pack Drafter (AIU-OSP-07). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Head of Demand Planning at OmniSpace. Use case: Consensus Meeting Pack Drafter (AIU-OSP-07). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Head of Demand Planning at OmniSpace. Use case: Consensus Meeting Pack Drafter (AIU-OSP-07). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Head of Demand Planning at OmniSpace. Use case: Consensus Meeting Pack Drafter (AIU-OSP-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Head of Demand Planning at OmniSpace. Use case: Consensus Meeting Pack Drafter (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

## AIU-OSP-08 Accuracy Narrator (Draft)

Owner: AI Demand Insight Steward (OSP-A03). Drafts a monthly reading of accuracy and bias with the products that drive the error.

### PR-OSP-036 Explain

```
Role: you assist the AI Demand Insight Steward at OmniSpace. Use case: Accuracy Narrator (AIU-OSP-08). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the AI Demand Insight Steward at OmniSpace. Use case: Accuracy Narrator (AIU-OSP-08). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out demand forecast for tenant handovers. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the AI Demand Insight Steward at OmniSpace. Use case: Accuracy Narrator (AIU-OSP-08). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the AI Demand Insight Steward at OmniSpace. Use case: Accuracy Narrator (AIU-OSP-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the AI Demand Insight Steward at OmniSpace. Use case: Accuracy Narrator (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

## AIU-OSP-09 Customer Forecast Comparator (Recommend)

Owner: Customer Collaboration Manager (OSP-R07). Lines up customer forecasts with ours and flags large gaps.

### PR-OSP-041 Explain

```
Role: you assist the Customer Collaboration Manager at OmniSpace. Use case: Customer Forecast Comparator (AIU-OSP-09). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Customer Collaboration Manager at OmniSpace. Use case: Customer Forecast Comparator (AIU-OSP-09). Using only the approved inputs below, draft the output for construction materials for new developments for the materials demand forecast for the development pipeline. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Customer Collaboration Manager at OmniSpace. Use case: Customer Forecast Comparator (AIU-OSP-09). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Customer Collaboration Manager at OmniSpace. Use case: Customer Forecast Comparator (AIU-OSP-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Customer Collaboration Manager at OmniSpace. Use case: Customer Forecast Comparator (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

## AIU-OSP-10 Demand Change Explainer (Draft)

Owner: Supply Planning Liaison (OSP-R12). Drafts a plain explanation of why the released demand changed.

### PR-OSP-046 Explain

```
Role: you assist the Supply Planning Liaison at OmniSpace. Use case: Demand Change Explainer (AIU-OSP-10). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Supply Planning Liaison at OmniSpace. Use case: Demand Change Explainer (AIU-OSP-10). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Supply Planning Liaison at OmniSpace. Use case: Demand Change Explainer (AIU-OSP-10). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Supply Planning Liaison at OmniSpace. Use case: Demand Change Explainer (AIU-OSP-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Supply Planning Liaison at OmniSpace. Use case: Demand Change Explainer (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

## AIU-OSP-11 History Completeness Checker (Monitor)

Owner: Demand Data Steward (OSP-R08). Checks history for missing periods and broken hierarchies before a run.

### PR-OSP-051 Explain

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: History Completeness Checker (AIU-OSP-11). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: History Completeness Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out demand forecast for tenant handovers. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: History Completeness Checker (AIU-OSP-11). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: History Completeness Checker (AIU-OSP-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Demand Data Steward at OmniSpace. Use case: History Completeness Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OSP-12 Forecast Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether models under-forecast small customers or regions more than others.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Forecast Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Forecast Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction materials for new developments for the materials demand forecast for the development pipeline. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Forecast Fairness Auditor (AIU-OSP-12). Check the draft below against programme-backed forecasts, tenant handover dates and forecast sign-off by the development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Forecast Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Forecast Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
