# OmniCapital AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OCF-A01). Suggests field mappings between partner and our formats.

### PR-OCF-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniCapital. Use case: Mapping Suggester (AIU-OCF-01). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniCapital. Use case: Mapping Suggester (AIU-OCF-01). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the branch order flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniCapital. Use case: Mapping Suggester (AIU-OCF-01). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniCapital. Use case: Mapping Suggester (AIU-OCF-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniCapital. Use case: Mapping Suggester (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OCF-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OCF-R03). Drafts a flow from a description using standard patterns.

### PR-OCF-006 Explain

```
Role: you assist the Integration Developer at OmniCapital. Use case: Flow Builder Assistant (AIU-OCF-02). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the Integration Developer at OmniCapital. Use case: Flow Builder Assistant (AIU-OCF-02). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the Integration Developer at OmniCapital. Use case: Flow Builder Assistant (AIU-OCF-02). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the Integration Developer at OmniCapital. Use case: Flow Builder Assistant (AIU-OCF-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the Integration Developer at OmniCapital. Use case: Flow Builder Assistant (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OCF-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OCF-R07). Classifies failed messages and suggests fixes.

### PR-OCF-011 Explain

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Error Triage Assistant (AIU-OCF-03). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Error Triage Assistant (AIU-OCF-03). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card bureau flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Error Triage Assistant (AIU-OCF-03). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Error Triage Assistant (AIU-OCF-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Error Triage Assistant (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OCF-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OCF-R07). Finds orders sent twice.

### PR-OCF-016 Explain

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Duplicate Message Detector (AIU-OCF-04). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Duplicate Message Detector (AIU-OCF-04). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the branch order flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Duplicate Message Detector (AIU-OCF-04). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Duplicate Message Detector (AIU-OCF-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniCapital. Use case: Duplicate Message Detector (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OCF-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OCF-R04). Finds master data that differs between systems.

### PR-OCF-021 Explain

```
Role: you assist the Master Data Manager at OmniCapital. Use case: Master Data Difference Finder (AIU-OCF-05). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Master Data Manager at OmniCapital. Use case: Master Data Difference Finder (AIU-OCF-05). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Master Data Manager at OmniCapital. Use case: Master Data Difference Finder (AIU-OCF-05). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Master Data Manager at OmniCapital. Use case: Master Data Difference Finder (AIU-OCF-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Master Data Manager at OmniCapital. Use case: Master Data Difference Finder (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OCF-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OCF-R01). Finds unused interfaces for retirement.

### PR-OCF-026 Explain

```
Role: you assist the Head of Integration at OmniCapital. Use case: Interface Usage Watcher (AIU-OCF-06). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Head of Integration at OmniCapital. Use case: Interface Usage Watcher (AIU-OCF-06). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card bureau flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Head of Integration at OmniCapital. Use case: Interface Usage Watcher (AIU-OCF-06). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Head of Integration at OmniCapital. Use case: Interface Usage Watcher (AIU-OCF-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Head of Integration at OmniCapital. Use case: Interface Usage Watcher (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OCF-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OCF-R08). Finds unusual API calls.

### PR-OCF-031 Explain

```
Role: you assist the Integration Security Lead at OmniCapital. Use case: API Abuse Watcher (AIU-OCF-07). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Integration Security Lead at OmniCapital. Use case: API Abuse Watcher (AIU-OCF-07). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the branch order flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Integration Security Lead at OmniCapital. Use case: API Abuse Watcher (AIU-OCF-07). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniCapital. Use case: API Abuse Watcher (AIU-OCF-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Integration Security Lead at OmniCapital. Use case: API Abuse Watcher (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OCF-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OCF-R05). Explains message status to partners in plain words.

### PR-OCF-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniCapital. Use case: Partner Status Explainer (AIU-OCF-08). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniCapital. Use case: Partner Status Explainer (AIU-OCF-08). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniCapital. Use case: Partner Status Explainer (AIU-OCF-08). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniCapital. Use case: Partner Status Explainer (AIU-OCF-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniCapital. Use case: Partner Status Explainer (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OCF-09 Change Impact Finder (Recommend)

Owner: Release Manager (OCF-R11). Lists flows affected by a planned change.

### PR-OCF-041 Explain

```
Role: you assist the Release Manager at OmniCapital. Use case: Change Impact Finder (AIU-OCF-09). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Release Manager at OmniCapital. Use case: Change Impact Finder (AIU-OCF-09). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card bureau flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Release Manager at OmniCapital. Use case: Change Impact Finder (AIU-OCF-09). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Release Manager at OmniCapital. Use case: Change Impact Finder (AIU-OCF-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Release Manager at OmniCapital. Use case: Change Impact Finder (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OCF-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OCF-A03). Explains monthly integration health in plain words.

### PR-OCF-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniCapital. Use case: Integration Health Narrator (AIU-OCF-10). Explain in plain words what this use case does for branch, ATM and cash-logistics supplies, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniCapital. Use case: Integration Health Narrator (AIU-OCF-10). Using only the approved inputs below, draft the output for laptops, devices and office equipment for the branch order flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniCapital. Use case: Integration Health Narrator (AIU-OCF-10). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniCapital. Use case: Integration Health Narrator (AIU-OCF-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniCapital. Use case: Integration Health Narrator (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OCF-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OCF-R09). Finds credentials stored outside the secure store.

### PR-OCF-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniCapital. Use case: Credential Exposure Checker (AIU-OCF-11). Explain in plain words what this use case does for payment cards, cheque books and secure print, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniCapital. Use case: Credential Exposure Checker (AIU-OCF-11). Using only the approved inputs below, draft the output for branch, ATM and cash-logistics supplies for the supplier invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Integration Controls Analyst at OmniCapital. Use case: Credential Exposure Checker (AIU-OCF-11). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniCapital. Use case: Credential Exposure Checker (AIU-OCF-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniCapital. Use case: Credential Exposure Checker (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OCF-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether error triage delays small partners unfairly.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Error Priority Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for laptops, devices and office equipment, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Error Priority Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for payment cards, cheque books and secure print for the card bureau flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Error Priority Fairness Auditor (AIU-OCF-12). Check the draft below against financial security standards, encryption of sensitive data and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Error Priority Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Error Priority Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
