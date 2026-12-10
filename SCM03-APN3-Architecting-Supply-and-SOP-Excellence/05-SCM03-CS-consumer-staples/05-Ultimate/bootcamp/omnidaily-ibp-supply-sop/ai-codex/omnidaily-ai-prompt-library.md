# OmniDaily AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (ODG-R02). Proposes a constrained supply plan with cost and service shown.

### PR-ODG-001 Explain

```
Role: you assist the Supply Planner at OmniDaily. Use case: Supply Plan Optimiser (AIU-ODG-01). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Supply Planner at OmniDaily. Use case: Supply Plan Optimiser (AIU-ODG-01). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Supply Planner at OmniDaily. Use case: Supply Plan Optimiser (AIU-ODG-01). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Supply Planner at OmniDaily. Use case: Supply Plan Optimiser (AIU-ODG-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Supply Planner at OmniDaily. Use case: Supply Plan Optimiser (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-ODG-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (ODG-R03). Flags months and lines where load exceeds capacity.

### PR-ODG-006 Explain

```
Role: you assist the Capacity Planner at OmniDaily. Use case: Capacity Overload Watcher (AIU-ODG-02). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the Capacity Planner at OmniDaily. Use case: Capacity Overload Watcher (AIU-ODG-02). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the Capacity Planner at OmniDaily. Use case: Capacity Overload Watcher (AIU-ODG-02). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the Capacity Planner at OmniDaily. Use case: Capacity Overload Watcher (AIU-ODG-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the Capacity Planner at OmniDaily. Use case: Capacity Overload Watcher (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-ODG-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (ODG-R04). Proposes safety stock from variability and service level, with the method used.

### PR-ODG-011 Explain

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Safety Stock Recommender (AIU-ODG-03). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Safety Stock Recommender (AIU-ODG-03). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly production plan for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Safety Stock Recommender (AIU-ODG-03). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Safety Stock Recommender (AIU-ODG-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Safety Stock Recommender (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-ODG-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (ODG-R04). Lists excess and slow-moving stock with value and owner.

### PR-ODG-016 Explain

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Excess Stock Finder (AIU-ODG-04). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Excess Stock Finder (AIU-ODG-04). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion supply plan. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Excess Stock Finder (AIU-ODG-04). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Excess Stock Finder (AIU-ODG-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Inventory Planner at OmniDaily. Use case: Excess Stock Finder (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-ODG-05 Scenario Builder (Draft)

Owner: Scenario Analyst (ODG-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-ODG-021 Explain

```
Role: you assist the Scenario Analyst at OmniDaily. Use case: Scenario Builder (AIU-ODG-05). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Scenario Analyst at OmniDaily. Use case: Scenario Builder (AIU-ODG-05). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer supply plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Scenario Analyst at OmniDaily. Use case: Scenario Builder (AIU-ODG-05). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniDaily. Use case: Scenario Builder (AIU-ODG-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Scenario Analyst at OmniDaily. Use case: Scenario Builder (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-ODG-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (ODG-R01). Drafts the supply review pack with gaps, risks and options.

### PR-ODG-026 Explain

```
Role: you assist the Head of S&OP at OmniDaily. Use case: Supply Review Pack Drafter (AIU-ODG-06). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Head of S&OP at OmniDaily. Use case: Supply Review Pack Drafter (AIU-ODG-06). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly production plan for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Head of S&OP at OmniDaily. Use case: Supply Review Pack Drafter (AIU-ODG-06). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Head of S&OP at OmniDaily. Use case: Supply Review Pack Drafter (AIU-ODG-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Head of S&OP at OmniDaily. Use case: Supply Review Pack Drafter (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-ODG-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (ODG-A03). Drafts a one-page executive summary of the decisions needed.

### PR-ODG-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniDaily. Use case: Executive Summary Writer (AIU-ODG-07). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniDaily. Use case: Executive Summary Writer (AIU-ODG-07). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion supply plan. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniDaily. Use case: Executive Summary Writer (AIU-ODG-07). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniDaily. Use case: Executive Summary Writer (AIU-ODG-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniDaily. Use case: Executive Summary Writer (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-ODG-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (ODG-R07). Shows where the S&OP plan differs from the budget.

### PR-ODG-036 Explain

```
Role: you assist the Finance Planning Partner at OmniDaily. Use case: Plan-to-Budget Gap Finder (AIU-ODG-08). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Finance Planning Partner at OmniDaily. Use case: Plan-to-Budget Gap Finder (AIU-ODG-08). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Finance Planning Partner at OmniDaily. Use case: Plan-to-Budget Gap Finder (AIU-ODG-08). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniDaily. Use case: Plan-to-Budget Gap Finder (AIU-ODG-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniDaily. Use case: Plan-to-Budget Gap Finder (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-ODG-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (ODG-R05). Compares planned and actual lead times and flags drift.

### PR-ODG-041 Explain

```
Role: you assist the Supply Network Modeller at OmniDaily. Use case: Lead Time Drift Detector (AIU-ODG-09). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Supply Network Modeller at OmniDaily. Use case: Lead Time Drift Detector (AIU-ODG-09). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly production plan for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Supply Network Modeller at OmniDaily. Use case: Lead Time Drift Detector (AIU-ODG-09). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniDaily. Use case: Lead Time Drift Detector (AIU-ODG-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniDaily. Use case: Lead Time Drift Detector (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-ODG-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (ODG-R08). Explains in plain words what changed in the released plan.

### PR-ODG-046 Explain

```
Role: you assist the Plant Planning Lead at OmniDaily. Use case: Plan Change Explainer (AIU-ODG-10). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Plant Planning Lead at OmniDaily. Use case: Plan Change Explainer (AIU-ODG-10). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the promotion supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Plant Planning Lead at OmniDaily. Use case: Plan Change Explainer (AIU-ODG-10). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniDaily. Use case: Plan Change Explainer (AIU-ODG-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniDaily. Use case: Plan Change Explainer (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-ODG-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (ODG-R09). Compares execution with the released plan and reports gaps.

### PR-ODG-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniDaily. Use case: Execution Gap Tracker (AIU-ODG-11). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniDaily. Use case: Execution Gap Tracker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniDaily. Use case: Execution Gap Tracker (AIU-ODG-11). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniDaily. Use case: Execution Gap Tracker (AIU-ODG-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniDaily. Use case: Execution Gap Tracker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-ODG-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Allocation Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Allocation Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the weekly production plan for chilled products. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Allocation Fairness Auditor (AIU-ODG-12). Check the draft below against shelf-life limits, retailer service levels and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Allocation Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Allocation Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
