# OmniDaily AI prompt library (SCM02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Forecast Model Selector (Recommend)

Owner: Statistical Forecasting Analyst (ODG-R03). Compares forecast models on held-back data and proposes the best one, with its error.

### PR-ODG-001 Explain

```
Role: you assist the Statistical Forecasting Analyst at OmniDaily. Use case: Forecast Model Selector (AIU-ODG-01). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Statistical Forecasting Analyst at OmniDaily. Use case: Forecast Model Selector (AIU-ODG-01). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the festive season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Statistical Forecasting Analyst at OmniDaily. Use case: Forecast Model Selector (AIU-ODG-01). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Statistical Forecasting Analyst at OmniDaily. Use case: Forecast Model Selector (AIU-ODG-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Statistical Forecasting Analyst at OmniDaily. Use case: Forecast Model Selector (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

## AIU-ODG-02 Outlier History Flagger (Monitor)

Owner: Demand Data Steward (ODG-R08). Flags spikes and gaps in history with a suggested reason.

### PR-ODG-006 Explain

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: Outlier History Flagger (AIU-ODG-02). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: Outlier History Flagger (AIU-ODG-02). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the promotion demand forecast with retailers. Mark anything you are unsure of.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: Outlier History Flagger (AIU-ODG-02). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: Outlier History Flagger (AIU-ODG-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: Outlier History Flagger (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

## AIU-ODG-03 Demand Sensing Assistant (Recommend)

Owner: AI Demand Signal Reviewer (ODG-A02). Proposes a short-term adjustment from recent orders and shipments, with the signal used.

### PR-ODG-011 Explain

```
Role: you assist the AI Demand Signal Reviewer at OmniDaily. Use case: Demand Sensing Assistant (AIU-ODG-03). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the AI Demand Signal Reviewer at OmniDaily. Use case: Demand Sensing Assistant (AIU-ODG-03). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly demand forecast for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the AI Demand Signal Reviewer at OmniDaily. Use case: Demand Sensing Assistant (AIU-ODG-03). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the AI Demand Signal Reviewer at OmniDaily. Use case: Demand Sensing Assistant (AIU-ODG-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the AI Demand Signal Reviewer at OmniDaily. Use case: Demand Sensing Assistant (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

## AIU-ODG-04 Promotion Uplift Estimator (Recommend)

Owner: Promotions and Events Planner (ODG-R05). Estimates promotion uplift from similar past promotions, with the references used.

### PR-ODG-016 Explain

```
Role: you assist the Promotions and Events Planner at OmniDaily. Use case: Promotion Uplift Estimator (AIU-ODG-04). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Promotions and Events Planner at OmniDaily. Use case: Promotion Uplift Estimator (AIU-ODG-04). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the festive season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Promotions and Events Planner at OmniDaily. Use case: Promotion Uplift Estimator (AIU-ODG-04). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Promotions and Events Planner at OmniDaily. Use case: Promotion Uplift Estimator (AIU-ODG-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Promotions and Events Planner at OmniDaily. Use case: Promotion Uplift Estimator (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

## AIU-ODG-05 New Product Analogue Finder (Recommend)

Owner: New Product Demand Planner (ODG-R06). Suggests like-for-like products for a launch and shows why they match.

### PR-ODG-021 Explain

```
Role: you assist the New Product Demand Planner at OmniDaily. Use case: New Product Analogue Finder (AIU-ODG-05). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the New Product Demand Planner at OmniDaily. Use case: New Product Analogue Finder (AIU-ODG-05). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the promotion demand forecast with retailers. Mark anything you are unsure of.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the New Product Demand Planner at OmniDaily. Use case: New Product Analogue Finder (AIU-ODG-05). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the New Product Demand Planner at OmniDaily. Use case: New Product Analogue Finder (AIU-ODG-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the New Product Demand Planner at OmniDaily. Use case: New Product Analogue Finder (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

## AIU-ODG-06 Override Value Tracker (Monitor)

Owner: Demand Controls Analyst (ODG-R09). Measures whether each override made the forecast better or worse over time.

### PR-ODG-026 Explain

```
Role: you assist the Demand Controls Analyst at OmniDaily. Use case: Override Value Tracker (AIU-ODG-06). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Demand Controls Analyst at OmniDaily. Use case: Override Value Tracker (AIU-ODG-06). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly demand forecast for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Demand Controls Analyst at OmniDaily. Use case: Override Value Tracker (AIU-ODG-06). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Demand Controls Analyst at OmniDaily. Use case: Override Value Tracker (AIU-ODG-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Demand Controls Analyst at OmniDaily. Use case: Override Value Tracker (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

## AIU-ODG-07 Consensus Meeting Pack Drafter (Draft)

Owner: Head of Demand Planning (ODG-R01). Drafts the demand review pack with the biggest changes and open questions.

### PR-ODG-031 Explain

```
Role: you assist the Head of Demand Planning at OmniDaily. Use case: Consensus Meeting Pack Drafter (AIU-ODG-07). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Head of Demand Planning at OmniDaily. Use case: Consensus Meeting Pack Drafter (AIU-ODG-07). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the festive season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Head of Demand Planning at OmniDaily. Use case: Consensus Meeting Pack Drafter (AIU-ODG-07). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Head of Demand Planning at OmniDaily. Use case: Consensus Meeting Pack Drafter (AIU-ODG-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Head of Demand Planning at OmniDaily. Use case: Consensus Meeting Pack Drafter (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

## AIU-ODG-08 Accuracy Narrator (Draft)

Owner: AI Demand Insight Steward (ODG-A03). Drafts a monthly reading of accuracy and bias with the products that drive the error.

### PR-ODG-036 Explain

```
Role: you assist the AI Demand Insight Steward at OmniDaily. Use case: Accuracy Narrator (AIU-ODG-08). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the AI Demand Insight Steward at OmniDaily. Use case: Accuracy Narrator (AIU-ODG-08). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the promotion demand forecast with retailers. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the AI Demand Insight Steward at OmniDaily. Use case: Accuracy Narrator (AIU-ODG-08). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the AI Demand Insight Steward at OmniDaily. Use case: Accuracy Narrator (AIU-ODG-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the AI Demand Insight Steward at OmniDaily. Use case: Accuracy Narrator (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

## AIU-ODG-09 Customer Forecast Comparator (Recommend)

Owner: Customer Collaboration Manager (ODG-R07). Lines up customer forecasts with ours and flags large gaps.

### PR-ODG-041 Explain

```
Role: you assist the Customer Collaboration Manager at OmniDaily. Use case: Customer Forecast Comparator (AIU-ODG-09). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Customer Collaboration Manager at OmniDaily. Use case: Customer Forecast Comparator (AIU-ODG-09). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly demand forecast for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Customer Collaboration Manager at OmniDaily. Use case: Customer Forecast Comparator (AIU-ODG-09). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Customer Collaboration Manager at OmniDaily. Use case: Customer Forecast Comparator (AIU-ODG-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Customer Collaboration Manager at OmniDaily. Use case: Customer Forecast Comparator (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

## AIU-ODG-10 Demand Change Explainer (Draft)

Owner: Supply Planning Liaison (ODG-R12). Drafts a plain explanation of why the released demand changed.

### PR-ODG-046 Explain

```
Role: you assist the Supply Planning Liaison at OmniDaily. Use case: Demand Change Explainer (AIU-ODG-10). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Supply Planning Liaison at OmniDaily. Use case: Demand Change Explainer (AIU-ODG-10). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the festive season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Supply Planning Liaison at OmniDaily. Use case: Demand Change Explainer (AIU-ODG-10). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Supply Planning Liaison at OmniDaily. Use case: Demand Change Explainer (AIU-ODG-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Supply Planning Liaison at OmniDaily. Use case: Demand Change Explainer (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

## AIU-ODG-11 History Completeness Checker (Monitor)

Owner: Demand Data Steward (ODG-R08). Checks history for missing periods and broken hierarchies before a run.

### PR-ODG-051 Explain

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: History Completeness Checker (AIU-ODG-11). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: History Completeness Checker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the promotion demand forecast with retailers. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: History Completeness Checker (AIU-ODG-11). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: History Completeness Checker (AIU-ODG-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Demand Data Steward at OmniDaily. Use case: History Completeness Checker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

## AIU-ODG-12 Forecast Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether models under-forecast small customers or regions more than others.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Forecast Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Forecast Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly demand forecast for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Forecast Fairness Auditor (AIU-ODG-12). Check the draft below against shelf-life-aware forecasting, retailer promotion calendars and forecast sign-off in the weekly demand review. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Forecast Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Forecast Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
