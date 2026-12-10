# OmniWorks AI prompt library (SCM09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Activity Data Gap Finder (Monitor)

Owner: Sustainability Data Manager (OW-R02). Finds missing or unusual activity data before calculation.

### PR-OW-001 Explain

```
Role: you assist the Sustainability Data Manager at OmniWorks. Use case: Activity Data Gap Finder (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Sustainability Data Manager at OmniWorks. Use case: Activity Data Gap Finder (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant energy report. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Sustainability Data Manager at OmniWorks. Use case: Activity Data Gap Finder (AIU-OW-01). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Sustainability Data Manager at OmniWorks. Use case: Activity Data Gap Finder (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Sustainability Data Manager at OmniWorks. Use case: Activity Data Gap Finder (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

## AIU-OW-02 Gap Estimator (Recommend)

Owner: AI Data Gap Filler Owner (OW-A01). Proposes estimates for missing data by the agreed method, labelled.

### PR-OW-006 Explain

```
Role: you assist the AI Data Gap Filler Owner at OmniWorks. Use case: Gap Estimator (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Data Gap Filler Owner at OmniWorks. Use case: Gap Estimator (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier steel emissions. Mark anything you are unsure of.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Data Gap Filler Owner at OmniWorks. Use case: Gap Estimator (AIU-OW-02). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Data Gap Filler Owner at OmniWorks. Use case: Gap Estimator (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Data Gap Filler Owner at OmniWorks. Use case: Gap Estimator (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

## AIU-OW-03 Supplier Report Extractor (Recommend)

Owner: Supplier Sustainability Manager (OW-R05). Extracts emission figures from supplier reports with page references.

### PR-OW-011 Explain

```
Role: you assist the Supplier Sustainability Manager at OmniWorks. Use case: Supplier Report Extractor (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Supplier Sustainability Manager at OmniWorks. Use case: Supplier Report Extractor (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine product footprint. Mark anything you are unsure of.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Supplier Sustainability Manager at OmniWorks. Use case: Supplier Report Extractor (AIU-OW-03). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Supplier Sustainability Manager at OmniWorks. Use case: Supplier Report Extractor (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Supplier Sustainability Manager at OmniWorks. Use case: Supplier Report Extractor (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

## AIU-OW-04 Footprint Hotspot Finder (Recommend)

Owner: Product Footprint Analyst (OW-R04). Shows the biggest contributors to a product footprint.

### PR-OW-016 Explain

```
Role: you assist the Product Footprint Analyst at OmniWorks. Use case: Footprint Hotspot Finder (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Product Footprint Analyst at OmniWorks. Use case: Footprint Hotspot Finder (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant energy report. Mark anything you are unsure of.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Product Footprint Analyst at OmniWorks. Use case: Footprint Hotspot Finder (AIU-OW-04). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Product Footprint Analyst at OmniWorks. Use case: Footprint Hotspot Finder (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Product Footprint Analyst at OmniWorks. Use case: Footprint Hotspot Finder (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

## AIU-OW-05 Mode Shift Advisor (Recommend)

Owner: Logistics Emissions Analyst (OW-R07). Compares emission and cost of transport options.

### PR-OW-021 Explain

```
Role: you assist the Logistics Emissions Analyst at OmniWorks. Use case: Mode Shift Advisor (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Logistics Emissions Analyst at OmniWorks. Use case: Mode Shift Advisor (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier steel emissions. Mark anything you are unsure of.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Logistics Emissions Analyst at OmniWorks. Use case: Mode Shift Advisor (AIU-OW-05). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Logistics Emissions Analyst at OmniWorks. Use case: Mode Shift Advisor (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Logistics Emissions Analyst at OmniWorks. Use case: Mode Shift Advisor (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

## AIU-OW-06 Factor Update Watcher (Monitor)

Owner: Carbon Accounting Analyst (OW-R03). Flags new factor versions from named sources.

### PR-OW-026 Explain

```
Role: you assist the Carbon Accounting Analyst at OmniWorks. Use case: Factor Update Watcher (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Carbon Accounting Analyst at OmniWorks. Use case: Factor Update Watcher (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine product footprint. Mark anything you are unsure of.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Carbon Accounting Analyst at OmniWorks. Use case: Factor Update Watcher (AIU-OW-06). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Carbon Accounting Analyst at OmniWorks. Use case: Factor Update Watcher (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Carbon Accounting Analyst at OmniWorks. Use case: Factor Update Watcher (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

## AIU-OW-07 Target Progress Narrator (Draft)

Owner: AI Sustainability Insight Steward (OW-A03). Explains progress against targets in plain words.

### PR-OW-031 Explain

```
Role: you assist the AI Sustainability Insight Steward at OmniWorks. Use case: Target Progress Narrator (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the AI Sustainability Insight Steward at OmniWorks. Use case: Target Progress Narrator (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant energy report. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the AI Sustainability Insight Steward at OmniWorks. Use case: Target Progress Narrator (AIU-OW-07). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the AI Sustainability Insight Steward at OmniWorks. Use case: Target Progress Narrator (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the AI Sustainability Insight Steward at OmniWorks. Use case: Target Progress Narrator (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

## AIU-OW-08 Disclosure Pack Drafter (Draft)

Owner: Chief Sustainability Officer (OW-R01). Drafts disclosure sections from approved figures.

### PR-OW-036 Explain

```
Role: you assist the Chief Sustainability Officer at OmniWorks. Use case: Disclosure Pack Drafter (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Chief Sustainability Officer at OmniWorks. Use case: Disclosure Pack Drafter (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier steel emissions. Mark anything you are unsure of.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Chief Sustainability Officer at OmniWorks. Use case: Disclosure Pack Drafter (AIU-OW-08). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Chief Sustainability Officer at OmniWorks. Use case: Disclosure Pack Drafter (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Chief Sustainability Officer at OmniWorks. Use case: Disclosure Pack Drafter (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

## AIU-OW-09 Investor Answer Drafter (Draft)

Owner: Investor Relations Partner (OW-R12). Drafts answers to investor questions from approved figures.

### PR-OW-041 Explain

```
Role: you assist the Investor Relations Partner at OmniWorks. Use case: Investor Answer Drafter (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Investor Relations Partner at OmniWorks. Use case: Investor Answer Drafter (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine product footprint. Mark anything you are unsure of.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Investor Relations Partner at OmniWorks. Use case: Investor Answer Drafter (AIU-OW-09). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Investor Relations Partner at OmniWorks. Use case: Investor Answer Drafter (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Investor Relations Partner at OmniWorks. Use case: Investor Answer Drafter (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

## AIU-OW-10 Figure Change Watcher (Monitor)

Owner: Sustainability Controls Analyst (OW-R09). Flags changes to reported figures after approval.

### PR-OW-046 Explain

```
Role: you assist the Sustainability Controls Analyst at OmniWorks. Use case: Figure Change Watcher (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Sustainability Controls Analyst at OmniWorks. Use case: Figure Change Watcher (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the plant energy report. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Sustainability Controls Analyst at OmniWorks. Use case: Figure Change Watcher (AIU-OW-10). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Sustainability Controls Analyst at OmniWorks. Use case: Figure Change Watcher (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Sustainability Controls Analyst at OmniWorks. Use case: Figure Change Watcher (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

## AIU-OW-11 Waste Trend Watcher (Monitor)

Owner: Waste and Circularity Lead (OW-R08). Flags rising landfill waste by site.

### PR-OW-051 Explain

```
Role: you assist the Waste and Circularity Lead at OmniWorks. Use case: Waste Trend Watcher (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Waste and Circularity Lead at OmniWorks. Use case: Waste Trend Watcher (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier steel emissions. Mark anything you are unsure of.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Waste and Circularity Lead at OmniWorks. Use case: Waste Trend Watcher (AIU-OW-11). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Waste and Circularity Lead at OmniWorks. Use case: Waste Trend Watcher (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Waste and Circularity Lead at OmniWorks. Use case: Waste Trend Watcher (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

## AIU-OW-12 Supplier Rating Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether ratings penalise suppliers that lack data tools.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Rating Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Rating Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the machine product footprint. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Rating Fairness Auditor (AIU-OW-12). Check the draft below against customer tender footprint rules, product declarations and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Rating Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Rating Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
