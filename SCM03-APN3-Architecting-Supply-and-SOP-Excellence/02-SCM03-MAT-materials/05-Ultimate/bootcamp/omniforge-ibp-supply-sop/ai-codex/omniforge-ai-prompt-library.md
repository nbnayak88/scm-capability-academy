# OmniForge AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (OMF-R02). Proposes a constrained supply plan with cost and service shown.

### PR-OMF-001 Explain

```
Role: you assist the Supply Planner at OmniForge. Use case: Supply Plan Optimiser (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Supply Planner at OmniForge. Use case: Supply Plan Optimiser (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker transfer plan between plants. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Supply Planner at OmniForge. Use case: Supply Plan Optimiser (AIU-OMF-01). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Supply Planner at OmniForge. Use case: Supply Plan Optimiser (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Supply Planner at OmniForge. Use case: Supply Plan Optimiser (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-OMF-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (OMF-R03). Flags months and lines where load exceeds capacity.

### PR-OMF-006 Explain

```
Role: you assist the Capacity Planner at OmniForge. Use case: Capacity Overload Watcher (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Capacity Planner at OmniForge. Use case: Capacity Overload Watcher (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the regional dispatch plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Capacity Planner at OmniForge. Use case: Capacity Overload Watcher (AIU-OMF-02). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Capacity Planner at OmniForge. Use case: Capacity Overload Watcher (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Capacity Planner at OmniForge. Use case: Capacity Overload Watcher (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-OMF-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (OMF-R04). Proposes safety stock from variability and service level, with the method used.

### PR-OMF-011 Explain

```
Role: you assist the Inventory Planner at OmniForge. Use case: Safety Stock Recommender (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Inventory Planner at OmniForge. Use case: Safety Stock Recommender (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly kiln and mill plan. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Inventory Planner at OmniForge. Use case: Safety Stock Recommender (AIU-OMF-03). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Inventory Planner at OmniForge. Use case: Safety Stock Recommender (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Inventory Planner at OmniForge. Use case: Safety Stock Recommender (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-OMF-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (OMF-R04). Lists excess and slow-moving stock with value and owner.

### PR-OMF-016 Explain

```
Role: you assist the Inventory Planner at OmniForge. Use case: Excess Stock Finder (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Inventory Planner at OmniForge. Use case: Excess Stock Finder (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker transfer plan between plants. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Inventory Planner at OmniForge. Use case: Excess Stock Finder (AIU-OMF-04). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Inventory Planner at OmniForge. Use case: Excess Stock Finder (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Inventory Planner at OmniForge. Use case: Excess Stock Finder (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-OMF-05 Scenario Builder (Draft)

Owner: Scenario Analyst (OMF-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-OMF-021 Explain

```
Role: you assist the Scenario Analyst at OmniForge. Use case: Scenario Builder (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Scenario Analyst at OmniForge. Use case: Scenario Builder (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the regional dispatch plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Scenario Analyst at OmniForge. Use case: Scenario Builder (AIU-OMF-05). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniForge. Use case: Scenario Builder (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Scenario Analyst at OmniForge. Use case: Scenario Builder (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-OMF-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (OMF-R01). Drafts the supply review pack with gaps, risks and options.

### PR-OMF-026 Explain

```
Role: you assist the Head of S&OP at OmniForge. Use case: Supply Review Pack Drafter (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Head of S&OP at OmniForge. Use case: Supply Review Pack Drafter (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly kiln and mill plan. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Head of S&OP at OmniForge. Use case: Supply Review Pack Drafter (AIU-OMF-06). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Head of S&OP at OmniForge. Use case: Supply Review Pack Drafter (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Head of S&OP at OmniForge. Use case: Supply Review Pack Drafter (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-OMF-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (OMF-A03). Drafts a one-page executive summary of the decisions needed.

### PR-OMF-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniForge. Use case: Executive Summary Writer (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniForge. Use case: Executive Summary Writer (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker transfer plan between plants. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniForge. Use case: Executive Summary Writer (AIU-OMF-07). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniForge. Use case: Executive Summary Writer (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniForge. Use case: Executive Summary Writer (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-OMF-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (OMF-R07). Shows where the S&OP plan differs from the budget.

### PR-OMF-036 Explain

```
Role: you assist the Finance Planning Partner at OmniForge. Use case: Plan-to-Budget Gap Finder (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Finance Planning Partner at OmniForge. Use case: Plan-to-Budget Gap Finder (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the regional dispatch plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Finance Planning Partner at OmniForge. Use case: Plan-to-Budget Gap Finder (AIU-OMF-08). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniForge. Use case: Plan-to-Budget Gap Finder (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniForge. Use case: Plan-to-Budget Gap Finder (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-OMF-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (OMF-R05). Compares planned and actual lead times and flags drift.

### PR-OMF-041 Explain

```
Role: you assist the Supply Network Modeller at OmniForge. Use case: Lead Time Drift Detector (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Supply Network Modeller at OmniForge. Use case: Lead Time Drift Detector (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly kiln and mill plan. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Supply Network Modeller at OmniForge. Use case: Lead Time Drift Detector (AIU-OMF-09). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniForge. Use case: Lead Time Drift Detector (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniForge. Use case: Lead Time Drift Detector (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-OMF-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (OMF-R08). Explains in plain words what changed in the released plan.

### PR-OMF-046 Explain

```
Role: you assist the Plant Planning Lead at OmniForge. Use case: Plan Change Explainer (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Plant Planning Lead at OmniForge. Use case: Plan Change Explainer (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the clinker transfer plan between plants. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Plant Planning Lead at OmniForge. Use case: Plan Change Explainer (AIU-OMF-10). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniForge. Use case: Plan Change Explainer (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniForge. Use case: Plan Change Explainer (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-OMF-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (OMF-R09). Compares execution with the released plan and reports gaps.

### PR-OMF-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniForge. Use case: Execution Gap Tracker (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniForge. Use case: Execution Gap Tracker (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the regional dispatch plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniForge. Use case: Execution Gap Tracker (AIU-OMF-11). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniForge. Use case: Execution Gap Tracker (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniForge. Use case: Execution Gap Tracker (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-OMF-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Allocation Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Allocation Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the monthly kiln and mill plan. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Allocation Fairness Auditor (AIU-OMF-12). Check the draft below against kiln maintenance windows, regional dispatch limits and executive sign-off of the monthly plan. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Allocation Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Allocation Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
