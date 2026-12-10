# OmniForge AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OMF-A01). Suggests field mappings between partner and our formats.

### PR-OMF-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniForge. Use case: Mapping Suggester (AIU-OMF-01). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniForge. Use case: Mapping Suggester (AIU-OMF-01). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the plant system to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniForge. Use case: Mapping Suggester (AIU-OMF-01). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniForge. Use case: Mapping Suggester (AIU-OMF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniForge. Use case: Mapping Suggester (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OMF-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OMF-R03). Drafts a flow from a description using standard patterns.

### PR-OMF-006 Explain

```
Role: you assist the Integration Developer at OmniForge. Use case: Flow Builder Assistant (AIU-OMF-02). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Integration Developer at OmniForge. Use case: Flow Builder Assistant (AIU-OMF-02). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dealer order flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Integration Developer at OmniForge. Use case: Flow Builder Assistant (AIU-OMF-02). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Integration Developer at OmniForge. Use case: Flow Builder Assistant (AIU-OMF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Integration Developer at OmniForge. Use case: Flow Builder Assistant (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OMF-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OMF-R07). Classifies failed messages and suggests fixes.

### PR-OMF-011 Explain

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Error Triage Assistant (AIU-OMF-03). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Error Triage Assistant (AIU-OMF-03). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the weighbridge to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Error Triage Assistant (AIU-OMF-03). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Error Triage Assistant (AIU-OMF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Error Triage Assistant (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OMF-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OMF-R07). Finds orders sent twice.

### PR-OMF-016 Explain

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Duplicate Message Detector (AIU-OMF-04). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Duplicate Message Detector (AIU-OMF-04). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the plant system to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Duplicate Message Detector (AIU-OMF-04). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Duplicate Message Detector (AIU-OMF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Duplicate Message Detector (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OMF-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OMF-R04). Finds master data that differs between systems.

### PR-OMF-021 Explain

```
Role: you assist the Master Data Manager at OmniForge. Use case: Master Data Difference Finder (AIU-OMF-05). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Master Data Manager at OmniForge. Use case: Master Data Difference Finder (AIU-OMF-05). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dealer order flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Master Data Manager at OmniForge. Use case: Master Data Difference Finder (AIU-OMF-05). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Master Data Manager at OmniForge. Use case: Master Data Difference Finder (AIU-OMF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Master Data Manager at OmniForge. Use case: Master Data Difference Finder (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OMF-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OMF-R01). Finds unused interfaces for retirement.

### PR-OMF-026 Explain

```
Role: you assist the Head of Integration at OmniForge. Use case: Interface Usage Watcher (AIU-OMF-06). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Head of Integration at OmniForge. Use case: Interface Usage Watcher (AIU-OMF-06). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the weighbridge to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Head of Integration at OmniForge. Use case: Interface Usage Watcher (AIU-OMF-06). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Head of Integration at OmniForge. Use case: Interface Usage Watcher (AIU-OMF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Head of Integration at OmniForge. Use case: Interface Usage Watcher (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OMF-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OMF-R08). Finds unusual API calls.

### PR-OMF-031 Explain

```
Role: you assist the Integration Security Lead at OmniForge. Use case: API Abuse Watcher (AIU-OMF-07). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Integration Security Lead at OmniForge. Use case: API Abuse Watcher (AIU-OMF-07). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the plant system to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Integration Security Lead at OmniForge. Use case: API Abuse Watcher (AIU-OMF-07). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniForge. Use case: API Abuse Watcher (AIU-OMF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Integration Security Lead at OmniForge. Use case: API Abuse Watcher (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OMF-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OMF-R05). Explains message status to partners in plain words.

### PR-OMF-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniForge. Use case: Partner Status Explainer (AIU-OMF-08). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniForge. Use case: Partner Status Explainer (AIU-OMF-08). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dealer order flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniForge. Use case: Partner Status Explainer (AIU-OMF-08). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniForge. Use case: Partner Status Explainer (AIU-OMF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniForge. Use case: Partner Status Explainer (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OMF-09 Change Impact Finder (Recommend)

Owner: Release Manager (OMF-R11). Lists flows affected by a planned change.

### PR-OMF-041 Explain

```
Role: you assist the Release Manager at OmniForge. Use case: Change Impact Finder (AIU-OMF-09). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Release Manager at OmniForge. Use case: Change Impact Finder (AIU-OMF-09). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the weighbridge to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Release Manager at OmniForge. Use case: Change Impact Finder (AIU-OMF-09). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Release Manager at OmniForge. Use case: Change Impact Finder (AIU-OMF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Release Manager at OmniForge. Use case: Change Impact Finder (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OMF-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OMF-A03). Explains monthly integration health in plain words.

### PR-OMF-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniForge. Use case: Integration Health Narrator (AIU-OMF-10). Explain in plain words what this use case does for kiln fuels, raw meal and plant spares, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniForge. Use case: Integration Health Narrator (AIU-OMF-10). Using only the approved inputs below, draft the output for bagged products, bulk tankers and depot stock for the plant system to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniForge. Use case: Integration Health Narrator (AIU-OMF-10). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniForge. Use case: Integration Health Narrator (AIU-OMF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniForge. Use case: Integration Health Narrator (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OMF-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OMF-R09). Finds credentials stored outside the secure store.

### PR-OMF-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniForge. Use case: Credential Exposure Checker (AIU-OMF-11). Explain in plain words what this use case does for cement, clinker and bulk building materials, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniForge. Use case: Credential Exposure Checker (AIU-OMF-11). Using only the approved inputs below, draft the output for kiln fuels, raw meal and plant spares for the dealer order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Integration Controls Analyst at OmniForge. Use case: Credential Exposure Checker (AIU-OMF-11). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniForge. Use case: Credential Exposure Checker (AIU-OMF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniForge. Use case: Credential Exposure Checker (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OMF-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether error triage delays small partners unfairly.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Error Priority Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for bagged products, bulk tankers and depot stock, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Error Priority Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for cement, clinker and bulk building materials for the weighbridge to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Error Priority Fairness Auditor (AIU-OMF-12). Check the draft below against plant network security, dealer data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Error Priority Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Error Priority Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
