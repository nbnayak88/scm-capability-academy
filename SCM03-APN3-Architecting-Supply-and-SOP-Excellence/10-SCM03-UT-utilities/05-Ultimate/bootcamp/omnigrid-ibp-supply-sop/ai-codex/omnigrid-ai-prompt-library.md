# OmniGrid AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (OGU-R02). Proposes a constrained supply plan with cost and service shown.

### PR-OGU-001 Explain

```
Role: you assist the Supply Planner at OmniGrid. Use case: Supply Plan Optimiser (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Supply Planner at OmniGrid. Use case: Supply Plan Optimiser (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season spares plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Supply Planner at OmniGrid. Use case: Supply Plan Optimiser (AIU-OGU-01). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Supply Planner at OmniGrid. Use case: Supply Plan Optimiser (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Supply Planner at OmniGrid. Use case: Supply Plan Optimiser (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-OGU-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (OGU-R03). Flags months and lines where load exceeds capacity.

### PR-OGU-006 Explain

```
Role: you assist the Capacity Planner at OmniGrid. Use case: Capacity Overload Watcher (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the Capacity Planner at OmniGrid. Use case: Capacity Overload Watcher (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the Capacity Planner at OmniGrid. Use case: Capacity Overload Watcher (AIU-OGU-02). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the Capacity Planner at OmniGrid. Use case: Capacity Overload Watcher (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the Capacity Planner at OmniGrid. Use case: Capacity Overload Watcher (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-OGU-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (OGU-R04). Proposes safety stock from variability and service level, with the method used.

### PR-OGU-011 Explain

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Recommender (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Recommender (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials supply plan for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Recommender (AIU-OGU-03). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Recommender (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Recommender (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-OGU-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (OGU-R04). Lists excess and slow-moving stock with value and owner.

### PR-OGU-016 Explain

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Excess Stock Finder (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Excess Stock Finder (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season spares plan. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Excess Stock Finder (AIU-OGU-04). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Excess Stock Finder (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Excess Stock Finder (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-OGU-05 Scenario Builder (Draft)

Owner: Scenario Analyst (OGU-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-OGU-021 Explain

```
Role: you assist the Scenario Analyst at OmniGrid. Use case: Scenario Builder (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Scenario Analyst at OmniGrid. Use case: Scenario Builder (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supply plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Scenario Analyst at OmniGrid. Use case: Scenario Builder (AIU-OGU-05). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniGrid. Use case: Scenario Builder (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Scenario Analyst at OmniGrid. Use case: Scenario Builder (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-OGU-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (OGU-R01). Drafts the supply review pack with gaps, risks and options.

### PR-OGU-026 Explain

```
Role: you assist the Head of S&OP at OmniGrid. Use case: Supply Review Pack Drafter (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Head of S&OP at OmniGrid. Use case: Supply Review Pack Drafter (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials supply plan for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Head of S&OP at OmniGrid. Use case: Supply Review Pack Drafter (AIU-OGU-06). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Head of S&OP at OmniGrid. Use case: Supply Review Pack Drafter (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Head of S&OP at OmniGrid. Use case: Supply Review Pack Drafter (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-OGU-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (OGU-A03). Drafts a one-page executive summary of the decisions needed.

### PR-OGU-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniGrid. Use case: Executive Summary Writer (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniGrid. Use case: Executive Summary Writer (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season spares plan. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniGrid. Use case: Executive Summary Writer (AIU-OGU-07). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniGrid. Use case: Executive Summary Writer (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniGrid. Use case: Executive Summary Writer (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-OGU-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (OGU-R07). Shows where the S&OP plan differs from the budget.

### PR-OGU-036 Explain

```
Role: you assist the Finance Planning Partner at OmniGrid. Use case: Plan-to-Budget Gap Finder (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Finance Planning Partner at OmniGrid. Use case: Plan-to-Budget Gap Finder (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Finance Planning Partner at OmniGrid. Use case: Plan-to-Budget Gap Finder (AIU-OGU-08). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniGrid. Use case: Plan-to-Budget Gap Finder (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniGrid. Use case: Plan-to-Budget Gap Finder (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-OGU-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (OGU-R05). Compares planned and actual lead times and flags drift.

### PR-OGU-041 Explain

```
Role: you assist the Supply Network Modeller at OmniGrid. Use case: Lead Time Drift Detector (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Supply Network Modeller at OmniGrid. Use case: Lead Time Drift Detector (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials supply plan for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Supply Network Modeller at OmniGrid. Use case: Lead Time Drift Detector (AIU-OGU-09). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniGrid. Use case: Lead Time Drift Detector (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniGrid. Use case: Lead Time Drift Detector (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-OGU-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (OGU-R08). Explains in plain words what changed in the released plan.

### PR-OGU-046 Explain

```
Role: you assist the Plant Planning Lead at OmniGrid. Use case: Plan Change Explainer (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Plant Planning Lead at OmniGrid. Use case: Plan Change Explainer (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-season spares plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Plant Planning Lead at OmniGrid. Use case: Plan Change Explainer (AIU-OGU-10). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniGrid. Use case: Plan Change Explainer (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniGrid. Use case: Plan Change Explainer (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-OGU-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (OGU-R09). Compares execution with the released plan and reports gaps.

### PR-OGU-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniGrid. Use case: Execution Gap Tracker (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniGrid. Use case: Execution Gap Tracker (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniGrid. Use case: Execution Gap Tracker (AIU-OGU-11). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniGrid. Use case: Execution Gap Tracker (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniGrid. Use case: Execution Gap Tracker (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-OGU-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the materials supply plan for capital projects. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Check the draft below against storm-season minimum stock, capital plan budgets and sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
