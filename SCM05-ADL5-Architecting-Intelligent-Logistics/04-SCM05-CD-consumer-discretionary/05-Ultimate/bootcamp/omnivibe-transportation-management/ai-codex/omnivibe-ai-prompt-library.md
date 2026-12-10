# OmniVibe AI prompt library (SCM05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Load Optimiser (Recommend)

Owner: Transport Planner (OVC-R02). Proposes loads and routes with cost and fill rate shown.

### PR-OVC-001 Explain

```
Role: you assist the Transport Planner at OmniVibe. Use case: Load Optimiser (AIU-OVC-01). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Transport Planner at OmniVibe. Use case: Load Optimiser (AIU-OVC-01). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the import container from Asia. Mark anything you are unsure of.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Transport Planner at OmniVibe. Use case: Load Optimiser (AIU-OVC-01). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Transport Planner at OmniVibe. Use case: Load Optimiser (AIU-OVC-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Transport Planner at OmniVibe. Use case: Load Optimiser (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

## AIU-OVC-02 Arrival Time Predictor (Monitor)

Owner: Shipment Tracking Coordinator (OVC-R06). Predicts arrival times from events, traffic and history.

### PR-OVC-006 Explain

```
Role: you assist the Shipment Tracking Coordinator at OmniVibe. Use case: Arrival Time Predictor (AIU-OVC-02). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the Shipment Tracking Coordinator at OmniVibe. Use case: Arrival Time Predictor (AIU-OVC-02). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online parcel delivery. Mark anything you are unsure of.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the Shipment Tracking Coordinator at OmniVibe. Use case: Arrival Time Predictor (AIU-OVC-02). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the Shipment Tracking Coordinator at OmniVibe. Use case: Arrival Time Predictor (AIU-OVC-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the Shipment Tracking Coordinator at OmniVibe. Use case: Arrival Time Predictor (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

## AIU-OVC-03 Carrier Recommender (Recommend)

Owner: Transport Planner (OVC-R02). Suggests carriers for a load from cost, service and capacity.

### PR-OVC-011 Explain

```
Role: you assist the Transport Planner at OmniVibe. Use case: Carrier Recommender (AIU-OVC-03). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Transport Planner at OmniVibe. Use case: Carrier Recommender (AIU-OVC-03). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment delivery. Mark anything you are unsure of.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Transport Planner at OmniVibe. Use case: Carrier Recommender (AIU-OVC-03). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Transport Planner at OmniVibe. Use case: Carrier Recommender (AIU-OVC-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Transport Planner at OmniVibe. Use case: Carrier Recommender (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

## AIU-OVC-04 Delay Cause Classifier (Recommend)

Owner: AI Arrival Predictor Reviewer (OVC-A02). Suggests a delay cause from carrier messages.

### PR-OVC-016 Explain

```
Role: you assist the AI Arrival Predictor Reviewer at OmniVibe. Use case: Delay Cause Classifier (AIU-OVC-04). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the AI Arrival Predictor Reviewer at OmniVibe. Use case: Delay Cause Classifier (AIU-OVC-04). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the import container from Asia. Mark anything you are unsure of.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the AI Arrival Predictor Reviewer at OmniVibe. Use case: Delay Cause Classifier (AIU-OVC-04). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the AI Arrival Predictor Reviewer at OmniVibe. Use case: Delay Cause Classifier (AIU-OVC-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the AI Arrival Predictor Reviewer at OmniVibe. Use case: Delay Cause Classifier (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

## AIU-OVC-05 Freight Invoice Matcher (Monitor)

Owner: Freight Audit Analyst (OVC-R08). Matches invoices to expected cost and flags differences.

### PR-OVC-021 Explain

```
Role: you assist the Freight Audit Analyst at OmniVibe. Use case: Freight Invoice Matcher (AIU-OVC-05). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Freight Audit Analyst at OmniVibe. Use case: Freight Invoice Matcher (AIU-OVC-05). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online parcel delivery. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Freight Audit Analyst at OmniVibe. Use case: Freight Invoice Matcher (AIU-OVC-05). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Freight Audit Analyst at OmniVibe. Use case: Freight Invoice Matcher (AIU-OVC-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Freight Audit Analyst at OmniVibe. Use case: Freight Invoice Matcher (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

## AIU-OVC-06 Customer Delay Notice Drafter (Draft)

Owner: Customer Delivery Lead (OVC-R12). Drafts a delay notice with the new expected time.

### PR-OVC-026 Explain

```
Role: you assist the Customer Delivery Lead at OmniVibe. Use case: Customer Delay Notice Drafter (AIU-OVC-06). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Customer Delivery Lead at OmniVibe. Use case: Customer Delay Notice Drafter (AIU-OVC-06). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment delivery. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Customer Delivery Lead at OmniVibe. Use case: Customer Delay Notice Drafter (AIU-OVC-06). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Customer Delivery Lead at OmniVibe. Use case: Customer Delay Notice Drafter (AIU-OVC-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Customer Delivery Lead at OmniVibe. Use case: Customer Delay Notice Drafter (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

## AIU-OVC-07 Dangerous Goods Checker (Monitor)

Owner: Dangerous Goods Officer (OVC-R07). Checks loads for incompatible dangerous goods.

### PR-OVC-031 Explain

```
Role: you assist the Dangerous Goods Officer at OmniVibe. Use case: Dangerous Goods Checker (AIU-OVC-07). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Dangerous Goods Officer at OmniVibe. Use case: Dangerous Goods Checker (AIU-OVC-07). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the import container from Asia. Mark anything you are unsure of.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Dangerous Goods Officer at OmniVibe. Use case: Dangerous Goods Checker (AIU-OVC-07). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Dangerous Goods Officer at OmniVibe. Use case: Dangerous Goods Checker (AIU-OVC-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Dangerous Goods Officer at OmniVibe. Use case: Dangerous Goods Checker (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

## AIU-OVC-08 Carrier Scorecard Writer (Draft)

Owner: Carrier Manager (OVC-R03). Drafts a quarterly carrier scorecard.

### PR-OVC-036 Explain

```
Role: you assist the Carrier Manager at OmniVibe. Use case: Carrier Scorecard Writer (AIU-OVC-08). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Carrier Manager at OmniVibe. Use case: Carrier Scorecard Writer (AIU-OVC-08). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online parcel delivery. Mark anything you are unsure of.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Carrier Manager at OmniVibe. Use case: Carrier Scorecard Writer (AIU-OVC-08). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Carrier Manager at OmniVibe. Use case: Carrier Scorecard Writer (AIU-OVC-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Carrier Manager at OmniVibe. Use case: Carrier Scorecard Writer (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

## AIU-OVC-09 Rate Change Watcher (Monitor)

Owner: Logistics Controls Analyst (OVC-R09). Flags unusual rate changes and who made them.

### PR-OVC-041 Explain

```
Role: you assist the Logistics Controls Analyst at OmniVibe. Use case: Rate Change Watcher (AIU-OVC-09). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Logistics Controls Analyst at OmniVibe. Use case: Rate Change Watcher (AIU-OVC-09). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment delivery. Mark anything you are unsure of.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Logistics Controls Analyst at OmniVibe. Use case: Rate Change Watcher (AIU-OVC-09). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Logistics Controls Analyst at OmniVibe. Use case: Rate Change Watcher (AIU-OVC-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Logistics Controls Analyst at OmniVibe. Use case: Rate Change Watcher (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

## AIU-OVC-10 Dock Slot Advisor (Recommend)

Owner: Dispatcher (OVC-R05). Suggests dock slots to avoid queues.

### PR-OVC-046 Explain

```
Role: you assist the Dispatcher at OmniVibe. Use case: Dock Slot Advisor (AIU-OVC-10). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the Dispatcher at OmniVibe. Use case: Dock Slot Advisor (AIU-OVC-10). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the import container from Asia. Mark anything you are unsure of.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the Dispatcher at OmniVibe. Use case: Dock Slot Advisor (AIU-OVC-10). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the Dispatcher at OmniVibe. Use case: Dock Slot Advisor (AIU-OVC-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the Dispatcher at OmniVibe. Use case: Dock Slot Advisor (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

## AIU-OVC-11 Freight Cost Narrator (Draft)

Owner: AI Logistics Insight Steward (OVC-A03). Explains freight cost changes by lane and carrier.

### PR-OVC-051 Explain

```
Role: you assist the AI Logistics Insight Steward at OmniVibe. Use case: Freight Cost Narrator (AIU-OVC-11). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the AI Logistics Insight Steward at OmniVibe. Use case: Freight Cost Narrator (AIU-OVC-11). Using only the approved inputs below, draft the output for consumer electronics and accessories for the online parcel delivery. Mark anything you are unsure of.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the AI Logistics Insight Steward at OmniVibe. Use case: Freight Cost Narrator (AIU-OVC-11). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the AI Logistics Insight Steward at OmniVibe. Use case: Freight Cost Narrator (AIU-OVC-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the AI Logistics Insight Steward at OmniVibe. Use case: Freight Cost Narrator (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

## AIU-OVC-12 Carrier Selection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether the recommender favours some carriers without reason.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Carrier Selection Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Carrier Selection Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the store replenishment delivery. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Carrier Selection Fairness Auditor (AIU-OVC-12). Check the draft below against store delivery windows, parcel service levels and import duties paid before release. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Carrier Selection Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Carrier Selection Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
