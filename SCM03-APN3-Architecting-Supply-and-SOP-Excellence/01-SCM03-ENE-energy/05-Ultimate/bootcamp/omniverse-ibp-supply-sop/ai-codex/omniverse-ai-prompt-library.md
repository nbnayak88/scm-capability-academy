# OmniVerse AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (OVE-R02). Proposes a constrained supply plan with cost and service shown.

### PR-OVE-001 Explain

```
Role: you assist the Supply Planner at OmniVerse. Use case: Supply Plan Optimiser (AIU-OVE-01). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Supply Planner at OmniVerse. Use case: Supply Plan Optimiser (AIU-OVE-01). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the LNG cargo supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Supply Planner at OmniVerse. Use case: Supply Plan Optimiser (AIU-OVE-01). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Supply Planner at OmniVerse. Use case: Supply Plan Optimiser (AIU-OVE-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Supply Planner at OmniVerse. Use case: Supply Plan Optimiser (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-OVE-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (OVE-R03). Flags months and lines where load exceeds capacity.

### PR-OVE-006 Explain

```
Role: you assist the Capacity Planner at OmniVerse. Use case: Capacity Overload Watcher (AIU-OVE-02). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the Capacity Planner at OmniVerse. Use case: Capacity Overload Watcher (AIU-OVE-02). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the depot replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the Capacity Planner at OmniVerse. Use case: Capacity Overload Watcher (AIU-OVE-02). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the Capacity Planner at OmniVerse. Use case: Capacity Overload Watcher (AIU-OVE-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the Capacity Planner at OmniVerse. Use case: Capacity Overload Watcher (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-OVE-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (OVE-R04). Proposes safety stock from variability and service level, with the method used.

### PR-OVE-011 Explain

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Safety Stock Recommender (AIU-OVE-03). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Safety Stock Recommender (AIU-OVE-03). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the monthly refinery run plan. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Safety Stock Recommender (AIU-OVE-03). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Safety Stock Recommender (AIU-OVE-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Safety Stock Recommender (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-OVE-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (OVE-R04). Lists excess and slow-moving stock with value and owner.

### PR-OVE-016 Explain

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Excess Stock Finder (AIU-OVE-04). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Excess Stock Finder (AIU-OVE-04). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the LNG cargo supply plan. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Excess Stock Finder (AIU-OVE-04). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Excess Stock Finder (AIU-OVE-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Inventory Planner at OmniVerse. Use case: Excess Stock Finder (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-OVE-05 Scenario Builder (Draft)

Owner: Scenario Analyst (OVE-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-OVE-021 Explain

```
Role: you assist the Scenario Analyst at OmniVerse. Use case: Scenario Builder (AIU-OVE-05). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Scenario Analyst at OmniVerse. Use case: Scenario Builder (AIU-OVE-05). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the depot replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Scenario Analyst at OmniVerse. Use case: Scenario Builder (AIU-OVE-05). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniVerse. Use case: Scenario Builder (AIU-OVE-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Scenario Analyst at OmniVerse. Use case: Scenario Builder (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-OVE-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (OVE-R01). Drafts the supply review pack with gaps, risks and options.

### PR-OVE-026 Explain

```
Role: you assist the Head of S&OP at OmniVerse. Use case: Supply Review Pack Drafter (AIU-OVE-06). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Head of S&OP at OmniVerse. Use case: Supply Review Pack Drafter (AIU-OVE-06). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the monthly refinery run plan. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Head of S&OP at OmniVerse. Use case: Supply Review Pack Drafter (AIU-OVE-06). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Head of S&OP at OmniVerse. Use case: Supply Review Pack Drafter (AIU-OVE-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Head of S&OP at OmniVerse. Use case: Supply Review Pack Drafter (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-OVE-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (OVE-A03). Drafts a one-page executive summary of the decisions needed.

### PR-OVE-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniVerse. Use case: Executive Summary Writer (AIU-OVE-07). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniVerse. Use case: Executive Summary Writer (AIU-OVE-07). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the LNG cargo supply plan. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniVerse. Use case: Executive Summary Writer (AIU-OVE-07). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniVerse. Use case: Executive Summary Writer (AIU-OVE-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniVerse. Use case: Executive Summary Writer (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-OVE-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (OVE-R07). Shows where the S&OP plan differs from the budget.

### PR-OVE-036 Explain

```
Role: you assist the Finance Planning Partner at OmniVerse. Use case: Plan-to-Budget Gap Finder (AIU-OVE-08). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Finance Planning Partner at OmniVerse. Use case: Plan-to-Budget Gap Finder (AIU-OVE-08). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the depot replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Finance Planning Partner at OmniVerse. Use case: Plan-to-Budget Gap Finder (AIU-OVE-08). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniVerse. Use case: Plan-to-Budget Gap Finder (AIU-OVE-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniVerse. Use case: Plan-to-Budget Gap Finder (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-OVE-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (OVE-R05). Compares planned and actual lead times and flags drift.

### PR-OVE-041 Explain

```
Role: you assist the Supply Network Modeller at OmniVerse. Use case: Lead Time Drift Detector (AIU-OVE-09). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Supply Network Modeller at OmniVerse. Use case: Lead Time Drift Detector (AIU-OVE-09). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the monthly refinery run plan. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Supply Network Modeller at OmniVerse. Use case: Lead Time Drift Detector (AIU-OVE-09). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniVerse. Use case: Lead Time Drift Detector (AIU-OVE-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniVerse. Use case: Lead Time Drift Detector (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-OVE-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (OVE-R08). Explains in plain words what changed in the released plan.

### PR-OVE-046 Explain

```
Role: you assist the Plant Planning Lead at OmniVerse. Use case: Plan Change Explainer (AIU-OVE-10). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Plant Planning Lead at OmniVerse. Use case: Plan Change Explainer (AIU-OVE-10). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the LNG cargo supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Plant Planning Lead at OmniVerse. Use case: Plan Change Explainer (AIU-OVE-10). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniVerse. Use case: Plan Change Explainer (AIU-OVE-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniVerse. Use case: Plan Change Explainer (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-OVE-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (OVE-R09). Compares execution with the released plan and reports gaps.

### PR-OVE-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniVerse. Use case: Execution Gap Tracker (AIU-OVE-11). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniVerse. Use case: Execution Gap Tracker (AIU-OVE-11). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the depot replenishment plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniVerse. Use case: Execution Gap Tracker (AIU-OVE-11). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniVerse. Use case: Execution Gap Tracker (AIU-OVE-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniVerse. Use case: Execution Gap Tracker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-OVE-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Allocation Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Allocation Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the monthly refinery run plan. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Allocation Fairness Auditor (AIU-OVE-12). Check the draft below against strategic stock obligations, safety limits on tank levels and executive sign-off of the monthly run plan. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Allocation Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Allocation Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
