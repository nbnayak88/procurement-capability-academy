# OmniTech AI prompt library (PROC12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Standard Content Finder (Recommend)

Owner: Integration Architect (OTS-R01). Suggests SAP standard integration content for an interface need.

### PR-OTS-001 Explain

```
Role: you assist the Integration Architect at OmniTech. Use case: Standard Content Finder (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Integration Architect at OmniTech. Use case: Standard Content Finder (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud billing feed. Mark anything you are unsure of.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Integration Architect at OmniTech. Use case: Standard Content Finder (AIU-OTS-01). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Integration Architect at OmniTech. Use case: Standard Content Finder (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Integration Architect at OmniTech. Use case: Standard Content Finder (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

## AIU-OTS-02 Mapping Suggestion Assistant (Recommend)

Owner: AI Mapping Assistant Steward (OTS-A02). Suggests field mappings between source and target with confidence.

### PR-OTS-006 Explain

```
Role: you assist the AI Mapping Assistant Steward at OmniTech. Use case: Mapping Suggestion Assistant (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Mapping Assistant Steward at OmniTech. Use case: Mapping Suggestion Assistant (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the licence usage feed. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Mapping Assistant Steward at OmniTech. Use case: Mapping Suggestion Assistant (AIU-OTS-02). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Mapping Assistant Steward at OmniTech. Use case: Mapping Suggestion Assistant (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Mapping Assistant Steward at OmniTech. Use case: Mapping Suggestion Assistant (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

## AIU-OTS-03 Master Data Reconciler (Monitor)

Owner: Supplier Master Data Steward (OTS-R04). Compares supplier records across systems and lists differences.

### PR-OTS-011 Explain

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Master Data Reconciler (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Master Data Reconciler (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Master Data Reconciler (AIU-OTS-03). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Master Data Reconciler (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Master Data Reconciler (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OTS-04 Bank Change Watch (Monitor)

Owner: Information Security Analyst (OTS-R09). Flags supplier bank changes not made in the system of record.

### PR-OTS-016 Explain

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Bank Change Watch (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Bank Change Watch (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud billing feed. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Bank Change Watch (AIU-OTS-04). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Bank Change Watch (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Bank Change Watch (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OTS-05 Document Trace Assistant (Draft)

Owner: Integration Support Analyst (OTS-R07). Traces a document across systems and explains where it stopped.

### PR-OTS-021 Explain

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Document Trace Assistant (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Document Trace Assistant (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the licence usage feed. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Document Trace Assistant (AIU-OTS-05). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Document Trace Assistant (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Document Trace Assistant (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OTS-06 API Consumer Tracker (Monitor)

Owner: API Product Manager (OTS-R06). Lists API consumers and their usage before a version change.

### PR-OTS-026 Explain

```
Role: you assist the API Product Manager at OmniTech. Use case: API Consumer Tracker (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the API Product Manager at OmniTech. Use case: API Consumer Tracker (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software order flow. Mark anything you are unsure of.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the API Product Manager at OmniTech. Use case: API Consumer Tracker (AIU-OTS-06). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the API Product Manager at OmniTech. Use case: API Consumer Tracker (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the API Product Manager at OmniTech. Use case: API Consumer Tracker (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

## AIU-OTS-07 Error Root Cause Suggester (Recommend)

Owner: AI Integration Error Owner (OTS-A01). Groups errors and suggests the likely cause with evidence.

### PR-OTS-031 Explain

```
Role: you assist the AI Integration Error Owner at OmniTech. Use case: Error Root Cause Suggester (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the AI Integration Error Owner at OmniTech. Use case: Error Root Cause Suggester (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud billing feed. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the AI Integration Error Owner at OmniTech. Use case: Error Root Cause Suggester (AIU-OTS-07). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the AI Integration Error Owner at OmniTech. Use case: Error Root Cause Suggester (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the AI Integration Error Owner at OmniTech. Use case: Error Root Cause Suggester (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

## AIU-OTS-08 Safe Reprocessing Checker (Recommend)

Owner: Integration Support Analyst (OTS-R07). Checks whether reprocessing a message would create a duplicate.

### PR-OTS-036 Explain

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Safe Reprocessing Checker (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Safe Reprocessing Checker (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the licence usage feed. Mark anything you are unsure of.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Safe Reprocessing Checker (AIU-OTS-08). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Safe Reprocessing Checker (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Integration Support Analyst at OmniTech. Use case: Safe Reprocessing Checker (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OTS-09 Test Case Generator (Draft)

Owner: Test Lead (OTS-R08). Drafts test cases for an interface from its design, including error cases.

### PR-OTS-041 Explain

```
Role: you assist the Test Lead at OmniTech. Use case: Test Case Generator (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Test Lead at OmniTech. Use case: Test Case Generator (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software order flow. Mark anything you are unsure of.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Test Lead at OmniTech. Use case: Test Case Generator (AIU-OTS-09). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Test Lead at OmniTech. Use case: Test Case Generator (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Test Lead at OmniTech. Use case: Test Case Generator (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

## AIU-OTS-10 Flow Documentation Drafter (Draft)

Owner: AI Flow Documentation Reviewer (OTS-A03). Drafts plain-words documentation for each flow from its design.

### PR-OTS-046 Explain

```
Role: you assist the AI Flow Documentation Reviewer at OmniTech. Use case: Flow Documentation Drafter (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the AI Flow Documentation Reviewer at OmniTech. Use case: Flow Documentation Drafter (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud billing feed. Mark anything you are unsure of.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the AI Flow Documentation Reviewer at OmniTech. Use case: Flow Documentation Drafter (AIU-OTS-10). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the AI Flow Documentation Reviewer at OmniTech. Use case: Flow Documentation Drafter (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the AI Flow Documentation Reviewer at OmniTech. Use case: Flow Documentation Drafter (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

## AIU-OTS-11 Credential Expiry Alerter (Monitor)

Owner: Information Security Analyst (OTS-R09). Alerts before certificates and credentials expire.

### PR-OTS-051 Explain

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Credential Expiry Alerter (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Credential Expiry Alerter (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the licence usage feed. Mark anything you are unsure of.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Credential Expiry Alerter (AIU-OTS-11). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Credential Expiry Alerter (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Credential Expiry Alerter (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OTS-12 Supplier Connection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether small suppliers' connections fail or wait longer for support.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Connection Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Connection Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Connection Fairness Auditor (AIU-OTS-12). Check the draft below against managed APIs only, least-privilege credentials and usage data reconciliation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Connection Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Connection Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
