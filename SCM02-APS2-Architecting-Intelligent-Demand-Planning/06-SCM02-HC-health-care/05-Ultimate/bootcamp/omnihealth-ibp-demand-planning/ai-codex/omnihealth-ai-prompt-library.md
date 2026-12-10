# OmniHealth AI prompt library (SCM02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Forecast Model Selector (Recommend)

Owner: Statistical Forecasting Analyst (OHS-R03). Compares forecast models on held-back data and proposes the best one, with its error.

### PR-OHS-001 Explain

```
Role: you assist the Statistical Forecasting Analyst at OmniHealth. Use case: Forecast Model Selector (AIU-OHS-01). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Statistical Forecasting Analyst at OmniHealth. Use case: Forecast Model Selector (AIU-OHS-01). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the flu season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Statistical Forecasting Analyst at OmniHealth. Use case: Forecast Model Selector (AIU-OHS-01). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Statistical Forecasting Analyst at OmniHealth. Use case: Forecast Model Selector (AIU-OHS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Statistical Forecasting Analyst at OmniHealth. Use case: Forecast Model Selector (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

## AIU-OHS-02 Outlier History Flagger (Monitor)

Owner: Demand Data Steward (OHS-R08). Flags spikes and gaps in history with a suggested reason.

### PR-OHS-006 Explain

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: Outlier History Flagger (AIU-OHS-02). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: Outlier History Flagger (AIU-OHS-02). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit demand forecast from surgery schedules. Mark anything you are unsure of.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: Outlier History Flagger (AIU-OHS-02). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: Outlier History Flagger (AIU-OHS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: Outlier History Flagger (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OHS-03 Demand Sensing Assistant (Recommend)

Owner: AI Demand Signal Reviewer (OHS-A02). Proposes a short-term adjustment from recent orders and shipments, with the signal used.

### PR-OHS-011 Explain

```
Role: you assist the AI Demand Signal Reviewer at OmniHealth. Use case: Demand Sensing Assistant (AIU-OHS-03). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the AI Demand Signal Reviewer at OmniHealth. Use case: Demand Sensing Assistant (AIU-OHS-03). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the monthly medicine demand forecast by hospital. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the AI Demand Signal Reviewer at OmniHealth. Use case: Demand Sensing Assistant (AIU-OHS-03). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the AI Demand Signal Reviewer at OmniHealth. Use case: Demand Sensing Assistant (AIU-OHS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the AI Demand Signal Reviewer at OmniHealth. Use case: Demand Sensing Assistant (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

## AIU-OHS-04 Promotion Uplift Estimator (Recommend)

Owner: Promotions and Events Planner (OHS-R05). Estimates promotion uplift from similar past promotions, with the references used.

### PR-OHS-016 Explain

```
Role: you assist the Promotions and Events Planner at OmniHealth. Use case: Promotion Uplift Estimator (AIU-OHS-04). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Promotions and Events Planner at OmniHealth. Use case: Promotion Uplift Estimator (AIU-OHS-04). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the flu season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Promotions and Events Planner at OmniHealth. Use case: Promotion Uplift Estimator (AIU-OHS-04). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Promotions and Events Planner at OmniHealth. Use case: Promotion Uplift Estimator (AIU-OHS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Promotions and Events Planner at OmniHealth. Use case: Promotion Uplift Estimator (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

## AIU-OHS-05 New Product Analogue Finder (Recommend)

Owner: New Product Demand Planner (OHS-R06). Suggests like-for-like products for a launch and shows why they match.

### PR-OHS-021 Explain

```
Role: you assist the New Product Demand Planner at OmniHealth. Use case: New Product Analogue Finder (AIU-OHS-05). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the New Product Demand Planner at OmniHealth. Use case: New Product Analogue Finder (AIU-OHS-05). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit demand forecast from surgery schedules. Mark anything you are unsure of.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the New Product Demand Planner at OmniHealth. Use case: New Product Analogue Finder (AIU-OHS-05). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the New Product Demand Planner at OmniHealth. Use case: New Product Analogue Finder (AIU-OHS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the New Product Demand Planner at OmniHealth. Use case: New Product Analogue Finder (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

## AIU-OHS-06 Override Value Tracker (Monitor)

Owner: Demand Controls Analyst (OHS-R09). Measures whether each override made the forecast better or worse over time.

### PR-OHS-026 Explain

```
Role: you assist the Demand Controls Analyst at OmniHealth. Use case: Override Value Tracker (AIU-OHS-06). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Demand Controls Analyst at OmniHealth. Use case: Override Value Tracker (AIU-OHS-06). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the monthly medicine demand forecast by hospital. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Demand Controls Analyst at OmniHealth. Use case: Override Value Tracker (AIU-OHS-06). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Demand Controls Analyst at OmniHealth. Use case: Override Value Tracker (AIU-OHS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Demand Controls Analyst at OmniHealth. Use case: Override Value Tracker (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

## AIU-OHS-07 Consensus Meeting Pack Drafter (Draft)

Owner: Head of Demand Planning (OHS-R01). Drafts the demand review pack with the biggest changes and open questions.

### PR-OHS-031 Explain

```
Role: you assist the Head of Demand Planning at OmniHealth. Use case: Consensus Meeting Pack Drafter (AIU-OHS-07). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Head of Demand Planning at OmniHealth. Use case: Consensus Meeting Pack Drafter (AIU-OHS-07). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the flu season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Head of Demand Planning at OmniHealth. Use case: Consensus Meeting Pack Drafter (AIU-OHS-07). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Head of Demand Planning at OmniHealth. Use case: Consensus Meeting Pack Drafter (AIU-OHS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Head of Demand Planning at OmniHealth. Use case: Consensus Meeting Pack Drafter (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

## AIU-OHS-08 Accuracy Narrator (Draft)

Owner: AI Demand Insight Steward (OHS-A03). Drafts a monthly reading of accuracy and bias with the products that drive the error.

### PR-OHS-036 Explain

```
Role: you assist the AI Demand Insight Steward at OmniHealth. Use case: Accuracy Narrator (AIU-OHS-08). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the AI Demand Insight Steward at OmniHealth. Use case: Accuracy Narrator (AIU-OHS-08). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit demand forecast from surgery schedules. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the AI Demand Insight Steward at OmniHealth. Use case: Accuracy Narrator (AIU-OHS-08). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the AI Demand Insight Steward at OmniHealth. Use case: Accuracy Narrator (AIU-OHS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the AI Demand Insight Steward at OmniHealth. Use case: Accuracy Narrator (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

## AIU-OHS-09 Customer Forecast Comparator (Recommend)

Owner: Customer Collaboration Manager (OHS-R07). Lines up customer forecasts with ours and flags large gaps.

### PR-OHS-041 Explain

```
Role: you assist the Customer Collaboration Manager at OmniHealth. Use case: Customer Forecast Comparator (AIU-OHS-09). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Customer Collaboration Manager at OmniHealth. Use case: Customer Forecast Comparator (AIU-OHS-09). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the monthly medicine demand forecast by hospital. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Customer Collaboration Manager at OmniHealth. Use case: Customer Forecast Comparator (AIU-OHS-09). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Customer Collaboration Manager at OmniHealth. Use case: Customer Forecast Comparator (AIU-OHS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Customer Collaboration Manager at OmniHealth. Use case: Customer Forecast Comparator (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

## AIU-OHS-10 Demand Change Explainer (Draft)

Owner: Supply Planning Liaison (OHS-R12). Drafts a plain explanation of why the released demand changed.

### PR-OHS-046 Explain

```
Role: you assist the Supply Planning Liaison at OmniHealth. Use case: Demand Change Explainer (AIU-OHS-10). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Supply Planning Liaison at OmniHealth. Use case: Demand Change Explainer (AIU-OHS-10). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the flu season demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Supply Planning Liaison at OmniHealth. Use case: Demand Change Explainer (AIU-OHS-10). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Supply Planning Liaison at OmniHealth. Use case: Demand Change Explainer (AIU-OHS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Supply Planning Liaison at OmniHealth. Use case: Demand Change Explainer (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

## AIU-OHS-11 History Completeness Checker (Monitor)

Owner: Demand Data Steward (OHS-R08). Checks history for missing periods and broken hierarchies before a run.

### PR-OHS-051 Explain

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: History Completeness Checker (AIU-OHS-11). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: History Completeness Checker (AIU-OHS-11). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre kit demand forecast from surgery schedules. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: History Completeness Checker (AIU-OHS-11). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: History Completeness Checker (AIU-OHS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Demand Data Steward at OmniHealth. Use case: History Completeness Checker (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OHS-12 Forecast Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether models under-forecast small customers or regions more than others.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Forecast Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Forecast Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the monthly medicine demand forecast by hospital. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Forecast Fairness Auditor (AIU-OHS-12). Check the draft below against clinical input on demand changes, surgery-schedule-based forecasts and forecast sign-off by the clinical supply committee. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Forecast Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Forecast Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
