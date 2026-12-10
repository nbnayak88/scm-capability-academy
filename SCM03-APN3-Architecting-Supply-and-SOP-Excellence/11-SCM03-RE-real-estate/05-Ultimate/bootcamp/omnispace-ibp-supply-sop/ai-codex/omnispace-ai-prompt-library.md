# OmniSpace AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (OSP-R02). Proposes a constrained supply plan with cost and service shown.

### PR-OSP-001 Explain

```
Role: you assist the Supply Planner at OmniSpace. Use case: Supply Plan Optimiser (AIU-OSP-01). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Supply Planner at OmniSpace. Use case: Supply Plan Optimiser (AIU-OSP-01). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Supply Planner at OmniSpace. Use case: Supply Plan Optimiser (AIU-OSP-01). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Supply Planner at OmniSpace. Use case: Supply Plan Optimiser (AIU-OSP-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Supply Planner at OmniSpace. Use case: Supply Plan Optimiser (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-OSP-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (OSP-R03). Flags months and lines where load exceeds capacity.

### PR-OSP-006 Explain

```
Role: you assist the Capacity Planner at OmniSpace. Use case: Capacity Overload Watcher (AIU-OSP-02). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Capacity Planner at OmniSpace. Use case: Capacity Overload Watcher (AIU-OSP-02). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Capacity Planner at OmniSpace. Use case: Capacity Overload Watcher (AIU-OSP-02). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Capacity Planner at OmniSpace. Use case: Capacity Overload Watcher (AIU-OSP-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Capacity Planner at OmniSpace. Use case: Capacity Overload Watcher (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-OSP-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (OSP-R04). Proposes safety stock from variability and service level, with the method used.

### PR-OSP-011 Explain

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Safety Stock Recommender (AIU-OSP-03). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Safety Stock Recommender (AIU-OSP-03). Using only the approved inputs below, draft the output for construction materials for new developments for the materials supply plan for developments. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Safety Stock Recommender (AIU-OSP-03). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Safety Stock Recommender (AIU-OSP-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Safety Stock Recommender (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-OSP-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (OSP-R04). Lists excess and slow-moving stock with value and owner.

### PR-OSP-016 Explain

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Excess Stock Finder (AIU-OSP-04). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Excess Stock Finder (AIU-OSP-04). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares plan. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Excess Stock Finder (AIU-OSP-04). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Excess Stock Finder (AIU-OSP-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Inventory Planner at OmniSpace. Use case: Excess Stock Finder (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-OSP-05 Scenario Builder (Draft)

Owner: Scenario Analyst (OSP-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-OSP-021 Explain

```
Role: you assist the Scenario Analyst at OmniSpace. Use case: Scenario Builder (AIU-OSP-05). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Scenario Analyst at OmniSpace. Use case: Scenario Builder (AIU-OSP-05). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out supply plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Scenario Analyst at OmniSpace. Use case: Scenario Builder (AIU-OSP-05). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniSpace. Use case: Scenario Builder (AIU-OSP-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Scenario Analyst at OmniSpace. Use case: Scenario Builder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-OSP-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (OSP-R01). Drafts the supply review pack with gaps, risks and options.

### PR-OSP-026 Explain

```
Role: you assist the Head of S&OP at OmniSpace. Use case: Supply Review Pack Drafter (AIU-OSP-06). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Head of S&OP at OmniSpace. Use case: Supply Review Pack Drafter (AIU-OSP-06). Using only the approved inputs below, draft the output for construction materials for new developments for the materials supply plan for developments. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Head of S&OP at OmniSpace. Use case: Supply Review Pack Drafter (AIU-OSP-06). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Head of S&OP at OmniSpace. Use case: Supply Review Pack Drafter (AIU-OSP-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Head of S&OP at OmniSpace. Use case: Supply Review Pack Drafter (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-OSP-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (OSP-A03). Drafts a one-page executive summary of the decisions needed.

### PR-OSP-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniSpace. Use case: Executive Summary Writer (AIU-OSP-07). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniSpace. Use case: Executive Summary Writer (AIU-OSP-07). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares plan. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniSpace. Use case: Executive Summary Writer (AIU-OSP-07). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniSpace. Use case: Executive Summary Writer (AIU-OSP-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniSpace. Use case: Executive Summary Writer (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-OSP-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (OSP-R07). Shows where the S&OP plan differs from the budget.

### PR-OSP-036 Explain

```
Role: you assist the Finance Planning Partner at OmniSpace. Use case: Plan-to-Budget Gap Finder (AIU-OSP-08). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Finance Planning Partner at OmniSpace. Use case: Plan-to-Budget Gap Finder (AIU-OSP-08). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Finance Planning Partner at OmniSpace. Use case: Plan-to-Budget Gap Finder (AIU-OSP-08). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniSpace. Use case: Plan-to-Budget Gap Finder (AIU-OSP-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniSpace. Use case: Plan-to-Budget Gap Finder (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-OSP-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (OSP-R05). Compares planned and actual lead times and flags drift.

### PR-OSP-041 Explain

```
Role: you assist the Supply Network Modeller at OmniSpace. Use case: Lead Time Drift Detector (AIU-OSP-09). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Supply Network Modeller at OmniSpace. Use case: Lead Time Drift Detector (AIU-OSP-09). Using only the approved inputs below, draft the output for construction materials for new developments for the materials supply plan for developments. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Supply Network Modeller at OmniSpace. Use case: Lead Time Drift Detector (AIU-OSP-09). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniSpace. Use case: Lead Time Drift Detector (AIU-OSP-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniSpace. Use case: Lead Time Drift Detector (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-OSP-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (OSP-R08). Explains in plain words what changed in the released plan.

### PR-OSP-046 Explain

```
Role: you assist the Plant Planning Lead at OmniSpace. Use case: Plan Change Explainer (AIU-OSP-10). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Plant Planning Lead at OmniSpace. Use case: Plan Change Explainer (AIU-OSP-10). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the facilities spares plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Plant Planning Lead at OmniSpace. Use case: Plan Change Explainer (AIU-OSP-10). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniSpace. Use case: Plan Change Explainer (AIU-OSP-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniSpace. Use case: Plan Change Explainer (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-OSP-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (OSP-R09). Compares execution with the released plan and reports gaps.

### PR-OSP-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniSpace. Use case: Execution Gap Tracker (AIU-OSP-11). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniSpace. Use case: Execution Gap Tracker (AIU-OSP-11). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the fit-out supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniSpace. Use case: Execution Gap Tracker (AIU-OSP-11). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniSpace. Use case: Execution Gap Tracker (AIU-OSP-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniSpace. Use case: Execution Gap Tracker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-OSP-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Allocation Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Allocation Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction materials for new developments for the materials supply plan for developments. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Allocation Fairness Auditor (AIU-OSP-12). Check the draft below against programme milestones, price-locked contracts and sign-off by development and facilities heads. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Allocation Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Allocation Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
