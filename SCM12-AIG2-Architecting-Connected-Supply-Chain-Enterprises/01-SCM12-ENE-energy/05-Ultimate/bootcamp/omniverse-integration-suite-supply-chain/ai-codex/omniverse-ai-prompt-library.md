# OmniVerse AI prompt library (SCM12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Mapping Suggester (Recommend)

Owner: AI Mapping Assistant Owner (OVE-A01). Suggests field mappings between partner and our formats.

### PR-OVE-001 Explain

```
Role: you assist the AI Mapping Assistant Owner at OmniVerse. Use case: Mapping Suggester (AIU-OVE-01). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the AI Mapping Assistant Owner at OmniVerse. Use case: Mapping Suggester (AIU-OVE-01). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the trading to supply order flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the AI Mapping Assistant Owner at OmniVerse. Use case: Mapping Suggester (AIU-OVE-01). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the AI Mapping Assistant Owner at OmniVerse. Use case: Mapping Suggester (AIU-OVE-01). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the AI Mapping Assistant Owner at OmniVerse. Use case: Mapping Suggester (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Owner reviews the output before any use.

## AIU-OVE-02 Flow Builder Assistant (Draft)

Owner: Integration Developer (OVE-R03). Drafts a flow from a description using standard patterns.

### PR-OVE-006 Explain

```
Role: you assist the Integration Developer at OmniVerse. Use case: Flow Builder Assistant (AIU-OVE-02). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the Integration Developer at OmniVerse. Use case: Flow Builder Assistant (AIU-OVE-02). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the carrier tanker tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the Integration Developer at OmniVerse. Use case: Flow Builder Assistant (AIU-OVE-02). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the Integration Developer at OmniVerse. Use case: Flow Builder Assistant (AIU-OVE-02). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the Integration Developer at OmniVerse. Use case: Flow Builder Assistant (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a flow. The developer tests.

Human check: Integration Developer reviews the output before any use.

## AIU-OVE-03 Error Triage Assistant (Recommend)

Owner: Integration Support Analyst (OVE-R07). Classifies failed messages and suggests fixes.

### PR-OVE-011 Explain

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Error Triage Assistant (AIU-OVE-03). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Error Triage Assistant (AIU-OVE-03). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the terminal to ERP stock flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Error Triage Assistant (AIU-OVE-03). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Error Triage Assistant (AIU-OVE-03). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Error Triage Assistant (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. The analyst decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OVE-04 Duplicate Message Detector (Monitor)

Owner: Integration Support Analyst (OVE-R07). Finds orders sent twice.

### PR-OVE-016 Explain

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Duplicate Message Detector (AIU-OVE-04). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Duplicate Message Detector (AIU-OVE-04). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the trading to supply order flow. Mark anything you are unsure of.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Duplicate Message Detector (AIU-OVE-04). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Duplicate Message Detector (AIU-OVE-04). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Duplicate Message Detector (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a message. Alerts only.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OVE-05 Master Data Difference Finder (Monitor)

Owner: Master Data Manager (OVE-R04). Finds master data that differs between systems.

### PR-OVE-021 Explain

```
Role: you assist the Master Data Manager at OmniVerse. Use case: Master Data Difference Finder (AIU-OVE-05). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Master Data Manager at OmniVerse. Use case: Master Data Difference Finder (AIU-OVE-05). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the carrier tanker tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Master Data Manager at OmniVerse. Use case: Master Data Difference Finder (AIU-OVE-05). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Master Data Manager at OmniVerse. Use case: Master Data Difference Finder (AIU-OVE-05). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Master Data Manager at OmniVerse. Use case: Master Data Difference Finder (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change master data. Reports only.

Human check: Master Data Manager reviews the output before any use.

## AIU-OVE-06 Interface Usage Watcher (Monitor)

Owner: Head of Integration (OVE-R01). Finds unused interfaces for retirement.

### PR-OVE-026 Explain

```
Role: you assist the Head of Integration at OmniVerse. Use case: Interface Usage Watcher (AIU-OVE-06). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Head of Integration at OmniVerse. Use case: Interface Usage Watcher (AIU-OVE-06). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the terminal to ERP stock flow. Mark anything you are unsure of.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Head of Integration at OmniVerse. Use case: Interface Usage Watcher (AIU-OVE-06). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Head of Integration at OmniVerse. Use case: Interface Usage Watcher (AIU-OVE-06). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Head of Integration at OmniVerse. Use case: Interface Usage Watcher (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete an interface. Reports only.

Human check: Head of Integration reviews the output before any use.

## AIU-OVE-07 API Abuse Watcher (Monitor)

Owner: Integration Security Lead (OVE-R08). Finds unusual API calls.

### PR-OVE-031 Explain

```
Role: you assist the Integration Security Lead at OmniVerse. Use case: API Abuse Watcher (AIU-OVE-07). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Integration Security Lead at OmniVerse. Use case: API Abuse Watcher (AIU-OVE-07). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the trading to supply order flow. Mark anything you are unsure of.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Integration Security Lead at OmniVerse. Use case: API Abuse Watcher (AIU-OVE-07). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Integration Security Lead at OmniVerse. Use case: API Abuse Watcher (AIU-OVE-07). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Integration Security Lead at OmniVerse. Use case: API Abuse Watcher (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a key. Alerts; the lead decides.

Human check: Integration Security Lead reviews the output before any use.

## AIU-OVE-08 Partner Status Explainer (Draft)

Owner: EDI and Partner Specialist (OVE-R05). Explains message status to partners in plain words.

### PR-OVE-036 Explain

```
Role: you assist the EDI and Partner Specialist at OmniVerse. Use case: Partner Status Explainer (AIU-OVE-08). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the EDI and Partner Specialist at OmniVerse. Use case: Partner Status Explainer (AIU-OVE-08). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the carrier tanker tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the EDI and Partner Specialist at OmniVerse. Use case: Partner Status Explainer (AIU-OVE-08). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the EDI and Partner Specialist at OmniVerse. Use case: Partner Status Explainer (AIU-OVE-08). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the EDI and Partner Specialist at OmniVerse. Use case: Partner Status Explainer (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a message. A person sends.

Human check: EDI and Partner Specialist reviews the output before any use.

## AIU-OVE-09 Change Impact Finder (Recommend)

Owner: Release Manager (OVE-R11). Lists flows affected by a planned change.

### PR-OVE-041 Explain

```
Role: you assist the Release Manager at OmniVerse. Use case: Change Impact Finder (AIU-OVE-09). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Release Manager at OmniVerse. Use case: Change Impact Finder (AIU-OVE-09). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the terminal to ERP stock flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Release Manager at OmniVerse. Use case: Change Impact Finder (AIU-OVE-09). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Release Manager at OmniVerse. Use case: Change Impact Finder (AIU-OVE-09). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Release Manager at OmniVerse. Use case: Change Impact Finder (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a release. The manager decides.

Human check: Release Manager reviews the output before any use.

## AIU-OVE-10 Integration Health Narrator (Draft)

Owner: AI Integration Insight Steward (OVE-A03). Explains monthly integration health in plain words.

### PR-OVE-046 Explain

```
Role: you assist the AI Integration Insight Steward at OmniVerse. Use case: Integration Health Narrator (AIU-OVE-10). Explain in plain words what this use case does for drilling spares, valves and critical maintenance stock, and list what it must never do.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the AI Integration Insight Steward at OmniVerse. Use case: Integration Health Narrator (AIU-OVE-10). Using only the approved inputs below, draft the output for LNG cargoes, depots and fuel-retail replenishment for the trading to supply order flow. Mark anything you are unsure of.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the AI Integration Insight Steward at OmniVerse. Use case: Integration Health Narrator (AIU-OVE-10). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the AI Integration Insight Steward at OmniVerse. Use case: Integration Health Narrator (AIU-OVE-10). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the AI Integration Insight Steward at OmniVerse. Use case: Integration Health Narrator (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change priorities. Uses supplied data only.

Human check: AI Integration Insight Steward reviews the output before any use.

## AIU-OVE-11 Credential Exposure Checker (Monitor)

Owner: Integration Controls Analyst (OVE-R09). Finds credentials stored outside the secure store.

### PR-OVE-051 Explain

```
Role: you assist the Integration Controls Analyst at OmniVerse. Use case: Credential Exposure Checker (AIU-OVE-11). Explain in plain words what this use case does for crude, refined fuels and lubricants, and list what it must never do.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Integration Controls Analyst at OmniVerse. Use case: Credential Exposure Checker (AIU-OVE-11). Using only the approved inputs below, draft the output for drilling spares, valves and critical maintenance stock for the carrier tanker tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Integration Controls Analyst at OmniVerse. Use case: Credential Exposure Checker (AIU-OVE-11). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Integration Controls Analyst at OmniVerse. Use case: Credential Exposure Checker (AIU-OVE-11). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Integration Controls Analyst at OmniVerse. Use case: Credential Exposure Checker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. Blocks and alerts.

Human check: Integration Controls Analyst reviews the output before any use.

## AIU-OVE-12 Error Priority Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether error triage delays small partners unfairly.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Error Priority Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for LNG cargoes, depots and fuel-retail replenishment, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Error Priority Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for crude, refined fuels and lubricants for the terminal to ERP stock flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Error Priority Fairness Auditor (AIU-OVE-12). Check the draft below against operational technology security, trading data restrictions and credential rotation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Error Priority Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a supply chain leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Error Priority Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
