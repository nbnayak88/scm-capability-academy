# OmniGrid AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OGU-A01). Suggests field mappings between partner and our formats.

### PR-OGU-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniGrid. Use case: Mapping Suggester (AIU-OGU-01). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniGrid. Use case: Mapping Suggester (AIU-OGU-01). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the asset system flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniGrid. Use case: Mapping Suggester (AIU-OGU-01). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniGrid. Use case: Mapping Suggester (AIU-OGU-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniGrid. Use case: Mapping Suggester (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OGU-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OGU-R03). Drafts a flow from a description using standard patterns.

### PR-OGU-006 Explain

```
Role: you assist the Integration Developer at OmniGrid. Use case: Flow Builder Assistant (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the Integration Developer at OmniGrid. Use case: Flow Builder Assistant (AIU-OGU-02). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter data flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the Integration Developer at OmniGrid. Use case: Flow Builder Assistant (AIU-OGU-02). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the Integration Developer at OmniGrid. Use case: Flow Builder Assistant (AIU-OGU-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the Integration Developer at OmniGrid. Use case: Flow Builder Assistant (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OGU-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OGU-R07). Classifies failed messages and suggests fixes.

### PR-OGU-011 Explain

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Error Triage Assistant (AIU-OGU-03). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Error Triage Assistant (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the work order to materials flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Error Triage Assistant (AIU-OGU-03). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Error Triage Assistant (AIU-OGU-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Error Triage Assistant (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OGU-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OGU-R07). Finds orders sent twice.

### PR-OGU-016 Explain

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Duplicate Message Detector (AIU-OGU-04). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Duplicate Message Detector (AIU-OGU-04). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the asset system flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Duplicate Message Detector (AIU-OGU-04). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Duplicate Message Detector (AIU-OGU-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniGrid. Use case: Duplicate Message Detector (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OGU-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OGU-R04). Finds master data that differs between systems.

### PR-OGU-021 Explain

```
Role: you assist the Master Data Manager at OmniGrid. Use case: Master Data Difference Finder (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Master Data Manager at OmniGrid. Use case: Master Data Difference Finder (AIU-OGU-05). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter data flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Master Data Manager at OmniGrid. Use case: Master Data Difference Finder (AIU-OGU-05). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Master Data Manager at OmniGrid. Use case: Master Data Difference Finder (AIU-OGU-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Master Data Manager at OmniGrid. Use case: Master Data Difference Finder (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OGU-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OGU-R01). Finds unused interfaces for retirement.

### PR-OGU-026 Explain

```
Role: you assist the Head of Integration at OmniGrid. Use case: Interface Usage Watcher (AIU-OGU-06). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Head of Integration at OmniGrid. Use case: Interface Usage Watcher (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the work order to materials flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Head of Integration at OmniGrid. Use case: Interface Usage Watcher (AIU-OGU-06). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Head of Integration at OmniGrid. Use case: Interface Usage Watcher (AIU-OGU-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Head of Integration at OmniGrid. Use case: Interface Usage Watcher (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OGU-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OGU-R08). Finds unusual API calls.

### PR-OGU-031 Explain

```
Role: you assist the Integration Security Lead at OmniGrid. Use case: API Abuse Watcher (AIU-OGU-07). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Integration Security Lead at OmniGrid. Use case: API Abuse Watcher (AIU-OGU-07). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the asset system flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Integration Security Lead at OmniGrid. Use case: API Abuse Watcher (AIU-OGU-07). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniGrid. Use case: API Abuse Watcher (AIU-OGU-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Integration Security Lead at OmniGrid. Use case: API Abuse Watcher (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OGU-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OGU-R05). Explains message status to partners in plain words.

### PR-OGU-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniGrid. Use case: Partner Status Explainer (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniGrid. Use case: Partner Status Explainer (AIU-OGU-08). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter data flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniGrid. Use case: Partner Status Explainer (AIU-OGU-08). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniGrid. Use case: Partner Status Explainer (AIU-OGU-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniGrid. Use case: Partner Status Explainer (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OGU-09 Change Impact Finder (Recommend)

Owner: Release Manager (OGU-R11). Lists flows affected by a planned change.

### PR-OGU-041 Explain

```
Role: you assist the Release Manager at OmniGrid. Use case: Change Impact Finder (AIU-OGU-09). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Release Manager at OmniGrid. Use case: Change Impact Finder (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the work order to materials flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Release Manager at OmniGrid. Use case: Change Impact Finder (AIU-OGU-09). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Release Manager at OmniGrid. Use case: Change Impact Finder (AIU-OGU-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Release Manager at OmniGrid. Use case: Change Impact Finder (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OGU-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OGU-A03). Explains monthly integration health in plain words.

### PR-OGU-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniGrid. Use case: Integration Health Narrator (AIU-OGU-10). Explain in plain words what this use case does for meters, pipes and water treatment materials, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniGrid. Use case: Integration Health Narrator (AIU-OGU-10). Using only the approved inputs below, draft the output for storm-response stock and field crew kits for the asset system flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniGrid. Use case: Integration Health Narrator (AIU-OGU-10). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniGrid. Use case: Integration Health Narrator (AIU-OGU-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniGrid. Use case: Integration Health Narrator (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OGU-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OGU-R09). Finds credentials stored outside the secure store.

### PR-OGU-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniGrid. Use case: Credential Exposure Checker (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniGrid. Use case: Credential Exposure Checker (AIU-OGU-11). Using only the approved inputs below, draft the output for meters, pipes and water treatment materials for the meter data flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Integration Controls Analyst at OmniGrid. Use case: Credential Exposure Checker (AIU-OGU-11). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniGrid. Use case: Credential Exposure Checker (AIU-OGU-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniGrid. Use case: Credential Exposure Checker (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OGU-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether error triage delays small partners unfairly.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Error Priority Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for storm-response stock and field crew kits, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Error Priority Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment for the work order to materials flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Error Priority Fairness Auditor (AIU-OGU-12). Check the draft below against critical infrastructure security, regulator data rules and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Error Priority Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Error Priority Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
