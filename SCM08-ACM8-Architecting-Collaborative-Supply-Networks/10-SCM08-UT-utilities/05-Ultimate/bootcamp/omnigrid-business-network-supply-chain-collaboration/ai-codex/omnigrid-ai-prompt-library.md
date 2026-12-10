# OmniGrid AI prompt library (SCM08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Commitment Gap Finder (Monitor)

Owner: Collaboration Planner (OGU-R02). Finds gaps between forecast and partner commitments.

### PR-OGU-001 Explain

```
Role: you assist the Collaboration Planner at OmniGrid. Use case: Commitment Gap Finder (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Collaboration Planner at OmniGrid. Use case: Commitment Gap Finder (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the contractor schedule. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Collaboration Planner at OmniGrid. Use case: Commitment Gap Finder (AIU-OGU-01). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Collaboration Planner at OmniGrid. Use case: Commitment Gap Finder (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Collaboration Planner at OmniGrid. Use case: Commitment Gap Finder (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

## AIU-OGU-02 Late Confirmation Chaser (Draft)

Owner: Order Coordinator (OGU-R03). Drafts reminders for orders not confirmed in time.

### PR-OGU-006 Explain

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Late Confirmation Chaser (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Late Confirmation Chaser (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Late Confirmation Chaser (AIU-OGU-02). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Late Confirmation Chaser (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Late Confirmation Chaser (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

## AIU-OGU-03 Change Impact Explainer (Recommend)

Owner: Order Coordinator (OGU-R03). Shows the impact of a partner date change on our plans.

### PR-OGU-011 Explain

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Change Impact Explainer (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Change Impact Explainer (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the transformer maker collaboration. Mark anything you are unsure of.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Change Impact Explainer (AIU-OGU-03). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Change Impact Explainer (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Order Coordinator at OmniGrid. Use case: Change Impact Explainer (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

## AIU-OGU-04 Notice Mismatch Flagger (Monitor)

Owner: Inbound Logistics Coordinator (OGU-R05). Flags notices that differ from confirmations.

### PR-OGU-016 Explain

```
Role: you assist the Inbound Logistics Coordinator at OmniGrid. Use case: Notice Mismatch Flagger (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Inbound Logistics Coordinator at OmniGrid. Use case: Notice Mismatch Flagger (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the contractor schedule. Mark anything you are unsure of.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Inbound Logistics Coordinator at OmniGrid. Use case: Notice Mismatch Flagger (AIU-OGU-04). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Inbound Logistics Coordinator at OmniGrid. Use case: Notice Mismatch Flagger (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Inbound Logistics Coordinator at OmniGrid. Use case: Notice Mismatch Flagger (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

## AIU-OGU-05 Partner Risk Scorer (Recommend)

Owner: AI Commitment Risk Owner (OGU-A01). Scores partners on delivery risk from history and signals.

### PR-OGU-021 Explain

```
Role: you assist the AI Commitment Risk Owner at OmniGrid. Use case: Partner Risk Scorer (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the AI Commitment Risk Owner at OmniGrid. Use case: Partner Risk Scorer (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the AI Commitment Risk Owner at OmniGrid. Use case: Partner Risk Scorer (AIU-OGU-05). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the AI Commitment Risk Owner at OmniGrid. Use case: Partner Risk Scorer (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the AI Commitment Risk Owner at OmniGrid. Use case: Partner Risk Scorer (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

## AIU-OGU-06 Consignment Reorder Advisor (Recommend)

Owner: Consignment Stock Controller (OGU-R06). Suggests when partners should refill consignment stock.

### PR-OGU-026 Explain

```
Role: you assist the Consignment Stock Controller at OmniGrid. Use case: Consignment Reorder Advisor (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Consignment Stock Controller at OmniGrid. Use case: Consignment Reorder Advisor (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the transformer maker collaboration. Mark anything you are unsure of.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Consignment Stock Controller at OmniGrid. Use case: Consignment Reorder Advisor (AIU-OGU-06). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Consignment Stock Controller at OmniGrid. Use case: Consignment Reorder Advisor (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Consignment Stock Controller at OmniGrid. Use case: Consignment Reorder Advisor (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

## AIU-OGU-07 Quality Issue Summariser (Draft)

Owner: Supplier Quality Partner (OGU-R08). Drafts a summary of open quality issues per partner.

### PR-OGU-031 Explain

```
Role: you assist the Supplier Quality Partner at OmniGrid. Use case: Quality Issue Summariser (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Supplier Quality Partner at OmniGrid. Use case: Quality Issue Summariser (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the contractor schedule. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Supplier Quality Partner at OmniGrid. Use case: Quality Issue Summariser (AIU-OGU-07). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Supplier Quality Partner at OmniGrid. Use case: Quality Issue Summariser (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Supplier Quality Partner at OmniGrid. Use case: Quality Issue Summariser (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

## AIU-OGU-08 Partner Scorecard Writer (Draft)

Owner: Head of Supplier Collaboration (OGU-R01). Drafts a partner performance scorecard.

### PR-OGU-036 Explain

```
Role: you assist the Head of Supplier Collaboration at OmniGrid. Use case: Partner Scorecard Writer (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Head of Supplier Collaboration at OmniGrid. Use case: Partner Scorecard Writer (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Head of Supplier Collaboration at OmniGrid. Use case: Partner Scorecard Writer (AIU-OGU-08). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Head of Supplier Collaboration at OmniGrid. Use case: Partner Scorecard Writer (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Head of Supplier Collaboration at OmniGrid. Use case: Partner Scorecard Writer (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

## AIU-OGU-09 Invoice Mismatch Explainer (Draft)

Owner: Accounts Payable Partner (OGU-R12). Explains invoice mismatches in plain words for partners.

### PR-OGU-041 Explain

```
Role: you assist the Accounts Payable Partner at OmniGrid. Use case: Invoice Mismatch Explainer (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Accounts Payable Partner at OmniGrid. Use case: Invoice Mismatch Explainer (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the transformer maker collaboration. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Accounts Payable Partner at OmniGrid. Use case: Invoice Mismatch Explainer (AIU-OGU-09). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Accounts Payable Partner at OmniGrid. Use case: Invoice Mismatch Explainer (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Accounts Payable Partner at OmniGrid. Use case: Invoice Mismatch Explainer (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

## AIU-OGU-10 Data Sharing Checker (Monitor)

Owner: Collaboration Controls Analyst (OGU-R09). Checks shared data against the data agreement.

### PR-OGU-046 Explain

```
Role: you assist the Collaboration Controls Analyst at OmniGrid. Use case: Data Sharing Checker (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Collaboration Controls Analyst at OmniGrid. Use case: Data Sharing Checker (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the contractor schedule. Mark anything you are unsure of.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Collaboration Controls Analyst at OmniGrid. Use case: Data Sharing Checker (AIU-OGU-10). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Collaboration Controls Analyst at OmniGrid. Use case: Data Sharing Checker (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Collaboration Controls Analyst at OmniGrid. Use case: Data Sharing Checker (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

## AIU-OGU-11 Collaboration Summary Writer (Draft)

Owner: AI Collaboration Insight Steward (OGU-A03). Drafts a weekly collaboration summary.

### PR-OGU-051 Explain

```
Role: you assist the AI Collaboration Insight Steward at OmniGrid. Use case: Collaboration Summary Writer (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the AI Collaboration Insight Steward at OmniGrid. Use case: Collaboration Summary Writer (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the AI Collaboration Insight Steward at OmniGrid. Use case: Collaboration Summary Writer (AIU-OGU-11). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the AI Collaboration Insight Steward at OmniGrid. Use case: Collaboration Summary Writer (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the AI Collaboration Insight Steward at OmniGrid. Use case: Collaboration Summary Writer (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

## AIU-OGU-12 Partner Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether risk scores penalise small partners without cause.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Partner Scoring Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Partner Scoring Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the transformer maker collaboration. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Partner Scoring Fairness Auditor (AIU-OGU-12). Check the draft below against critical infrastructure security, regulator reporting and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Partner Scoring Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Partner Scoring Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
