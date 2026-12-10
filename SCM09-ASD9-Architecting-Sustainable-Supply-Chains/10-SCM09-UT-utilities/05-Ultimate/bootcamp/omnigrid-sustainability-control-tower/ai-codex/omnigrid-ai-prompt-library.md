# OmniGrid AI prompt library (SCM09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Activity Data Gap Finder (Monitor)

Owner: Sustainability Data Manager (OGU-R02). Finds missing or unusual activity data before calculation.

### PR-OGU-001 Explain

```
Role: you assist the Sustainability Data Manager at OmniGrid. Use case: Activity Data Gap Finder (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Sustainability Data Manager at OmniGrid. Use case: Activity Data Gap Finder (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the fleet emissions report. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Sustainability Data Manager at OmniGrid. Use case: Activity Data Gap Finder (AIU-OGU-01). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Sustainability Data Manager at OmniGrid. Use case: Activity Data Gap Finder (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Sustainability Data Manager at OmniGrid. Use case: Activity Data Gap Finder (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

## AIU-OGU-02 Gap Estimator (Recommend)

Owner: AI Data Gap Filler Owner (OGU-A01). Proposes estimates for missing data by the agreed method, labelled.

### PR-OGU-006 Explain

```
Role: you assist the AI Data Gap Filler Owner at OmniGrid. Use case: Gap Estimator (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the AI Data Gap Filler Owner at OmniGrid. Use case: Gap Estimator (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the SF6 gas leak report. Mark anything you are unsure of.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the AI Data Gap Filler Owner at OmniGrid. Use case: Gap Estimator (AIU-OGU-02). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the AI Data Gap Filler Owner at OmniGrid. Use case: Gap Estimator (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the AI Data Gap Filler Owner at OmniGrid. Use case: Gap Estimator (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

## AIU-OGU-03 Supplier Report Extractor (Recommend)

Owner: Supplier Sustainability Manager (OGU-R05). Extracts emission figures from supplier reports with page references.

### PR-OGU-011 Explain

```
Role: you assist the Supplier Sustainability Manager at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Supplier Sustainability Manager at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the grid loss emissions report. Mark anything you are unsure of.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Supplier Sustainability Manager at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-03). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Supplier Sustainability Manager at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Supplier Sustainability Manager at OmniGrid. Use case: Supplier Report Extractor (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

## AIU-OGU-04 Footprint Hotspot Finder (Recommend)

Owner: Product Footprint Analyst (OGU-R04). Shows the biggest contributors to a product footprint.

### PR-OGU-016 Explain

```
Role: you assist the Product Footprint Analyst at OmniGrid. Use case: Footprint Hotspot Finder (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Product Footprint Analyst at OmniGrid. Use case: Footprint Hotspot Finder (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the fleet emissions report. Mark anything you are unsure of.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Product Footprint Analyst at OmniGrid. Use case: Footprint Hotspot Finder (AIU-OGU-04). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Product Footprint Analyst at OmniGrid. Use case: Footprint Hotspot Finder (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Product Footprint Analyst at OmniGrid. Use case: Footprint Hotspot Finder (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

## AIU-OGU-05 Mode Shift Advisor (Recommend)

Owner: Logistics Emissions Analyst (OGU-R07). Compares emission and cost of transport options.

### PR-OGU-021 Explain

```
Role: you assist the Logistics Emissions Analyst at OmniGrid. Use case: Mode Shift Advisor (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Logistics Emissions Analyst at OmniGrid. Use case: Mode Shift Advisor (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the SF6 gas leak report. Mark anything you are unsure of.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Logistics Emissions Analyst at OmniGrid. Use case: Mode Shift Advisor (AIU-OGU-05). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Logistics Emissions Analyst at OmniGrid. Use case: Mode Shift Advisor (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Logistics Emissions Analyst at OmniGrid. Use case: Mode Shift Advisor (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

## AIU-OGU-06 Factor Update Watcher (Monitor)

Owner: Carbon Accounting Analyst (OGU-R03). Flags new factor versions from named sources.

### PR-OGU-026 Explain

```
Role: you assist the Carbon Accounting Analyst at OmniGrid. Use case: Factor Update Watcher (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Carbon Accounting Analyst at OmniGrid. Use case: Factor Update Watcher (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the grid loss emissions report. Mark anything you are unsure of.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Carbon Accounting Analyst at OmniGrid. Use case: Factor Update Watcher (AIU-OGU-06). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Carbon Accounting Analyst at OmniGrid. Use case: Factor Update Watcher (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Carbon Accounting Analyst at OmniGrid. Use case: Factor Update Watcher (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

## AIU-OGU-07 Target Progress Narrator (Draft)

Owner: AI Sustainability Insight Steward (OGU-A03). Explains progress against targets in plain words.

### PR-OGU-031 Explain

```
Role: you assist the AI Sustainability Insight Steward at OmniGrid. Use case: Target Progress Narrator (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the AI Sustainability Insight Steward at OmniGrid. Use case: Target Progress Narrator (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the fleet emissions report. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the AI Sustainability Insight Steward at OmniGrid. Use case: Target Progress Narrator (AIU-OGU-07). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the AI Sustainability Insight Steward at OmniGrid. Use case: Target Progress Narrator (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the AI Sustainability Insight Steward at OmniGrid. Use case: Target Progress Narrator (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

## AIU-OGU-08 Disclosure Pack Drafter (Draft)

Owner: Chief Sustainability Officer (OGU-R01). Drafts disclosure sections from approved figures.

### PR-OGU-036 Explain

```
Role: you assist the Chief Sustainability Officer at OmniGrid. Use case: Disclosure Pack Drafter (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Chief Sustainability Officer at OmniGrid. Use case: Disclosure Pack Drafter (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the SF6 gas leak report. Mark anything you are unsure of.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Chief Sustainability Officer at OmniGrid. Use case: Disclosure Pack Drafter (AIU-OGU-08). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Chief Sustainability Officer at OmniGrid. Use case: Disclosure Pack Drafter (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Chief Sustainability Officer at OmniGrid. Use case: Disclosure Pack Drafter (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

## AIU-OGU-09 Investor Answer Drafter (Draft)

Owner: Investor Relations Partner (OGU-R12). Drafts answers to investor questions from approved figures.

### PR-OGU-041 Explain

```
Role: you assist the Investor Relations Partner at OmniGrid. Use case: Investor Answer Drafter (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Investor Relations Partner at OmniGrid. Use case: Investor Answer Drafter (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the grid loss emissions report. Mark anything you are unsure of.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Investor Relations Partner at OmniGrid. Use case: Investor Answer Drafter (AIU-OGU-09). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Investor Relations Partner at OmniGrid. Use case: Investor Answer Drafter (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Investor Relations Partner at OmniGrid. Use case: Investor Answer Drafter (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

## AIU-OGU-10 Figure Change Watcher (Monitor)

Owner: Sustainability Controls Analyst (OGU-R09). Flags changes to reported figures after approval.

### PR-OGU-046 Explain

```
Role: you assist the Sustainability Controls Analyst at OmniGrid. Use case: Figure Change Watcher (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Sustainability Controls Analyst at OmniGrid. Use case: Figure Change Watcher (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the fleet emissions report. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Sustainability Controls Analyst at OmniGrid. Use case: Figure Change Watcher (AIU-OGU-10). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Sustainability Controls Analyst at OmniGrid. Use case: Figure Change Watcher (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Sustainability Controls Analyst at OmniGrid. Use case: Figure Change Watcher (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

## AIU-OGU-11 Waste Trend Watcher (Monitor)

Owner: Waste and Circularity Lead (OGU-R08). Flags rising landfill waste by site.

### PR-OGU-051 Explain

```
Role: you assist the Waste and Circularity Lead at OmniGrid. Use case: Waste Trend Watcher (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Waste and Circularity Lead at OmniGrid. Use case: Waste Trend Watcher (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the SF6 gas leak report. Mark anything you are unsure of.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Waste and Circularity Lead at OmniGrid. Use case: Waste Trend Watcher (AIU-OGU-11). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Waste and Circularity Lead at OmniGrid. Use case: Waste Trend Watcher (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Waste and Circularity Lead at OmniGrid. Use case: Waste Trend Watcher (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

## AIU-OGU-12 Supplier Rating Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether ratings penalise suppliers that lack data tools.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Rating Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Rating Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the grid loss emissions report. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Rating Fairness Auditor (AIU-OGU-12). Check the draft below against regulator emissions reporting, SF6 leak rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Rating Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Rating Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
