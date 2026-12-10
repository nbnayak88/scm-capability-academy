# OmniDaily AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (ODG-A01). Suggests field mappings between partner and our formats.

### PR-ODG-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniDaily. Use case: Mapping Suggester (AIU-ODG-01). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniDaily. Use case: Mapping Suggester (AIU-ODG-01). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the temperature sensor flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniDaily. Use case: Mapping Suggester (AIU-ODG-01). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniDaily. Use case: Mapping Suggester (AIU-ODG-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniDaily. Use case: Mapping Suggester (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-ODG-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (ODG-R03). Drafts a flow from a description using standard patterns.

### PR-ODG-006 Explain

```
Role: you assist the Integration Developer at OmniDaily. Use case: Flow Builder Assistant (AIU-ODG-02). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the Integration Developer at OmniDaily. Use case: Flow Builder Assistant (AIU-ODG-02). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the Integration Developer at OmniDaily. Use case: Flow Builder Assistant (AIU-ODG-02). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the Integration Developer at OmniDaily. Use case: Flow Builder Assistant (AIU-ODG-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the Integration Developer at OmniDaily. Use case: Flow Builder Assistant (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-ODG-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (ODG-R07). Classifies failed messages and suggests fixes.

### PR-ODG-011 Explain

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Error Triage Assistant (AIU-ODG-03). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Error Triage Assistant (AIU-ODG-03). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer EDI order flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Error Triage Assistant (AIU-ODG-03). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Error Triage Assistant (AIU-ODG-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Error Triage Assistant (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-ODG-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (ODG-R07). Finds orders sent twice.

### PR-ODG-016 Explain

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Duplicate Message Detector (AIU-ODG-04). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Duplicate Message Detector (AIU-ODG-04). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the temperature sensor flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Duplicate Message Detector (AIU-ODG-04). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Duplicate Message Detector (AIU-ODG-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Duplicate Message Detector (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-ODG-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (ODG-R04). Finds master data that differs between systems.

### PR-ODG-021 Explain

```
Role: you assist the Master Data Manager at OmniDaily. Use case: Master Data Difference Finder (AIU-ODG-05). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Master Data Manager at OmniDaily. Use case: Master Data Difference Finder (AIU-ODG-05). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Master Data Manager at OmniDaily. Use case: Master Data Difference Finder (AIU-ODG-05). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Master Data Manager at OmniDaily. Use case: Master Data Difference Finder (AIU-ODG-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Master Data Manager at OmniDaily. Use case: Master Data Difference Finder (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-ODG-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (ODG-R01). Finds unused interfaces for retirement.

### PR-ODG-026 Explain

```
Role: you assist the Head of Integration at OmniDaily. Use case: Interface Usage Watcher (AIU-ODG-06). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Head of Integration at OmniDaily. Use case: Interface Usage Watcher (AIU-ODG-06). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer EDI order flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Head of Integration at OmniDaily. Use case: Interface Usage Watcher (AIU-ODG-06). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Head of Integration at OmniDaily. Use case: Interface Usage Watcher (AIU-ODG-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Head of Integration at OmniDaily. Use case: Interface Usage Watcher (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-ODG-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (ODG-R08). Finds unusual API calls.

### PR-ODG-031 Explain

```
Role: you assist the Integration Security Lead at OmniDaily. Use case: API Abuse Watcher (AIU-ODG-07). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Integration Security Lead at OmniDaily. Use case: API Abuse Watcher (AIU-ODG-07). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the temperature sensor flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Integration Security Lead at OmniDaily. Use case: API Abuse Watcher (AIU-ODG-07). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniDaily. Use case: API Abuse Watcher (AIU-ODG-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Integration Security Lead at OmniDaily. Use case: API Abuse Watcher (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-ODG-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (ODG-R05). Explains message status to partners in plain words.

### PR-ODG-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniDaily. Use case: Partner Status Explainer (AIU-ODG-08). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniDaily. Use case: Partner Status Explainer (AIU-ODG-08). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniDaily. Use case: Partner Status Explainer (AIU-ODG-08). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniDaily. Use case: Partner Status Explainer (AIU-ODG-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniDaily. Use case: Partner Status Explainer (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-ODG-09 Change Impact Finder (Recommend)

Owner: Release Manager (ODG-R11). Lists flows affected by a planned change.

### PR-ODG-041 Explain

```
Role: you assist the Release Manager at OmniDaily. Use case: Change Impact Finder (AIU-ODG-09). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Release Manager at OmniDaily. Use case: Change Impact Finder (AIU-ODG-09). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer EDI order flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Release Manager at OmniDaily. Use case: Change Impact Finder (AIU-ODG-09). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Release Manager at OmniDaily. Use case: Change Impact Finder (AIU-ODG-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Release Manager at OmniDaily. Use case: Change Impact Finder (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-ODG-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (ODG-A03). Explains monthly integration health in plain words.

### PR-ODG-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniDaily. Use case: Integration Health Narrator (AIU-ODG-10). Explain in plain words what this use case does for packaged foods, beverages and home care, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniDaily. Use case: Integration Health Narrator (AIU-ODG-10). Using only the approved inputs below, draft the output for promotional packs and distributor stock for the temperature sensor flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniDaily. Use case: Integration Health Narrator (AIU-ODG-10). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniDaily. Use case: Integration Health Narrator (AIU-ODG-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniDaily. Use case: Integration Health Narrator (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-ODG-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (ODG-R09). Finds credentials stored outside the secure store.

### PR-ODG-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniDaily. Use case: Credential Exposure Checker (AIU-ODG-11). Explain in plain words what this use case does for dairy, chilled and short-life products, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniDaily. Use case: Credential Exposure Checker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaged foods, beverages and home care for the co-packer flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Integration Controls Analyst at OmniDaily. Use case: Credential Exposure Checker (AIU-ODG-11). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniDaily. Use case: Credential Exposure Checker (AIU-ODG-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniDaily. Use case: Credential Exposure Checker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-ODG-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether error triage delays small partners unfairly.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Error Priority Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for promotional packs and distributor stock, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Error Priority Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for dairy, chilled and short-life products for the retailer EDI order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Error Priority Fairness Auditor (AIU-ODG-12). Check the draft below against retailer EDI standards, food safety records and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Error Priority Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Error Priority Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
