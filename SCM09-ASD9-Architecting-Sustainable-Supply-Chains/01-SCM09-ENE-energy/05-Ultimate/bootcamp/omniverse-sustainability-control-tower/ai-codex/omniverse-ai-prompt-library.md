# OmniVerse AI prompt library (SCM09)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Activity Data Gap Finder (Monitor)

Owner: Sustainability Data Manager (OVE-R02). Finds missing or unusual activity data before calculation.

### PR-OVE-001 Explain

```
Role: you assist the Sustainability Data Manager at OmniVerse. Use case: Activity Data Gap Finder (AIU-OVE-01). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Sustainability Data Manager at OmniVerse. Use case: Activity Data Gap Finder (AIU-OVE-01). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the methane leak report. Mark anything you are unsure of.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Sustainability Data Manager at OmniVerse. Use case: Activity Data Gap Finder (AIU-OVE-01). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Sustainability Data Manager at OmniVerse. Use case: Activity Data Gap Finder (AIU-OVE-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Sustainability Data Manager at OmniVerse. Use case: Activity Data Gap Finder (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change data. Alerts only.

Human check: Sustainability Data Manager reviews the output before any use.

## AIU-OVE-02 Gap Estimator (Recommend)

Owner: AI Data Gap Filler Owner (OVE-A01). Proposes estimates for missing data by the agreed method, labelled.

### PR-OVE-006 Explain

```
Role: you assist the AI Data Gap Filler Owner at OmniVerse. Use case: Gap Estimator (AIU-OVE-02). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Data Gap Filler Owner at OmniVerse. Use case: Gap Estimator (AIU-OVE-02). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the fuel product carbon intensity. Mark anything you are unsure of.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Data Gap Filler Owner at OmniVerse. Use case: Gap Estimator (AIU-OVE-02). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Data Gap Filler Owner at OmniVerse. Use case: Gap Estimator (AIU-OVE-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Data Gap Filler Owner at OmniVerse. Use case: Gap Estimator (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures. The manager approves each estimate.

Human check: AI Data Gap Filler Owner reviews the output before any use.

## AIU-OVE-03 Supplier Report Extractor (Recommend)

Owner: Supplier Sustainability Manager (OVE-R05). Extracts emission figures from supplier reports with page references.

### PR-OVE-011 Explain

```
Role: you assist the Supplier Sustainability Manager at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-03). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Supplier Sustainability Manager at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-03). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the annual emissions disclosure. Mark anything you are unsure of.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Supplier Sustainability Manager at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-03). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Supplier Sustainability Manager at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Supplier Sustainability Manager at OmniVerse. Use case: Supplier Report Extractor (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept supplier data. The manager checks each value.

Human check: Supplier Sustainability Manager reviews the output before any use.

## AIU-OVE-04 Footprint Hotspot Finder (Recommend)

Owner: Product Footprint Analyst (OVE-R04). Shows the biggest contributors to a product footprint.

### PR-OVE-016 Explain

```
Role: you assist the Product Footprint Analyst at OmniVerse. Use case: Footprint Hotspot Finder (AIU-OVE-04). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Product Footprint Analyst at OmniVerse. Use case: Footprint Hotspot Finder (AIU-OVE-04). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the methane leak report. Mark anything you are unsure of.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Product Footprint Analyst at OmniVerse. Use case: Footprint Hotspot Finder (AIU-OVE-04). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Product Footprint Analyst at OmniVerse. Use case: Footprint Hotspot Finder (AIU-OVE-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Product Footprint Analyst at OmniVerse. Use case: Footprint Hotspot Finder (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a product. The analyst reviews.

Human check: Product Footprint Analyst reviews the output before any use.

## AIU-OVE-05 Mode Shift Advisor (Recommend)

Owner: Logistics Emissions Analyst (OVE-R07). Compares emission and cost of transport options.

### PR-OVE-021 Explain

```
Role: you assist the Logistics Emissions Analyst at OmniVerse. Use case: Mode Shift Advisor (AIU-OVE-05). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Logistics Emissions Analyst at OmniVerse. Use case: Mode Shift Advisor (AIU-OVE-05). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the fuel product carbon intensity. Mark anything you are unsure of.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Logistics Emissions Analyst at OmniVerse. Use case: Mode Shift Advisor (AIU-OVE-05). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Logistics Emissions Analyst at OmniVerse. Use case: Mode Shift Advisor (AIU-OVE-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Logistics Emissions Analyst at OmniVerse. Use case: Mode Shift Advisor (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a carrier. The planner decides.

Human check: Logistics Emissions Analyst reviews the output before any use.

## AIU-OVE-06 Factor Update Watcher (Monitor)

Owner: Carbon Accounting Analyst (OVE-R03). Flags new factor versions from named sources.

### PR-OVE-026 Explain

```
Role: you assist the Carbon Accounting Analyst at OmniVerse. Use case: Factor Update Watcher (AIU-OVE-06). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Carbon Accounting Analyst at OmniVerse. Use case: Factor Update Watcher (AIU-OVE-06). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the annual emissions disclosure. Mark anything you are unsure of.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Carbon Accounting Analyst at OmniVerse. Use case: Factor Update Watcher (AIU-OVE-06). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Carbon Accounting Analyst at OmniVerse. Use case: Factor Update Watcher (AIU-OVE-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Carbon Accounting Analyst at OmniVerse. Use case: Factor Update Watcher (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a factor. Reports only.

Human check: Carbon Accounting Analyst reviews the output before any use.

## AIU-OVE-07 Target Progress Narrator (Draft)

Owner: AI Sustainability Insight Steward (OVE-A03). Explains progress against targets in plain words.

### PR-OVE-031 Explain

```
Role: you assist the AI Sustainability Insight Steward at OmniVerse. Use case: Target Progress Narrator (AIU-OVE-07). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the AI Sustainability Insight Steward at OmniVerse. Use case: Target Progress Narrator (AIU-OVE-07). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the methane leak report. Mark anything you are unsure of.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the AI Sustainability Insight Steward at OmniVerse. Use case: Target Progress Narrator (AIU-OVE-07). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the AI Sustainability Insight Steward at OmniVerse. Use case: Target Progress Narrator (AIU-OVE-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the AI Sustainability Insight Steward at OmniVerse. Use case: Target Progress Narrator (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change targets. Uses supplied data only.

Human check: AI Sustainability Insight Steward reviews the output before any use.

## AIU-OVE-08 Disclosure Pack Drafter (Draft)

Owner: Chief Sustainability Officer (OVE-R01). Drafts disclosure sections from approved figures.

### PR-OVE-036 Explain

```
Role: you assist the Chief Sustainability Officer at OmniVerse. Use case: Disclosure Pack Drafter (AIU-OVE-08). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Chief Sustainability Officer at OmniVerse. Use case: Disclosure Pack Drafter (AIU-OVE-08). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the fuel product carbon intensity. Mark anything you are unsure of.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Chief Sustainability Officer at OmniVerse. Use case: Disclosure Pack Drafter (AIU-OVE-08). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Chief Sustainability Officer at OmniVerse. Use case: Disclosure Pack Drafter (AIU-OVE-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Chief Sustainability Officer at OmniVerse. Use case: Disclosure Pack Drafter (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a report. The officer approves.

Human check: Chief Sustainability Officer reviews the output before any use.

## AIU-OVE-09 Investor Answer Drafter (Draft)

Owner: Investor Relations Partner (OVE-R12). Drafts answers to investor questions from approved figures.

### PR-OVE-041 Explain

```
Role: you assist the Investor Relations Partner at OmniVerse. Use case: Investor Answer Drafter (AIU-OVE-09). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Investor Relations Partner at OmniVerse. Use case: Investor Answer Drafter (AIU-OVE-09). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the annual emissions disclosure. Mark anything you are unsure of.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Investor Relations Partner at OmniVerse. Use case: Investor Answer Drafter (AIU-OVE-09). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Investor Relations Partner at OmniVerse. Use case: Investor Answer Drafter (AIU-OVE-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Investor Relations Partner at OmniVerse. Use case: Investor Answer Drafter (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer. A person sends.

Human check: Investor Relations Partner reviews the output before any use.

## AIU-OVE-10 Figure Change Watcher (Monitor)

Owner: Sustainability Controls Analyst (OVE-R09). Flags changes to reported figures after approval.

### PR-OVE-046 Explain

```
Role: you assist the Sustainability Controls Analyst at OmniVerse. Use case: Figure Change Watcher (AIU-OVE-10). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Sustainability Controls Analyst at OmniVerse. Use case: Figure Change Watcher (AIU-OVE-10). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the methane leak report. Mark anything you are unsure of.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Sustainability Controls Analyst at OmniVerse. Use case: Figure Change Watcher (AIU-OVE-10). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Sustainability Controls Analyst at OmniVerse. Use case: Figure Change Watcher (AIU-OVE-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Sustainability Controls Analyst at OmniVerse. Use case: Figure Change Watcher (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a user. Reports only.

Human check: Sustainability Controls Analyst reviews the output before any use.

## AIU-OVE-11 Waste Trend Watcher (Monitor)

Owner: Waste and Circularity Lead (OVE-R08). Flags rising landfill waste by site.

### PR-OVE-051 Explain

```
Role: you assist the Waste and Circularity Lead at OmniVerse. Use case: Waste Trend Watcher (AIU-OVE-11). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Waste and Circularity Lead at OmniVerse. Use case: Waste Trend Watcher (AIU-OVE-11). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the fuel product carbon intensity. Mark anything you are unsure of.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Waste and Circularity Lead at OmniVerse. Use case: Waste Trend Watcher (AIU-OVE-11). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Waste and Circularity Lead at OmniVerse. Use case: Waste Trend Watcher (AIU-OVE-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Waste and Circularity Lead at OmniVerse. Use case: Waste Trend Watcher (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change contracts. Reports only.

Human check: Waste and Circularity Lead reviews the output before any use.

## AIU-OVE-12 Supplier Rating Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether ratings penalise suppliers that lack data tools.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Rating Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Rating Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the annual emissions disclosure. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Rating Fairness Auditor (AIU-OVE-12). Check the draft below against climate disclosure regulation, methane reporting rules and external assurance. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Rating Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Rating Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
