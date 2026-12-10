# OmniVibe AI prompt library (SCM11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Joule Planning Assistant (Draft)

Owner: Supply Planner (OVC-R03). Answers planning questions and drafts next steps with sources.

### PR-OVC-001 Explain

```
Role: you assist the Supply Planner at OmniVibe. Use case: Joule Planning Assistant (AIU-OVC-01). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Supply Planner at OmniVibe. Use case: Joule Planning Assistant (AIU-OVC-01). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the Joule assistant for merchandisers. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Supply Planner at OmniVibe. Use case: Joule Planning Assistant (AIU-OVC-01). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Supply Planner at OmniVibe. Use case: Joule Planning Assistant (AIU-OVC-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Supply Planner at OmniVibe. Use case: Joule Planning Assistant (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

## AIU-OVC-02 Shortage Resolution Agent (Recommend)

Owner: AI Agent Owner (OVC-A01). Finds options to fix a shortage: other stock, suppliers or dates.

### PR-OVC-006 Explain

```
Role: you assist the AI Agent Owner at OmniVibe. Use case: Shortage Resolution Agent (AIU-OVC-02). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the AI Agent Owner at OmniVibe. Use case: Shortage Resolution Agent (AIU-OVC-02). Using only the approved inputs below, draft the output for consumer electronics and accessories for the returns routing assistant. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the AI Agent Owner at OmniVibe. Use case: Shortage Resolution Agent (AIU-OVC-02). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniVibe. Use case: Shortage Resolution Agent (AIU-OVC-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the AI Agent Owner at OmniVibe. Use case: Shortage Resolution Agent (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OVC-03 Purchase Suggestion Agent (Recommend)

Owner: Buyer (OVC-R04). Proposes purchase orders within agreed limits.

### PR-OVC-011 Explain

```
Role: you assist the Buyer at OmniVibe. Use case: Purchase Suggestion Agent (AIU-OVC-03). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Buyer at OmniVibe. Use case: Purchase Suggestion Agent (AIU-OVC-03). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Buyer at OmniVibe. Use case: Purchase Suggestion Agent (AIU-OVC-03). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Buyer at OmniVibe. Use case: Purchase Suggestion Agent (AIU-OVC-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Buyer at OmniVibe. Use case: Purchase Suggestion Agent (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-OVC-04 Exception Triage Agent (Recommend)

Owner: Supply Planner (OVC-R03). Sorts planning exceptions by impact and suggests owners.

### PR-OVC-016 Explain

```
Role: you assist the Supply Planner at OmniVibe. Use case: Exception Triage Agent (AIU-OVC-04). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Supply Planner at OmniVibe. Use case: Exception Triage Agent (AIU-OVC-04). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the Joule assistant for merchandisers. Mark anything you are unsure of.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Supply Planner at OmniVibe. Use case: Exception Triage Agent (AIU-OVC-04). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Supply Planner at OmniVibe. Use case: Exception Triage Agent (AIU-OVC-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Supply Planner at OmniVibe. Use case: Exception Triage Agent (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

## AIU-OVC-05 Supplier Delay Agent (Draft)

Owner: Buyer (OVC-R04). Drafts a message to a late supplier with facts.

### PR-OVC-021 Explain

```
Role: you assist the Buyer at OmniVibe. Use case: Supplier Delay Agent (AIU-OVC-05). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Buyer at OmniVibe. Use case: Supplier Delay Agent (AIU-OVC-05). Using only the approved inputs below, draft the output for consumer electronics and accessories for the returns routing assistant. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Buyer at OmniVibe. Use case: Supplier Delay Agent (AIU-OVC-05). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Buyer at OmniVibe. Use case: Supplier Delay Agent (AIU-OVC-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Buyer at OmniVibe. Use case: Supplier Delay Agent (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

## AIU-OVC-06 Document Reader (Recommend)

Owner: Supply Chain Data Owner (OVC-R07). Reads supplier confirmations and fills fields with references.

### PR-OVC-026 Explain

```
Role: you assist the Supply Chain Data Owner at OmniVibe. Use case: Document Reader (AIU-OVC-06). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Supply Chain Data Owner at OmniVibe. Use case: Document Reader (AIU-OVC-06). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Supply Chain Data Owner at OmniVibe. Use case: Document Reader (AIU-OVC-06). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Supply Chain Data Owner at OmniVibe. Use case: Document Reader (AIU-OVC-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Supply Chain Data Owner at OmniVibe. Use case: Document Reader (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

## AIU-OVC-07 Agent Boundary Checker (Monitor)

Owner: AI Controls Analyst (OVC-R09). Checks every agent action against its limits.

### PR-OVC-031 Explain

```
Role: you assist the AI Controls Analyst at OmniVibe. Use case: Agent Boundary Checker (AIU-OVC-07). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the AI Controls Analyst at OmniVibe. Use case: Agent Boundary Checker (AIU-OVC-07). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the Joule assistant for merchandisers. Mark anything you are unsure of.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the AI Controls Analyst at OmniVibe. Use case: Agent Boundary Checker (AIU-OVC-07). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the AI Controls Analyst at OmniVibe. Use case: Agent Boundary Checker (AIU-OVC-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the AI Controls Analyst at OmniVibe. Use case: Agent Boundary Checker (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

## AIU-OVC-08 AI Accuracy Monitor (Monitor)

Owner: AI Evaluation Analyst (OVC-R06). Tracks accuracy and drift for each AI use.

### PR-OVC-036 Explain

```
Role: you assist the AI Evaluation Analyst at OmniVibe. Use case: AI Accuracy Monitor (AIU-OVC-08). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the AI Evaluation Analyst at OmniVibe. Use case: AI Accuracy Monitor (AIU-OVC-08). Using only the approved inputs below, draft the output for consumer electronics and accessories for the returns routing assistant. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the AI Evaluation Analyst at OmniVibe. Use case: AI Accuracy Monitor (AIU-OVC-08). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the AI Evaluation Analyst at OmniVibe. Use case: AI Accuracy Monitor (AIU-OVC-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the AI Evaluation Analyst at OmniVibe. Use case: AI Accuracy Monitor (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

## AIU-OVC-09 Override Pattern Finder (Monitor)

Owner: Supply Chain AI Product Owner (OVC-R02). Finds where users often override AI suggestions.

### PR-OVC-041 Explain

```
Role: you assist the Supply Chain AI Product Owner at OmniVibe. Use case: Override Pattern Finder (AIU-OVC-09). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Supply Chain AI Product Owner at OmniVibe. Use case: Override Pattern Finder (AIU-OVC-09). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Supply Chain AI Product Owner at OmniVibe. Use case: Override Pattern Finder (AIU-OVC-09). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Supply Chain AI Product Owner at OmniVibe. Use case: Override Pattern Finder (AIU-OVC-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Supply Chain AI Product Owner at OmniVibe. Use case: Override Pattern Finder (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

## AIU-OVC-10 AI Value Narrator (Draft)

Owner: AI Insight Steward (OVC-A03). Explains AI value and incidents in plain words each month.

### PR-OVC-046 Explain

```
Role: you assist the AI Insight Steward at OmniVibe. Use case: AI Value Narrator (AIU-OVC-10). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the AI Insight Steward at OmniVibe. Use case: AI Value Narrator (AIU-OVC-10). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the Joule assistant for merchandisers. Mark anything you are unsure of.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the AI Insight Steward at OmniVibe. Use case: AI Value Narrator (AIU-OVC-10). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the AI Insight Steward at OmniVibe. Use case: AI Value Narrator (AIU-OVC-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the AI Insight Steward at OmniVibe. Use case: AI Value Narrator (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

## AIU-OVC-11 Adoption Coach (Draft)

Owner: AI Change and Adoption Lead (OVC-R08). Drafts short how-to tips from real usage.

### PR-OVC-051 Explain

```
Role: you assist the AI Change and Adoption Lead at OmniVibe. Use case: Adoption Coach (AIU-OVC-11). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the AI Change and Adoption Lead at OmniVibe. Use case: Adoption Coach (AIU-OVC-11). Using only the approved inputs below, draft the output for consumer electronics and accessories for the returns routing assistant. Mark anything you are unsure of.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the AI Change and Adoption Lead at OmniVibe. Use case: Adoption Coach (AIU-OVC-11). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the AI Change and Adoption Lead at OmniVibe. Use case: Adoption Coach (AIU-OVC-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the AI Change and Adoption Lead at OmniVibe. Use case: Adoption Coach (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

## AIU-OVC-12 AI Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether AI treats regions, customers and suppliers fairly.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: AI Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: AI Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment agent. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: AI Fairness Auditor (AIU-OVC-12). Check the draft below against buying budgets, customer data privacy and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: AI Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: AI Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
