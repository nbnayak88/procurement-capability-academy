# OmniForge AI prompt library (PROC12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Standard Content Finder (Recommend)

Owner: Integration Architect (OMF-R01). Suggests SAP standard integration content for an interface need.

### PR-OMF-001 Explain

```
Role: you assist the Integration Architect at OmniForge. Use case: Standard Content Finder (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Integration Architect at OmniForge. Use case: Standard Content Finder (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Integration Architect at OmniForge. Use case: Standard Content Finder (AIU-OMF-01). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Integration Architect at OmniForge. Use case: Standard Content Finder (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Integration Architect at OmniForge. Use case: Standard Content Finder (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

## AIU-OMF-02 Mapping Suggestion Assistant (Recommend)

Owner: AI Mapping Assistant Steward (OMF-A02). Suggests field mappings between source and target with confidence.

### PR-OMF-006 Explain

```
Role: you assist the AI Mapping Assistant Steward at OmniForge. Use case: Mapping Suggestion Assistant (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the AI Mapping Assistant Steward at OmniForge. Use case: Mapping Suggestion Assistant (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the weighbridge receipt flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the AI Mapping Assistant Steward at OmniForge. Use case: Mapping Suggestion Assistant (AIU-OMF-02). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the AI Mapping Assistant Steward at OmniForge. Use case: Mapping Suggestion Assistant (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the AI Mapping Assistant Steward at OmniForge. Use case: Mapping Suggestion Assistant (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

## AIU-OMF-03 Master Data Reconciler (Monitor)

Owner: Supplier Master Data Steward (OMF-R04). Compares supplier records across systems and lists differences.

### PR-OMF-011 Explain

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Master Data Reconciler (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Master Data Reconciler (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Master Data Reconciler (AIU-OMF-03). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Master Data Reconciler (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Master Data Reconciler (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OMF-04 Bank Change Watch (Monitor)

Owner: Information Security Analyst (OMF-R09). Flags supplier bank changes not made in the system of record.

### PR-OMF-016 Explain

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Bank Change Watch (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Bank Change Watch (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Bank Change Watch (AIU-OMF-04). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Bank Change Watch (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Bank Change Watch (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OMF-05 Document Trace Assistant (Draft)

Owner: Integration Support Analyst (OMF-R07). Traces a document across systems and explains where it stopped.

### PR-OMF-021 Explain

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Document Trace Assistant (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Document Trace Assistant (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the weighbridge receipt flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Document Trace Assistant (AIU-OMF-05). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Document Trace Assistant (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Document Trace Assistant (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OMF-06 API Consumer Tracker (Monitor)

Owner: API Product Manager (OMF-R06). Lists API consumers and their usage before a version change.

### PR-OMF-026 Explain

```
Role: you assist the API Product Manager at OmniForge. Use case: API Consumer Tracker (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the API Product Manager at OmniForge. Use case: API Consumer Tracker (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material order flow. Mark anything you are unsure of.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the API Product Manager at OmniForge. Use case: API Consumer Tracker (AIU-OMF-06). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the API Product Manager at OmniForge. Use case: API Consumer Tracker (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the API Product Manager at OmniForge. Use case: API Consumer Tracker (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

## AIU-OMF-07 Error Root Cause Suggester (Recommend)

Owner: AI Integration Error Owner (OMF-A01). Groups errors and suggests the likely cause with evidence.

### PR-OMF-031 Explain

```
Role: you assist the AI Integration Error Owner at OmniForge. Use case: Error Root Cause Suggester (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the AI Integration Error Owner at OmniForge. Use case: Error Root Cause Suggester (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the AI Integration Error Owner at OmniForge. Use case: Error Root Cause Suggester (AIU-OMF-07). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the AI Integration Error Owner at OmniForge. Use case: Error Root Cause Suggester (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the AI Integration Error Owner at OmniForge. Use case: Error Root Cause Suggester (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

## AIU-OMF-08 Safe Reprocessing Checker (Recommend)

Owner: Integration Support Analyst (OMF-R07). Checks whether reprocessing a message would create a duplicate.

### PR-OMF-036 Explain

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Safe Reprocessing Checker (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Safe Reprocessing Checker (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the weighbridge receipt flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Safe Reprocessing Checker (AIU-OMF-08). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Safe Reprocessing Checker (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Integration Support Analyst at OmniForge. Use case: Safe Reprocessing Checker (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OMF-09 Test Case Generator (Draft)

Owner: Test Lead (OMF-R08). Drafts test cases for an interface from its design, including error cases.

### PR-OMF-041 Explain

```
Role: you assist the Test Lead at OmniForge. Use case: Test Case Generator (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Test Lead at OmniForge. Use case: Test Case Generator (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material order flow. Mark anything you are unsure of.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Test Lead at OmniForge. Use case: Test Case Generator (AIU-OMF-09). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Test Lead at OmniForge. Use case: Test Case Generator (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Test Lead at OmniForge. Use case: Test Case Generator (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

## AIU-OMF-10 Flow Documentation Drafter (Draft)

Owner: AI Flow Documentation Reviewer (OMF-A03). Drafts plain-words documentation for each flow from its design.

### PR-OMF-046 Explain

```
Role: you assist the AI Flow Documentation Reviewer at OmniForge. Use case: Flow Documentation Drafter (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the AI Flow Documentation Reviewer at OmniForge. Use case: Flow Documentation Drafter (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the AI Flow Documentation Reviewer at OmniForge. Use case: Flow Documentation Drafter (AIU-OMF-10). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the AI Flow Documentation Reviewer at OmniForge. Use case: Flow Documentation Drafter (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the AI Flow Documentation Reviewer at OmniForge. Use case: Flow Documentation Drafter (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

## AIU-OMF-11 Credential Expiry Alerter (Monitor)

Owner: Information Security Analyst (OMF-R09). Alerts before certificates and credentials expire.

### PR-OMF-051 Explain

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Credential Expiry Alerter (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Credential Expiry Alerter (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the weighbridge receipt flow. Mark anything you are unsure of.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Credential Expiry Alerter (AIU-OMF-11). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Credential Expiry Alerter (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Information Security Analyst at OmniForge. Use case: Credential Expiry Alerter (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OMF-12 Supplier Connection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether small suppliers' connections fail or wait longer for support.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Connection Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Connection Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Connection Fairness Auditor (AIU-OMF-12). Check the draft below against weighbridge data as the receipt source, plant connectivity standards and freight audit integration. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Connection Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Connection Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
