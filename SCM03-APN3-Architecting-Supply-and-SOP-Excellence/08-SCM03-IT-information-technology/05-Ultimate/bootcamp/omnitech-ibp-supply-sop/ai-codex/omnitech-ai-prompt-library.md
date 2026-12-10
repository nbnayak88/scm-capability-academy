# OmniTech AI prompt library (SCM03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Supply Plan Optimiser (Recommend)

Owner: Supply Planner (OTS-R02). Proposes a constrained supply plan with cost and service shown.

### PR-OTS-001 Explain

```
Role: you assist the Supply Planner at OmniTech. Use case: Supply Plan Optimiser (AIU-OTS-01). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Supply Planner at OmniTech. Use case: Supply Plan Optimiser (AIU-OTS-01). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Supply Planner at OmniTech. Use case: Supply Plan Optimiser (AIU-OTS-01). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Supply Planner at OmniTech. Use case: Supply Plan Optimiser (AIU-OTS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Supply Planner at OmniTech. Use case: Supply Plan Optimiser (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. The supply planner accepts each run.

Human check: Supply Planner reviews the output before any use.

## AIU-OTS-02 Capacity Overload Watcher (Monitor)

Owner: Capacity Planner (OTS-R03). Flags months and lines where load exceeds capacity.

### PR-OTS-006 Explain

```
Role: you assist the Capacity Planner at OmniTech. Use case: Capacity Overload Watcher (AIU-OTS-02). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the Capacity Planner at OmniTech. Use case: Capacity Overload Watcher (AIU-OTS-02). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the Capacity Planner at OmniTech. Use case: Capacity Overload Watcher (AIU-OTS-02). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the Capacity Planner at OmniTech. Use case: Capacity Overload Watcher (AIU-OTS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the Capacity Planner at OmniTech. Use case: Capacity Overload Watcher (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change capacity. Flags only; the planner decides.

Human check: Capacity Planner reviews the output before any use.

## AIU-OTS-03 Safety Stock Recommender (Recommend)

Owner: Inventory Planner (OTS-R04). Proposes safety stock from variability and service level, with the method used.

### PR-OTS-011 Explain

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Recommender (AIU-OTS-03). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Recommender (AIU-OTS-03). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the data centre hardware supply plan. Mark anything you are unsure of.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Recommender (AIU-OTS-03). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Recommender (AIU-OTS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Recommender (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: set targets. The inventory planner approves.

Human check: Inventory Planner reviews the output before any use.

## AIU-OTS-04 Excess Stock Finder (Monitor)

Owner: Inventory Planner (OTS-R04). Lists excess and slow-moving stock with value and owner.

### PR-OTS-016 Explain

```
Role: you assist the Inventory Planner at OmniTech. Use case: Excess Stock Finder (AIU-OTS-04). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Inventory Planner at OmniTech. Use case: Excess Stock Finder (AIU-OTS-04). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts supply plan. Mark anything you are unsure of.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Inventory Planner at OmniTech. Use case: Excess Stock Finder (AIU-OTS-04). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Inventory Planner at OmniTech. Use case: Excess Stock Finder (AIU-OTS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Inventory Planner at OmniTech. Use case: Excess Stock Finder (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: write off stock. Reports only.

Human check: Inventory Planner reviews the output before any use.

## AIU-OTS-05 Scenario Builder (Draft)

Owner: Scenario Analyst (OTS-R06). Builds what-if scenarios from stated assumptions and compares them.

### PR-OTS-021 Explain

```
Role: you assist the Scenario Analyst at OmniTech. Use case: Scenario Builder (AIU-OTS-05). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Scenario Analyst at OmniTech. Use case: Scenario Builder (AIU-OTS-05). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device supply plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Scenario Analyst at OmniTech. Use case: Scenario Builder (AIU-OTS-05). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Scenario Analyst at OmniTech. Use case: Scenario Builder (AIU-OTS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Scenario Analyst at OmniTech. Use case: Scenario Builder (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a scenario. The analyst checks assumptions.

Human check: Scenario Analyst reviews the output before any use.

## AIU-OTS-06 Supply Review Pack Drafter (Draft)

Owner: Head of S&OP (OTS-R01). Drafts the supply review pack with gaps, risks and options.

### PR-OTS-026 Explain

```
Role: you assist the Head of S&OP at OmniTech. Use case: Supply Review Pack Drafter (AIU-OTS-06). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Head of S&OP at OmniTech. Use case: Supply Review Pack Drafter (AIU-OTS-06). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the data centre hardware supply plan. Mark anything you are unsure of.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Head of S&OP at OmniTech. Use case: Supply Review Pack Drafter (AIU-OTS-06). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Head of S&OP at OmniTech. Use case: Supply Review Pack Drafter (AIU-OTS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Head of S&OP at OmniTech. Use case: Supply Review Pack Drafter (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree the response. The head of S&OP checks before sharing.

Human check: Head of S&OP reviews the output before any use.

## AIU-OTS-07 Executive Summary Writer (Draft)

Owner: AI S&OP Insight Steward (OTS-A03). Drafts a one-page executive summary of the decisions needed.

### PR-OTS-031 Explain

```
Role: you assist the AI S&OP Insight Steward at OmniTech. Use case: Executive Summary Writer (AIU-OTS-07). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the AI S&OP Insight Steward at OmniTech. Use case: Executive Summary Writer (AIU-OTS-07). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts supply plan. Mark anything you are unsure of.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the AI S&OP Insight Steward at OmniTech. Use case: Executive Summary Writer (AIU-OTS-07). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the AI S&OP Insight Steward at OmniTech. Use case: Executive Summary Writer (AIU-OTS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the AI S&OP Insight Steward at OmniTech. Use case: Executive Summary Writer (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make a decision. Uses supplied data only; a person checks.

Human check: AI S&OP Insight Steward reviews the output before any use.

## AIU-OTS-08 Plan-to-Budget Gap Finder (Monitor)

Owner: Finance Planning Partner (OTS-R07). Shows where the S&OP plan differs from the budget.

### PR-OTS-036 Explain

```
Role: you assist the Finance Planning Partner at OmniTech. Use case: Plan-to-Budget Gap Finder (AIU-OTS-08). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Finance Planning Partner at OmniTech. Use case: Plan-to-Budget Gap Finder (AIU-OTS-08). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Finance Planning Partner at OmniTech. Use case: Plan-to-Budget Gap Finder (AIU-OTS-08). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Finance Planning Partner at OmniTech. Use case: Plan-to-Budget Gap Finder (AIU-OTS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Finance Planning Partner at OmniTech. Use case: Plan-to-Budget Gap Finder (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the budget. Reports only.

Human check: Finance Planning Partner reviews the output before any use.

## AIU-OTS-09 Lead Time Drift Detector (Monitor)

Owner: Supply Network Modeller (OTS-R05). Compares planned and actual lead times and flags drift.

### PR-OTS-041 Explain

```
Role: you assist the Supply Network Modeller at OmniTech. Use case: Lead Time Drift Detector (AIU-OTS-09). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Supply Network Modeller at OmniTech. Use case: Lead Time Drift Detector (AIU-OTS-09). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the data centre hardware supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Supply Network Modeller at OmniTech. Use case: Lead Time Drift Detector (AIU-OTS-09). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Supply Network Modeller at OmniTech. Use case: Lead Time Drift Detector (AIU-OTS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Supply Network Modeller at OmniTech. Use case: Lead Time Drift Detector (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the modeller fixes.

Human check: Supply Network Modeller reviews the output before any use.

## AIU-OTS-10 Plan Change Explainer (Draft)

Owner: Plant Planning Lead (OTS-R08). Explains in plain words what changed in the released plan.

### PR-OTS-046 Explain

```
Role: you assist the Plant Planning Lead at OmniTech. Use case: Plan Change Explainer (AIU-OTS-10). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Plant Planning Lead at OmniTech. Use case: Plan Change Explainer (AIU-OTS-10). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts supply plan. Mark anything you are unsure of.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Plant Planning Lead at OmniTech. Use case: Plan Change Explainer (AIU-OTS-10). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Plant Planning Lead at OmniTech. Use case: Plan Change Explainer (AIU-OTS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Plant Planning Lead at OmniTech. Use case: Plan Change Explainer (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a plan. A person sends.

Human check: Plant Planning Lead reviews the output before any use.

## AIU-OTS-11 Execution Gap Tracker (Monitor)

Owner: S&OP Controls Analyst (OTS-R09). Compares execution with the released plan and reports gaps.

### PR-OTS-051 Explain

```
Role: you assist the S&OP Controls Analyst at OmniTech. Use case: Execution Gap Tracker (AIU-OTS-11). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the S&OP Controls Analyst at OmniTech. Use case: Execution Gap Tracker (AIU-OTS-11). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the S&OP Controls Analyst at OmniTech. Use case: Execution Gap Tracker (AIU-OTS-11). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the S&OP Controls Analyst at OmniTech. Use case: Execution Gap Tracker (AIU-OTS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the S&OP Controls Analyst at OmniTech. Use case: Execution Gap Tracker (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change execution. Reports only.

Human check: S&OP Controls Analyst reviews the output before any use.

## AIU-OTS-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether allocation rules treat regions and customers as agreed.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the data centre hardware supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Check the draft below against contract-backed capacity, component allocation rules and sign-off by technology and finance. List each problem with the line it affects.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change allocation. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
