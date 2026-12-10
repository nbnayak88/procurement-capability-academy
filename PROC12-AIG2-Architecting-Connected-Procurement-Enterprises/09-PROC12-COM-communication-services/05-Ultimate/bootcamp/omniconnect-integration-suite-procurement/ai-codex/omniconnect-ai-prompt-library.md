# OmniConnect AI prompt library (PROC12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Standard Content Finder (Recommend)

Owner: Integration Architect (OCN-R01). Suggests SAP standard integration content for an interface need.

### PR-OCN-001 Explain

```
Role: you assist the Integration Architect at OmniConnect. Use case: Standard Content Finder (AIU-OCN-01). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Integration Architect at OmniConnect. Use case: Standard Content Finder (AIU-OCN-01). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device ship notice flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Integration Architect at OmniConnect. Use case: Standard Content Finder (AIU-OCN-01). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Integration Architect at OmniConnect. Use case: Standard Content Finder (AIU-OCN-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Integration Architect at OmniConnect. Use case: Standard Content Finder (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

## AIU-OCN-02 Mapping Suggestion Assistant (Recommend)

Owner: AI Mapping Assistant Steward (OCN-A02). Suggests field mappings between source and target with confidence.

### PR-OCN-006 Explain

```
Role: you assist the AI Mapping Assistant Steward at OmniConnect. Use case: Mapping Suggestion Assistant (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the AI Mapping Assistant Steward at OmniConnect. Use case: Mapping Suggestion Assistant (AIU-OCN-02). Using only the approved inputs below, draft the output for content, media rights and production categories for the serial number flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the AI Mapping Assistant Steward at OmniConnect. Use case: Mapping Suggestion Assistant (AIU-OCN-02). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the AI Mapping Assistant Steward at OmniConnect. Use case: Mapping Suggestion Assistant (AIU-OCN-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the AI Mapping Assistant Steward at OmniConnect. Use case: Mapping Suggestion Assistant (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

## AIU-OCN-03 Master Data Reconciler (Monitor)

Owner: Supplier Master Data Steward (OCN-R04). Compares supplier records across systems and lists differences.

### PR-OCN-011 Explain

```
Role: you assist the Supplier Master Data Steward at OmniConnect. Use case: Master Data Reconciler (AIU-OCN-03). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Supplier Master Data Steward at OmniConnect. Use case: Master Data Reconciler (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Supplier Master Data Steward at OmniConnect. Use case: Master Data Reconciler (AIU-OCN-03). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniConnect. Use case: Master Data Reconciler (AIU-OCN-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniConnect. Use case: Master Data Reconciler (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OCN-04 Bank Change Watch (Monitor)

Owner: Information Security Analyst (OCN-R09). Flags supplier bank changes not made in the system of record.

### PR-OCN-016 Explain

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Bank Change Watch (AIU-OCN-04). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Bank Change Watch (AIU-OCN-04). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device ship notice flow. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Bank Change Watch (AIU-OCN-04). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Bank Change Watch (AIU-OCN-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Bank Change Watch (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OCN-05 Document Trace Assistant (Draft)

Owner: Integration Support Analyst (OCN-R07). Traces a document across systems and explains where it stopped.

### PR-OCN-021 Explain

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Document Trace Assistant (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Document Trace Assistant (AIU-OCN-05). Using only the approved inputs below, draft the output for content, media rights and production categories for the serial number flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Document Trace Assistant (AIU-OCN-05). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Document Trace Assistant (AIU-OCN-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Document Trace Assistant (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OCN-06 API Consumer Tracker (Monitor)

Owner: API Product Manager (OCN-R06). Lists API consumers and their usage before a version change.

### PR-OCN-026 Explain

```
Role: you assist the API Product Manager at OmniConnect. Use case: API Consumer Tracker (AIU-OCN-06). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the API Product Manager at OmniConnect. Use case: API Consumer Tracker (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment order flow. Mark anything you are unsure of.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the API Product Manager at OmniConnect. Use case: API Consumer Tracker (AIU-OCN-06). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the API Product Manager at OmniConnect. Use case: API Consumer Tracker (AIU-OCN-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the API Product Manager at OmniConnect. Use case: API Consumer Tracker (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

## AIU-OCN-07 Error Root Cause Suggester (Recommend)

Owner: AI Integration Error Owner (OCN-A01). Groups errors and suggests the likely cause with evidence.

### PR-OCN-031 Explain

```
Role: you assist the AI Integration Error Owner at OmniConnect. Use case: Error Root Cause Suggester (AIU-OCN-07). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the AI Integration Error Owner at OmniConnect. Use case: Error Root Cause Suggester (AIU-OCN-07). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device ship notice flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the AI Integration Error Owner at OmniConnect. Use case: Error Root Cause Suggester (AIU-OCN-07). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the AI Integration Error Owner at OmniConnect. Use case: Error Root Cause Suggester (AIU-OCN-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the AI Integration Error Owner at OmniConnect. Use case: Error Root Cause Suggester (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

## AIU-OCN-08 Safe Reprocessing Checker (Recommend)

Owner: Integration Support Analyst (OCN-R07). Checks whether reprocessing a message would create a duplicate.

### PR-OCN-036 Explain

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Safe Reprocessing Checker (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Safe Reprocessing Checker (AIU-OCN-08). Using only the approved inputs below, draft the output for content, media rights and production categories for the serial number flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Safe Reprocessing Checker (AIU-OCN-08). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Safe Reprocessing Checker (AIU-OCN-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the Integration Support Analyst at OmniConnect. Use case: Safe Reprocessing Checker (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OCN-09 Test Case Generator (Draft)

Owner: Test Lead (OCN-R08). Drafts test cases for an interface from its design, including error cases.

### PR-OCN-041 Explain

```
Role: you assist the Test Lead at OmniConnect. Use case: Test Case Generator (AIU-OCN-09). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Test Lead at OmniConnect. Use case: Test Case Generator (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment order flow. Mark anything you are unsure of.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Test Lead at OmniConnect. Use case: Test Case Generator (AIU-OCN-09). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Test Lead at OmniConnect. Use case: Test Case Generator (AIU-OCN-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Test Lead at OmniConnect. Use case: Test Case Generator (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

## AIU-OCN-10 Flow Documentation Drafter (Draft)

Owner: AI Flow Documentation Reviewer (OCN-A03). Drafts plain-words documentation for each flow from its design.

### PR-OCN-046 Explain

```
Role: you assist the AI Flow Documentation Reviewer at OmniConnect. Use case: Flow Documentation Drafter (AIU-OCN-10). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the AI Flow Documentation Reviewer at OmniConnect. Use case: Flow Documentation Drafter (AIU-OCN-10). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device ship notice flow. Mark anything you are unsure of.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the AI Flow Documentation Reviewer at OmniConnect. Use case: Flow Documentation Drafter (AIU-OCN-10). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the AI Flow Documentation Reviewer at OmniConnect. Use case: Flow Documentation Drafter (AIU-OCN-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the AI Flow Documentation Reviewer at OmniConnect. Use case: Flow Documentation Drafter (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

## AIU-OCN-11 Credential Expiry Alerter (Monitor)

Owner: Information Security Analyst (OCN-R09). Alerts before certificates and credentials expire.

### PR-OCN-051 Explain

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Credential Expiry Alerter (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Credential Expiry Alerter (AIU-OCN-11). Using only the approved inputs below, draft the output for content, media rights and production categories for the serial number flow. Mark anything you are unsure of.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Credential Expiry Alerter (AIU-OCN-11). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Credential Expiry Alerter (AIU-OCN-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Information Security Analyst at OmniConnect. Use case: Credential Expiry Alerter (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OCN-12 Supplier Connection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether small suppliers' connections fail or wait longer for support.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Connection Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Connection Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Connection Fairness Auditor (AIU-OCN-12). Check the draft below against serial number tracking across systems, vendor restriction checks and launch volume testing. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Connection Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Connection Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
