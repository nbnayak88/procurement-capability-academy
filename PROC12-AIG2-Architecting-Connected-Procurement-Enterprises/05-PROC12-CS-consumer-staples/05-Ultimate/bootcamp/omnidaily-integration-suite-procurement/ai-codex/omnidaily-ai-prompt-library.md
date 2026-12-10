# OmniDaily AI prompt library (PROC12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Standard Content Finder (Recommend)

Owner: Integration Architect (ODG-R01). Suggests SAP standard integration content for an interface need.

### PR-ODG-001 Explain

```
Role: you assist the Integration Architect at OmniDaily. Use case: Standard Content Finder (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Integration Architect at OmniDaily. Use case: Standard Content Finder (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packer invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Integration Architect at OmniDaily. Use case: Standard Content Finder (AIU-ODG-01). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Integration Architect at OmniDaily. Use case: Standard Content Finder (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Integration Architect at OmniDaily. Use case: Standard Content Finder (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

## AIU-ODG-02 Mapping Suggestion Assistant (Recommend)

Owner: AI Mapping Assistant Steward (ODG-A02). Suggests field mappings between source and target with confidence.

### PR-ODG-006 Explain

```
Role: you assist the AI Mapping Assistant Steward at OmniDaily. Use case: Mapping Suggestion Assistant (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Mapping Assistant Steward at OmniDaily. Use case: Mapping Suggestion Assistant (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the batch traceability flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Mapping Assistant Steward at OmniDaily. Use case: Mapping Suggestion Assistant (AIU-ODG-02). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Mapping Assistant Steward at OmniDaily. Use case: Mapping Suggestion Assistant (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Mapping Assistant Steward at OmniDaily. Use case: Mapping Suggestion Assistant (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

## AIU-ODG-03 Master Data Reconciler (Monitor)

Owner: Supplier Master Data Steward (ODG-R04). Compares supplier records across systems and lists differences.

### PR-ODG-011 Explain

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Master Data Reconciler (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Master Data Reconciler (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Master Data Reconciler (AIU-ODG-03). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Master Data Reconciler (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Master Data Reconciler (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-ODG-04 Bank Change Watch (Monitor)

Owner: Information Security Analyst (ODG-R09). Flags supplier bank changes not made in the system of record.

### PR-ODG-016 Explain

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Bank Change Watch (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Bank Change Watch (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packer invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Bank Change Watch (AIU-ODG-04). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Bank Change Watch (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Bank Change Watch (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

## AIU-ODG-05 Document Trace Assistant (Draft)

Owner: Integration Support Analyst (ODG-R07). Traces a document across systems and explains where it stopped.

### PR-ODG-021 Explain

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Document Trace Assistant (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Document Trace Assistant (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the batch traceability flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Document Trace Assistant (AIU-ODG-05). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Document Trace Assistant (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Document Trace Assistant (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-ODG-06 API Consumer Tracker (Monitor)

Owner: API Product Manager (ODG-R06). Lists API consumers and their usage before a version change.

### PR-ODG-026 Explain

```
Role: you assist the API Product Manager at OmniDaily. Use case: API Consumer Tracker (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the API Product Manager at OmniDaily. Use case: API Consumer Tracker (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient order flow. Mark anything you are unsure of.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the API Product Manager at OmniDaily. Use case: API Consumer Tracker (AIU-ODG-06). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the API Product Manager at OmniDaily. Use case: API Consumer Tracker (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the API Product Manager at OmniDaily. Use case: API Consumer Tracker (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

## AIU-ODG-07 Error Root Cause Suggester (Recommend)

Owner: AI Integration Error Owner (ODG-A01). Groups errors and suggests the likely cause with evidence.

### PR-ODG-031 Explain

```
Role: you assist the AI Integration Error Owner at OmniDaily. Use case: Error Root Cause Suggester (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the AI Integration Error Owner at OmniDaily. Use case: Error Root Cause Suggester (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packer invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the AI Integration Error Owner at OmniDaily. Use case: Error Root Cause Suggester (AIU-ODG-07). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the AI Integration Error Owner at OmniDaily. Use case: Error Root Cause Suggester (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the AI Integration Error Owner at OmniDaily. Use case: Error Root Cause Suggester (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

## AIU-ODG-08 Safe Reprocessing Checker (Recommend)

Owner: Integration Support Analyst (ODG-R07). Checks whether reprocessing a message would create a duplicate.

### PR-ODG-036 Explain

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Safe Reprocessing Checker (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Safe Reprocessing Checker (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the batch traceability flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Safe Reprocessing Checker (AIU-ODG-08). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Safe Reprocessing Checker (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Integration Support Analyst at OmniDaily. Use case: Safe Reprocessing Checker (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-ODG-09 Test Case Generator (Draft)

Owner: Test Lead (ODG-R08). Drafts test cases for an interface from its design, including error cases.

### PR-ODG-041 Explain

```
Role: you assist the Test Lead at OmniDaily. Use case: Test Case Generator (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Test Lead at OmniDaily. Use case: Test Case Generator (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient order flow. Mark anything you are unsure of.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Test Lead at OmniDaily. Use case: Test Case Generator (AIU-ODG-09). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Test Lead at OmniDaily. Use case: Test Case Generator (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Test Lead at OmniDaily. Use case: Test Case Generator (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

## AIU-ODG-10 Flow Documentation Drafter (Draft)

Owner: AI Flow Documentation Reviewer (ODG-A03). Drafts plain-words documentation for each flow from its design.

### PR-ODG-046 Explain

```
Role: you assist the AI Flow Documentation Reviewer at OmniDaily. Use case: Flow Documentation Drafter (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the AI Flow Documentation Reviewer at OmniDaily. Use case: Flow Documentation Drafter (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packer invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the AI Flow Documentation Reviewer at OmniDaily. Use case: Flow Documentation Drafter (AIU-ODG-10). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the AI Flow Documentation Reviewer at OmniDaily. Use case: Flow Documentation Drafter (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the AI Flow Documentation Reviewer at OmniDaily. Use case: Flow Documentation Drafter (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

## AIU-ODG-11 Credential Expiry Alerter (Monitor)

Owner: Information Security Analyst (ODG-R09). Alerts before certificates and credentials expire.

### PR-ODG-051 Explain

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Credential Expiry Alerter (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Credential Expiry Alerter (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the batch traceability flow. Mark anything you are unsure of.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Credential Expiry Alerter (AIU-ODG-11). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Credential Expiry Alerter (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Credential Expiry Alerter (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

## AIU-ODG-12 Supplier Connection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether small suppliers' connections fail or wait longer for support.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Connection Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Connection Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Connection Fairness Auditor (AIU-ODG-12). Check the draft below against batch traceability across systems, food-safety data links and promotion volume testing. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Connection Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Connection Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
