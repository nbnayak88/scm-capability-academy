# OmniVibe AI prompt library (SCM08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Commitment Gap Finder (Monitor)

Owner: Collaboration Planner (OVC-R02). Finds gaps between forecast and partner commitments.

### PR-OVC-001 Explain

```
Role: you assist the Collaboration Planner at OmniVibe. Use case: Commitment Gap Finder (AIU-OVC-01). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Collaboration Planner at OmniVibe. Use case: Commitment Gap Finder (AIU-OVC-01). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the logistics partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Collaboration Planner at OmniVibe. Use case: Commitment Gap Finder (AIU-OVC-01). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Collaboration Planner at OmniVibe. Use case: Commitment Gap Finder (AIU-OVC-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Collaboration Planner at OmniVibe. Use case: Commitment Gap Finder (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

## AIU-OVC-02 Late Confirmation Chaser (Draft)

Owner: Order Coordinator (OVC-R03). Drafts reminders for orders not confirmed in time.

### PR-OVC-006 Explain

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Late Confirmation Chaser (AIU-OVC-02). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Late Confirmation Chaser (AIU-OVC-02). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics maker forecast. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Late Confirmation Chaser (AIU-OVC-02). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Late Confirmation Chaser (AIU-OVC-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Late Confirmation Chaser (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

## AIU-OVC-03 Change Impact Explainer (Recommend)

Owner: Order Coordinator (OVC-R03). Shows the impact of a partner date change on our plans.

### PR-OVC-011 Explain

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Change Impact Explainer (AIU-OVC-03). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Change Impact Explainer (AIU-OVC-03). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the garment factory collaboration. Mark anything you are unsure of.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Change Impact Explainer (AIU-OVC-03). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Change Impact Explainer (AIU-OVC-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Order Coordinator at OmniVibe. Use case: Change Impact Explainer (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

## AIU-OVC-04 Notice Mismatch Flagger (Monitor)

Owner: Inbound Logistics Coordinator (OVC-R05). Flags notices that differ from confirmations.

### PR-OVC-016 Explain

```
Role: you assist the Inbound Logistics Coordinator at OmniVibe. Use case: Notice Mismatch Flagger (AIU-OVC-04). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Inbound Logistics Coordinator at OmniVibe. Use case: Notice Mismatch Flagger (AIU-OVC-04). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the logistics partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Inbound Logistics Coordinator at OmniVibe. Use case: Notice Mismatch Flagger (AIU-OVC-04). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Inbound Logistics Coordinator at OmniVibe. Use case: Notice Mismatch Flagger (AIU-OVC-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Inbound Logistics Coordinator at OmniVibe. Use case: Notice Mismatch Flagger (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

## AIU-OVC-05 Partner Risk Scorer (Recommend)

Owner: AI Commitment Risk Owner (OVC-A01). Scores partners on delivery risk from history and signals.

### PR-OVC-021 Explain

```
Role: you assist the AI Commitment Risk Owner at OmniVibe. Use case: Partner Risk Scorer (AIU-OVC-05). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the AI Commitment Risk Owner at OmniVibe. Use case: Partner Risk Scorer (AIU-OVC-05). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics maker forecast. Mark anything you are unsure of.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the AI Commitment Risk Owner at OmniVibe. Use case: Partner Risk Scorer (AIU-OVC-05). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the AI Commitment Risk Owner at OmniVibe. Use case: Partner Risk Scorer (AIU-OVC-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the AI Commitment Risk Owner at OmniVibe. Use case: Partner Risk Scorer (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

## AIU-OVC-06 Consignment Reorder Advisor (Recommend)

Owner: Consignment Stock Controller (OVC-R06). Suggests when partners should refill consignment stock.

### PR-OVC-026 Explain

```
Role: you assist the Consignment Stock Controller at OmniVibe. Use case: Consignment Reorder Advisor (AIU-OVC-06). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Consignment Stock Controller at OmniVibe. Use case: Consignment Reorder Advisor (AIU-OVC-06). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the garment factory collaboration. Mark anything you are unsure of.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Consignment Stock Controller at OmniVibe. Use case: Consignment Reorder Advisor (AIU-OVC-06). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Consignment Stock Controller at OmniVibe. Use case: Consignment Reorder Advisor (AIU-OVC-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Consignment Stock Controller at OmniVibe. Use case: Consignment Reorder Advisor (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

## AIU-OVC-07 Quality Issue Summariser (Draft)

Owner: Supplier Quality Partner (OVC-R08). Drafts a summary of open quality issues per partner.

### PR-OVC-031 Explain

```
Role: you assist the Supplier Quality Partner at OmniVibe. Use case: Quality Issue Summariser (AIU-OVC-07). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Supplier Quality Partner at OmniVibe. Use case: Quality Issue Summariser (AIU-OVC-07). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the logistics partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Supplier Quality Partner at OmniVibe. Use case: Quality Issue Summariser (AIU-OVC-07). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Supplier Quality Partner at OmniVibe. Use case: Quality Issue Summariser (AIU-OVC-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Supplier Quality Partner at OmniVibe. Use case: Quality Issue Summariser (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

## AIU-OVC-08 Partner Scorecard Writer (Draft)

Owner: Head of Supplier Collaboration (OVC-R01). Drafts a partner performance scorecard.

### PR-OVC-036 Explain

```
Role: you assist the Head of Supplier Collaboration at OmniVibe. Use case: Partner Scorecard Writer (AIU-OVC-08). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Head of Supplier Collaboration at OmniVibe. Use case: Partner Scorecard Writer (AIU-OVC-08). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics maker forecast. Mark anything you are unsure of.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Head of Supplier Collaboration at OmniVibe. Use case: Partner Scorecard Writer (AIU-OVC-08). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Head of Supplier Collaboration at OmniVibe. Use case: Partner Scorecard Writer (AIU-OVC-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Head of Supplier Collaboration at OmniVibe. Use case: Partner Scorecard Writer (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

## AIU-OVC-09 Invoice Mismatch Explainer (Draft)

Owner: Accounts Payable Partner (OVC-R12). Explains invoice mismatches in plain words for partners.

### PR-OVC-041 Explain

```
Role: you assist the Accounts Payable Partner at OmniVibe. Use case: Invoice Mismatch Explainer (AIU-OVC-09). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Accounts Payable Partner at OmniVibe. Use case: Invoice Mismatch Explainer (AIU-OVC-09). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the garment factory collaboration. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Accounts Payable Partner at OmniVibe. Use case: Invoice Mismatch Explainer (AIU-OVC-09). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Accounts Payable Partner at OmniVibe. Use case: Invoice Mismatch Explainer (AIU-OVC-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Accounts Payable Partner at OmniVibe. Use case: Invoice Mismatch Explainer (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

## AIU-OVC-10 Data Sharing Checker (Monitor)

Owner: Collaboration Controls Analyst (OVC-R09). Checks shared data against the data agreement.

### PR-OVC-046 Explain

```
Role: you assist the Collaboration Controls Analyst at OmniVibe. Use case: Data Sharing Checker (AIU-OVC-10). Explain in plain words what this use case does for consumer electronics and accessories, and list what it must never do.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the Collaboration Controls Analyst at OmniVibe. Use case: Data Sharing Checker (AIU-OVC-10). Using only the approved inputs below, draft the output for store and e-commerce fulfilment stock for the logistics partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the Collaboration Controls Analyst at OmniVibe. Use case: Data Sharing Checker (AIU-OVC-10). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the Collaboration Controls Analyst at OmniVibe. Use case: Data Sharing Checker (AIU-OVC-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the Collaboration Controls Analyst at OmniVibe. Use case: Data Sharing Checker (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

## AIU-OVC-11 Collaboration Summary Writer (Draft)

Owner: AI Collaboration Insight Steward (OVC-A03). Drafts a weekly collaboration summary.

### PR-OVC-051 Explain

```
Role: you assist the AI Collaboration Insight Steward at OmniVibe. Use case: Collaboration Summary Writer (AIU-OVC-11). Explain in plain words what this use case does for seasonal apparel and footwear, and list what it must never do.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the AI Collaboration Insight Steward at OmniVibe. Use case: Collaboration Summary Writer (AIU-OVC-11). Using only the approved inputs below, draft the output for consumer electronics and accessories for the electronics maker forecast. Mark anything you are unsure of.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the AI Collaboration Insight Steward at OmniVibe. Use case: Collaboration Summary Writer (AIU-OVC-11). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the AI Collaboration Insight Steward at OmniVibe. Use case: Collaboration Summary Writer (AIU-OVC-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the AI Collaboration Insight Steward at OmniVibe. Use case: Collaboration Summary Writer (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

## AIU-OVC-12 Partner Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether risk scores penalise small partners without cause.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Partner Scoring Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for store and e-commerce fulfilment stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Partner Scoring Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for seasonal apparel and footwear for the garment factory collaboration. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Partner Scoring Fairness Auditor (AIU-OVC-12). Check the draft below against supplier code of conduct, factory audits and agreed data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Partner Scoring Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Partner Scoring Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
