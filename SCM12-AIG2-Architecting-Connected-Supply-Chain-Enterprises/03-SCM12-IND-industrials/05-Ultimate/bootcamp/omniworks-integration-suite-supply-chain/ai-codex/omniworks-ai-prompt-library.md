# OmniWorks AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OW-A01). Suggests field mappings between partner and our formats.

### PR-OW-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniWorks. Use case: Mapping Suggester (AIU-OW-01). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniWorks. Use case: Mapping Suggester (AIU-OW-01). Using only the approved inputs below, draft the output for spare parts and field service kits for the PLM to ERP product flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniWorks. Use case: Mapping Suggester (AIU-OW-01). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniWorks. Use case: Mapping Suggester (AIU-OW-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniWorks. Use case: Mapping Suggester (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OW-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OW-R03). Drafts a flow from a description using standard patterns.

### PR-OW-006 Explain

```
Role: you assist the Integration Developer at OmniWorks. Use case: Flow Builder Assistant (AIU-OW-02). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the Integration Developer at OmniWorks. Use case: Flow Builder Assistant (AIU-OW-02). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier EDI flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the Integration Developer at OmniWorks. Use case: Flow Builder Assistant (AIU-OW-02). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the Integration Developer at OmniWorks. Use case: Flow Builder Assistant (AIU-OW-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the Integration Developer at OmniWorks. Use case: Flow Builder Assistant (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OW-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OW-R07). Classifies failed messages and suggests fixes.

### PR-OW-011 Explain

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Error Triage Assistant (AIU-OW-03). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Error Triage Assistant (AIU-OW-03). Using only the approved inputs below, draft the output for engineered machines and configured systems for the MES to ERP confirmation flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Error Triage Assistant (AIU-OW-03). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Error Triage Assistant (AIU-OW-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Error Triage Assistant (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OW-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OW-R07). Finds orders sent twice.

### PR-OW-016 Explain

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Duplicate Message Detector (AIU-OW-04). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Duplicate Message Detector (AIU-OW-04). Using only the approved inputs below, draft the output for spare parts and field service kits for the PLM to ERP product flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Duplicate Message Detector (AIU-OW-04). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Duplicate Message Detector (AIU-OW-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniWorks. Use case: Duplicate Message Detector (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OW-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OW-R04). Finds master data that differs between systems.

### PR-OW-021 Explain

```
Role: you assist the Master Data Manager at OmniWorks. Use case: Master Data Difference Finder (AIU-OW-05). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Master Data Manager at OmniWorks. Use case: Master Data Difference Finder (AIU-OW-05). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier EDI flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Master Data Manager at OmniWorks. Use case: Master Data Difference Finder (AIU-OW-05). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Master Data Manager at OmniWorks. Use case: Master Data Difference Finder (AIU-OW-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Master Data Manager at OmniWorks. Use case: Master Data Difference Finder (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OW-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OW-R01). Finds unused interfaces for retirement.

### PR-OW-026 Explain

```
Role: you assist the Head of Integration at OmniWorks. Use case: Interface Usage Watcher (AIU-OW-06). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Head of Integration at OmniWorks. Use case: Interface Usage Watcher (AIU-OW-06). Using only the approved inputs below, draft the output for engineered machines and configured systems for the MES to ERP confirmation flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Head of Integration at OmniWorks. Use case: Interface Usage Watcher (AIU-OW-06). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Head of Integration at OmniWorks. Use case: Interface Usage Watcher (AIU-OW-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Head of Integration at OmniWorks. Use case: Interface Usage Watcher (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OW-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OW-R08). Finds unusual API calls.

### PR-OW-031 Explain

```
Role: you assist the Integration Security Lead at OmniWorks. Use case: API Abuse Watcher (AIU-OW-07). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Integration Security Lead at OmniWorks. Use case: API Abuse Watcher (AIU-OW-07). Using only the approved inputs below, draft the output for spare parts and field service kits for the PLM to ERP product flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Integration Security Lead at OmniWorks. Use case: API Abuse Watcher (AIU-OW-07). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniWorks. Use case: API Abuse Watcher (AIU-OW-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Integration Security Lead at OmniWorks. Use case: API Abuse Watcher (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OW-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OW-R05). Explains message status to partners in plain words.

### PR-OW-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniWorks. Use case: Partner Status Explainer (AIU-OW-08). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniWorks. Use case: Partner Status Explainer (AIU-OW-08). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier EDI flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniWorks. Use case: Partner Status Explainer (AIU-OW-08). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniWorks. Use case: Partner Status Explainer (AIU-OW-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniWorks. Use case: Partner Status Explainer (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OW-09 Change Impact Finder (Recommend)

Owner: Release Manager (OW-R11). Lists flows affected by a planned change.

### PR-OW-041 Explain

```
Role: you assist the Release Manager at OmniWorks. Use case: Change Impact Finder (AIU-OW-09). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Release Manager at OmniWorks. Use case: Change Impact Finder (AIU-OW-09). Using only the approved inputs below, draft the output for engineered machines and configured systems for the MES to ERP confirmation flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Release Manager at OmniWorks. Use case: Change Impact Finder (AIU-OW-09). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Release Manager at OmniWorks. Use case: Change Impact Finder (AIU-OW-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Release Manager at OmniWorks. Use case: Change Impact Finder (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OW-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OW-A03). Explains monthly integration health in plain words.

### PR-OW-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniWorks. Use case: Integration Health Narrator (AIU-OW-10). Explain in plain words what this use case does for castings, drives and long-lead components, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniWorks. Use case: Integration Health Narrator (AIU-OW-10). Using only the approved inputs below, draft the output for spare parts and field service kits for the PLM to ERP product flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniWorks. Use case: Integration Health Narrator (AIU-OW-10). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniWorks. Use case: Integration Health Narrator (AIU-OW-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniWorks. Use case: Integration Health Narrator (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OW-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OW-R09). Finds credentials stored outside the secure store.

### PR-OW-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniWorks. Use case: Credential Exposure Checker (AIU-OW-11). Explain in plain words what this use case does for engineered machines and configured systems, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniWorks. Use case: Credential Exposure Checker (AIU-OW-11). Using only the approved inputs below, draft the output for castings, drives and long-lead components for the supplier EDI flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Integration Controls Analyst at OmniWorks. Use case: Credential Exposure Checker (AIU-OW-11). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniWorks. Use case: Credential Exposure Checker (AIU-OW-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniWorks. Use case: Credential Exposure Checker (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OW-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether error triage delays small partners unfairly.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Error Priority Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for spare parts and field service kits, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Error Priority Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for engineered machines and configured systems for the MES to ERP confirmation flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Error Priority Fairness Auditor (AIU-OW-12). Check the draft below against export-controlled data rules, supplier agreements and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Error Priority Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Error Priority Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
