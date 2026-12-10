# OmniTech AI prompt library (SCM01)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Statistical Forecast Assistant (Recommend)

Owner: AI Forecast Model Owner (OTS-A01). Proposes a statistical forecast with the method used, accuracy and bias.

### PR-OTS-001 Explain

```
Role: you assist the AI Forecast Model Owner at OmniTech. Use case: Statistical Forecast Assistant (AIU-OTS-01). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the AI Forecast Model Owner at OmniTech. Use case: Statistical Forecast Assistant (AIU-OTS-01). Using only the approved inputs below, draft the output for customer devices and spare parts for the device and spares availability plan. Mark anything you are unsure of.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the AI Forecast Model Owner at OmniTech. Use case: Statistical Forecast Assistant (AIU-OTS-01). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the AI Forecast Model Owner at OmniTech. Use case: Statistical Forecast Assistant (AIU-OTS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the AI Forecast Model Owner at OmniTech. Use case: Statistical Forecast Assistant (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

## AIU-OTS-02 Demand Sensing Signal Watcher (Monitor)

Owner: AI Exception Signal Reviewer (OTS-A02). Watches recent orders and shipments for shifts from the forecast and flags them with the source.

### PR-OTS-006 Explain

```
Role: you assist the AI Exception Signal Reviewer at OmniTech. Use case: Demand Sensing Signal Watcher (AIU-OTS-02). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Exception Signal Reviewer at OmniTech. Use case: Demand Sensing Signal Watcher (AIU-OTS-02). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the component allocation plan. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Exception Signal Reviewer at OmniTech. Use case: Demand Sensing Signal Watcher (AIU-OTS-02). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Exception Signal Reviewer at OmniTech. Use case: Demand Sensing Signal Watcher (AIU-OTS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Exception Signal Reviewer at OmniTech. Use case: Demand Sensing Signal Watcher (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

## AIU-OTS-03 Supply Constraint Finder (Recommend)

Owner: Supply Planning Manager (OTS-R03). Lists the first constraint that limits supply and the options to relieve it.

### PR-OTS-011 Explain

```
Role: you assist the Supply Planning Manager at OmniTech. Use case: Supply Constraint Finder (AIU-OTS-03). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Supply Planning Manager at OmniTech. Use case: Supply Constraint Finder (AIU-OTS-03). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the quarterly capacity and hardware plan. Mark anything you are unsure of.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Supply Planning Manager at OmniTech. Use case: Supply Constraint Finder (AIU-OTS-03). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Supply Planning Manager at OmniTech. Use case: Supply Constraint Finder (AIU-OTS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Supply Planning Manager at OmniTech. Use case: Supply Constraint Finder (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

## AIU-OTS-04 Safety Stock Proposer (Recommend)

Owner: Inventory Planner (OTS-R04). Proposes safety stock targets from service targets and variability, with the rule used.

### PR-OTS-016 Explain

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Proposer (AIU-OTS-04). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Proposer (AIU-OTS-04). Using only the approved inputs below, draft the output for customer devices and spare parts for the device and spares availability plan. Mark anything you are unsure of.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Proposer (AIU-OTS-04). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Proposer (AIU-OTS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Inventory Planner at OmniTech. Use case: Safety Stock Proposer (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

## AIU-OTS-05 Allocation Impact Checker (Recommend)

Owner: Order Promising Analyst (OTS-R06). Shows which customers and orders receive less under a proposed allocation, and why.

### PR-OTS-021 Explain

```
Role: you assist the Order Promising Analyst at OmniTech. Use case: Allocation Impact Checker (AIU-OTS-05). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Order Promising Analyst at OmniTech. Use case: Allocation Impact Checker (AIU-OTS-05). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the component allocation plan. Mark anything you are unsure of.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Order Promising Analyst at OmniTech. Use case: Allocation Impact Checker (AIU-OTS-05). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Order Promising Analyst at OmniTech. Use case: Allocation Impact Checker (AIU-OTS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Order Promising Analyst at OmniTech. Use case: Allocation Impact Checker (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

## AIU-OTS-06 Scenario Comparator (Draft)

Owner: Financial Planning Partner (OTS-R07). Drafts a side-by-side of plan scenarios with volume, service, stock, cost and cash.

### PR-OTS-026 Explain

```
Role: you assist the Financial Planning Partner at OmniTech. Use case: Scenario Comparator (AIU-OTS-06). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Financial Planning Partner at OmniTech. Use case: Scenario Comparator (AIU-OTS-06). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the quarterly capacity and hardware plan. Mark anything you are unsure of.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Financial Planning Partner at OmniTech. Use case: Scenario Comparator (AIU-OTS-06). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Financial Planning Partner at OmniTech. Use case: Scenario Comparator (AIU-OTS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Financial Planning Partner at OmniTech. Use case: Scenario Comparator (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

## AIU-OTS-07 Executive Review Pack Drafter (Draft)

Owner: Head of Integrated Business Planning (OTS-R01). Drafts the executive review pack with open decisions and owners, labelling estimated figures.

### PR-OTS-031 Explain

```
Role: you assist the Head of Integrated Business Planning at OmniTech. Use case: Executive Review Pack Drafter (AIU-OTS-07). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Head of Integrated Business Planning at OmniTech. Use case: Executive Review Pack Drafter (AIU-OTS-07). Using only the approved inputs below, draft the output for customer devices and spare parts for the device and spares availability plan. Mark anything you are unsure of.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Head of Integrated Business Planning at OmniTech. Use case: Executive Review Pack Drafter (AIU-OTS-07). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Head of Integrated Business Planning at OmniTech. Use case: Executive Review Pack Drafter (AIU-OTS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Head of Integrated Business Planning at OmniTech. Use case: Executive Review Pack Drafter (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

## AIU-OTS-08 Planning Master Data Checker (Monitor)

Owner: Planning Master Data Steward (OTS-R05). Flags missing, stale or odd lead times and capacities before a planning run.

### PR-OTS-036 Explain

```
Role: you assist the Planning Master Data Steward at OmniTech. Use case: Planning Master Data Checker (AIU-OTS-08). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Planning Master Data Steward at OmniTech. Use case: Planning Master Data Checker (AIU-OTS-08). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the component allocation plan. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Planning Master Data Steward at OmniTech. Use case: Planning Master Data Checker (AIU-OTS-08). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Planning Master Data Steward at OmniTech. Use case: Planning Master Data Checker (AIU-OTS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Planning Master Data Steward at OmniTech. Use case: Planning Master Data Checker (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

## AIU-OTS-09 Plan Drift Watcher (Monitor)

Owner: Supply Chain Control Tower Lead (OTS-R12). Compares execution with the released plan and flags drift beyond tolerance.

### PR-OTS-041 Explain

```
Role: you assist the Supply Chain Control Tower Lead at OmniTech. Use case: Plan Drift Watcher (AIU-OTS-09). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Supply Chain Control Tower Lead at OmniTech. Use case: Plan Drift Watcher (AIU-OTS-09). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the quarterly capacity and hardware plan. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Supply Chain Control Tower Lead at OmniTech. Use case: Plan Drift Watcher (AIU-OTS-09). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Supply Chain Control Tower Lead at OmniTech. Use case: Plan Drift Watcher (AIU-OTS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Supply Chain Control Tower Lead at OmniTech. Use case: Plan Drift Watcher (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

## AIU-OTS-10 Planner Question Answerer (Draft)

Owner: AI Planning Insight Steward (OTS-A03). Drafts answers to questions such as why a date moved, using plan data only.

### PR-OTS-046 Explain

```
Role: you assist the AI Planning Insight Steward at OmniTech. Use case: Planner Question Answerer (AIU-OTS-10). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the AI Planning Insight Steward at OmniTech. Use case: Planner Question Answerer (AIU-OTS-10). Using only the approved inputs below, draft the output for customer devices and spare parts for the device and spares availability plan. Mark anything you are unsure of.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the AI Planning Insight Steward at OmniTech. Use case: Planner Question Answerer (AIU-OTS-10). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the AI Planning Insight Steward at OmniTech. Use case: Planner Question Answerer (AIU-OTS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the AI Planning Insight Steward at OmniTech. Use case: Planner Question Answerer (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

## AIU-OTS-11 Override Pattern Narrator (Draft)

Owner: Planning Controls Analyst (OTS-R09). Drafts a monthly reading of manual overrides and their accuracy, with owners.

### PR-OTS-051 Explain

```
Role: you assist the Planning Controls Analyst at OmniTech. Use case: Override Pattern Narrator (AIU-OTS-11). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Planning Controls Analyst at OmniTech. Use case: Override Pattern Narrator (AIU-OTS-11). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the component allocation plan. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Planning Controls Analyst at OmniTech. Use case: Override Pattern Narrator (AIU-OTS-11). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Planning Controls Analyst at OmniTech. Use case: Override Pattern Narrator (AIU-OTS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Planning Controls Analyst at OmniTech. Use case: Override Pattern Narrator (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

## AIU-OTS-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether automated allocation cuts some customers or regions more often than the agreed rules allow.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the quarterly capacity and hardware plan. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Check the draft below against component allocation by contract priority, end-of-life buy limits, export control checks and plan sign-off by the technology and supply chain leads. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Allocation Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
