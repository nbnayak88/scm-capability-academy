# OmniForge AI prompt library (SCM09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Activity Data Gap Finder (Monitor)

Owner: Sustainability Data Manager (OMF-R02). Finds missing or unusual activity data before calculation.

### PR-OMF-001 Explain

```
Role: you assist the Sustainability Data Manager at OmniForge. Use case: Activity Data Gap Finder (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Sustainability Data Manager at OmniForge. Use case: Activity Data Gap Finder (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the product footprint for green cement. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Sustainability Data Manager at OmniForge. Use case: Activity Data Gap Finder (AIU-OMF-01). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Sustainability Data Manager at OmniForge. Use case: Activity Data Gap Finder (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Sustainability Data Manager at OmniForge. Use case: Activity Data Gap Finder (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

## AIU-OMF-02 Gap Estimator (Recommend)

Owner: AI Data Gap Filler Owner (OMF-A01). Proposes estimates for missing data by the agreed method, labelled.

### PR-OMF-006 Explain

```
Role: you assist the AI Data Gap Filler Owner at OmniForge. Use case: Gap Estimator (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the AI Data Gap Filler Owner at OmniForge. Use case: Gap Estimator (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the alternative fuel tracking. Mark anything you are unsure of.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the AI Data Gap Filler Owner at OmniForge. Use case: Gap Estimator (AIU-OMF-02). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the AI Data Gap Filler Owner at OmniForge. Use case: Gap Estimator (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the AI Data Gap Filler Owner at OmniForge. Use case: Gap Estimator (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

## AIU-OMF-03 Supplier Report Extractor (Recommend)

Owner: Supplier Sustainability Manager (OMF-R05). Extracts emission figures from supplier reports with page references.

### PR-OMF-011 Explain

```
Role: you assist the Supplier Sustainability Manager at OmniForge. Use case: Supplier Report Extractor (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Supplier Sustainability Manager at OmniForge. Use case: Supplier Report Extractor (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement carbon intensity report. Mark anything you are unsure of.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Supplier Sustainability Manager at OmniForge. Use case: Supplier Report Extractor (AIU-OMF-03). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Supplier Sustainability Manager at OmniForge. Use case: Supplier Report Extractor (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Supplier Sustainability Manager at OmniForge. Use case: Supplier Report Extractor (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

## AIU-OMF-04 Footprint Hotspot Finder (Recommend)

Owner: Product Footprint Analyst (OMF-R04). Shows the biggest contributors to a product footprint.

### PR-OMF-016 Explain

```
Role: you assist the Product Footprint Analyst at OmniForge. Use case: Footprint Hotspot Finder (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Product Footprint Analyst at OmniForge. Use case: Footprint Hotspot Finder (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the product footprint for green cement. Mark anything you are unsure of.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Product Footprint Analyst at OmniForge. Use case: Footprint Hotspot Finder (AIU-OMF-04). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Product Footprint Analyst at OmniForge. Use case: Footprint Hotspot Finder (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Product Footprint Analyst at OmniForge. Use case: Footprint Hotspot Finder (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

## AIU-OMF-05 Mode Shift Advisor (Recommend)

Owner: Logistics Emissions Analyst (OMF-R07). Compares emission and cost of transport options.

### PR-OMF-021 Explain

```
Role: you assist the Logistics Emissions Analyst at OmniForge. Use case: Mode Shift Advisor (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Logistics Emissions Analyst at OmniForge. Use case: Mode Shift Advisor (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the alternative fuel tracking. Mark anything you are unsure of.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Logistics Emissions Analyst at OmniForge. Use case: Mode Shift Advisor (AIU-OMF-05). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Logistics Emissions Analyst at OmniForge. Use case: Mode Shift Advisor (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Logistics Emissions Analyst at OmniForge. Use case: Mode Shift Advisor (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

## AIU-OMF-06 Factor Update Watcher (Monitor)

Owner: Carbon Accounting Analyst (OMF-R03). Flags new factor versions from named sources.

### PR-OMF-026 Explain

```
Role: you assist the Carbon Accounting Analyst at OmniForge. Use case: Factor Update Watcher (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Carbon Accounting Analyst at OmniForge. Use case: Factor Update Watcher (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement carbon intensity report. Mark anything you are unsure of.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Carbon Accounting Analyst at OmniForge. Use case: Factor Update Watcher (AIU-OMF-06). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Carbon Accounting Analyst at OmniForge. Use case: Factor Update Watcher (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Carbon Accounting Analyst at OmniForge. Use case: Factor Update Watcher (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

## AIU-OMF-07 Target Progress Narrator (Draft)

Owner: AI Sustainability Insight Steward (OMF-A03). Explains progress against targets in plain words.

### PR-OMF-031 Explain

```
Role: you assist the AI Sustainability Insight Steward at OmniForge. Use case: Target Progress Narrator (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the AI Sustainability Insight Steward at OmniForge. Use case: Target Progress Narrator (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the product footprint for green cement. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the AI Sustainability Insight Steward at OmniForge. Use case: Target Progress Narrator (AIU-OMF-07). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the AI Sustainability Insight Steward at OmniForge. Use case: Target Progress Narrator (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the AI Sustainability Insight Steward at OmniForge. Use case: Target Progress Narrator (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

## AIU-OMF-08 Disclosure Pack Drafter (Draft)

Owner: Chief Sustainability Officer (OMF-R01). Drafts disclosure sections from approved figures.

### PR-OMF-036 Explain

```
Role: you assist the Chief Sustainability Officer at OmniForge. Use case: Disclosure Pack Drafter (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Chief Sustainability Officer at OmniForge. Use case: Disclosure Pack Drafter (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the alternative fuel tracking. Mark anything you are unsure of.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Chief Sustainability Officer at OmniForge. Use case: Disclosure Pack Drafter (AIU-OMF-08). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Chief Sustainability Officer at OmniForge. Use case: Disclosure Pack Drafter (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Chief Sustainability Officer at OmniForge. Use case: Disclosure Pack Drafter (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

## AIU-OMF-09 Investor Answer Drafter (Draft)

Owner: Investor Relations Partner (OMF-R12). Drafts answers to investor questions from approved figures.

### PR-OMF-041 Explain

```
Role: you assist the Investor Relations Partner at OmniForge. Use case: Investor Answer Drafter (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Investor Relations Partner at OmniForge. Use case: Investor Answer Drafter (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement carbon intensity report. Mark anything you are unsure of.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Investor Relations Partner at OmniForge. Use case: Investor Answer Drafter (AIU-OMF-09). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Investor Relations Partner at OmniForge. Use case: Investor Answer Drafter (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Investor Relations Partner at OmniForge. Use case: Investor Answer Drafter (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

## AIU-OMF-10 Figure Change Watcher (Monitor)

Owner: Sustainability Controls Analyst (OMF-R09). Flags changes to reported figures after approval.

### PR-OMF-046 Explain

```
Role: you assist the Sustainability Controls Analyst at OmniForge. Use case: Figure Change Watcher (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Sustainability Controls Analyst at OmniForge. Use case: Figure Change Watcher (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the product footprint for green cement. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Sustainability Controls Analyst at OmniForge. Use case: Figure Change Watcher (AIU-OMF-10). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Sustainability Controls Analyst at OmniForge. Use case: Figure Change Watcher (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Sustainability Controls Analyst at OmniForge. Use case: Figure Change Watcher (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

## AIU-OMF-11 Waste Trend Watcher (Monitor)

Owner: Waste and Circularity Lead (OMF-R08). Flags rising landfill waste by site.

### PR-OMF-051 Explain

```
Role: you assist the Waste and Circularity Lead at OmniForge. Use case: Waste Trend Watcher (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Waste and Circularity Lead at OmniForge. Use case: Waste Trend Watcher (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the alternative fuel tracking. Mark anything you are unsure of.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Waste and Circularity Lead at OmniForge. Use case: Waste Trend Watcher (AIU-OMF-11). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Waste and Circularity Lead at OmniForge. Use case: Waste Trend Watcher (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Waste and Circularity Lead at OmniForge. Use case: Waste Trend Watcher (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

## AIU-OMF-12 Supplier Rating Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether ratings penalise suppliers that lack data tools.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Rating Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Rating Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the cement carbon intensity report. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Rating Fairness Auditor (AIU-OMF-12). Check the draft below against process emission rules for clinker, carbon price reporting and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Rating Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Rating Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
