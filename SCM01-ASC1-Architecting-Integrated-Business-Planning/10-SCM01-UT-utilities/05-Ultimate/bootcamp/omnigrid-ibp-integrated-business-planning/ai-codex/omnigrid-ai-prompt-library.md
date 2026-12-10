# OmniGrid AI prompt library (SCM01)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Statistical Forecast Assistant (Recommend)

Owner: AI Forecast Model Owner (OGU-A01). Proposes a statistical forecast with the method used, accuracy and bias.

### PR-OGU-001 Explain

```
Role: you assist the AI Forecast Model Owner at OmniGrid. Use case: Statistical Forecast Assistant (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the AI Forecast Model Owner at OmniGrid. Use case: Statistical Forecast Assistant (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-response stock plan. Mark anything you are unsure of.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the AI Forecast Model Owner at OmniGrid. Use case: Statistical Forecast Assistant (AIU-OGU-01). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the AI Forecast Model Owner at OmniGrid. Use case: Statistical Forecast Assistant (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the AI Forecast Model Owner at OmniGrid. Use case: Statistical Forecast Assistant (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

## AIU-OGU-02 Demand Sensing Signal Watcher (Monitor)

Owner: AI Exception Signal Reviewer (OGU-A02). Watches recent orders and shipments for shifts from the forecast and flags them with the source.

### PR-OGU-006 Explain

```
Role: you assist the AI Exception Signal Reviewer at OmniGrid. Use case: Demand Sensing Signal Watcher (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the AI Exception Signal Reviewer at OmniGrid. Use case: Demand Sensing Signal Watcher (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter rollout supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the AI Exception Signal Reviewer at OmniGrid. Use case: Demand Sensing Signal Watcher (AIU-OGU-02). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the AI Exception Signal Reviewer at OmniGrid. Use case: Demand Sensing Signal Watcher (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the AI Exception Signal Reviewer at OmniGrid. Use case: Demand Sensing Signal Watcher (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

## AIU-OGU-03 Supply Constraint Finder (Recommend)

Owner: Supply Planning Manager (OGU-R03). Lists the first constraint that limits supply and the options to relieve it.

### PR-OGU-011 Explain

```
Role: you assist the Supply Planning Manager at OmniGrid. Use case: Supply Constraint Finder (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Supply Planning Manager at OmniGrid. Use case: Supply Constraint Finder (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the capital project materials plan. Mark anything you are unsure of.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Supply Planning Manager at OmniGrid. Use case: Supply Constraint Finder (AIU-OGU-03). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Supply Planning Manager at OmniGrid. Use case: Supply Constraint Finder (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Supply Planning Manager at OmniGrid. Use case: Supply Constraint Finder (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

## AIU-OGU-04 Safety Stock Proposer (Recommend)

Owner: Inventory Planner (OGU-R04). Proposes safety stock targets from service targets and variability, with the rule used.

### PR-OGU-016 Explain

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Proposer (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Proposer (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-response stock plan. Mark anything you are unsure of.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Proposer (AIU-OGU-04). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Proposer (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Inventory Planner at OmniGrid. Use case: Safety Stock Proposer (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

## AIU-OGU-05 Allocation Impact Checker (Recommend)

Owner: Order Promising Analyst (OGU-R06). Shows which customers and orders receive less under a proposed allocation, and why.

### PR-OGU-021 Explain

```
Role: you assist the Order Promising Analyst at OmniGrid. Use case: Allocation Impact Checker (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Order Promising Analyst at OmniGrid. Use case: Allocation Impact Checker (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter rollout supply plan. Mark anything you are unsure of.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Order Promising Analyst at OmniGrid. Use case: Allocation Impact Checker (AIU-OGU-05). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Order Promising Analyst at OmniGrid. Use case: Allocation Impact Checker (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Order Promising Analyst at OmniGrid. Use case: Allocation Impact Checker (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

## AIU-OGU-06 Scenario Comparator (Draft)

Owner: Financial Planning Partner (OGU-R07). Drafts a side-by-side of plan scenarios with volume, service, stock, cost and cash.

### PR-OGU-026 Explain

```
Role: you assist the Financial Planning Partner at OmniGrid. Use case: Scenario Comparator (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Financial Planning Partner at OmniGrid. Use case: Scenario Comparator (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the capital project materials plan. Mark anything you are unsure of.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Financial Planning Partner at OmniGrid. Use case: Scenario Comparator (AIU-OGU-06). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Financial Planning Partner at OmniGrid. Use case: Scenario Comparator (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Financial Planning Partner at OmniGrid. Use case: Scenario Comparator (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

## AIU-OGU-07 Executive Review Pack Drafter (Draft)

Owner: Head of Integrated Business Planning (OGU-R01). Drafts the executive review pack with open decisions and owners, labelling estimated figures.

### PR-OGU-031 Explain

```
Role: you assist the Head of Integrated Business Planning at OmniGrid. Use case: Executive Review Pack Drafter (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Head of Integrated Business Planning at OmniGrid. Use case: Executive Review Pack Drafter (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-response stock plan. Mark anything you are unsure of.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Head of Integrated Business Planning at OmniGrid. Use case: Executive Review Pack Drafter (AIU-OGU-07). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Head of Integrated Business Planning at OmniGrid. Use case: Executive Review Pack Drafter (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Head of Integrated Business Planning at OmniGrid. Use case: Executive Review Pack Drafter (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

## AIU-OGU-08 Planning Master Data Checker (Monitor)

Owner: Planning Master Data Steward (OGU-R05). Flags missing, stale or odd lead times and capacities before a planning run.

### PR-OGU-036 Explain

```
Role: you assist the Planning Master Data Steward at OmniGrid. Use case: Planning Master Data Checker (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Planning Master Data Steward at OmniGrid. Use case: Planning Master Data Checker (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter rollout supply plan. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Planning Master Data Steward at OmniGrid. Use case: Planning Master Data Checker (AIU-OGU-08). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Planning Master Data Steward at OmniGrid. Use case: Planning Master Data Checker (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Planning Master Data Steward at OmniGrid. Use case: Planning Master Data Checker (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

## AIU-OGU-09 Plan Drift Watcher (Monitor)

Owner: Supply Chain Control Tower Lead (OGU-R12). Compares execution with the released plan and flags drift beyond tolerance.

### PR-OGU-041 Explain

```
Role: you assist the Supply Chain Control Tower Lead at OmniGrid. Use case: Plan Drift Watcher (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Supply Chain Control Tower Lead at OmniGrid. Use case: Plan Drift Watcher (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the capital project materials plan. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Supply Chain Control Tower Lead at OmniGrid. Use case: Plan Drift Watcher (AIU-OGU-09). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Supply Chain Control Tower Lead at OmniGrid. Use case: Plan Drift Watcher (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Supply Chain Control Tower Lead at OmniGrid. Use case: Plan Drift Watcher (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

## AIU-OGU-10 Planner Question Answerer (Draft)

Owner: AI Planning Insight Steward (OGU-A03). Drafts answers to questions such as why a date moved, using plan data only.

### PR-OGU-046 Explain

```
Role: you assist the AI Planning Insight Steward at OmniGrid. Use case: Planner Question Answerer (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the AI Planning Insight Steward at OmniGrid. Use case: Planner Question Answerer (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the storm-response stock plan. Mark anything you are unsure of.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the AI Planning Insight Steward at OmniGrid. Use case: Planner Question Answerer (AIU-OGU-10). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the AI Planning Insight Steward at OmniGrid. Use case: Planner Question Answerer (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the AI Planning Insight Steward at OmniGrid. Use case: Planner Question Answerer (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

## AIU-OGU-11 Override Pattern Narrator (Draft)

Owner: Planning Controls Analyst (OGU-R09). Drafts a monthly reading of manual overrides and their accuracy, with owners.

### PR-OGU-051 Explain

```
Role: you assist the Planning Controls Analyst at OmniGrid. Use case: Override Pattern Narrator (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Planning Controls Analyst at OmniGrid. Use case: Override Pattern Narrator (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter rollout supply plan. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Planning Controls Analyst at OmniGrid. Use case: Override Pattern Narrator (AIU-OGU-11). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Planning Controls Analyst at OmniGrid. Use case: Override Pattern Narrator (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Planning Controls Analyst at OmniGrid. Use case: Override Pattern Narrator (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

## AIU-OGU-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether automated allocation cuts some customers or regions more often than the agreed rules allow.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the capital project materials plan. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Check the draft below against regulator-approved capital plans, minimum storm stock in every depot, type-tested equipment only and plan sign-off by the investment committee. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Allocation Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
