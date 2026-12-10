# OmniConnect AI prompt library (SCM11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Joule Planning Assistant (Draft)

Owner: Supply Planner (OCN-R03). Answers planning questions and drafts next steps with sources.

### PR-OCN-001 Explain

```
Role: you assist the Supply Planner at OmniConnect. Use case: Joule Planning Assistant (AIU-OCN-01). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Supply Planner at OmniConnect. Use case: Joule Planning Assistant (AIU-OCN-01). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the Joule assistant for retail planners. Mark anything you are unsure of.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Supply Planner at OmniConnect. Use case: Joule Planning Assistant (AIU-OCN-01). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Supply Planner at OmniConnect. Use case: Joule Planning Assistant (AIU-OCN-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Supply Planner at OmniConnect. Use case: Joule Planning Assistant (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a plan. The planner decides.

Human check: Supply Planner reviews the output before any use.

## AIU-OCN-02 Shortage Resolution Agent (Recommend)

Owner: AI Agent Owner (OCN-A01). Finds options to fix a shortage: other stock, suppliers or dates.

### PR-OCN-006 Explain

```
Role: you assist the AI Agent Owner at OmniConnect. Use case: Shortage Resolution Agent (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the AI Agent Owner at OmniConnect. Use case: Shortage Resolution Agent (AIU-OCN-02). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network spares assistant. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the AI Agent Owner at OmniConnect. Use case: Shortage Resolution Agent (AIU-OCN-02). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniConnect. Use case: Shortage Resolution Agent (AIU-OCN-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the AI Agent Owner at OmniConnect. Use case: Shortage Resolution Agent (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The planner approves each option.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OCN-03 Purchase Suggestion Agent (Recommend)

Owner: Buyer (OCN-R04). Proposes purchase orders within agreed limits.

### PR-OCN-011 Explain

```
Role: you assist the Buyer at OmniConnect. Use case: Purchase Suggestion Agent (AIU-OCN-03). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Buyer at OmniConnect. Use case: Purchase Suggestion Agent (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch allocation agent. Mark anything you are unsure of.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Buyer at OmniConnect. Use case: Purchase Suggestion Agent (AIU-OCN-03). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Buyer at OmniConnect. Use case: Purchase Suggestion Agent (AIU-OCN-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Buyer at OmniConnect. Use case: Purchase Suggestion Agent (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an order. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-OCN-04 Exception Triage Agent (Recommend)

Owner: Supply Planner (OCN-R03). Sorts planning exceptions by impact and suggests owners.

### PR-OCN-016 Explain

```
Role: you assist the Supply Planner at OmniConnect. Use case: Exception Triage Agent (AIU-OCN-04). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Supply Planner at OmniConnect. Use case: Exception Triage Agent (AIU-OCN-04). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the Joule assistant for retail planners. Mark anything you are unsure of.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Supply Planner at OmniConnect. Use case: Exception Triage Agent (AIU-OCN-04). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Supply Planner at OmniConnect. Use case: Exception Triage Agent (AIU-OCN-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Supply Planner at OmniConnect. Use case: Exception Triage Agent (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an exception. The owner acts.

Human check: Supply Planner reviews the output before any use.

## AIU-OCN-05 Supplier Delay Agent (Draft)

Owner: Buyer (OCN-R04). Drafts a message to a late supplier with facts.

### PR-OCN-021 Explain

```
Role: you assist the Buyer at OmniConnect. Use case: Supplier Delay Agent (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Buyer at OmniConnect. Use case: Supplier Delay Agent (AIU-OCN-05). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network spares assistant. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Buyer at OmniConnect. Use case: Supplier Delay Agent (AIU-OCN-05). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Buyer at OmniConnect. Use case: Supplier Delay Agent (AIU-OCN-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Buyer at OmniConnect. Use case: Supplier Delay Agent (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The buyer sends.

Human check: Buyer reviews the output before any use.

## AIU-OCN-06 Document Reader (Recommend)

Owner: Supply Chain Data Owner (OCN-R07). Reads supplier confirmations and fills fields with references.

### PR-OCN-026 Explain

```
Role: you assist the Supply Chain Data Owner at OmniConnect. Use case: Document Reader (AIU-OCN-06). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Supply Chain Data Owner at OmniConnect. Use case: Document Reader (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch allocation agent. Mark anything you are unsure of.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Supply Chain Data Owner at OmniConnect. Use case: Document Reader (AIU-OCN-06). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Supply Chain Data Owner at OmniConnect. Use case: Document Reader (AIU-OCN-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Supply Chain Data Owner at OmniConnect. Use case: Document Reader (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a document. A person checks.

Human check: Supply Chain Data Owner reviews the output before any use.

## AIU-OCN-07 Agent Boundary Checker (Monitor)

Owner: AI Controls Analyst (OCN-R09). Checks every agent action against its limits.

### PR-OCN-031 Explain

```
Role: you assist the AI Controls Analyst at OmniConnect. Use case: Agent Boundary Checker (AIU-OCN-07). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the AI Controls Analyst at OmniConnect. Use case: Agent Boundary Checker (AIU-OCN-07). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the Joule assistant for retail planners. Mark anything you are unsure of.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the AI Controls Analyst at OmniConnect. Use case: Agent Boundary Checker (AIU-OCN-07). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the AI Controls Analyst at OmniConnect. Use case: Agent Boundary Checker (AIU-OCN-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the AI Controls Analyst at OmniConnect. Use case: Agent Boundary Checker (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: run an action. Blocks and alerts.

Human check: AI Controls Analyst reviews the output before any use.

## AIU-OCN-08 AI Accuracy Monitor (Monitor)

Owner: AI Evaluation Analyst (OCN-R06). Tracks accuracy and drift for each AI use.

### PR-OCN-036 Explain

```
Role: you assist the AI Evaluation Analyst at OmniConnect. Use case: AI Accuracy Monitor (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the AI Evaluation Analyst at OmniConnect. Use case: AI Accuracy Monitor (AIU-OCN-08). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network spares assistant. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the AI Evaluation Analyst at OmniConnect. Use case: AI Accuracy Monitor (AIU-OCN-08). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the AI Evaluation Analyst at OmniConnect. Use case: AI Accuracy Monitor (AIU-OCN-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the AI Evaluation Analyst at OmniConnect. Use case: AI Accuracy Monitor (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports only.

Human check: AI Evaluation Analyst reviews the output before any use.

## AIU-OCN-09 Override Pattern Finder (Monitor)

Owner: Supply Chain AI Product Owner (OCN-R02). Finds where users often override AI suggestions.

### PR-OCN-041 Explain

```
Role: you assist the Supply Chain AI Product Owner at OmniConnect. Use case: Override Pattern Finder (AIU-OCN-09). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Supply Chain AI Product Owner at OmniConnect. Use case: Override Pattern Finder (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch allocation agent. Mark anything you are unsure of.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Supply Chain AI Product Owner at OmniConnect. Use case: Override Pattern Finder (AIU-OCN-09). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Supply Chain AI Product Owner at OmniConnect. Use case: Override Pattern Finder (AIU-OCN-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Supply Chain AI Product Owner at OmniConnect. Use case: Override Pattern Finder (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a use. Reports only.

Human check: Supply Chain AI Product Owner reviews the output before any use.

## AIU-OCN-10 AI Value Narrator (Draft)

Owner: AI Insight Steward (OCN-A03). Explains AI value and incidents in plain words each month.

### PR-OCN-046 Explain

```
Role: you assist the AI Insight Steward at OmniConnect. Use case: AI Value Narrator (AIU-OCN-10). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the AI Insight Steward at OmniConnect. Use case: AI Value Narrator (AIU-OCN-10). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the Joule assistant for retail planners. Mark anything you are unsure of.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the AI Insight Steward at OmniConnect. Use case: AI Value Narrator (AIU-OCN-10). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the AI Insight Steward at OmniConnect. Use case: AI Value Narrator (AIU-OCN-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the AI Insight Steward at OmniConnect. Use case: AI Value Narrator (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the roadmap. Uses supplied data only.

Human check: AI Insight Steward reviews the output before any use.

## AIU-OCN-11 Adoption Coach (Draft)

Owner: AI Change and Adoption Lead (OCN-R08). Drafts short how-to tips from real usage.

### PR-OCN-051 Explain

```
Role: you assist the AI Change and Adoption Lead at OmniConnect. Use case: Adoption Coach (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the AI Change and Adoption Lead at OmniConnect. Use case: Adoption Coach (AIU-OCN-11). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network spares assistant. Mark anything you are unsure of.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the AI Change and Adoption Lead at OmniConnect. Use case: Adoption Coach (AIU-OCN-11). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the AI Change and Adoption Lead at OmniConnect. Use case: Adoption Coach (AIU-OCN-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the AI Change and Adoption Lead at OmniConnect. Use case: Adoption Coach (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change training. The lead checks.

Human check: AI Change and Adoption Lead reviews the output before any use.

## AIU-OCN-12 AI Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether AI treats regions, customers and suppliers fairly.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: AI Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: AI Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the launch allocation agent. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: AI Fairness Auditor (AIU-OCN-12). Check the draft below against launch confidentiality, subscriber data protection and the AI use register. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: AI Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: AI Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
