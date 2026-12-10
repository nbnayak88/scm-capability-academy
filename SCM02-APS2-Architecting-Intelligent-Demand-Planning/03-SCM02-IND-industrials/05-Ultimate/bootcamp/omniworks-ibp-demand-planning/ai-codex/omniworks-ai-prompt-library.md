# OmniWorks AI prompt library (SCM02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Forecast Model Selector (Recommend)

Owner: Statistical Forecasting Analyst (OW-R03). Compares forecast models on held-back data and proposes the best one, with its error.

### PR-OW-001 Explain

```
Role: you assist the Statistical Forecasting Analyst at OmniWorks. Use case: Forecast Model Selector (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Statistical Forecasting Analyst at OmniWorks. Use case: Forecast Model Selector (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the project pipeline demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Statistical Forecasting Analyst at OmniWorks. Use case: Forecast Model Selector (AIU-OW-01). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Statistical Forecasting Analyst at OmniWorks. Use case: Forecast Model Selector (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Statistical Forecasting Analyst at OmniWorks. Use case: Forecast Model Selector (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a forecast. The analyst accepts each model.

Human check: Statistical Forecasting Analyst reviews the output before any use.

## AIU-OW-02 Outlier History Flagger (Monitor)

Owner: Demand Data Steward (OW-R08). Flags spikes and gaps in history with a suggested reason.

### PR-OW-006 Explain

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: Outlier History Flagger (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: Outlier History Flagger (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts demand forecast for the installed base. Mark anything you are unsure of.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: Outlier History Flagger (AIU-OW-02). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: Outlier History Flagger (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: Outlier History Flagger (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change history. Flags only; the steward decides.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OW-03 Demand Sensing Assistant (Recommend)

Owner: AI Demand Signal Reviewer (OW-A02). Proposes a short-term adjustment from recent orders and shipments, with the signal used.

### PR-OW-011 Explain

```
Role: you assist the AI Demand Signal Reviewer at OmniWorks. Use case: Demand Sensing Assistant (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the AI Demand Signal Reviewer at OmniWorks. Use case: Demand Sensing Assistant (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine order forecast by family. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the AI Demand Signal Reviewer at OmniWorks. Use case: Demand Sensing Assistant (AIU-OW-03). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the AI Demand Signal Reviewer at OmniWorks. Use case: Demand Sensing Assistant (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the AI Demand Signal Reviewer at OmniWorks. Use case: Demand Sensing Assistant (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. The demand planner accepts or rejects.

Human check: AI Demand Signal Reviewer reviews the output before any use.

## AIU-OW-04 Promotion Uplift Estimator (Recommend)

Owner: Promotions and Events Planner (OW-R05). Estimates promotion uplift from similar past promotions, with the references used.

### PR-OW-016 Explain

```
Role: you assist the Promotions and Events Planner at OmniWorks. Use case: Promotion Uplift Estimator (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Promotions and Events Planner at OmniWorks. Use case: Promotion Uplift Estimator (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the project pipeline demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Promotions and Events Planner at OmniWorks. Use case: Promotion Uplift Estimator (AIU-OW-04). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Promotions and Events Planner at OmniWorks. Use case: Promotion Uplift Estimator (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Promotions and Events Planner at OmniWorks. Use case: Promotion Uplift Estimator (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a promotion. The planner sets the final uplift.

Human check: Promotions and Events Planner reviews the output before any use.

## AIU-OW-05 New Product Analogue Finder (Recommend)

Owner: New Product Demand Planner (OW-R06). Suggests like-for-like products for a launch and shows why they match.

### PR-OW-021 Explain

```
Role: you assist the New Product Demand Planner at OmniWorks. Use case: New Product Analogue Finder (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the New Product Demand Planner at OmniWorks. Use case: New Product Analogue Finder (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts demand forecast for the installed base. Mark anything you are unsure of.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the New Product Demand Planner at OmniWorks. Use case: New Product Analogue Finder (AIU-OW-05). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the New Product Demand Planner at OmniWorks. Use case: New Product Analogue Finder (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the New Product Demand Planner at OmniWorks. Use case: New Product Analogue Finder (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set the launch forecast. The planner chooses the reference.

Human check: New Product Demand Planner reviews the output before any use.

## AIU-OW-06 Override Value Tracker (Monitor)

Owner: Demand Controls Analyst (OW-R09). Measures whether each override made the forecast better or worse over time.

### PR-OW-026 Explain

```
Role: you assist the Demand Controls Analyst at OmniWorks. Use case: Override Value Tracker (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Demand Controls Analyst at OmniWorks. Use case: Override Value Tracker (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine order forecast by family. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Demand Controls Analyst at OmniWorks. Use case: Override Value Tracker (AIU-OW-06). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Demand Controls Analyst at OmniWorks. Use case: Override Value Tracker (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Demand Controls Analyst at OmniWorks. Use case: Override Value Tracker (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Reports only; a person acts.

Human check: Demand Controls Analyst reviews the output before any use.

## AIU-OW-07 Consensus Meeting Pack Drafter (Draft)

Owner: Head of Demand Planning (OW-R01). Drafts the demand review pack with the biggest changes and open questions.

### PR-OW-031 Explain

```
Role: you assist the Head of Demand Planning at OmniWorks. Use case: Consensus Meeting Pack Drafter (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Head of Demand Planning at OmniWorks. Use case: Consensus Meeting Pack Drafter (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the project pipeline demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Head of Demand Planning at OmniWorks. Use case: Consensus Meeting Pack Drafter (AIU-OW-07). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Head of Demand Planning at OmniWorks. Use case: Consensus Meeting Pack Drafter (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Head of Demand Planning at OmniWorks. Use case: Consensus Meeting Pack Drafter (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the consensus. The head of demand planning checks before it is shared.

Human check: Head of Demand Planning reviews the output before any use.

## AIU-OW-08 Accuracy Narrator (Draft)

Owner: AI Demand Insight Steward (OW-A03). Drafts a monthly reading of accuracy and bias with the products that drive the error.

### PR-OW-036 Explain

```
Role: you assist the AI Demand Insight Steward at OmniWorks. Use case: Accuracy Narrator (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the AI Demand Insight Steward at OmniWorks. Use case: Accuracy Narrator (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts demand forecast for the installed base. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the AI Demand Insight Steward at OmniWorks. Use case: Accuracy Narrator (AIU-OW-08). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the AI Demand Insight Steward at OmniWorks. Use case: Accuracy Narrator (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the AI Demand Insight Steward at OmniWorks. Use case: Accuracy Narrator (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only; a person checks.

Human check: AI Demand Insight Steward reviews the output before any use.

## AIU-OW-09 Customer Forecast Comparator (Recommend)

Owner: Customer Collaboration Manager (OW-R07). Lines up customer forecasts with ours and flags large gaps.

### PR-OW-041 Explain

```
Role: you assist the Customer Collaboration Manager at OmniWorks. Use case: Customer Forecast Comparator (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Customer Collaboration Manager at OmniWorks. Use case: Customer Forecast Comparator (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine order forecast by family. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Customer Collaboration Manager at OmniWorks. Use case: Customer Forecast Comparator (AIU-OW-09). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Customer Collaboration Manager at OmniWorks. Use case: Customer Forecast Comparator (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Customer Collaboration Manager at OmniWorks. Use case: Customer Forecast Comparator (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. The manager discusses gaps with the customer.

Human check: Customer Collaboration Manager reviews the output before any use.

## AIU-OW-10 Demand Change Explainer (Draft)

Owner: Supply Planning Liaison (OW-R12). Drafts a plain explanation of why the released demand changed.

### PR-OW-046 Explain

```
Role: you assist the Supply Planning Liaison at OmniWorks. Use case: Demand Change Explainer (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Supply Planning Liaison at OmniWorks. Use case: Demand Change Explainer (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the project pipeline demand outlook. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Supply Planning Liaison at OmniWorks. Use case: Demand Change Explainer (AIU-OW-10). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Supply Planning Liaison at OmniWorks. Use case: Demand Change Explainer (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Supply Planning Liaison at OmniWorks. Use case: Demand Change Explainer (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. Uses plan data only; a person sends.

Human check: Supply Planning Liaison reviews the output before any use.

## AIU-OW-11 History Completeness Checker (Monitor)

Owner: Demand Data Steward (OW-R08). Checks history for missing periods and broken hierarchies before a run.

### PR-OW-051 Explain

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: History Completeness Checker (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: History Completeness Checker (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the spare parts demand forecast for the installed base. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: History Completeness Checker (AIU-OW-11). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: History Completeness Checker (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Demand Data Steward at OmniWorks. Use case: History Completeness Checker (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward fixes.

Human check: Demand Data Steward reviews the output before any use.

## AIU-OW-12 Forecast Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether models under-forecast small customers or regions more than others.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Forecast Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Forecast Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine order forecast by family. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Forecast Fairness Auditor (AIU-OW-12). Check the draft below against pipeline probability weighting, installed-base forecasting for spares and forecast sign-off by the business unit heads. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Forecast Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Forecast Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
