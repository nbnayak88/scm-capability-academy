# OmniSpace AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OSP-A01). Suggests field mappings between partner and our formats.

### PR-OSP-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniSpace. Use case: Mapping Suggester (AIU-OSP-01). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniSpace. Use case: Mapping Suggester (AIU-OSP-01). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the contractor portal API. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniSpace. Use case: Mapping Suggester (AIU-OSP-01). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniSpace. Use case: Mapping Suggester (AIU-OSP-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniSpace. Use case: Mapping Suggester (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OSP-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OSP-R03). Drafts a flow from a description using standard patterns.

### PR-OSP-006 Explain

```
Role: you assist the Integration Developer at OmniSpace. Use case: Flow Builder Assistant (AIU-OSP-02). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Integration Developer at OmniSpace. Use case: Flow Builder Assistant (AIU-OSP-02). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the property management flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Integration Developer at OmniSpace. Use case: Flow Builder Assistant (AIU-OSP-02). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Integration Developer at OmniSpace. Use case: Flow Builder Assistant (AIU-OSP-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Integration Developer at OmniSpace. Use case: Flow Builder Assistant (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OSP-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OSP-R07). Classifies failed messages and suggests fixes.

### PR-OSP-011 Explain

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Error Triage Assistant (AIU-OSP-03). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Error Triage Assistant (AIU-OSP-03). Using only the approved inputs below, draft the output for construction materials for new developments for the construction programme flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Error Triage Assistant (AIU-OSP-03). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Error Triage Assistant (AIU-OSP-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Error Triage Assistant (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OSP-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OSP-R07). Finds orders sent twice.

### PR-OSP-016 Explain

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Duplicate Message Detector (AIU-OSP-04). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Duplicate Message Detector (AIU-OSP-04). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the contractor portal API. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Duplicate Message Detector (AIU-OSP-04). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Duplicate Message Detector (AIU-OSP-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Duplicate Message Detector (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OSP-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OSP-R04). Finds master data that differs between systems.

### PR-OSP-021 Explain

```
Role: you assist the Master Data Manager at OmniSpace. Use case: Master Data Difference Finder (AIU-OSP-05). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Master Data Manager at OmniSpace. Use case: Master Data Difference Finder (AIU-OSP-05). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the property management flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Master Data Manager at OmniSpace. Use case: Master Data Difference Finder (AIU-OSP-05). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Master Data Manager at OmniSpace. Use case: Master Data Difference Finder (AIU-OSP-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Master Data Manager at OmniSpace. Use case: Master Data Difference Finder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OSP-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OSP-R01). Finds unused interfaces for retirement.

### PR-OSP-026 Explain

```
Role: you assist the Head of Integration at OmniSpace. Use case: Interface Usage Watcher (AIU-OSP-06). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Head of Integration at OmniSpace. Use case: Interface Usage Watcher (AIU-OSP-06). Using only the approved inputs below, draft the output for construction materials for new developments for the construction programme flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Head of Integration at OmniSpace. Use case: Interface Usage Watcher (AIU-OSP-06). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Head of Integration at OmniSpace. Use case: Interface Usage Watcher (AIU-OSP-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Head of Integration at OmniSpace. Use case: Interface Usage Watcher (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OSP-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OSP-R08). Finds unusual API calls.

### PR-OSP-031 Explain

```
Role: you assist the Integration Security Lead at OmniSpace. Use case: API Abuse Watcher (AIU-OSP-07). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Integration Security Lead at OmniSpace. Use case: API Abuse Watcher (AIU-OSP-07). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the contractor portal API. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Integration Security Lead at OmniSpace. Use case: API Abuse Watcher (AIU-OSP-07). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniSpace. Use case: API Abuse Watcher (AIU-OSP-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Integration Security Lead at OmniSpace. Use case: API Abuse Watcher (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OSP-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OSP-R05). Explains message status to partners in plain words.

### PR-OSP-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniSpace. Use case: Partner Status Explainer (AIU-OSP-08). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniSpace. Use case: Partner Status Explainer (AIU-OSP-08). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the property management flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniSpace. Use case: Partner Status Explainer (AIU-OSP-08). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniSpace. Use case: Partner Status Explainer (AIU-OSP-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniSpace. Use case: Partner Status Explainer (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OSP-09 Change Impact Finder (Recommend)

Owner: Release Manager (OSP-R11). Lists flows affected by a planned change.

### PR-OSP-041 Explain

```
Role: you assist the Release Manager at OmniSpace. Use case: Change Impact Finder (AIU-OSP-09). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Release Manager at OmniSpace. Use case: Change Impact Finder (AIU-OSP-09). Using only the approved inputs below, draft the output for construction materials for new developments for the construction programme flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Release Manager at OmniSpace. Use case: Change Impact Finder (AIU-OSP-09). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Release Manager at OmniSpace. Use case: Change Impact Finder (AIU-OSP-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Release Manager at OmniSpace. Use case: Change Impact Finder (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OSP-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OSP-A03). Explains monthly integration health in plain words.

### PR-OSP-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniSpace. Use case: Integration Health Narrator (AIU-OSP-10). Explain in plain words what this use case does for fit-out materials, fixtures and equipment, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniSpace. Use case: Integration Health Narrator (AIU-OSP-10). Using only the approved inputs below, draft the output for facilities spares, energy and building systems for the contractor portal API. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniSpace. Use case: Integration Health Narrator (AIU-OSP-10). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniSpace. Use case: Integration Health Narrator (AIU-OSP-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniSpace. Use case: Integration Health Narrator (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OSP-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OSP-R09). Finds credentials stored outside the secure store.

### PR-OSP-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniSpace. Use case: Credential Exposure Checker (AIU-OSP-11). Explain in plain words what this use case does for construction materials for new developments, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniSpace. Use case: Credential Exposure Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for fit-out materials, fixtures and equipment for the property management flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Integration Controls Analyst at OmniSpace. Use case: Credential Exposure Checker (AIU-OSP-11). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniSpace. Use case: Credential Exposure Checker (AIU-OSP-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniSpace. Use case: Credential Exposure Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OSP-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether error triage delays small partners unfairly.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Error Priority Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for facilities spares, energy and building systems, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Error Priority Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction materials for new developments for the construction programme flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Error Priority Fairness Auditor (AIU-OSP-12). Check the draft below against tenant data protection, contractor access limits and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Error Priority Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Error Priority Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
