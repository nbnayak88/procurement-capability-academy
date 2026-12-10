# OmniSpace AI prompt library (PROC12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Standard Content Finder (Recommend)

Owner: Integration Architect (OSP-R01). Suggests SAP standard integration content for an interface need.

### PR-OSP-001 Explain

```
Role: you assist the Integration Architect at OmniSpace. Use case: Standard Content Finder (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Integration Architect at OmniSpace. Use case: Standard Content Finder (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Integration Architect at OmniSpace. Use case: Standard Content Finder (AIU-OSP-01). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Integration Architect at OmniSpace. Use case: Standard Content Finder (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Integration Architect at OmniSpace. Use case: Standard Content Finder (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

## AIU-OSP-02 Mapping Suggestion Assistant (Recommend)

Owner: AI Mapping Assistant Steward (OSP-A02). Suggests field mappings between source and target with confidence.

### PR-OSP-006 Explain

```
Role: you assist the AI Mapping Assistant Steward at OmniSpace. Use case: Mapping Suggestion Assistant (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Mapping Assistant Steward at OmniSpace. Use case: Mapping Suggestion Assistant (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the progress certificate flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Mapping Assistant Steward at OmniSpace. Use case: Mapping Suggestion Assistant (AIU-OSP-02). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Mapping Assistant Steward at OmniSpace. Use case: Mapping Suggestion Assistant (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Mapping Assistant Steward at OmniSpace. Use case: Mapping Suggestion Assistant (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

## AIU-OSP-03 Master Data Reconciler (Monitor)

Owner: Supplier Master Data Steward (OSP-R04). Compares supplier records across systems and lists differences.

### PR-OSP-011 Explain

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Master Data Reconciler (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Master Data Reconciler (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Master Data Reconciler (AIU-OSP-03). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Master Data Reconciler (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Master Data Reconciler (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OSP-04 Bank Change Watch (Monitor)

Owner: Information Security Analyst (OSP-R09). Flags supplier bank changes not made in the system of record.

### PR-OSP-016 Explain

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Bank Change Watch (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Bank Change Watch (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Bank Change Watch (AIU-OSP-04). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Bank Change Watch (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Bank Change Watch (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OSP-05 Document Trace Assistant (Draft)

Owner: Integration Support Analyst (OSP-R07). Traces a document across systems and explains where it stopped.

### PR-OSP-021 Explain

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Document Trace Assistant (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Document Trace Assistant (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the progress certificate flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Document Trace Assistant (AIU-OSP-05). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Document Trace Assistant (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Document Trace Assistant (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OSP-06 API Consumer Tracker (Monitor)

Owner: API Product Manager (OSP-R06). Lists API consumers and their usage before a version change.

### PR-OSP-026 Explain

```
Role: you assist the API Product Manager at OmniSpace. Use case: API Consumer Tracker (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the API Product Manager at OmniSpace. Use case: API Consumer Tracker (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction order flow. Mark anything you are unsure of.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the API Product Manager at OmniSpace. Use case: API Consumer Tracker (AIU-OSP-06). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the API Product Manager at OmniSpace. Use case: API Consumer Tracker (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the API Product Manager at OmniSpace. Use case: API Consumer Tracker (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

## AIU-OSP-07 Error Root Cause Suggester (Recommend)

Owner: AI Integration Error Owner (OSP-A01). Groups errors and suggests the likely cause with evidence.

### PR-OSP-031 Explain

```
Role: you assist the AI Integration Error Owner at OmniSpace. Use case: Error Root Cause Suggester (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the AI Integration Error Owner at OmniSpace. Use case: Error Root Cause Suggester (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the AI Integration Error Owner at OmniSpace. Use case: Error Root Cause Suggester (AIU-OSP-07). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the AI Integration Error Owner at OmniSpace. Use case: Error Root Cause Suggester (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the AI Integration Error Owner at OmniSpace. Use case: Error Root Cause Suggester (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

## AIU-OSP-08 Safe Reprocessing Checker (Recommend)

Owner: Integration Support Analyst (OSP-R07). Checks whether reprocessing a message would create a duplicate.

### PR-OSP-036 Explain

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Safe Reprocessing Checker (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Safe Reprocessing Checker (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the progress certificate flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Safe Reprocessing Checker (AIU-OSP-08). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Safe Reprocessing Checker (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Integration Support Analyst at OmniSpace. Use case: Safe Reprocessing Checker (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OSP-09 Test Case Generator (Draft)

Owner: Test Lead (OSP-R08). Drafts test cases for an interface from its design, including error cases.

### PR-OSP-041 Explain

```
Role: you assist the Test Lead at OmniSpace. Use case: Test Case Generator (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Test Lead at OmniSpace. Use case: Test Case Generator (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction order flow. Mark anything you are unsure of.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Test Lead at OmniSpace. Use case: Test Case Generator (AIU-OSP-09). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Test Lead at OmniSpace. Use case: Test Case Generator (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Test Lead at OmniSpace. Use case: Test Case Generator (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

## AIU-OSP-10 Flow Documentation Drafter (Draft)

Owner: AI Flow Documentation Reviewer (OSP-A03). Drafts plain-words documentation for each flow from its design.

### PR-OSP-046 Explain

```
Role: you assist the AI Flow Documentation Reviewer at OmniSpace. Use case: Flow Documentation Drafter (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the AI Flow Documentation Reviewer at OmniSpace. Use case: Flow Documentation Drafter (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the AI Flow Documentation Reviewer at OmniSpace. Use case: Flow Documentation Drafter (AIU-OSP-10). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the AI Flow Documentation Reviewer at OmniSpace. Use case: Flow Documentation Drafter (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the AI Flow Documentation Reviewer at OmniSpace. Use case: Flow Documentation Drafter (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

## AIU-OSP-11 Credential Expiry Alerter (Monitor)

Owner: Information Security Analyst (OSP-R09). Alerts before certificates and credentials expire.

### PR-OSP-051 Explain

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Credential Expiry Alerter (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Credential Expiry Alerter (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the progress certificate flow. Mark anything you are unsure of.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Credential Expiry Alerter (AIU-OSP-11). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Credential Expiry Alerter (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Information Security Analyst at OmniSpace. Use case: Credential Expiry Alerter (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OSP-12 Supplier Connection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether small suppliers' connections fail or wait longer for support.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Connection Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Connection Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Connection Fairness Auditor (AIU-OSP-12). Check the draft below against certified progress data in invoice flows, property-level coding and contractor connectivity standards. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Connection Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Connection Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
