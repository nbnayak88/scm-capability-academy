# OmniWorks AI prompt library (SCM11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Joule Planning Assistant (Draft)

Owner: Supply Planner (OW-R03). Answers planning questions and drafts next steps with sources.

### PR-OW-001 Explain

```
Role: you assist the Supply Planner at OmniWorks. Use case: Joule Planning Assistant (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Supply Planner at OmniWorks. Use case: Joule Planning Assistant (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the Joule assistant for plant planners. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Supply Planner at OmniWorks. Use case: Joule Planning Assistant (AIU-OW-01). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Supply Planner at OmniWorks. Use case: Joule Planning Assistant (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Supply Planner at OmniWorks. Use case: Joule Planning Assistant (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

## AIU-OW-02 Shortage Resolution Agent (Recommend)

Owner: AI Agent Owner (OW-A01). Finds options to fix a shortage: other stock, suppliers or dates.

### PR-OW-006 Explain

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Shortage Resolution Agent (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Shortage Resolution Agent (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the order promising assistant. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Shortage Resolution Agent (AIU-OW-02). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Shortage Resolution Agent (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Shortage Resolution Agent (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OW-03 Purchase Suggestion Agent (Recommend)

Owner: Buyer (OW-R04). Proposes purchase orders within agreed limits.

### PR-OW-011 Explain

```
Role: you assist the Buyer at OmniWorks. Use case: Purchase Suggestion Agent (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Buyer at OmniWorks. Use case: Purchase Suggestion Agent (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the component shortage agent. Mark anything you are unsure of.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Buyer at OmniWorks. Use case: Purchase Suggestion Agent (AIU-OW-03). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Buyer at OmniWorks. Use case: Purchase Suggestion Agent (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Buyer at OmniWorks. Use case: Purchase Suggestion Agent (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-OW-04 Exception Triage Agent (Recommend)

Owner: Supply Planner (OW-R03). Sorts planning exceptions by impact and suggests owners.

### PR-OW-016 Explain

```
Role: you assist the Supply Planner at OmniWorks. Use case: Exception Triage Agent (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Supply Planner at OmniWorks. Use case: Exception Triage Agent (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the Joule assistant for plant planners. Mark anything you are unsure of.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Supply Planner at OmniWorks. Use case: Exception Triage Agent (AIU-OW-04). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Supply Planner at OmniWorks. Use case: Exception Triage Agent (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Supply Planner at OmniWorks. Use case: Exception Triage Agent (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

## AIU-OW-05 Supplier Delay Agent (Draft)

Owner: Buyer (OW-R04). Drafts a message to a late supplier with facts.

### PR-OW-021 Explain

```
Role: you assist the Buyer at OmniWorks. Use case: Supplier Delay Agent (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Buyer at OmniWorks. Use case: Supplier Delay Agent (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the order promising assistant. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Buyer at OmniWorks. Use case: Supplier Delay Agent (AIU-OW-05). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Buyer at OmniWorks. Use case: Supplier Delay Agent (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Buyer at OmniWorks. Use case: Supplier Delay Agent (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

## AIU-OW-06 Document Reader (Recommend)

Owner: Supply Chain Data Owner (OW-R07). Reads supplier confirmations and fills fields with references.

### PR-OW-026 Explain

```
Role: you assist the Supply Chain Data Owner at OmniWorks. Use case: Document Reader (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Supply Chain Data Owner at OmniWorks. Use case: Document Reader (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the component shortage agent. Mark anything you are unsure of.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Supply Chain Data Owner at OmniWorks. Use case: Document Reader (AIU-OW-06). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Supply Chain Data Owner at OmniWorks. Use case: Document Reader (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Supply Chain Data Owner at OmniWorks. Use case: Document Reader (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

## AIU-OW-07 Agent Boundary Checker (Monitor)

Owner: AI Controls Analyst (OW-R09). Checks every agent action against its limits.

### PR-OW-031 Explain

```
Role: you assist the AI Controls Analyst at OmniWorks. Use case: Agent Boundary Checker (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the AI Controls Analyst at OmniWorks. Use case: Agent Boundary Checker (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the Joule assistant for plant planners. Mark anything you are unsure of.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the AI Controls Analyst at OmniWorks. Use case: Agent Boundary Checker (AIU-OW-07). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the AI Controls Analyst at OmniWorks. Use case: Agent Boundary Checker (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the AI Controls Analyst at OmniWorks. Use case: Agent Boundary Checker (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

## AIU-OW-08 AI Accuracy Monitor (Monitor)

Owner: AI Evaluation Analyst (OW-R06). Tracks accuracy and drift for each AI use.

### PR-OW-036 Explain

```
Role: you assist the AI Evaluation Analyst at OmniWorks. Use case: AI Accuracy Monitor (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the AI Evaluation Analyst at OmniWorks. Use case: AI Accuracy Monitor (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the order promising assistant. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the AI Evaluation Analyst at OmniWorks. Use case: AI Accuracy Monitor (AIU-OW-08). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the AI Evaluation Analyst at OmniWorks. Use case: AI Accuracy Monitor (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the AI Evaluation Analyst at OmniWorks. Use case: AI Accuracy Monitor (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

## AIU-OW-09 Override Pattern Finder (Monitor)

Owner: Supply Chain AI Product Owner (OW-R02). Finds where users often override AI suggestions.

### PR-OW-041 Explain

```
Role: you assist the Supply Chain AI Product Owner at OmniWorks. Use case: Override Pattern Finder (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Supply Chain AI Product Owner at OmniWorks. Use case: Override Pattern Finder (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the component shortage agent. Mark anything you are unsure of.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Supply Chain AI Product Owner at OmniWorks. Use case: Override Pattern Finder (AIU-OW-09). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Supply Chain AI Product Owner at OmniWorks. Use case: Override Pattern Finder (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Supply Chain AI Product Owner at OmniWorks. Use case: Override Pattern Finder (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

## AIU-OW-10 AI Value Narrator (Draft)

Owner: AI Insight Steward (OW-A03). Explains AI value and incidents in plain words each month.

### PR-OW-046 Explain

```
Role: you assist the AI Insight Steward at OmniWorks. Use case: AI Value Narrator (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the AI Insight Steward at OmniWorks. Use case: AI Value Narrator (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the Joule assistant for plant planners. Mark anything you are unsure of.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the AI Insight Steward at OmniWorks. Use case: AI Value Narrator (AIU-OW-10). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the AI Insight Steward at OmniWorks. Use case: AI Value Narrator (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the AI Insight Steward at OmniWorks. Use case: AI Value Narrator (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

## AIU-OW-11 Adoption Coach (Draft)

Owner: AI Change and Adoption Lead (OW-R08). Drafts short how-to tips from real usage.

### PR-OW-051 Explain

```
Role: you assist the AI Change and Adoption Lead at OmniWorks. Use case: Adoption Coach (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the AI Change and Adoption Lead at OmniWorks. Use case: Adoption Coach (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the order promising assistant. Mark anything you are unsure of.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the AI Change and Adoption Lead at OmniWorks. Use case: Adoption Coach (AIU-OW-11). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the AI Change and Adoption Lead at OmniWorks. Use case: Adoption Coach (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the AI Change and Adoption Lead at OmniWorks. Use case: Adoption Coach (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

## AIU-OW-12 AI Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether AI treats regions, customers and suppliers fairly.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the component shortage agent. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Fairness Auditor (AIU-OW-12). Check the draft below against customer commitments approved by people, export control and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
