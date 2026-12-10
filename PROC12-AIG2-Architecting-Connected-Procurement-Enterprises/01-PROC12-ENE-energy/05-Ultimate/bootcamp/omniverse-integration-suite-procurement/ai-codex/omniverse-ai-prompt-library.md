# OmniVerse AI prompt library (PROC12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Standard Content Finder (Recommend)

Owner: Integration Architect (OVE-R01). Suggests SAP standard integration content for an interface need.

### PR-OVE-001 Explain

```
Role: you assist the Integration Architect at OmniVerse. Use case: Standard Content Finder (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Integration Architect at OmniVerse. Use case: Standard Content Finder (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the joint-venture invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Integration Architect at OmniVerse. Use case: Standard Content Finder (AIU-OVE-01). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Integration Architect at OmniVerse. Use case: Standard Content Finder (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Integration Architect at OmniVerse. Use case: Standard Content Finder (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

## AIU-OVE-02 Mapping Suggestion Assistant (Recommend)

Owner: AI Mapping Assistant Steward (OVE-A02). Suggests field mappings between source and target with confidence.

### PR-OVE-006 Explain

```
Role: you assist the AI Mapping Assistant Steward at OmniVerse. Use case: Mapping Suggestion Assistant (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Mapping Assistant Steward at OmniVerse. Use case: Mapping Suggestion Assistant (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares master data. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Mapping Assistant Steward at OmniVerse. Use case: Mapping Suggestion Assistant (AIU-OVE-02). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Mapping Assistant Steward at OmniVerse. Use case: Mapping Suggestion Assistant (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Mapping Assistant Steward at OmniVerse. Use case: Mapping Suggestion Assistant (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

## AIU-OVE-03 Master Data Reconciler (Monitor)

Owner: Supplier Master Data Steward (OVE-R04). Compares supplier records across systems and lists differences.

### PR-OVE-011 Explain

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Master Data Reconciler (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Master Data Reconciler (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the contractor order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Master Data Reconciler (AIU-OVE-03). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Master Data Reconciler (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Master Data Reconciler (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OVE-04 Bank Change Watch (Monitor)

Owner: Information Security Analyst (OVE-R09). Flags supplier bank changes not made in the system of record.

### PR-OVE-016 Explain

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Bank Change Watch (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Bank Change Watch (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the joint-venture invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Bank Change Watch (AIU-OVE-04). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Bank Change Watch (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Bank Change Watch (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OVE-05 Document Trace Assistant (Draft)

Owner: Integration Support Analyst (OVE-R07). Traces a document across systems and explains where it stopped.

### PR-OVE-021 Explain

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Document Trace Assistant (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Document Trace Assistant (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares master data. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Document Trace Assistant (AIU-OVE-05). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Document Trace Assistant (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Document Trace Assistant (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OVE-06 API Consumer Tracker (Monitor)

Owner: API Product Manager (OVE-R06). Lists API consumers and their usage before a version change.

### PR-OVE-026 Explain

```
Role: you assist the API Product Manager at OmniVerse. Use case: API Consumer Tracker (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the API Product Manager at OmniVerse. Use case: API Consumer Tracker (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the contractor order flow. Mark anything you are unsure of.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the API Product Manager at OmniVerse. Use case: API Consumer Tracker (AIU-OVE-06). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the API Product Manager at OmniVerse. Use case: API Consumer Tracker (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the API Product Manager at OmniVerse. Use case: API Consumer Tracker (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

## AIU-OVE-07 Error Root Cause Suggester (Recommend)

Owner: AI Integration Error Owner (OVE-A01). Groups errors and suggests the likely cause with evidence.

### PR-OVE-031 Explain

```
Role: you assist the AI Integration Error Owner at OmniVerse. Use case: Error Root Cause Suggester (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the AI Integration Error Owner at OmniVerse. Use case: Error Root Cause Suggester (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the joint-venture invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the AI Integration Error Owner at OmniVerse. Use case: Error Root Cause Suggester (AIU-OVE-07). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the AI Integration Error Owner at OmniVerse. Use case: Error Root Cause Suggester (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the AI Integration Error Owner at OmniVerse. Use case: Error Root Cause Suggester (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

## AIU-OVE-08 Safe Reprocessing Checker (Recommend)

Owner: Integration Support Analyst (OVE-R07). Checks whether reprocessing a message would create a duplicate.

### PR-OVE-036 Explain

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Safe Reprocessing Checker (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Safe Reprocessing Checker (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares master data. Mark anything you are unsure of.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Safe Reprocessing Checker (AIU-OVE-08). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Safe Reprocessing Checker (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Integration Support Analyst at OmniVerse. Use case: Safe Reprocessing Checker (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OVE-09 Test Case Generator (Draft)

Owner: Test Lead (OVE-R08). Drafts test cases for an interface from its design, including error cases.

### PR-OVE-041 Explain

```
Role: you assist the Test Lead at OmniVerse. Use case: Test Case Generator (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Test Lead at OmniVerse. Use case: Test Case Generator (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the contractor order flow. Mark anything you are unsure of.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Test Lead at OmniVerse. Use case: Test Case Generator (AIU-OVE-09). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Test Lead at OmniVerse. Use case: Test Case Generator (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Test Lead at OmniVerse. Use case: Test Case Generator (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

## AIU-OVE-10 Flow Documentation Drafter (Draft)

Owner: AI Flow Documentation Reviewer (OVE-A03). Drafts plain-words documentation for each flow from its design.

### PR-OVE-046 Explain

```
Role: you assist the AI Flow Documentation Reviewer at OmniVerse. Use case: Flow Documentation Drafter (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the AI Flow Documentation Reviewer at OmniVerse. Use case: Flow Documentation Drafter (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the joint-venture invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the AI Flow Documentation Reviewer at OmniVerse. Use case: Flow Documentation Drafter (AIU-OVE-10). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the AI Flow Documentation Reviewer at OmniVerse. Use case: Flow Documentation Drafter (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the AI Flow Documentation Reviewer at OmniVerse. Use case: Flow Documentation Drafter (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

## AIU-OVE-11 Credential Expiry Alerter (Monitor)

Owner: Information Security Analyst (OVE-R09). Alerts before certificates and credentials expire.

### PR-OVE-051 Explain

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Credential Expiry Alerter (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Credential Expiry Alerter (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares master data. Mark anything you are unsure of.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Credential Expiry Alerter (AIU-OVE-11). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Credential Expiry Alerter (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Credential Expiry Alerter (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OVE-12 Supplier Connection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether small suppliers' connections fail or wait longer for support.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Connection Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Connection Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the contractor order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Connection Fairness Auditor (AIU-OVE-12). Check the draft below against joint-venture data sharing limits, sanctions-screened supplier data and offshore connectivity limits. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Connection Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Connection Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
