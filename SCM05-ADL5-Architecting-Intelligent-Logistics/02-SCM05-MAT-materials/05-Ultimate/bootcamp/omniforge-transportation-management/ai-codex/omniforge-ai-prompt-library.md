# OmniForge AI prompt library (SCM05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Load Optimiser (Recommend)

Owner: Transport Planner (OMF-R02). Proposes loads and routes with cost and fill rate shown.

### PR-OMF-001 Explain

```
Role: you assist the Transport Planner at OmniForge. Use case: Load Optimiser (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Transport Planner at OmniForge. Use case: Load Optimiser (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the rail clinker transfer. Mark anything you are unsure of.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Transport Planner at OmniForge. Use case: Load Optimiser (AIU-OMF-01). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Transport Planner at OmniForge. Use case: Load Optimiser (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Transport Planner at OmniForge. Use case: Load Optimiser (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a load. The planner accepts each plan.

Human check: Transport Planner reviews the output before any use.

## AIU-OMF-02 Arrival Time Predictor (Monitor)

Owner: Shipment Tracking Coordinator (OMF-R06). Predicts arrival times from events, traffic and history.

### PR-OMF-006 Explain

```
Role: you assist the Shipment Tracking Coordinator at OmniForge. Use case: Arrival Time Predictor (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Shipment Tracking Coordinator at OmniForge. Use case: Arrival Time Predictor (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagged cement delivery to dealers. Mark anything you are unsure of.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Shipment Tracking Coordinator at OmniForge. Use case: Arrival Time Predictor (AIU-OMF-02). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Shipment Tracking Coordinator at OmniForge. Use case: Arrival Time Predictor (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Shipment Tracking Coordinator at OmniForge. Use case: Arrival Time Predictor (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: tell a customer. The coordinator decides what to share.

Human check: Shipment Tracking Coordinator reviews the output before any use.

## AIU-OMF-03 Carrier Recommender (Recommend)

Owner: Transport Planner (OMF-R02). Suggests carriers for a load from cost, service and capacity.

### PR-OMF-011 Explain

```
Role: you assist the Transport Planner at OmniForge. Use case: Carrier Recommender (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Transport Planner at OmniForge. Use case: Carrier Recommender (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bulk cement truck delivery. Mark anything you are unsure of.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Transport Planner at OmniForge. Use case: Carrier Recommender (AIU-OMF-03). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Transport Planner at OmniForge. Use case: Carrier Recommender (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Transport Planner at OmniForge. Use case: Carrier Recommender (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a tender. The planner awards.

Human check: Transport Planner reviews the output before any use.

## AIU-OMF-04 Delay Cause Classifier (Recommend)

Owner: AI Arrival Predictor Reviewer (OMF-A02). Suggests a delay cause from carrier messages.

### PR-OMF-016 Explain

```
Role: you assist the AI Arrival Predictor Reviewer at OmniForge. Use case: Delay Cause Classifier (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the AI Arrival Predictor Reviewer at OmniForge. Use case: Delay Cause Classifier (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the rail clinker transfer. Mark anything you are unsure of.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the AI Arrival Predictor Reviewer at OmniForge. Use case: Delay Cause Classifier (AIU-OMF-04). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the AI Arrival Predictor Reviewer at OmniForge. Use case: Delay Cause Classifier (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the AI Arrival Predictor Reviewer at OmniForge. Use case: Delay Cause Classifier (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close a delay. The coordinator confirms.

Human check: AI Arrival Predictor Reviewer reviews the output before any use.

## AIU-OMF-05 Freight Invoice Matcher (Monitor)

Owner: Freight Audit Analyst (OMF-R08). Matches invoices to expected cost and flags differences.

### PR-OMF-021 Explain

```
Role: you assist the Freight Audit Analyst at OmniForge. Use case: Freight Invoice Matcher (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Freight Audit Analyst at OmniForge. Use case: Freight Invoice Matcher (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagged cement delivery to dealers. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Freight Audit Analyst at OmniForge. Use case: Freight Invoice Matcher (AIU-OMF-05). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Freight Audit Analyst at OmniForge. Use case: Freight Invoice Matcher (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Freight Audit Analyst at OmniForge. Use case: Freight Invoice Matcher (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. The analyst approves.

Human check: Freight Audit Analyst reviews the output before any use.

## AIU-OMF-06 Customer Delay Notice Drafter (Draft)

Owner: Customer Delivery Lead (OMF-R12). Drafts a delay notice with the new expected time.

### PR-OMF-026 Explain

```
Role: you assist the Customer Delivery Lead at OmniForge. Use case: Customer Delay Notice Drafter (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Customer Delivery Lead at OmniForge. Use case: Customer Delay Notice Drafter (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bulk cement truck delivery. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Customer Delivery Lead at OmniForge. Use case: Customer Delay Notice Drafter (AIU-OMF-06). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Customer Delivery Lead at OmniForge. Use case: Customer Delay Notice Drafter (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Customer Delivery Lead at OmniForge. Use case: Customer Delay Notice Drafter (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: Customer Delivery Lead reviews the output before any use.

## AIU-OMF-07 Dangerous Goods Checker (Monitor)

Owner: Dangerous Goods Officer (OMF-R07). Checks loads for incompatible dangerous goods.

### PR-OMF-031 Explain

```
Role: you assist the Dangerous Goods Officer at OmniForge. Use case: Dangerous Goods Checker (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Dangerous Goods Officer at OmniForge. Use case: Dangerous Goods Checker (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the rail clinker transfer. Mark anything you are unsure of.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Dangerous Goods Officer at OmniForge. Use case: Dangerous Goods Checker (AIU-OMF-07). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Dangerous Goods Officer at OmniForge. Use case: Dangerous Goods Checker (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Dangerous Goods Officer at OmniForge. Use case: Dangerous Goods Checker (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a load. Blocks and alerts; the officer decides.

Human check: Dangerous Goods Officer reviews the output before any use.

## AIU-OMF-08 Carrier Scorecard Writer (Draft)

Owner: Carrier Manager (OMF-R03). Drafts a quarterly carrier scorecard.

### PR-OMF-036 Explain

```
Role: you assist the Carrier Manager at OmniForge. Use case: Carrier Scorecard Writer (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Carrier Manager at OmniForge. Use case: Carrier Scorecard Writer (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagged cement delivery to dealers. Mark anything you are unsure of.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Carrier Manager at OmniForge. Use case: Carrier Scorecard Writer (AIU-OMF-08). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Carrier Manager at OmniForge. Use case: Carrier Scorecard Writer (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Carrier Manager at OmniForge. Use case: Carrier Scorecard Writer (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a contract. The manager checks.

Human check: Carrier Manager reviews the output before any use.

## AIU-OMF-09 Rate Change Watcher (Monitor)

Owner: Logistics Controls Analyst (OMF-R09). Flags unusual rate changes and who made them.

### PR-OMF-041 Explain

```
Role: you assist the Logistics Controls Analyst at OmniForge. Use case: Rate Change Watcher (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Logistics Controls Analyst at OmniForge. Use case: Rate Change Watcher (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bulk cement truck delivery. Mark anything you are unsure of.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Logistics Controls Analyst at OmniForge. Use case: Rate Change Watcher (AIU-OMF-09). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Logistics Controls Analyst at OmniForge. Use case: Rate Change Watcher (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Logistics Controls Analyst at OmniForge. Use case: Rate Change Watcher (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rate. Reports only.

Human check: Logistics Controls Analyst reviews the output before any use.

## AIU-OMF-10 Dock Slot Advisor (Recommend)

Owner: Dispatcher (OMF-R05). Suggests dock slots to avoid queues.

### PR-OMF-046 Explain

```
Role: you assist the Dispatcher at OmniForge. Use case: Dock Slot Advisor (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Dispatcher at OmniForge. Use case: Dock Slot Advisor (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the rail clinker transfer. Mark anything you are unsure of.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Dispatcher at OmniForge. Use case: Dock Slot Advisor (AIU-OMF-10). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Dispatcher at OmniForge. Use case: Dock Slot Advisor (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Dispatcher at OmniForge. Use case: Dock Slot Advisor (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: book a slot. The dispatcher books.

Human check: Dispatcher reviews the output before any use.

## AIU-OMF-11 Freight Cost Narrator (Draft)

Owner: AI Logistics Insight Steward (OMF-A03). Explains freight cost changes by lane and carrier.

### PR-OMF-051 Explain

```
Role: you assist the AI Logistics Insight Steward at OmniForge. Use case: Freight Cost Narrator (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the AI Logistics Insight Steward at OmniForge. Use case: Freight Cost Narrator (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the bagged cement delivery to dealers. Mark anything you are unsure of.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the AI Logistics Insight Steward at OmniForge. Use case: Freight Cost Narrator (AIU-OMF-11). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the AI Logistics Insight Steward at OmniForge. Use case: Freight Cost Narrator (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the AI Logistics Insight Steward at OmniForge. Use case: Freight Cost Narrator (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change budgets. Uses supplied data only.

Human check: AI Logistics Insight Steward reviews the output before any use.

## AIU-OMF-12 Carrier Selection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether the recommender favours some carriers without reason.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Carrier Selection Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Carrier Selection Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the bulk cement truck delivery. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Carrier Selection Fairness Auditor (AIU-OMF-12). Check the draft below against axle weight limits, dealer delivery windows and dispatch sign-off by the plant. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Carrier Selection Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Carrier Selection Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
