# OmniForge AI prompt library (SCM08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Commitment Gap Finder (Monitor)

Owner: Collaboration Planner (OMF-R02). Finds gaps between forecast and partner commitments.

### PR-OMF-001 Explain

```
Role: you assist the Collaboration Planner at OmniForge. Use case: Commitment Gap Finder (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Collaboration Planner at OmniForge. Use case: Commitment Gap Finder (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the transport partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Collaboration Planner at OmniForge. Use case: Commitment Gap Finder (AIU-OMF-01). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Collaboration Planner at OmniForge. Use case: Commitment Gap Finder (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Collaboration Planner at OmniForge. Use case: Commitment Gap Finder (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Reports only.

Human check: Collaboration Planner reviews the output before any use.

## AIU-OMF-02 Late Confirmation Chaser (Draft)

Owner: Order Coordinator (OMF-R03). Drafts reminders for orders not confirmed in time.

### PR-OMF-006 Explain

```
Role: you assist the Order Coordinator at OmniForge. Use case: Late Confirmation Chaser (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Order Coordinator at OmniForge. Use case: Late Confirmation Chaser (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the packaging supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Order Coordinator at OmniForge. Use case: Late Confirmation Chaser (AIU-OMF-02). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Order Coordinator at OmniForge. Use case: Late Confirmation Chaser (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Order Coordinator at OmniForge. Use case: Late Confirmation Chaser (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. The coordinator sends.

Human check: Order Coordinator reviews the output before any use.

## AIU-OMF-03 Change Impact Explainer (Recommend)

Owner: Order Coordinator (OMF-R03). Shows the impact of a partner date change on our plans.

### PR-OMF-011 Explain

```
Role: you assist the Order Coordinator at OmniForge. Use case: Change Impact Explainer (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Order Coordinator at OmniForge. Use case: Change Impact Explainer (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the coal and gypsum supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Order Coordinator at OmniForge. Use case: Change Impact Explainer (AIU-OMF-03). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Order Coordinator at OmniForge. Use case: Change Impact Explainer (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Order Coordinator at OmniForge. Use case: Change Impact Explainer (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a change. The coordinator decides.

Human check: Order Coordinator reviews the output before any use.

## AIU-OMF-04 Notice Mismatch Flagger (Monitor)

Owner: Inbound Logistics Coordinator (OMF-R05). Flags notices that differ from confirmations.

### PR-OMF-016 Explain

```
Role: you assist the Inbound Logistics Coordinator at OmniForge. Use case: Notice Mismatch Flagger (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Inbound Logistics Coordinator at OmniForge. Use case: Notice Mismatch Flagger (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the transport partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Inbound Logistics Coordinator at OmniForge. Use case: Notice Mismatch Flagger (AIU-OMF-04). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Inbound Logistics Coordinator at OmniForge. Use case: Notice Mismatch Flagger (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Inbound Logistics Coordinator at OmniForge. Use case: Notice Mismatch Flagger (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a notice. Alerts only.

Human check: Inbound Logistics Coordinator reviews the output before any use.

## AIU-OMF-05 Partner Risk Scorer (Recommend)

Owner: AI Commitment Risk Owner (OMF-A01). Scores partners on delivery risk from history and signals.

### PR-OMF-021 Explain

```
Role: you assist the AI Commitment Risk Owner at OmniForge. Use case: Partner Risk Scorer (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the AI Commitment Risk Owner at OmniForge. Use case: Partner Risk Scorer (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the packaging supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the AI Commitment Risk Owner at OmniForge. Use case: Partner Risk Scorer (AIU-OMF-05). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the AI Commitment Risk Owner at OmniForge. Use case: Partner Risk Scorer (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the AI Commitment Risk Owner at OmniForge. Use case: Partner Risk Scorer (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: end a partner. The manager decides.

Human check: AI Commitment Risk Owner reviews the output before any use.

## AIU-OMF-06 Consignment Reorder Advisor (Recommend)

Owner: Consignment Stock Controller (OMF-R06). Suggests when partners should refill consignment stock.

### PR-OMF-026 Explain

```
Role: you assist the Consignment Stock Controller at OmniForge. Use case: Consignment Reorder Advisor (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Consignment Stock Controller at OmniForge. Use case: Consignment Reorder Advisor (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the coal and gypsum supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Consignment Stock Controller at OmniForge. Use case: Consignment Reorder Advisor (AIU-OMF-06). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Consignment Stock Controller at OmniForge. Use case: Consignment Reorder Advisor (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Consignment Stock Controller at OmniForge. Use case: Consignment Reorder Advisor (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: order stock. The controller confirms.

Human check: Consignment Stock Controller reviews the output before any use.

## AIU-OMF-07 Quality Issue Summariser (Draft)

Owner: Supplier Quality Partner (OMF-R08). Drafts a summary of open quality issues per partner.

### PR-OMF-031 Explain

```
Role: you assist the Supplier Quality Partner at OmniForge. Use case: Quality Issue Summariser (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Supplier Quality Partner at OmniForge. Use case: Quality Issue Summariser (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the transport partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Supplier Quality Partner at OmniForge. Use case: Quality Issue Summariser (AIU-OMF-07). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Supplier Quality Partner at OmniForge. Use case: Quality Issue Summariser (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Supplier Quality Partner at OmniForge. Use case: Quality Issue Summariser (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an issue. A person checks.

Human check: Supplier Quality Partner reviews the output before any use.

## AIU-OMF-08 Partner Scorecard Writer (Draft)

Owner: Head of Supplier Collaboration (OMF-R01). Drafts a partner performance scorecard.

### PR-OMF-036 Explain

```
Role: you assist the Head of Supplier Collaboration at OmniForge. Use case: Partner Scorecard Writer (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Head of Supplier Collaboration at OmniForge. Use case: Partner Scorecard Writer (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the packaging supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Head of Supplier Collaboration at OmniForge. Use case: Partner Scorecard Writer (AIU-OMF-08). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Head of Supplier Collaboration at OmniForge. Use case: Partner Scorecard Writer (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Head of Supplier Collaboration at OmniForge. Use case: Partner Scorecard Writer (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change terms. The head checks.

Human check: Head of Supplier Collaboration reviews the output before any use.

## AIU-OMF-09 Invoice Mismatch Explainer (Draft)

Owner: Accounts Payable Partner (OMF-R12). Explains invoice mismatches in plain words for partners.

### PR-OMF-041 Explain

```
Role: you assist the Accounts Payable Partner at OmniForge. Use case: Invoice Mismatch Explainer (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Accounts Payable Partner at OmniForge. Use case: Invoice Mismatch Explainer (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the coal and gypsum supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Accounts Payable Partner at OmniForge. Use case: Invoice Mismatch Explainer (AIU-OMF-09). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Accounts Payable Partner at OmniForge. Use case: Invoice Mismatch Explainer (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Accounts Payable Partner at OmniForge. Use case: Invoice Mismatch Explainer (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: pay an invoice. A person sends.

Human check: Accounts Payable Partner reviews the output before any use.

## AIU-OMF-10 Data Sharing Checker (Monitor)

Owner: Collaboration Controls Analyst (OMF-R09). Checks shared data against the data agreement.

### PR-OMF-046 Explain

```
Role: you assist the Collaboration Controls Analyst at OmniForge. Use case: Data Sharing Checker (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Collaboration Controls Analyst at OmniForge. Use case: Data Sharing Checker (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the transport partner schedule. Mark anything you are unsure of.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Collaboration Controls Analyst at OmniForge. Use case: Data Sharing Checker (AIU-OMF-10). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Collaboration Controls Analyst at OmniForge. Use case: Data Sharing Checker (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Collaboration Controls Analyst at OmniForge. Use case: Data Sharing Checker (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share data. Blocks and alerts.

Human check: Collaboration Controls Analyst reviews the output before any use.

## AIU-OMF-11 Collaboration Summary Writer (Draft)

Owner: AI Collaboration Insight Steward (OMF-A03). Drafts a weekly collaboration summary.

### PR-OMF-051 Explain

```
Role: you assist the AI Collaboration Insight Steward at OmniForge. Use case: Collaboration Summary Writer (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the AI Collaboration Insight Steward at OmniForge. Use case: Collaboration Summary Writer (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the packaging supplier forecast. Mark anything you are unsure of.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the AI Collaboration Insight Steward at OmniForge. Use case: Collaboration Summary Writer (AIU-OMF-11). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the AI Collaboration Insight Steward at OmniForge. Use case: Collaboration Summary Writer (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the AI Collaboration Insight Steward at OmniForge. Use case: Collaboration Summary Writer (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change orders. Uses supplied data only.

Human check: AI Collaboration Insight Steward reviews the output before any use.

## AIU-OMF-12 Partner Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether risk scores penalise small partners without cause.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Partner Scoring Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Partner Scoring Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the coal and gypsum supplier collaboration. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Partner Scoring Fairness Auditor (AIU-OMF-12). Check the draft below against supplier quality limits, agreed forecast horizons and data sharing terms. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Partner Scoring Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Partner Scoring Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
