# OmniHealth AI prompt library (PROC12)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Standard Content Finder (Recommend)

Owner: Integration Architect (OHS-R01). Suggests SAP standard integration content for an interface need.

### PR-OHS-001 Explain

```
Role: you assist the Integration Architect at OmniHealth. Use case: Standard Content Finder (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Integration Architect at OmniHealth. Use case: Standard Content Finder (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the implant invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Integration Architect at OmniHealth. Use case: Standard Content Finder (AIU-OHS-01). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Integration Architect at OmniHealth. Use case: Standard Content Finder (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Integration Architect at OmniHealth. Use case: Standard Content Finder (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy content. The architect decides.

Human check: Integration Architect reviews the output before any use.

## AIU-OHS-02 Mapping Suggestion Assistant (Recommend)

Owner: AI Mapping Assistant Steward (OHS-A02). Suggests field mappings between source and target with confidence.

### PR-OHS-006 Explain

```
Role: you assist the AI Mapping Assistant Steward at OmniHealth. Use case: Mapping Suggestion Assistant (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Mapping Assistant Steward at OmniHealth. Use case: Mapping Suggestion Assistant (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the lot tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Mapping Assistant Steward at OmniHealth. Use case: Mapping Suggestion Assistant (AIU-OHS-02). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Mapping Assistant Steward at OmniHealth. Use case: Mapping Suggestion Assistant (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Mapping Assistant Steward at OmniHealth. Use case: Mapping Suggestion Assistant (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: deploy a mapping. The developer reviews and tests.

Human check: AI Mapping Assistant Steward reviews the output before any use.

## AIU-OHS-03 Master Data Reconciler (Monitor)

Owner: Supplier Master Data Steward (OHS-R04). Compares supplier records across systems and lists differences.

### PR-OHS-011 Explain

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Master Data Reconciler (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Master Data Reconciler (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Master Data Reconciler (AIU-OHS-03). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Master Data Reconciler (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Master Data Reconciler (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a record. The steward decides.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OHS-04 Bank Change Watch (Monitor)

Owner: Information Security Analyst (OHS-R09). Flags supplier bank changes not made in the system of record.

### PR-OHS-016 Explain

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Bank Change Watch (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Bank Change Watch (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the implant invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Bank Change Watch (AIU-OHS-04). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Bank Change Watch (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Bank Change Watch (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Security and payables decide.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OHS-05 Document Trace Assistant (Draft)

Owner: Integration Support Analyst (OHS-R07). Traces a document across systems and explains where it stopped.

### PR-OHS-021 Explain

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Document Trace Assistant (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Document Trace Assistant (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the lot tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Document Trace Assistant (AIU-OHS-05). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Document Trace Assistant (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Document Trace Assistant (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess a message. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OHS-06 API Consumer Tracker (Monitor)

Owner: API Product Manager (OHS-R06). Lists API consumers and their usage before a version change.

### PR-OHS-026 Explain

```
Role: you assist the API Product Manager at OmniHealth. Use case: API Consumer Tracker (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the API Product Manager at OmniHealth. Use case: API Consumer Tracker (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the API Product Manager at OmniHealth. Use case: API Consumer Tracker (AIU-OHS-06). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the API Product Manager at OmniHealth. Use case: API Consumer Tracker (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the API Product Manager at OmniHealth. Use case: API Consumer Tracker (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retire an api. The product manager decides.

Human check: API Product Manager reviews the output before any use.

## AIU-OHS-07 Error Root Cause Suggester (Recommend)

Owner: AI Integration Error Owner (OHS-A01). Groups errors and suggests the likely cause with evidence.

### PR-OHS-031 Explain

```
Role: you assist the AI Integration Error Owner at OmniHealth. Use case: Error Root Cause Suggester (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the AI Integration Error Owner at OmniHealth. Use case: Error Root Cause Suggester (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the implant invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the AI Integration Error Owner at OmniHealth. Use case: Error Root Cause Suggester (AIU-OHS-07). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the AI Integration Error Owner at OmniHealth. Use case: Error Root Cause Suggester (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the AI Integration Error Owner at OmniHealth. Use case: Error Root Cause Suggester (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a flow. The developer decides.

Human check: AI Integration Error Owner reviews the output before any use.

## AIU-OHS-08 Safe Reprocessing Checker (Recommend)

Owner: Integration Support Analyst (OHS-R07). Checks whether reprocessing a message would create a duplicate.

### PR-OHS-036 Explain

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Safe Reprocessing Checker (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Safe Reprocessing Checker (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the lot tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Safe Reprocessing Checker (AIU-OHS-08). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Safe Reprocessing Checker (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Integration Support Analyst at OmniHealth. Use case: Safe Reprocessing Checker (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reprocess. Support decides.

Human check: Integration Support Analyst reviews the output before any use.

## AIU-OHS-09 Test Case Generator (Draft)

Owner: Test Lead (OHS-R08). Drafts test cases for an interface from its design, including error cases.

### PR-OHS-041 Explain

```
Role: you assist the Test Lead at OmniHealth. Use case: Test Case Generator (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Test Lead at OmniHealth. Use case: Test Case Generator (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Test Lead at OmniHealth. Use case: Test Case Generator (AIU-OHS-09). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Test Lead at OmniHealth. Use case: Test Case Generator (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Test Lead at OmniHealth. Use case: Test Case Generator (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: sign off tests. The test lead approves.

Human check: Test Lead reviews the output before any use.

## AIU-OHS-10 Flow Documentation Drafter (Draft)

Owner: AI Flow Documentation Reviewer (OHS-A03). Drafts plain-words documentation for each flow from its design.

### PR-OHS-046 Explain

```
Role: you assist the AI Flow Documentation Reviewer at OmniHealth. Use case: Flow Documentation Drafter (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the AI Flow Documentation Reviewer at OmniHealth. Use case: Flow Documentation Drafter (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the implant invoice flow. Mark anything you are unsure of.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the AI Flow Documentation Reviewer at OmniHealth. Use case: Flow Documentation Drafter (AIU-OHS-10). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the AI Flow Documentation Reviewer at OmniHealth. Use case: Flow Documentation Drafter (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the AI Flow Documentation Reviewer at OmniHealth. Use case: Flow Documentation Drafter (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish without review. The architect checks first.

Human check: AI Flow Documentation Reviewer reviews the output before any use.

## AIU-OHS-11 Credential Expiry Alerter (Monitor)

Owner: Information Security Analyst (OHS-R09). Alerts before certificates and credentials expire.

### PR-OHS-051 Explain

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Credential Expiry Alerter (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Credential Expiry Alerter (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the lot tracking flow. Mark anything you are unsure of.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Credential Expiry Alerter (AIU-OHS-11). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Credential Expiry Alerter (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Information Security Analyst at OmniHealth. Use case: Credential Expiry Alerter (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rotate credentials. Security rotates.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OHS-12 Supplier Connection Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether small suppliers' connections fail or wait longer for support.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Connection Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Connection Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Connection Fairness Auditor (AIU-OHS-12). Check the draft below against lot and expiry data in every flow, patient data kept out of procurement flows and group catalogue updates. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Connection Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Connection Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
