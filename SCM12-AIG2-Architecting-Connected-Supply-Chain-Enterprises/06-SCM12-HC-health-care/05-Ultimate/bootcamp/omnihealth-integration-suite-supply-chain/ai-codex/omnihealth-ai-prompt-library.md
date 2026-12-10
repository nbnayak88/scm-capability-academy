# OmniHealth AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OHS-A01). Suggests field mappings between partner and our formats.

### PR-OHS-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniHealth. Use case: Mapping Suggester (AIU-OHS-01). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniHealth. Use case: Mapping Suggester (AIU-OHS-01). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the supplier catalogue flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniHealth. Use case: Mapping Suggester (AIU-OHS-01). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniHealth. Use case: Mapping Suggester (AIU-OHS-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniHealth. Use case: Mapping Suggester (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OHS-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OHS-R03). Drafts a flow from a description using standard patterns.

### PR-OHS-006 Explain

```
Role: you assist the Integration Developer at OmniHealth. Use case: Flow Builder Assistant (AIU-OHS-02). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the Integration Developer at OmniHealth. Use case: Flow Builder Assistant (AIU-OHS-02). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre system flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the Integration Developer at OmniHealth. Use case: Flow Builder Assistant (AIU-OHS-02). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the Integration Developer at OmniHealth. Use case: Flow Builder Assistant (AIU-OHS-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the Integration Developer at OmniHealth. Use case: Flow Builder Assistant (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OHS-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OHS-R07). Classifies failed messages and suggests fixes.

### PR-OHS-011 Explain

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Error Triage Assistant (AIU-OHS-03). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Error Triage Assistant (AIU-OHS-03). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the pharmacy to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Error Triage Assistant (AIU-OHS-03). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Error Triage Assistant (AIU-OHS-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Error Triage Assistant (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OHS-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OHS-R07). Finds orders sent twice.

### PR-OHS-016 Explain

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Duplicate Message Detector (AIU-OHS-04). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Duplicate Message Detector (AIU-OHS-04). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the supplier catalogue flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Duplicate Message Detector (AIU-OHS-04). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Duplicate Message Detector (AIU-OHS-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Duplicate Message Detector (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OHS-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OHS-R04). Finds master data that differs between systems.

### PR-OHS-021 Explain

```
Role: you assist the Master Data Manager at OmniHealth. Use case: Master Data Difference Finder (AIU-OHS-05). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Master Data Manager at OmniHealth. Use case: Master Data Difference Finder (AIU-OHS-05). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre system flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Master Data Manager at OmniHealth. Use case: Master Data Difference Finder (AIU-OHS-05). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Master Data Manager at OmniHealth. Use case: Master Data Difference Finder (AIU-OHS-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Master Data Manager at OmniHealth. Use case: Master Data Difference Finder (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OHS-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OHS-R01). Finds unused interfaces for retirement.

### PR-OHS-026 Explain

```
Role: you assist the Head of Integration at OmniHealth. Use case: Interface Usage Watcher (AIU-OHS-06). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Head of Integration at OmniHealth. Use case: Interface Usage Watcher (AIU-OHS-06). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the pharmacy to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Head of Integration at OmniHealth. Use case: Interface Usage Watcher (AIU-OHS-06). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Head of Integration at OmniHealth. Use case: Interface Usage Watcher (AIU-OHS-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Head of Integration at OmniHealth. Use case: Interface Usage Watcher (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OHS-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OHS-R08). Finds unusual API calls.

### PR-OHS-031 Explain

```
Role: you assist the Integration Security Lead at OmniHealth. Use case: API Abuse Watcher (AIU-OHS-07). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Integration Security Lead at OmniHealth. Use case: API Abuse Watcher (AIU-OHS-07). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the supplier catalogue flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Integration Security Lead at OmniHealth. Use case: API Abuse Watcher (AIU-OHS-07). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniHealth. Use case: API Abuse Watcher (AIU-OHS-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Integration Security Lead at OmniHealth. Use case: API Abuse Watcher (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OHS-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OHS-R05). Explains message status to partners in plain words.

### PR-OHS-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniHealth. Use case: Partner Status Explainer (AIU-OHS-08). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniHealth. Use case: Partner Status Explainer (AIU-OHS-08). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre system flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniHealth. Use case: Partner Status Explainer (AIU-OHS-08). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniHealth. Use case: Partner Status Explainer (AIU-OHS-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniHealth. Use case: Partner Status Explainer (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OHS-09 Change Impact Finder (Recommend)

Owner: Release Manager (OHS-R11). Lists flows affected by a planned change.

### PR-OHS-041 Explain

```
Role: you assist the Release Manager at OmniHealth. Use case: Change Impact Finder (AIU-OHS-09). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Release Manager at OmniHealth. Use case: Change Impact Finder (AIU-OHS-09). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the pharmacy to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Release Manager at OmniHealth. Use case: Change Impact Finder (AIU-OHS-09). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Release Manager at OmniHealth. Use case: Change Impact Finder (AIU-OHS-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Release Manager at OmniHealth. Use case: Change Impact Finder (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OHS-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OHS-A03). Explains monthly integration health in plain words.

### PR-OHS-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniHealth. Use case: Integration Health Narrator (AIU-OHS-10). Explain in plain words what this use case does for medical devices, implants and theatre kits, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniHealth. Use case: Integration Health Narrator (AIU-OHS-10). Using only the approved inputs below, draft the output for clinical consumables and ward stock for the supplier catalogue flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniHealth. Use case: Integration Health Narrator (AIU-OHS-10). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniHealth. Use case: Integration Health Narrator (AIU-OHS-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniHealth. Use case: Integration Health Narrator (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OHS-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OHS-R09). Finds credentials stored outside the secure store.

### PR-OHS-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniHealth. Use case: Credential Exposure Checker (AIU-OHS-11). Explain in plain words what this use case does for medicines and cold-chain biologics, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniHealth. Use case: Credential Exposure Checker (AIU-OHS-11). Using only the approved inputs below, draft the output for medical devices, implants and theatre kits for the theatre system flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Integration Controls Analyst at OmniHealth. Use case: Credential Exposure Checker (AIU-OHS-11). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniHealth. Use case: Credential Exposure Checker (AIU-OHS-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniHealth. Use case: Credential Exposure Checker (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OHS-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether error triage delays small partners unfairly.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Error Priority Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for clinical consumables and ward stock, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Error Priority Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medicines and cold-chain biologics for the pharmacy to ERP flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Error Priority Fairness Auditor (AIU-OHS-12). Check the draft below against patient data never in supply flows, clinical system security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Error Priority Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Error Priority Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
