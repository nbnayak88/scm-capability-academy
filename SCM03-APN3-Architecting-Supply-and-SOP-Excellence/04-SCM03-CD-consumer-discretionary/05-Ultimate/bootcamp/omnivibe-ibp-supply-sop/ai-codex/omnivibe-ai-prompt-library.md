# OmniVibe AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (OVC-R02). Proposes a constrained supply plan with cost and service shown.

### PR-OVC-001 Explain

```
Role: you assist the Supply Planner at OmniVibe. Use case: Supply Plan Optimiser (AIU-OVC-01). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Supply Planner at OmniVibe. Use case: Supply Plan Optimiser (AIU-OVC-01). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the online fulfilment plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Supply Planner at OmniVibe. Use case: Supply Plan Optimiser (AIU-OVC-01). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Supply Planner at OmniVibe. Use case: Supply Plan Optimiser (AIU-OVC-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Supply Planner at OmniVibe. Use case: Supply Plan Optimiser (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-OVC-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (OVC-R03). Flags months and lines where load exceeds capacity.

### PR-OVC-006 Explain

```
Role: you assist the Capacity Planner at OmniVibe. Use case: Capacity Overload Watcher (AIU-OVC-02). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the Capacity Planner at OmniVibe. Use case: Capacity Overload Watcher (AIU-OVC-02). Using only the approved inputs below, draft the output for consumer electronics and accessories for the store replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the Capacity Planner at OmniVibe. Use case: Capacity Overload Watcher (AIU-OVC-02). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the Capacity Planner at OmniVibe. Use case: Capacity Overload Watcher (AIU-OVC-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the Capacity Planner at OmniVibe. Use case: Capacity Overload Watcher (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-OVC-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (OVC-R04). Proposes safety stock from variability and service level, with the method used.

### PR-OVC-011 Explain

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Safety Stock Recommender (AIU-OVC-03). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Safety Stock Recommender (AIU-OVC-03). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the season buy and production plan. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Safety Stock Recommender (AIU-OVC-03). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Safety Stock Recommender (AIU-OVC-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Safety Stock Recommender (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-OVC-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (OVC-R04). Lists excess and slow-moving stock with value and owner.

### PR-OVC-016 Explain

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Excess Stock Finder (AIU-OVC-04). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Excess Stock Finder (AIU-OVC-04). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the online fulfilment plan. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Excess Stock Finder (AIU-OVC-04). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Excess Stock Finder (AIU-OVC-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Inventory Planner at OmniVibe. Use case: Excess Stock Finder (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-OVC-05 Scenario Builder (Draft)

Owner: Scenario Analyst (OVC-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-OVC-021 Explain

```
Role: you assist the Scenario Analyst at OmniVibe. Use case: Scenario Builder (AIU-OVC-05). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Scenario Analyst at OmniVibe. Use case: Scenario Builder (AIU-OVC-05). Using only the approved inputs below, draft the output for consumer electronics and accessories for the store replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Scenario Analyst at OmniVibe. Use case: Scenario Builder (AIU-OVC-05). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniVibe. Use case: Scenario Builder (AIU-OVC-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Scenario Analyst at OmniVibe. Use case: Scenario Builder (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-OVC-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (OVC-R01). Drafts the supply review pack with gaps, risks and options.

### PR-OVC-026 Explain

```
Role: you assist the Head of S&OP at OmniVibe. Use case: Supply Review Pack Drafter (AIU-OVC-06). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Head of S&OP at OmniVibe. Use case: Supply Review Pack Drafter (AIU-OVC-06). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the season buy and production plan. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Head of S&OP at OmniVibe. Use case: Supply Review Pack Drafter (AIU-OVC-06). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Head of S&OP at OmniVibe. Use case: Supply Review Pack Drafter (AIU-OVC-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Head of S&OP at OmniVibe. Use case: Supply Review Pack Drafter (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-OVC-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (OVC-A03). Drafts a one-page executive summary of the decisions needed.

### PR-OVC-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniVibe. Use case: Executive Summary Writer (AIU-OVC-07). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniVibe. Use case: Executive Summary Writer (AIU-OVC-07). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the online fulfilment plan. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniVibe. Use case: Executive Summary Writer (AIU-OVC-07). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniVibe. Use case: Executive Summary Writer (AIU-OVC-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniVibe. Use case: Executive Summary Writer (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-OVC-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (OVC-R07). Shows where the S&OP plan differs from the budget.

### PR-OVC-036 Explain

```
Role: you assist the Finance Planning Partner at OmniVibe. Use case: Plan-to-Budget Gap Finder (AIU-OVC-08). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Finance Planning Partner at OmniVibe. Use case: Plan-to-Budget Gap Finder (AIU-OVC-08). Using only the approved inputs below, draft the output for consumer electronics and accessories for the store replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Finance Planning Partner at OmniVibe. Use case: Plan-to-Budget Gap Finder (AIU-OVC-08). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniVibe. Use case: Plan-to-Budget Gap Finder (AIU-OVC-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniVibe. Use case: Plan-to-Budget Gap Finder (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-OVC-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (OVC-R05). Compares planned and actual lead times and flags drift.

### PR-OVC-041 Explain

```
Role: you assist the Supply Network Modeller at OmniVibe. Use case: Lead Time Drift Detector (AIU-OVC-09). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Supply Network Modeller at OmniVibe. Use case: Lead Time Drift Detector (AIU-OVC-09). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the season buy and production plan. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Supply Network Modeller at OmniVibe. Use case: Lead Time Drift Detector (AIU-OVC-09). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniVibe. Use case: Lead Time Drift Detector (AIU-OVC-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniVibe. Use case: Lead Time Drift Detector (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-OVC-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (OVC-R08). Explains in plain words what changed in the released plan.

### PR-OVC-046 Explain

```
Role: you assist the Plant Planning Lead at OmniVibe. Use case: Plan Change Explainer (AIU-OVC-10). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the Plant Planning Lead at OmniVibe. Use case: Plan Change Explainer (AIU-OVC-10). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the online fulfilment plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the Plant Planning Lead at OmniVibe. Use case: Plan Change Explainer (AIU-OVC-10). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniVibe. Use case: Plan Change Explainer (AIU-OVC-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniVibe. Use case: Plan Change Explainer (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-OVC-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (OVC-R09). Compares execution with the released plan and reports gaps.

### PR-OVC-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniVibe. Use case: Execution Gap Tracker (AIU-OVC-11). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniVibe. Use case: Execution Gap Tracker (AIU-OVC-11). Using only the approved inputs below, draft the output for consumer electronics and accessories for the store replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniVibe. Use case: Execution Gap Tracker (AIU-OVC-11). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniVibe. Use case: Execution Gap Tracker (AIU-OVC-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniVibe. Use case: Execution Gap Tracker (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-OVC-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Allocation Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Allocation Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the season buy and production plan. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Allocation Fairness Auditor (AIU-OVC-12). Check the draft below against season buy deadlines, open-to-buy budgets and executive sign-off of the season plan. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Allocation Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Allocation Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
