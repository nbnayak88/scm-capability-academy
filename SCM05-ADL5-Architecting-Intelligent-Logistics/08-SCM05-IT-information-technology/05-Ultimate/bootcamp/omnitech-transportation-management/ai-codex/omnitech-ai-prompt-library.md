# OmniTech AI prompt library (SCM05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Load Optimiser (Recommend)

Owner: Transport Planner (OTS-R02). Proposes loads and routes with cost and fill rate shown.

### PR-OTS-001 Explain

```
Role: you assist the Transport Planner at OmniTech. Use case: Load Optimiser (AIU-OTS-01). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Transport Planner at OmniTech. Use case: Load Optimiser (AIU-OTS-01). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts courier. Mark anything you are unsure of.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Transport Planner at OmniTech. Use case: Load Optimiser (AIU-OTS-01). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Transport Planner at OmniTech. Use case: Load Optimiser (AIU-OTS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Transport Planner at OmniTech. Use case: Load Optimiser (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

## AIU-OTS-02 Arrival Time Predictor (Monitor)

Owner: Shipment Tracking Coordinator (OTS-R06). Predicts arrival times from events, traffic and history.

### PR-OTS-006 Explain

```
Role: you assist the Shipment Tracking Coordinator at OmniTech. Use case: Arrival Time Predictor (AIU-OTS-02). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the Shipment Tracking Coordinator at OmniTech. Use case: Arrival Time Predictor (AIU-OTS-02). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device delivery to customers. Mark anything you are unsure of.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the Shipment Tracking Coordinator at OmniTech. Use case: Arrival Time Predictor (AIU-OTS-02). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the Shipment Tracking Coordinator at OmniTech. Use case: Arrival Time Predictor (AIU-OTS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the Shipment Tracking Coordinator at OmniTech. Use case: Arrival Time Predictor (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

## AIU-OTS-03 Carrier Recommender (Recommend)

Owner: Transport Planner (OTS-R02). Suggests carriers for a load from cost, service and capacity.

### PR-OTS-011 Explain

```
Role: you assist the Transport Planner at OmniTech. Use case: Carrier Recommender (AIU-OTS-03). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Transport Planner at OmniTech. Use case: Carrier Recommender (AIU-OTS-03). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the server delivery to data centres. Mark anything you are unsure of.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Transport Planner at OmniTech. Use case: Carrier Recommender (AIU-OTS-03). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Transport Planner at OmniTech. Use case: Carrier Recommender (AIU-OTS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Transport Planner at OmniTech. Use case: Carrier Recommender (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

## AIU-OTS-04 Delay Cause Classifier (Recommend)

Owner: AI Arrival Predictor Reviewer (OTS-A02). Suggests a delay cause from carrier messages.

### PR-OTS-016 Explain

```
Role: you assist the AI Arrival Predictor Reviewer at OmniTech. Use case: Delay Cause Classifier (AIU-OTS-04). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the AI Arrival Predictor Reviewer at OmniTech. Use case: Delay Cause Classifier (AIU-OTS-04). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts courier. Mark anything you are unsure of.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the AI Arrival Predictor Reviewer at OmniTech. Use case: Delay Cause Classifier (AIU-OTS-04). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the AI Arrival Predictor Reviewer at OmniTech. Use case: Delay Cause Classifier (AIU-OTS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the AI Arrival Predictor Reviewer at OmniTech. Use case: Delay Cause Classifier (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

## AIU-OTS-05 Freight Invoice Matcher (Monitor)

Owner: Freight Audit Analyst (OTS-R08). Matches invoices to expected cost and flags differences.

### PR-OTS-021 Explain

```
Role: you assist the Freight Audit Analyst at OmniTech. Use case: Freight Invoice Matcher (AIU-OTS-05). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Freight Audit Analyst at OmniTech. Use case: Freight Invoice Matcher (AIU-OTS-05). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device delivery to customers. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Freight Audit Analyst at OmniTech. Use case: Freight Invoice Matcher (AIU-OTS-05). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Freight Audit Analyst at OmniTech. Use case: Freight Invoice Matcher (AIU-OTS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Freight Audit Analyst at OmniTech. Use case: Freight Invoice Matcher (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

## AIU-OTS-06 Customer Delay Notice Drafter (Draft)

Owner: Customer Delivery Lead (OTS-R12). Drafts a delay notice with the new expected time.

### PR-OTS-026 Explain

```
Role: you assist the Customer Delivery Lead at OmniTech. Use case: Customer Delay Notice Drafter (AIU-OTS-06). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Customer Delivery Lead at OmniTech. Use case: Customer Delay Notice Drafter (AIU-OTS-06). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the server delivery to data centres. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Customer Delivery Lead at OmniTech. Use case: Customer Delay Notice Drafter (AIU-OTS-06). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Customer Delivery Lead at OmniTech. Use case: Customer Delay Notice Drafter (AIU-OTS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Customer Delivery Lead at OmniTech. Use case: Customer Delay Notice Drafter (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

## AIU-OTS-07 Dangerous Goods Checker (Monitor)

Owner: Dangerous Goods Officer (OTS-R07). Checks loads for incompatible dangerous goods.

### PR-OTS-031 Explain

```
Role: you assist the Dangerous Goods Officer at OmniTech. Use case: Dangerous Goods Checker (AIU-OTS-07). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Dangerous Goods Officer at OmniTech. Use case: Dangerous Goods Checker (AIU-OTS-07). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts courier. Mark anything you are unsure of.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Dangerous Goods Officer at OmniTech. Use case: Dangerous Goods Checker (AIU-OTS-07). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Dangerous Goods Officer at OmniTech. Use case: Dangerous Goods Checker (AIU-OTS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Dangerous Goods Officer at OmniTech. Use case: Dangerous Goods Checker (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

## AIU-OTS-08 Carrier Scorecard Writer (Draft)

Owner: Carrier Manager (OTS-R03). Drafts a quarterly carrier scorecard.

### PR-OTS-036 Explain

```
Role: you assist the Carrier Manager at OmniTech. Use case: Carrier Scorecard Writer (AIU-OTS-08). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Carrier Manager at OmniTech. Use case: Carrier Scorecard Writer (AIU-OTS-08). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device delivery to customers. Mark anything you are unsure of.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Carrier Manager at OmniTech. Use case: Carrier Scorecard Writer (AIU-OTS-08). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Carrier Manager at OmniTech. Use case: Carrier Scorecard Writer (AIU-OTS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Carrier Manager at OmniTech. Use case: Carrier Scorecard Writer (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

## AIU-OTS-09 Rate Change Watcher (Monitor)

Owner: Logistics Controls Analyst (OTS-R09). Flags unusual rate changes and who made them.

### PR-OTS-041 Explain

```
Role: you assist the Logistics Controls Analyst at OmniTech. Use case: Rate Change Watcher (AIU-OTS-09). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Logistics Controls Analyst at OmniTech. Use case: Rate Change Watcher (AIU-OTS-09). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the server delivery to data centres. Mark anything you are unsure of.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Logistics Controls Analyst at OmniTech. Use case: Rate Change Watcher (AIU-OTS-09). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Logistics Controls Analyst at OmniTech. Use case: Rate Change Watcher (AIU-OTS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Logistics Controls Analyst at OmniTech. Use case: Rate Change Watcher (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

## AIU-OTS-10 Dock Slot Advisor (Recommend)

Owner: Dispatcher (OTS-R05). Suggests dock slots to avoid queues.

### PR-OTS-046 Explain

```
Role: you assist the Dispatcher at OmniTech. Use case: Dock Slot Advisor (AIU-OTS-10). Explain in plain words what this use case does for networking gear and semiconductor components, and list what it must never do.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Dispatcher at OmniTech. Use case: Dock Slot Advisor (AIU-OTS-10). Using only the approved inputs below, draft the output for customer devices and spare parts for the spare parts courier. Mark anything you are unsure of.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Dispatcher at OmniTech. Use case: Dock Slot Advisor (AIU-OTS-10). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Dispatcher at OmniTech. Use case: Dock Slot Advisor (AIU-OTS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Dispatcher at OmniTech. Use case: Dock Slot Advisor (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

## AIU-OTS-11 Freight Cost Narrator (Draft)

Owner: AI Logistics Insight Steward (OTS-A03). Explains freight cost changes by lane and carrier.

### PR-OTS-051 Explain

```
Role: you assist the AI Logistics Insight Steward at OmniTech. Use case: Freight Cost Narrator (AIU-OTS-11). Explain in plain words what this use case does for servers, storage and data-centre hardware, and list what it must never do.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the AI Logistics Insight Steward at OmniTech. Use case: Freight Cost Narrator (AIU-OTS-11). Using only the approved inputs below, draft the output for networking gear and semiconductor components for the device delivery to customers. Mark anything you are unsure of.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the AI Logistics Insight Steward at OmniTech. Use case: Freight Cost Narrator (AIU-OTS-11). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the AI Logistics Insight Steward at OmniTech. Use case: Freight Cost Narrator (AIU-OTS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the AI Logistics Insight Steward at OmniTech. Use case: Freight Cost Narrator (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

## AIU-OTS-12 Carrier Selection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether the recommender favours some carriers without reason.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Carrier Selection Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for customer devices and spare parts, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Carrier Selection Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for servers, storage and data-centre hardware for the server delivery to data centres. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Carrier Selection Fairness Auditor (AIU-OTS-12). Check the draft below against data centre access windows, export control for hardware and asset tracking. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Carrier Selection Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Carrier Selection Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
