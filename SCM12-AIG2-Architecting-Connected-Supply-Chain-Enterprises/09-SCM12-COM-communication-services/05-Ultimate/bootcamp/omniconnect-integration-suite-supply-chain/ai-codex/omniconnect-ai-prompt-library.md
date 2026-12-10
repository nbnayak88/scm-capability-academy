# OmniConnect AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OCN-A01). Suggests field mappings between partner and our formats.

### PR-OCN-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniConnect. Use case: Mapping Suggester (AIU-OCN-01). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniConnect. Use case: Mapping Suggester (AIU-OCN-01). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the retail stock flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniConnect. Use case: Mapping Suggester (AIU-OCN-01). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniConnect. Use case: Mapping Suggester (AIU-OCN-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniConnect. Use case: Mapping Suggester (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OCN-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OCN-R03). Drafts a flow from a description using standard patterns.

### PR-OCN-006 Explain

```
Role: you assist the Integration Developer at OmniConnect. Use case: Flow Builder Assistant (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Integration Developer at OmniConnect. Use case: Flow Builder Assistant (AIU-OCN-02). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network inventory flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Integration Developer at OmniConnect. Use case: Flow Builder Assistant (AIU-OCN-02). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Integration Developer at OmniConnect. Use case: Flow Builder Assistant (AIU-OCN-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Integration Developer at OmniConnect. Use case: Flow Builder Assistant (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OCN-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OCN-R07). Classifies failed messages and suggests fixes.

### PR-OCN-011 Explain

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Error Triage Assistant (AIU-OCN-03). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Error Triage Assistant (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device order flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Error Triage Assistant (AIU-OCN-03). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Error Triage Assistant (AIU-OCN-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Error Triage Assistant (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OCN-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OCN-R07). Finds orders sent twice.

### PR-OCN-016 Explain

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Duplicate Message Detector (AIU-OCN-04). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Duplicate Message Detector (AIU-OCN-04). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the retail stock flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Duplicate Message Detector (AIU-OCN-04). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Duplicate Message Detector (AIU-OCN-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Duplicate Message Detector (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OCN-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OCN-R04). Finds master data that differs between systems.

### PR-OCN-021 Explain

```
Role: you assist the Master Data Manager at OmniConnect. Use case: Master Data Difference Finder (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Master Data Manager at OmniConnect. Use case: Master Data Difference Finder (AIU-OCN-05). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network inventory flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Master Data Manager at OmniConnect. Use case: Master Data Difference Finder (AIU-OCN-05). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Master Data Manager at OmniConnect. Use case: Master Data Difference Finder (AIU-OCN-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Master Data Manager at OmniConnect. Use case: Master Data Difference Finder (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OCN-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OCN-R01). Finds unused interfaces for retirement.

### PR-OCN-026 Explain

```
Role: you assist the Head of Integration at OmniConnect. Use case: Interface Usage Watcher (AIU-OCN-06). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Head of Integration at OmniConnect. Use case: Interface Usage Watcher (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device order flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Head of Integration at OmniConnect. Use case: Interface Usage Watcher (AIU-OCN-06). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Head of Integration at OmniConnect. Use case: Interface Usage Watcher (AIU-OCN-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Head of Integration at OmniConnect. Use case: Interface Usage Watcher (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OCN-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OCN-R08). Finds unusual API calls.

### PR-OCN-031 Explain

```
Role: you assist the Integration Security Lead at OmniConnect. Use case: API Abuse Watcher (AIU-OCN-07). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Integration Security Lead at OmniConnect. Use case: API Abuse Watcher (AIU-OCN-07). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the retail stock flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Integration Security Lead at OmniConnect. Use case: API Abuse Watcher (AIU-OCN-07). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniConnect. Use case: API Abuse Watcher (AIU-OCN-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Integration Security Lead at OmniConnect. Use case: API Abuse Watcher (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OCN-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OCN-R05). Explains message status to partners in plain words.

### PR-OCN-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniConnect. Use case: Partner Status Explainer (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniConnect. Use case: Partner Status Explainer (AIU-OCN-08). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network inventory flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniConnect. Use case: Partner Status Explainer (AIU-OCN-08). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniConnect. Use case: Partner Status Explainer (AIU-OCN-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniConnect. Use case: Partner Status Explainer (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OCN-09 Change Impact Finder (Recommend)

Owner: Release Manager (OCN-R11). Lists flows affected by a planned change.

### PR-OCN-041 Explain

```
Role: you assist the Release Manager at OmniConnect. Use case: Change Impact Finder (AIU-OCN-09). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Release Manager at OmniConnect. Use case: Change Impact Finder (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device order flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Release Manager at OmniConnect. Use case: Change Impact Finder (AIU-OCN-09). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Release Manager at OmniConnect. Use case: Change Impact Finder (AIU-OCN-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Release Manager at OmniConnect. Use case: Change Impact Finder (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OCN-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OCN-A03). Explains monthly integration health in plain words.

### PR-OCN-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniConnect. Use case: Integration Health Narrator (AIU-OCN-10). Explain in plain words what this use case does for handsets, routers and customer devices, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniConnect. Use case: Integration Health Narrator (AIU-OCN-10). Using only the approved inputs below, draft the output for SIM cards, set-top boxes and store stock for the retail stock flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniConnect. Use case: Integration Health Narrator (AIU-OCN-10). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniConnect. Use case: Integration Health Narrator (AIU-OCN-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniConnect. Use case: Integration Health Narrator (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OCN-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OCN-R09). Finds credentials stored outside the secure store.

### PR-OCN-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniConnect. Use case: Credential Exposure Checker (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniConnect. Use case: Credential Exposure Checker (AIU-OCN-11). Using only the approved inputs below, draft the output for handsets, routers and customer devices for the network inventory flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Integration Controls Analyst at OmniConnect. Use case: Credential Exposure Checker (AIU-OCN-11). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniConnect. Use case: Credential Exposure Checker (AIU-OCN-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniConnect. Use case: Credential Exposure Checker (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OCN-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether error triage delays small partners unfairly.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Error Priority Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for SIM cards, set-top boxes and store stock, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Error Priority Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre for the device order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Error Priority Fairness Auditor (AIU-OCN-12). Check the draft below against subscriber data protection, network security and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Error Priority Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Error Priority Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
