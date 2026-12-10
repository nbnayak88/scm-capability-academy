# OmniConnect AI prompt library (SCM05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Load Optimiser (Recommend)

Owner: Transport Planner (OCN-R02). Proposes loads and routes with cost and fill rate shown.

### PR-OCN-001 Explain

```
Role: you assist the Transport Planner at OmniConnect. Use case: Load Optimiser (AIU-OCN-01). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Transport Planner at OmniConnect. Use case: Load Optimiser (AIU-OCN-01). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the customer router delivery. Mark anything you are unsure of.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Transport Planner at OmniConnect. Use case: Load Optimiser (AIU-OCN-01). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Transport Planner at OmniConnect. Use case: Load Optimiser (AIU-OCN-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Transport Planner at OmniConnect. Use case: Load Optimiser (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

## AIU-OCN-02 Arrival Time Predictor (Monitor)

Owner: Shipment Tracking Coordinator (OCN-R06). Predicts arrival times from events, traffic and history.

### PR-OCN-006 Explain

```
Role: you assist the Shipment Tracking Coordinator at OmniConnect. Use case: Arrival Time Predictor (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Shipment Tracking Coordinator at OmniConnect. Use case: Arrival Time Predictor (AIU-OCN-02). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment delivery to sites. Mark anything you are unsure of.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Shipment Tracking Coordinator at OmniConnect. Use case: Arrival Time Predictor (AIU-OCN-02). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Shipment Tracking Coordinator at OmniConnect. Use case: Arrival Time Predictor (AIU-OCN-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Shipment Tracking Coordinator at OmniConnect. Use case: Arrival Time Predictor (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

## AIU-OCN-03 Carrier Recommender (Recommend)

Owner: Transport Planner (OCN-R02). Suggests carriers for a load from cost, service and capacity.

### PR-OCN-011 Explain

```
Role: you assist the Transport Planner at OmniConnect. Use case: Carrier Recommender (AIU-OCN-03). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Transport Planner at OmniConnect. Use case: Carrier Recommender (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device delivery to stores for launch. Mark anything you are unsure of.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Transport Planner at OmniConnect. Use case: Carrier Recommender (AIU-OCN-03). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Transport Planner at OmniConnect. Use case: Carrier Recommender (AIU-OCN-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Transport Planner at OmniConnect. Use case: Carrier Recommender (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

## AIU-OCN-04 Delay Cause Classifier (Recommend)

Owner: AI Arrival Predictor Reviewer (OCN-A02). Suggests a delay cause from carrier messages.

### PR-OCN-016 Explain

```
Role: you assist the AI Arrival Predictor Reviewer at OmniConnect. Use case: Delay Cause Classifier (AIU-OCN-04). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the AI Arrival Predictor Reviewer at OmniConnect. Use case: Delay Cause Classifier (AIU-OCN-04). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the customer router delivery. Mark anything you are unsure of.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the AI Arrival Predictor Reviewer at OmniConnect. Use case: Delay Cause Classifier (AIU-OCN-04). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the AI Arrival Predictor Reviewer at OmniConnect. Use case: Delay Cause Classifier (AIU-OCN-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the AI Arrival Predictor Reviewer at OmniConnect. Use case: Delay Cause Classifier (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

## AIU-OCN-05 Freight Invoice Matcher (Monitor)

Owner: Freight Audit Analyst (OCN-R08). Matches invoices to expected cost and flags differences.

### PR-OCN-021 Explain

```
Role: you assist the Freight Audit Analyst at OmniConnect. Use case: Freight Invoice Matcher (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Freight Audit Analyst at OmniConnect. Use case: Freight Invoice Matcher (AIU-OCN-05). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment delivery to sites. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Freight Audit Analyst at OmniConnect. Use case: Freight Invoice Matcher (AIU-OCN-05). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Freight Audit Analyst at OmniConnect. Use case: Freight Invoice Matcher (AIU-OCN-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Freight Audit Analyst at OmniConnect. Use case: Freight Invoice Matcher (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

## AIU-OCN-06 Customer Delay Notice Drafter (Draft)

Owner: Customer Delivery Lead (OCN-R12). Drafts a delay notice with the new expected time.

### PR-OCN-026 Explain

```
Role: you assist the Customer Delivery Lead at OmniConnect. Use case: Customer Delay Notice Drafter (AIU-OCN-06). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Customer Delivery Lead at OmniConnect. Use case: Customer Delay Notice Drafter (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device delivery to stores for launch. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Customer Delivery Lead at OmniConnect. Use case: Customer Delay Notice Drafter (AIU-OCN-06). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Customer Delivery Lead at OmniConnect. Use case: Customer Delay Notice Drafter (AIU-OCN-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Customer Delivery Lead at OmniConnect. Use case: Customer Delay Notice Drafter (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

## AIU-OCN-07 Dangerous Goods Checker (Monitor)

Owner: Dangerous Goods Officer (OCN-R07). Checks loads for incompatible dangerous goods.

### PR-OCN-031 Explain

```
Role: you assist the Dangerous Goods Officer at OmniConnect. Use case: Dangerous Goods Checker (AIU-OCN-07). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Dangerous Goods Officer at OmniConnect. Use case: Dangerous Goods Checker (AIU-OCN-07). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the customer router delivery. Mark anything you are unsure of.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Dangerous Goods Officer at OmniConnect. Use case: Dangerous Goods Checker (AIU-OCN-07). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Dangerous Goods Officer at OmniConnect. Use case: Dangerous Goods Checker (AIU-OCN-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Dangerous Goods Officer at OmniConnect. Use case: Dangerous Goods Checker (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

## AIU-OCN-08 Carrier Scorecard Writer (Draft)

Owner: Carrier Manager (OCN-R03). Drafts a quarterly carrier scorecard.

### PR-OCN-036 Explain

```
Role: you assist the Carrier Manager at OmniConnect. Use case: Carrier Scorecard Writer (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the Carrier Manager at OmniConnect. Use case: Carrier Scorecard Writer (AIU-OCN-08). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment delivery to sites. Mark anything you are unsure of.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the Carrier Manager at OmniConnect. Use case: Carrier Scorecard Writer (AIU-OCN-08). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the Carrier Manager at OmniConnect. Use case: Carrier Scorecard Writer (AIU-OCN-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the Carrier Manager at OmniConnect. Use case: Carrier Scorecard Writer (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

## AIU-OCN-09 Rate Change Watcher (Monitor)

Owner: Logistics Controls Analyst (OCN-R09). Flags unusual rate changes and who made them.

### PR-OCN-041 Explain

```
Role: you assist the Logistics Controls Analyst at OmniConnect. Use case: Rate Change Watcher (AIU-OCN-09). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Logistics Controls Analyst at OmniConnect. Use case: Rate Change Watcher (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device delivery to stores for launch. Mark anything you are unsure of.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Logistics Controls Analyst at OmniConnect. Use case: Rate Change Watcher (AIU-OCN-09). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Logistics Controls Analyst at OmniConnect. Use case: Rate Change Watcher (AIU-OCN-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Logistics Controls Analyst at OmniConnect. Use case: Rate Change Watcher (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

## AIU-OCN-10 Dock Slot Advisor (Recommend)

Owner: Dispatcher (OCN-R05). Suggests dock slots to avoid queues.

### PR-OCN-046 Explain

```
Role: you assist the Dispatcher at OmniConnect. Use case: Dock Slot Advisor (AIU-OCN-10). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Dispatcher at OmniConnect. Use case: Dock Slot Advisor (AIU-OCN-10). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the customer router delivery. Mark anything you are unsure of.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Dispatcher at OmniConnect. Use case: Dock Slot Advisor (AIU-OCN-10). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Dispatcher at OmniConnect. Use case: Dock Slot Advisor (AIU-OCN-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Dispatcher at OmniConnect. Use case: Dock Slot Advisor (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

## AIU-OCN-11 Freight Cost Narrator (Draft)

Owner: AI Logistics Insight Steward (OCN-A03). Explains freight cost changes by lane and carrier.

### PR-OCN-051 Explain

```
Role: you assist the AI Logistics Insight Steward at OmniConnect. Use case: Freight Cost Narrator (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the AI Logistics Insight Steward at OmniConnect. Use case: Freight Cost Narrator (AIU-OCN-11). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network equipment delivery to sites. Mark anything you are unsure of.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the AI Logistics Insight Steward at OmniConnect. Use case: Freight Cost Narrator (AIU-OCN-11). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the AI Logistics Insight Steward at OmniConnect. Use case: Freight Cost Narrator (AIU-OCN-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the AI Logistics Insight Steward at OmniConnect. Use case: Freight Cost Narrator (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

## AIU-OCN-12 Carrier Selection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether the recommender favours some carriers without reason.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Carrier Selection Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Carrier Selection Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device delivery to stores for launch. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Carrier Selection Fairness Auditor (AIU-OCN-12). Check the draft below against launch embargo times, site safety access and secure handling of devices. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Carrier Selection Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Carrier Selection Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
