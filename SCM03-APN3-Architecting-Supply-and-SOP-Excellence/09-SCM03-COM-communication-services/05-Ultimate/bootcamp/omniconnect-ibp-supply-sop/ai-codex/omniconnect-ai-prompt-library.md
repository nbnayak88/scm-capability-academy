# OmniConnect AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (OCN-R02). Proposes a constrained supply plan with cost and service shown.

### PR-OCN-001 Explain

```
Role: you assist the Supply Planner at OmniConnect. Use case: Supply Plan Optimiser (AIU-OCN-01). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Supply Planner at OmniConnect. Use case: Supply Plan Optimiser (AIU-OCN-01). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the SIM and router supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Supply Planner at OmniConnect. Use case: Supply Plan Optimiser (AIU-OCN-01). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Supply Planner at OmniConnect. Use case: Supply Plan Optimiser (AIU-OCN-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Supply Planner at OmniConnect. Use case: Supply Plan Optimiser (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-OCN-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (OCN-R03). Flags months and lines where load exceeds capacity.

### PR-OCN-006 Explain

```
Role: you assist the Capacity Planner at OmniConnect. Use case: Capacity Overload Watcher (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Capacity Planner at OmniConnect. Use case: Capacity Overload Watcher (AIU-OCN-02). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Capacity Planner at OmniConnect. Use case: Capacity Overload Watcher (AIU-OCN-02). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Capacity Planner at OmniConnect. Use case: Capacity Overload Watcher (AIU-OCN-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Capacity Planner at OmniConnect. Use case: Capacity Overload Watcher (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-OCN-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (OCN-R04). Proposes safety stock from variability and service level, with the method used.

### PR-OCN-011 Explain

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Safety Stock Recommender (AIU-OCN-03). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Safety Stock Recommender (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device supply plan for the launch. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Safety Stock Recommender (AIU-OCN-03). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Safety Stock Recommender (AIU-OCN-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Safety Stock Recommender (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-OCN-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (OCN-R04). Lists excess and slow-moving stock with value and owner.

### PR-OCN-016 Explain

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Excess Stock Finder (AIU-OCN-04). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Excess Stock Finder (AIU-OCN-04). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the SIM and router supply plan. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Excess Stock Finder (AIU-OCN-04). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Excess Stock Finder (AIU-OCN-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Inventory Planner at OmniConnect. Use case: Excess Stock Finder (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-OCN-05 Scenario Builder (Draft)

Owner: Scenario Analyst (OCN-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-OCN-021 Explain

```
Role: you assist the Scenario Analyst at OmniConnect. Use case: Scenario Builder (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Scenario Analyst at OmniConnect. Use case: Scenario Builder (AIU-OCN-05). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment supply plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Scenario Analyst at OmniConnect. Use case: Scenario Builder (AIU-OCN-05). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniConnect. Use case: Scenario Builder (AIU-OCN-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Scenario Analyst at OmniConnect. Use case: Scenario Builder (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-OCN-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (OCN-R01). Drafts the supply review pack with gaps, risks and options.

### PR-OCN-026 Explain

```
Role: you assist the Head of S&OP at OmniConnect. Use case: Supply Review Pack Drafter (AIU-OCN-06). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Head of S&OP at OmniConnect. Use case: Supply Review Pack Drafter (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device supply plan for the launch. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Head of S&OP at OmniConnect. Use case: Supply Review Pack Drafter (AIU-OCN-06). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Head of S&OP at OmniConnect. Use case: Supply Review Pack Drafter (AIU-OCN-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Head of S&OP at OmniConnect. Use case: Supply Review Pack Drafter (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-OCN-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (OCN-A03). Drafts a one-page executive summary of the decisions needed.

### PR-OCN-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniConnect. Use case: Executive Summary Writer (AIU-OCN-07). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniConnect. Use case: Executive Summary Writer (AIU-OCN-07). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the SIM and router supply plan. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniConnect. Use case: Executive Summary Writer (AIU-OCN-07). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniConnect. Use case: Executive Summary Writer (AIU-OCN-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniConnect. Use case: Executive Summary Writer (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-OCN-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (OCN-R07). Shows where the S&OP plan differs from the budget.

### PR-OCN-036 Explain

```
Role: you assist the Finance Planning Partner at OmniConnect. Use case: Plan-to-Budget Gap Finder (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the Finance Planning Partner at OmniConnect. Use case: Plan-to-Budget Gap Finder (AIU-OCN-08). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the Finance Planning Partner at OmniConnect. Use case: Plan-to-Budget Gap Finder (AIU-OCN-08). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniConnect. Use case: Plan-to-Budget Gap Finder (AIU-OCN-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniConnect. Use case: Plan-to-Budget Gap Finder (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-OCN-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (OCN-R05). Compares planned and actual lead times and flags drift.

### PR-OCN-041 Explain

```
Role: you assist the Supply Network Modeller at OmniConnect. Use case: Lead Time Drift Detector (AIU-OCN-09). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Supply Network Modeller at OmniConnect. Use case: Lead Time Drift Detector (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device supply plan for the launch. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Supply Network Modeller at OmniConnect. Use case: Lead Time Drift Detector (AIU-OCN-09). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniConnect. Use case: Lead Time Drift Detector (AIU-OCN-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniConnect. Use case: Lead Time Drift Detector (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-OCN-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (OCN-R08). Explains in plain words what changed in the released plan.

### PR-OCN-046 Explain

```
Role: you assist the Plant Planning Lead at OmniConnect. Use case: Plan Change Explainer (AIU-OCN-10). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Plant Planning Lead at OmniConnect. Use case: Plan Change Explainer (AIU-OCN-10). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the SIM and router supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Plant Planning Lead at OmniConnect. Use case: Plan Change Explainer (AIU-OCN-10). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniConnect. Use case: Plan Change Explainer (AIU-OCN-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniConnect. Use case: Plan Change Explainer (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-OCN-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (OCN-R09). Compares execution with the released plan and reports gaps.

### PR-OCN-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniConnect. Use case: Execution Gap Tracker (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniConnect. Use case: Execution Gap Tracker (AIU-OCN-11). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniConnect. Use case: Execution Gap Tracker (AIU-OCN-11). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniConnect. Use case: Execution Gap Tracker (AIU-OCN-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniConnect. Use case: Execution Gap Tracker (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-OCN-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Allocation Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Allocation Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device supply plan for the launch. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Allocation Fairness Auditor (AIU-OCN-12). Check the draft below against launch allocations from makers, rollout milestones and sign-off by retail and network heads. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Allocation Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Allocation Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
