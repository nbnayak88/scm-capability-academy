# OmniCapital AI prompt library (SCM02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Forecast Model Selector (Recommend)

Owner: Statistical Forecasting Analyst (OCF-R03). Compares forecast models on held-back data and proposes the best one, with its error.

### PR-OCF-001 Explain

```
Role: you assist the Statistical Forecasting Analyst at OmniCapital. Use case: Forecast Model Selector (AIU-OCF-01). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Statistical Forecasting Analyst at OmniCapital. Use case: Forecast Model Selector (AIU-OCF-01). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the device demand forecast for staff. Mark anything you are unsure of.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Statistical Forecasting Analyst at OmniCapital. Use case: Forecast Model Selector (AIU-OCF-01). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Statistical Forecasting Analyst at OmniCapital. Use case: Forecast Model Selector (AIU-OCF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Statistical Forecasting Analyst at OmniCapital. Use case: Forecast Model Selector (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

## AIU-OCF-02 Outlier History Flagger (Monitor)

Owner: Demand Data Steward (OCF-R08). Flags spikes and gaps in history with a suggested reason.

### PR-OCF-006 Explain

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: Outlier History Flagger (AIU-OCF-02). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: Outlier History Flagger (AIU-OCF-02). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: Outlier History Flagger (AIU-OCF-02). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: Outlier History Flagger (AIU-OCF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: Outlier History Flagger (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OCF-03 Demand Sensing Assistant (Recommend)

Owner: AI Demand Signal Reviewer (OCF-A02). Proposes a short-term adjustment from recent orders and shipments, with the signal used.

### PR-OCF-011 Explain

```
Role: you assist the AI Demand Signal Reviewer at OmniCapital. Use case: Demand Sensing Assistant (AIU-OCF-03). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the AI Demand Signal Reviewer at OmniCapital. Use case: Demand Sensing Assistant (AIU-OCF-03). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card issuance demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the AI Demand Signal Reviewer at OmniCapital. Use case: Demand Sensing Assistant (AIU-OCF-03). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the AI Demand Signal Reviewer at OmniCapital. Use case: Demand Sensing Assistant (AIU-OCF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the AI Demand Signal Reviewer at OmniCapital. Use case: Demand Sensing Assistant (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

## AIU-OCF-04 Promotion Uplift Estimator (Recommend)

Owner: Promotions and Events Planner (OCF-R05). Estimates promotion uplift from similar past promotions, with the references used.

### PR-OCF-016 Explain

```
Role: you assist the Promotions and Events Planner at OmniCapital. Use case: Promotion Uplift Estimator (AIU-OCF-04). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Promotions and Events Planner at OmniCapital. Use case: Promotion Uplift Estimator (AIU-OCF-04). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the device demand forecast for staff. Mark anything you are unsure of.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Promotions and Events Planner at OmniCapital. Use case: Promotion Uplift Estimator (AIU-OCF-04). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Promotions and Events Planner at OmniCapital. Use case: Promotion Uplift Estimator (AIU-OCF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Promotions and Events Planner at OmniCapital. Use case: Promotion Uplift Estimator (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

## AIU-OCF-05 New Product Analogue Finder (Recommend)

Owner: New Product Demand Planner (OCF-R06). Suggests like-for-like products for a launch and shows why they match.

### PR-OCF-021 Explain

```
Role: you assist the New Product Demand Planner at OmniCapital. Use case: New Product Analogue Finder (AIU-OCF-05). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the New Product Demand Planner at OmniCapital. Use case: New Product Analogue Finder (AIU-OCF-05). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the New Product Demand Planner at OmniCapital. Use case: New Product Analogue Finder (AIU-OCF-05). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the New Product Demand Planner at OmniCapital. Use case: New Product Analogue Finder (AIU-OCF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the New Product Demand Planner at OmniCapital. Use case: New Product Analogue Finder (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

## AIU-OCF-06 Override Value Tracker (Monitor)

Owner: Demand Controls Analyst (OCF-R09). Measures whether each override made the forecast better or worse over time.

### PR-OCF-026 Explain

```
Role: you assist the Demand Controls Analyst at OmniCapital. Use case: Override Value Tracker (AIU-OCF-06). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Demand Controls Analyst at OmniCapital. Use case: Override Value Tracker (AIU-OCF-06). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card issuance demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Demand Controls Analyst at OmniCapital. Use case: Override Value Tracker (AIU-OCF-06). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Demand Controls Analyst at OmniCapital. Use case: Override Value Tracker (AIU-OCF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Demand Controls Analyst at OmniCapital. Use case: Override Value Tracker (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

## AIU-OCF-07 Consensus Meeting Pack Drafter (Draft)

Owner: Head of Demand Planning (OCF-R01). Drafts the demand review pack with the biggest changes and open questions.

### PR-OCF-031 Explain

```
Role: you assist the Head of Demand Planning at OmniCapital. Use case: Consensus Meeting Pack Drafter (AIU-OCF-07). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Head of Demand Planning at OmniCapital. Use case: Consensus Meeting Pack Drafter (AIU-OCF-07). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the device demand forecast for staff. Mark anything you are unsure of.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Head of Demand Planning at OmniCapital. Use case: Consensus Meeting Pack Drafter (AIU-OCF-07). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Head of Demand Planning at OmniCapital. Use case: Consensus Meeting Pack Drafter (AIU-OCF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Head of Demand Planning at OmniCapital. Use case: Consensus Meeting Pack Drafter (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

## AIU-OCF-08 Accuracy Narrator (Draft)

Owner: AI Demand Insight Steward (OCF-A03). Drafts a monthly reading of accuracy and bias with the products that drive the error.

### PR-OCF-036 Explain

```
Role: you assist the AI Demand Insight Steward at OmniCapital. Use case: Accuracy Narrator (AIU-OCF-08). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the AI Demand Insight Steward at OmniCapital. Use case: Accuracy Narrator (AIU-OCF-08). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the AI Demand Insight Steward at OmniCapital. Use case: Accuracy Narrator (AIU-OCF-08). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the AI Demand Insight Steward at OmniCapital. Use case: Accuracy Narrator (AIU-OCF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the AI Demand Insight Steward at OmniCapital. Use case: Accuracy Narrator (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

## AIU-OCF-09 Customer Forecast Comparator (Recommend)

Owner: Customer Collaboration Manager (OCF-R07). Lines up customer forecasts with ours and flags large gaps.

### PR-OCF-041 Explain

```
Role: you assist the Customer Collaboration Manager at OmniCapital. Use case: Customer Forecast Comparator (AIU-OCF-09). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Customer Collaboration Manager at OmniCapital. Use case: Customer Forecast Comparator (AIU-OCF-09). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card issuance demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Customer Collaboration Manager at OmniCapital. Use case: Customer Forecast Comparator (AIU-OCF-09). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Customer Collaboration Manager at OmniCapital. Use case: Customer Forecast Comparator (AIU-OCF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Customer Collaboration Manager at OmniCapital. Use case: Customer Forecast Comparator (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

## AIU-OCF-10 Demand Change Explainer (Draft)

Owner: Supply Planning Liaison (OCF-R12). Drafts a plain explanation of why the released demand changed.

### PR-OCF-046 Explain

```
Role: you assist the Supply Planning Liaison at OmniCapital. Use case: Demand Change Explainer (AIU-OCF-10). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the Supply Planning Liaison at OmniCapital. Use case: Demand Change Explainer (AIU-OCF-10). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the device demand forecast for staff. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the Supply Planning Liaison at OmniCapital. Use case: Demand Change Explainer (AIU-OCF-10). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the Supply Planning Liaison at OmniCapital. Use case: Demand Change Explainer (AIU-OCF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the Supply Planning Liaison at OmniCapital. Use case: Demand Change Explainer (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

## AIU-OCF-11 History Completeness Checker (Monitor)

Owner: Demand Data Steward (OCF-R08). Checks history for missing periods and broken hierarchies before a run.

### PR-OCF-051 Explain

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: History Completeness Checker (AIU-OCF-11). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: History Completeness Checker (AIU-OCF-11). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the branch supplies demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: History Completeness Checker (AIU-OCF-11). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: History Completeness Checker (AIU-OCF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Demand Data Steward at OmniCapital. Use case: History Completeness Checker (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OCF-12 Forecast Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether models under-forecast small customers or regions more than others.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Forecast Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Forecast Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card issuance demand forecast. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Forecast Fairness Auditor (AIU-OCF-12). Check the draft below against scheme deadline-driven forecasts, branch network plans and forecast sign-off by operations and finance. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Forecast Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Forecast Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
