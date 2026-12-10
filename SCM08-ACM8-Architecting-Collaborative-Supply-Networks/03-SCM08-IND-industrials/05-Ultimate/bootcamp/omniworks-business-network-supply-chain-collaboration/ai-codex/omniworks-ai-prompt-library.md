# OmniWorks AI prompt library (SCM08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Commitment Gap Finder (Monitor)

Owner: Collaboration Planner (OW-R02). Finds gaps between forecast and partner commitments.

### PR-OW-001 Explain

```
Role: you assist the Collaboration Planner at OmniWorks. Use case: Commitment Gap Finder (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Collaboration Planner at OmniWorks. Use case: Commitment Gap Finder (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the electronics supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Collaboration Planner at OmniWorks. Use case: Commitment Gap Finder (AIU-OW-01). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Collaboration Planner at OmniWorks. Use case: Commitment Gap Finder (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Collaboration Planner at OmniWorks. Use case: Commitment Gap Finder (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

## AIU-OW-02 Late Confirmation Chaser (Draft)

Owner: Order Coordinator (OW-R03). Drafts reminders for orders not confirmed in time.

### PR-OW-006 Explain

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Late Confirmation Chaser (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Late Confirmation Chaser (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the contract machining partner. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Late Confirmation Chaser (AIU-OW-02). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Late Confirmation Chaser (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Late Confirmation Chaser (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

## AIU-OW-03 Change Impact Explainer (Recommend)

Owner: Order Coordinator (OW-R03). Shows the impact of a partner date change on our plans.

### PR-OW-011 Explain

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Change Impact Explainer (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Change Impact Explainer (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the casting supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Change Impact Explainer (AIU-OW-03). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Change Impact Explainer (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Order Coordinator at OmniWorks. Use case: Change Impact Explainer (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

## AIU-OW-04 Notice Mismatch Flagger (Monitor)

Owner: Inbound Logistics Coordinator (OW-R05). Flags notices that differ from confirmations.

### PR-OW-016 Explain

```
Role: you assist the Inbound Logistics Coordinator at OmniWorks. Use case: Notice Mismatch Flagger (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Inbound Logistics Coordinator at OmniWorks. Use case: Notice Mismatch Flagger (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the electronics supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Inbound Logistics Coordinator at OmniWorks. Use case: Notice Mismatch Flagger (AIU-OW-04). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Inbound Logistics Coordinator at OmniWorks. Use case: Notice Mismatch Flagger (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Inbound Logistics Coordinator at OmniWorks. Use case: Notice Mismatch Flagger (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

## AIU-OW-05 Partner Risk Scorer (Recommend)

Owner: AI Commitment Risk Owner (OW-A01). Scores partners on delivery risk from history and signals.

### PR-OW-021 Explain

```
Role: you assist the AI Commitment Risk Owner at OmniWorks. Use case: Partner Risk Scorer (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the AI Commitment Risk Owner at OmniWorks. Use case: Partner Risk Scorer (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the contract machining partner. Mark anything you are unsure of.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the AI Commitment Risk Owner at OmniWorks. Use case: Partner Risk Scorer (AIU-OW-05). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the AI Commitment Risk Owner at OmniWorks. Use case: Partner Risk Scorer (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the AI Commitment Risk Owner at OmniWorks. Use case: Partner Risk Scorer (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

## AIU-OW-06 Consignment Reorder Advisor (Recommend)

Owner: Consignment Stock Controller (OW-R06). Suggests when partners should refill consignment stock.

### PR-OW-026 Explain

```
Role: you assist the Consignment Stock Controller at OmniWorks. Use case: Consignment Reorder Advisor (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Consignment Stock Controller at OmniWorks. Use case: Consignment Reorder Advisor (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the casting supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Consignment Stock Controller at OmniWorks. Use case: Consignment Reorder Advisor (AIU-OW-06). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Consignment Stock Controller at OmniWorks. Use case: Consignment Reorder Advisor (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Consignment Stock Controller at OmniWorks. Use case: Consignment Reorder Advisor (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

## AIU-OW-07 Quality Issue Summariser (Draft)

Owner: Supplier Quality Partner (OW-R08). Drafts a summary of open quality issues per partner.

### PR-OW-031 Explain

```
Role: you assist the Supplier Quality Partner at OmniWorks. Use case: Quality Issue Summariser (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Supplier Quality Partner at OmniWorks. Use case: Quality Issue Summariser (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the electronics supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Supplier Quality Partner at OmniWorks. Use case: Quality Issue Summariser (AIU-OW-07). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Supplier Quality Partner at OmniWorks. Use case: Quality Issue Summariser (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Supplier Quality Partner at OmniWorks. Use case: Quality Issue Summariser (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

## AIU-OW-08 Partner Scorecard Writer (Draft)

Owner: Head of Supplier Collaboration (OW-R01). Drafts a partner performance scorecard.

### PR-OW-036 Explain

```
Role: you assist the Head of Supplier Collaboration at OmniWorks. Use case: Partner Scorecard Writer (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Head of Supplier Collaboration at OmniWorks. Use case: Partner Scorecard Writer (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the contract machining partner. Mark anything you are unsure of.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Head of Supplier Collaboration at OmniWorks. Use case: Partner Scorecard Writer (AIU-OW-08). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Head of Supplier Collaboration at OmniWorks. Use case: Partner Scorecard Writer (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Head of Supplier Collaboration at OmniWorks. Use case: Partner Scorecard Writer (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

## AIU-OW-09 Invoice Mismatch Explainer (Draft)

Owner: Accounts Payable Partner (OW-R12). Explains invoice mismatches in plain words for partners.

### PR-OW-041 Explain

```
Role: you assist the Accounts Payable Partner at OmniWorks. Use case: Invoice Mismatch Explainer (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Accounts Payable Partner at OmniWorks. Use case: Invoice Mismatch Explainer (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the casting supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Accounts Payable Partner at OmniWorks. Use case: Invoice Mismatch Explainer (AIU-OW-09). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Accounts Payable Partner at OmniWorks. Use case: Invoice Mismatch Explainer (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Accounts Payable Partner at OmniWorks. Use case: Invoice Mismatch Explainer (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

## AIU-OW-10 Data Sharing Checker (Monitor)

Owner: Collaboration Controls Analyst (OW-R09). Checks shared data against the data agreement.

### PR-OW-046 Explain

```
Role: you assist the Collaboration Controls Analyst at OmniWorks. Use case: Data Sharing Checker (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Collaboration Controls Analyst at OmniWorks. Use case: Data Sharing Checker (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the electronics supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Collaboration Controls Analyst at OmniWorks. Use case: Data Sharing Checker (AIU-OW-10). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Collaboration Controls Analyst at OmniWorks. Use case: Data Sharing Checker (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Collaboration Controls Analyst at OmniWorks. Use case: Data Sharing Checker (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

## AIU-OW-11 Collaboration Summary Writer (Draft)

Owner: AI Collaboration Insight Steward (OW-A03). Drafts a weekly collaboration summary.

### PR-OW-051 Explain

```
Role: you assist the AI Collaboration Insight Steward at OmniWorks. Use case: Collaboration Summary Writer (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the AI Collaboration Insight Steward at OmniWorks. Use case: Collaboration Summary Writer (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the contract machining partner. Mark anything you are unsure of.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the AI Collaboration Insight Steward at OmniWorks. Use case: Collaboration Summary Writer (AIU-OW-11). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the AI Collaboration Insight Steward at OmniWorks. Use case: Collaboration Summary Writer (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the AI Collaboration Insight Steward at OmniWorks. Use case: Collaboration Summary Writer (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

## AIU-OW-12 Partner Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether risk scores penalise small partners without cause.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Partner Scoring Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Partner Scoring Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the casting supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Partner Scoring Fairness Auditor (AIU-OW-12). Check the draft below against supplier quality agreements, export control on drawings and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Partner Scoring Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Partner Scoring Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
