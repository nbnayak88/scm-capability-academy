# OmniCapital AI prompt library (SCM11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Joule Planning Assistant (Draft)

Owner: Supply Planner (OCF-R03). Answers planning questions and drafts next steps with sources.

### PR-OCF-001 Explain

```
Role: you assist the Supply Planner at OmniCapital. Use case: Joule Planning Assistant (AIU-OCF-01). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Supply Planner at OmniCapital. Use case: Joule Planning Assistant (AIU-OCF-01). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the Joule assistant for operations. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Supply Planner at OmniCapital. Use case: Joule Planning Assistant (AIU-OCF-01). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Supply Planner at OmniCapital. Use case: Joule Planning Assistant (AIU-OCF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Supply Planner at OmniCapital. Use case: Joule Planning Assistant (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

## AIU-OCF-02 Shortage Resolution Agent (Recommend)

Owner: AI Agent Owner (OCF-A01). Finds options to fix a shortage: other stock, suppliers or dates.

### PR-OCF-006 Explain

```
Role: you assist the AI Agent Owner at OmniCapital. Use case: Shortage Resolution Agent (AIU-OCF-02). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Agent Owner at OmniCapital. Use case: Shortage Resolution Agent (AIU-OCF-02). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier risk assistant. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Agent Owner at OmniCapital. Use case: Shortage Resolution Agent (AIU-OCF-02). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniCapital. Use case: Shortage Resolution Agent (AIU-OCF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Agent Owner at OmniCapital. Use case: Shortage Resolution Agent (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OCF-03 Purchase Suggestion Agent (Recommend)

Owner: Buyer (OCF-R04). Proposes purchase orders within agreed limits.

### PR-OCF-011 Explain

```
Role: you assist the Buyer at OmniCapital. Use case: Purchase Suggestion Agent (AIU-OCF-03). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Buyer at OmniCapital. Use case: Purchase Suggestion Agent (AIU-OCF-03). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card stock agent. Mark anything you are unsure of.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Buyer at OmniCapital. Use case: Purchase Suggestion Agent (AIU-OCF-03). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Buyer at OmniCapital. Use case: Purchase Suggestion Agent (AIU-OCF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Buyer at OmniCapital. Use case: Purchase Suggestion Agent (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-OCF-04 Exception Triage Agent (Recommend)

Owner: Supply Planner (OCF-R03). Sorts planning exceptions by impact and suggests owners.

### PR-OCF-016 Explain

```
Role: you assist the Supply Planner at OmniCapital. Use case: Exception Triage Agent (AIU-OCF-04). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Supply Planner at OmniCapital. Use case: Exception Triage Agent (AIU-OCF-04). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the Joule assistant for operations. Mark anything you are unsure of.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Supply Planner at OmniCapital. Use case: Exception Triage Agent (AIU-OCF-04). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Supply Planner at OmniCapital. Use case: Exception Triage Agent (AIU-OCF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Supply Planner at OmniCapital. Use case: Exception Triage Agent (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

## AIU-OCF-05 Supplier Delay Agent (Draft)

Owner: Buyer (OCF-R04). Drafts a message to a late supplier with facts.

### PR-OCF-021 Explain

```
Role: you assist the Buyer at OmniCapital. Use case: Supplier Delay Agent (AIU-OCF-05). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Buyer at OmniCapital. Use case: Supplier Delay Agent (AIU-OCF-05). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier risk assistant. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Buyer at OmniCapital. Use case: Supplier Delay Agent (AIU-OCF-05). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Buyer at OmniCapital. Use case: Supplier Delay Agent (AIU-OCF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Buyer at OmniCapital. Use case: Supplier Delay Agent (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

## AIU-OCF-06 Document Reader (Recommend)

Owner: Supply Chain Data Owner (OCF-R07). Reads supplier confirmations and fills fields with references.

### PR-OCF-026 Explain

```
Role: you assist the Supply Chain Data Owner at OmniCapital. Use case: Document Reader (AIU-OCF-06). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Supply Chain Data Owner at OmniCapital. Use case: Document Reader (AIU-OCF-06). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card stock agent. Mark anything you are unsure of.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Supply Chain Data Owner at OmniCapital. Use case: Document Reader (AIU-OCF-06). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Supply Chain Data Owner at OmniCapital. Use case: Document Reader (AIU-OCF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Supply Chain Data Owner at OmniCapital. Use case: Document Reader (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

## AIU-OCF-07 Agent Boundary Checker (Monitor)

Owner: AI Controls Analyst (OCF-R09). Checks every agent action against its limits.

### PR-OCF-031 Explain

```
Role: you assist the AI Controls Analyst at OmniCapital. Use case: Agent Boundary Checker (AIU-OCF-07). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the AI Controls Analyst at OmniCapital. Use case: Agent Boundary Checker (AIU-OCF-07). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the Joule assistant for operations. Mark anything you are unsure of.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the AI Controls Analyst at OmniCapital. Use case: Agent Boundary Checker (AIU-OCF-07). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the AI Controls Analyst at OmniCapital. Use case: Agent Boundary Checker (AIU-OCF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the AI Controls Analyst at OmniCapital. Use case: Agent Boundary Checker (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

## AIU-OCF-08 AI Accuracy Monitor (Monitor)

Owner: AI Evaluation Analyst (OCF-R06). Tracks accuracy and drift for each AI use.

### PR-OCF-036 Explain

```
Role: you assist the AI Evaluation Analyst at OmniCapital. Use case: AI Accuracy Monitor (AIU-OCF-08). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the AI Evaluation Analyst at OmniCapital. Use case: AI Accuracy Monitor (AIU-OCF-08). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier risk assistant. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the AI Evaluation Analyst at OmniCapital. Use case: AI Accuracy Monitor (AIU-OCF-08). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the AI Evaluation Analyst at OmniCapital. Use case: AI Accuracy Monitor (AIU-OCF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the AI Evaluation Analyst at OmniCapital. Use case: AI Accuracy Monitor (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

## AIU-OCF-09 Override Pattern Finder (Monitor)

Owner: Supply Chain AI Product Owner (OCF-R02). Finds where users often override AI suggestions.

### PR-OCF-041 Explain

```
Role: you assist the Supply Chain AI Product Owner at OmniCapital. Use case: Override Pattern Finder (AIU-OCF-09). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Supply Chain AI Product Owner at OmniCapital. Use case: Override Pattern Finder (AIU-OCF-09). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card stock agent. Mark anything you are unsure of.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Supply Chain AI Product Owner at OmniCapital. Use case: Override Pattern Finder (AIU-OCF-09). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Supply Chain AI Product Owner at OmniCapital. Use case: Override Pattern Finder (AIU-OCF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Supply Chain AI Product Owner at OmniCapital. Use case: Override Pattern Finder (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

## AIU-OCF-10 AI Value Narrator (Draft)

Owner: AI Insight Steward (OCF-A03). Explains AI value and incidents in plain words each month.

### PR-OCF-046 Explain

```
Role: you assist the AI Insight Steward at OmniCapital. Use case: AI Value Narrator (AIU-OCF-10). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the AI Insight Steward at OmniCapital. Use case: AI Value Narrator (AIU-OCF-10). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the Joule assistant for operations. Mark anything you are unsure of.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the AI Insight Steward at OmniCapital. Use case: AI Value Narrator (AIU-OCF-10). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the AI Insight Steward at OmniCapital. Use case: AI Value Narrator (AIU-OCF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the AI Insight Steward at OmniCapital. Use case: AI Value Narrator (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

## AIU-OCF-11 Adoption Coach (Draft)

Owner: AI Change and Adoption Lead (OCF-R08). Drafts short how-to tips from real usage.

### PR-OCF-051 Explain

```
Role: you assist the AI Change and Adoption Lead at OmniCapital. Use case: Adoption Coach (AIU-OCF-11). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the AI Change and Adoption Lead at OmniCapital. Use case: Adoption Coach (AIU-OCF-11). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier risk assistant. Mark anything you are unsure of.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the AI Change and Adoption Lead at OmniCapital. Use case: Adoption Coach (AIU-OCF-11). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the AI Change and Adoption Lead at OmniCapital. Use case: Adoption Coach (AIU-OCF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the AI Change and Adoption Lead at OmniCapital. Use case: Adoption Coach (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

## AIU-OCF-12 AI Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether AI treats regions, customers and suppliers fairly.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: AI Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: AI Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card stock agent. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: AI Fairness Auditor (AIU-OCF-12). Check the draft below against financial regulator AI rules, customer data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: AI Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: AI Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
