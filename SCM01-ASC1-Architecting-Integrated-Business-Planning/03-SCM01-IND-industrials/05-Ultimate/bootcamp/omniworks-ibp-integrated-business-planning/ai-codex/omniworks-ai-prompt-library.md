# OmniWorks AI prompt library (SCM01)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Statistical Forecast Assistant (Recommend)

Owner: AI Forecast Model Owner (OW-A01). Proposes a statistical forecast with the method used, accuracy and bias.

### PR-OW-001 Explain

```
Role: you assist the AI Forecast Model Owner at OmniWorks. Use case: Statistical Forecast Assistant (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the AI Forecast Model Owner at OmniWorks. Use case: Statistical Forecast Assistant (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the spare parts availability plan for service. Mark anything you are unsure of.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the AI Forecast Model Owner at OmniWorks. Use case: Statistical Forecast Assistant (AIU-OW-01). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the AI Forecast Model Owner at OmniWorks. Use case: Statistical Forecast Assistant (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the AI Forecast Model Owner at OmniWorks. Use case: Statistical Forecast Assistant (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish the consensus demand. The demand planning manager decides the consensus.

Human check: AI Forecast Model Owner reviews the output before any use.

## AIU-OW-02 Demand Sensing Signal Watcher (Monitor)

Owner: AI Exception Signal Reviewer (OW-A02). Watches recent orders and shipments for shifts from the forecast and flags them with the source.

### PR-OW-006 Explain

```
Role: you assist the AI Exception Signal Reviewer at OmniWorks. Use case: Demand Sensing Signal Watcher (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Exception Signal Reviewer at OmniWorks. Use case: Demand Sensing Signal Watcher (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the long-lead component plan. Mark anything you are unsure of.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Exception Signal Reviewer at OmniWorks. Use case: Demand Sensing Signal Watcher (AIU-OW-02). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Exception Signal Reviewer at OmniWorks. Use case: Demand Sensing Signal Watcher (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Exception Signal Reviewer at OmniWorks. Use case: Demand Sensing Signal Watcher (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the forecast. Flags only; the planner decides.

Human check: AI Exception Signal Reviewer reviews the output before any use.

## AIU-OW-03 Supply Constraint Finder (Recommend)

Owner: Supply Planning Manager (OW-R03). Lists the first constraint that limits supply and the options to relieve it.

### PR-OW-011 Explain

```
Role: you assist the Supply Planning Manager at OmniWorks. Use case: Supply Constraint Finder (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Supply Planning Manager at OmniWorks. Use case: Supply Constraint Finder (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the monthly integrated business plan for machine families. Mark anything you are unsure of.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Supply Planning Manager at OmniWorks. Use case: Supply Constraint Finder (AIU-OW-03). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Supply Planning Manager at OmniWorks. Use case: Supply Constraint Finder (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Supply Planning Manager at OmniWorks. Use case: Supply Constraint Finder (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: commit capacity or overtime. The supply planning manager decides.

Human check: Supply Planning Manager reviews the output before any use.

## AIU-OW-04 Safety Stock Proposer (Recommend)

Owner: Inventory Planner (OW-R04). Proposes safety stock targets from service targets and variability, with the rule used.

### PR-OW-016 Explain

```
Role: you assist the Inventory Planner at OmniWorks. Use case: Safety Stock Proposer (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Inventory Planner at OmniWorks. Use case: Safety Stock Proposer (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the spare parts availability plan for service. Mark anything you are unsure of.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Inventory Planner at OmniWorks. Use case: Safety Stock Proposer (AIU-OW-04). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Inventory Planner at OmniWorks. Use case: Safety Stock Proposer (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Inventory Planner at OmniWorks. Use case: Safety Stock Proposer (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a stock floor. The inventory planner approves each target.

Human check: Inventory Planner reviews the output before any use.

## AIU-OW-05 Allocation Impact Checker (Recommend)

Owner: Order Promising Analyst (OW-R06). Shows which customers and orders receive less under a proposed allocation, and why.

### PR-OW-021 Explain

```
Role: you assist the Order Promising Analyst at OmniWorks. Use case: Allocation Impact Checker (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Order Promising Analyst at OmniWorks. Use case: Allocation Impact Checker (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the long-lead component plan. Mark anything you are unsure of.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Order Promising Analyst at OmniWorks. Use case: Allocation Impact Checker (AIU-OW-05). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Order Promising Analyst at OmniWorks. Use case: Allocation Impact Checker (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Order Promising Analyst at OmniWorks. Use case: Allocation Impact Checker (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: confirm or cut an order. The analyst approves each allocation.

Human check: Order Promising Analyst reviews the output before any use.

## AIU-OW-06 Scenario Comparator (Draft)

Owner: Financial Planning Partner (OW-R07). Drafts a side-by-side of plan scenarios with volume, service, stock, cost and cash.

### PR-OW-026 Explain

```
Role: you assist the Financial Planning Partner at OmniWorks. Use case: Scenario Comparator (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Financial Planning Partner at OmniWorks. Use case: Scenario Comparator (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the monthly integrated business plan for machine families. Mark anything you are unsure of.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Financial Planning Partner at OmniWorks. Use case: Scenario Comparator (AIU-OW-06). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Financial Planning Partner at OmniWorks. Use case: Scenario Comparator (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Financial Planning Partner at OmniWorks. Use case: Scenario Comparator (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: choose a scenario. The executive review decides.

Human check: Financial Planning Partner reviews the output before any use.

## AIU-OW-07 Executive Review Pack Drafter (Draft)

Owner: Head of Integrated Business Planning (OW-R01). Drafts the executive review pack with open decisions and owners, labelling estimated figures.

### PR-OW-031 Explain

```
Role: you assist the Head of Integrated Business Planning at OmniWorks. Use case: Executive Review Pack Drafter (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Head of Integrated Business Planning at OmniWorks. Use case: Executive Review Pack Drafter (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the spare parts availability plan for service. Mark anything you are unsure of.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Head of Integrated Business Planning at OmniWorks. Use case: Executive Review Pack Drafter (AIU-OW-07). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Head of Integrated Business Planning at OmniWorks. Use case: Executive Review Pack Drafter (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Head of Integrated Business Planning at OmniWorks. Use case: Executive Review Pack Drafter (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: record a decision. The head of planning checks before it is shared.

Human check: Head of Integrated Business Planning reviews the output before any use.

## AIU-OW-08 Planning Master Data Checker (Monitor)

Owner: Planning Master Data Steward (OW-R05). Flags missing, stale or odd lead times and capacities before a planning run.

### PR-OW-036 Explain

```
Role: you assist the Planning Master Data Steward at OmniWorks. Use case: Planning Master Data Checker (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Planning Master Data Steward at OmniWorks. Use case: Planning Master Data Checker (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the long-lead component plan. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Planning Master Data Steward at OmniWorks. Use case: Planning Master Data Checker (AIU-OW-08). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Planning Master Data Steward at OmniWorks. Use case: Planning Master Data Checker (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Planning Master Data Steward at OmniWorks. Use case: Planning Master Data Checker (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Alerts only; the steward decides.

Human check: Planning Master Data Steward reviews the output before any use.

## AIU-OW-09 Plan Drift Watcher (Monitor)

Owner: Supply Chain Control Tower Lead (OW-R12). Compares execution with the released plan and flags drift beyond tolerance.

### PR-OW-041 Explain

```
Role: you assist the Supply Chain Control Tower Lead at OmniWorks. Use case: Plan Drift Watcher (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Supply Chain Control Tower Lead at OmniWorks. Use case: Plan Drift Watcher (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the monthly integrated business plan for machine families. Mark anything you are unsure of.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Supply Chain Control Tower Lead at OmniWorks. Use case: Plan Drift Watcher (AIU-OW-09). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Supply Chain Control Tower Lead at OmniWorks. Use case: Plan Drift Watcher (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Supply Chain Control Tower Lead at OmniWorks. Use case: Plan Drift Watcher (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the released plan. Flags only; the owner acts.

Human check: Supply Chain Control Tower Lead reviews the output before any use.

## AIU-OW-10 Planner Question Answerer (Draft)

Owner: AI Planning Insight Steward (OW-A03). Drafts answers to questions such as why a date moved, using plan data only.

### PR-OW-046 Explain

```
Role: you assist the AI Planning Insight Steward at OmniWorks. Use case: Planner Question Answerer (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the AI Planning Insight Steward at OmniWorks. Use case: Planner Question Answerer (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the spare parts availability plan for service. Mark anything you are unsure of.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the AI Planning Insight Steward at OmniWorks. Use case: Planner Question Answerer (AIU-OW-10). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the AI Planning Insight Steward at OmniWorks. Use case: Planner Question Answerer (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the AI Planning Insight Steward at OmniWorks. Use case: Planner Question Answerer (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a new date. Uses plan data only; a person sends.

Human check: AI Planning Insight Steward reviews the output before any use.

## AIU-OW-11 Override Pattern Narrator (Draft)

Owner: Planning Controls Analyst (OW-R09). Drafts a monthly reading of manual overrides and their accuracy, with owners.

### PR-OW-051 Explain

```
Role: you assist the Planning Controls Analyst at OmniWorks. Use case: Override Pattern Narrator (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Planning Controls Analyst at OmniWorks. Use case: Override Pattern Narrator (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the long-lead component plan. Mark anything you are unsure of.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Planning Controls Analyst at OmniWorks. Use case: Override Pattern Narrator (AIU-OW-11). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Planning Controls Analyst at OmniWorks. Use case: Override Pattern Narrator (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Planning Controls Analyst at OmniWorks. Use case: Override Pattern Narrator (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an override. Uses supplied data only; a person checks.

Human check: Planning Controls Analyst reviews the output before any use.

## AIU-OW-12 Allocation Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether automated allocation cuts some customers or regions more often than the agreed rules allow.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Allocation Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Allocation Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the monthly integrated business plan for machine families. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Allocation Fairness Auditor (AIU-OW-12). Check the draft below against frozen planning horizon for configured orders, safety stock for critical spares, engineering release before planning and sign-off in the monthly executive review. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Allocation Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Allocation Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
