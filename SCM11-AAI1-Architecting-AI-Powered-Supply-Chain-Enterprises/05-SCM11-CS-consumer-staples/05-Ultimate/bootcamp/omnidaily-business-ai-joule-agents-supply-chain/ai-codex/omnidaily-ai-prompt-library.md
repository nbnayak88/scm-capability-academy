# OmniDaily AI prompt library (SCM11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Joule Planning Assistant (Draft)

Owner: Supply Planner (ODG-R03). Answers planning questions and drafts next steps with sources.

### PR-ODG-001 Explain

```
Role: you assist the Supply Planner at OmniDaily. Use case: Joule Planning Assistant (AIU-ODG-01). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Supply Planner at OmniDaily. Use case: Joule Planning Assistant (AIU-ODG-01). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the Joule assistant for demand planners. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Supply Planner at OmniDaily. Use case: Joule Planning Assistant (AIU-ODG-01). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Supply Planner at OmniDaily. Use case: Joule Planning Assistant (AIU-ODG-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Supply Planner at OmniDaily. Use case: Joule Planning Assistant (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

## AIU-ODG-02 Shortage Resolution Agent (Recommend)

Owner: AI Agent Owner (ODG-A01). Finds options to fix a shortage: other stock, suppliers or dates.

### PR-ODG-006 Explain

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Shortage Resolution Agent (AIU-ODG-02). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Shortage Resolution Agent (AIU-ODG-02). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste reduction assistant. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Shortage Resolution Agent (AIU-ODG-02). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Shortage Resolution Agent (AIU-ODG-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Shortage Resolution Agent (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

## AIU-ODG-03 Purchase Suggestion Agent (Recommend)

Owner: Buyer (ODG-R04). Proposes purchase orders within agreed limits.

### PR-ODG-011 Explain

```
Role: you assist the Buyer at OmniDaily. Use case: Purchase Suggestion Agent (AIU-ODG-03). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Buyer at OmniDaily. Use case: Purchase Suggestion Agent (AIU-ODG-03). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the fresh replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Buyer at OmniDaily. Use case: Purchase Suggestion Agent (AIU-ODG-03). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Buyer at OmniDaily. Use case: Purchase Suggestion Agent (AIU-ODG-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Buyer at OmniDaily. Use case: Purchase Suggestion Agent (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-ODG-04 Exception Triage Agent (Recommend)

Owner: Supply Planner (ODG-R03). Sorts planning exceptions by impact and suggests owners.

### PR-ODG-016 Explain

```
Role: you assist the Supply Planner at OmniDaily. Use case: Exception Triage Agent (AIU-ODG-04). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Supply Planner at OmniDaily. Use case: Exception Triage Agent (AIU-ODG-04). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the Joule assistant for demand planners. Mark anything you are unsure of.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Supply Planner at OmniDaily. Use case: Exception Triage Agent (AIU-ODG-04). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Supply Planner at OmniDaily. Use case: Exception Triage Agent (AIU-ODG-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Supply Planner at OmniDaily. Use case: Exception Triage Agent (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

## AIU-ODG-05 Supplier Delay Agent (Draft)

Owner: Buyer (ODG-R04). Drafts a message to a late supplier with facts.

### PR-ODG-021 Explain

```
Role: you assist the Buyer at OmniDaily. Use case: Supplier Delay Agent (AIU-ODG-05). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Buyer at OmniDaily. Use case: Supplier Delay Agent (AIU-ODG-05). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste reduction assistant. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Buyer at OmniDaily. Use case: Supplier Delay Agent (AIU-ODG-05). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Buyer at OmniDaily. Use case: Supplier Delay Agent (AIU-ODG-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Buyer at OmniDaily. Use case: Supplier Delay Agent (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

## AIU-ODG-06 Document Reader (Recommend)

Owner: Supply Chain Data Owner (ODG-R07). Reads supplier confirmations and fills fields with references.

### PR-ODG-026 Explain

```
Role: you assist the Supply Chain Data Owner at OmniDaily. Use case: Document Reader (AIU-ODG-06). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Supply Chain Data Owner at OmniDaily. Use case: Document Reader (AIU-ODG-06). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the fresh replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Supply Chain Data Owner at OmniDaily. Use case: Document Reader (AIU-ODG-06). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Supply Chain Data Owner at OmniDaily. Use case: Document Reader (AIU-ODG-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Supply Chain Data Owner at OmniDaily. Use case: Document Reader (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

## AIU-ODG-07 Agent Boundary Checker (Monitor)

Owner: AI Controls Analyst (ODG-R09). Checks every agent action against its limits.

### PR-ODG-031 Explain

```
Role: you assist the AI Controls Analyst at OmniDaily. Use case: Agent Boundary Checker (AIU-ODG-07). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the AI Controls Analyst at OmniDaily. Use case: Agent Boundary Checker (AIU-ODG-07). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the Joule assistant for demand planners. Mark anything you are unsure of.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the AI Controls Analyst at OmniDaily. Use case: Agent Boundary Checker (AIU-ODG-07). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the AI Controls Analyst at OmniDaily. Use case: Agent Boundary Checker (AIU-ODG-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the AI Controls Analyst at OmniDaily. Use case: Agent Boundary Checker (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

## AIU-ODG-08 AI Accuracy Monitor (Monitor)

Owner: AI Evaluation Analyst (ODG-R06). Tracks accuracy and drift for each AI use.

### PR-ODG-036 Explain

```
Role: you assist the AI Evaluation Analyst at OmniDaily. Use case: AI Accuracy Monitor (AIU-ODG-08). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the AI Evaluation Analyst at OmniDaily. Use case: AI Accuracy Monitor (AIU-ODG-08). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste reduction assistant. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the AI Evaluation Analyst at OmniDaily. Use case: AI Accuracy Monitor (AIU-ODG-08). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the AI Evaluation Analyst at OmniDaily. Use case: AI Accuracy Monitor (AIU-ODG-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the AI Evaluation Analyst at OmniDaily. Use case: AI Accuracy Monitor (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

## AIU-ODG-09 Override Pattern Finder (Monitor)

Owner: Supply Chain AI Product Owner (ODG-R02). Finds where users often override AI suggestions.

### PR-ODG-041 Explain

```
Role: you assist the Supply Chain AI Product Owner at OmniDaily. Use case: Override Pattern Finder (AIU-ODG-09). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Supply Chain AI Product Owner at OmniDaily. Use case: Override Pattern Finder (AIU-ODG-09). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the fresh replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Supply Chain AI Product Owner at OmniDaily. Use case: Override Pattern Finder (AIU-ODG-09). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Supply Chain AI Product Owner at OmniDaily. Use case: Override Pattern Finder (AIU-ODG-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Supply Chain AI Product Owner at OmniDaily. Use case: Override Pattern Finder (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

## AIU-ODG-10 AI Value Narrator (Draft)

Owner: AI Insight Steward (ODG-A03). Explains AI value and incidents in plain words each month.

### PR-ODG-046 Explain

```
Role: you assist the AI Insight Steward at OmniDaily. Use case: AI Value Narrator (AIU-ODG-10). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the AI Insight Steward at OmniDaily. Use case: AI Value Narrator (AIU-ODG-10). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the Joule assistant for demand planners. Mark anything you are unsure of.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the AI Insight Steward at OmniDaily. Use case: AI Value Narrator (AIU-ODG-10). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the AI Insight Steward at OmniDaily. Use case: AI Value Narrator (AIU-ODG-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the AI Insight Steward at OmniDaily. Use case: AI Value Narrator (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

## AIU-ODG-11 Adoption Coach (Draft)

Owner: AI Change and Adoption Lead (ODG-R08). Drafts short how-to tips from real usage.

### PR-ODG-051 Explain

```
Role: you assist the AI Change and Adoption Lead at OmniDaily. Use case: Adoption Coach (AIU-ODG-11). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the AI Change and Adoption Lead at OmniDaily. Use case: Adoption Coach (AIU-ODG-11). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the waste reduction assistant. Mark anything you are unsure of.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the AI Change and Adoption Lead at OmniDaily. Use case: Adoption Coach (AIU-ODG-11). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the AI Change and Adoption Lead at OmniDaily. Use case: Adoption Coach (AIU-ODG-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the AI Change and Adoption Lead at OmniDaily. Use case: Adoption Coach (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

## AIU-ODG-12 AI Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether AI treats regions, customers and suppliers fairly.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the fresh replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Fairness Auditor (AIU-ODG-12). Check the draft below against food safety decisions kept with people, shelf-life rules and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
