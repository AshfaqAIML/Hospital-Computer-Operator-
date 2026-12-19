# Chapter 07 — Hospital Management Information Systems (HMIS): Explained Answer Key

**Programme:** Hospital Computer Operator | **Chapter duration:** 14 hours  
**Use:** Instructor and learner revision | **Data:** Fictional examples only

This key follows the learner chapter. Accept equivalent wording when the meaning is correct. Local HMIS names and workflows vary; actual hospital SOPs and role permissions take priority.

## Multiple-choice answers

| Q | Answer | Explanation |
|---:|---|---|
| 1 | B — UHID | UHID identifies the patient master record. A bed, invoice or receipt has a different purpose. |
| 2 | A — Encounter number | An encounter identifies a particular visit or episode of service. |
| 3 | C — Escalate through the approved process | Operators must not independently merge or delete patient records. |
| 4 | B — Only access needed for duties | Least privilege reduces unnecessary access and risk. |
| 5 | C — Sharing an OTP | Passwords and MFA codes must never be shared. |
| 6 | B — Accountability and traceability | Audit records help establish who performed an action and when. |
| 7 | A — Money received | A receipt records payment received; an invoice records charges billed. |
| 8 | C — Follow permitted status/routing steps | Operators do not interpret, validate or change clinical results. |
| 9 | C — Follow reconciliation procedure | Do not repeat a payment or force a status. Preserve references and escalate. |
| 10 | B — Follow approved downtime process | Temporary records and later reconciliation must follow hospital policy. |
| 11 | A — Accuracy | Accuracy is a core data-quality dimension. |
| 12 | A — Date range and filters | Report scope and definitions must be checked before interpretation. |
| 13 | B — Lock or sign out according to policy | This protects the authenticated session and patient information. |
| 14 | B — Authorised laboratory professional | Clinical validation belongs to appropriately authorised professionals. |
| 15 | A — A functional part of the HMIS | Registration, billing and laboratory are examples of modules. |

## Short-answer questions — model answers

### 1. Define HMIS.
A Hospital Management Information System is a coordinated information environment of software, databases, devices, procedures and people that supports hospital administration and operational information management.

### 2. Name six common modules and one function of each.
Examples: patient registration maintains identity and demographic records; OPD supports outpatient encounters and appointments; IPD supports admission and inpatient administrative records; billing records authorised charges and payments; laboratory supports diagnostic request and status workflows; radiology supports imaging requests and scheduling. Pharmacy, inventory, medical records, HR and reporting are also valid examples.

### 3. Difference between patient master and encounter.
The patient master is the central identity record. An encounter represents a particular visit or episode of service linked to that patient.

### 4. Why is UHID not the same as an admission number?
A UHID identifies the patient record across the hospital. An admission number identifies one inpatient admission. A patient may have multiple admissions while retaining the same UHID.

### 5. Five safe steps before saving a patient-related transaction.
Any five: verify the correct patient and encounter; check module and transaction type; complete required fields; verify dates and codes; confirm authorised source or instruction; check for duplicates; review entries; save and confirm status.

### 6. What does least-privilege access mean?
A user receives only the system access required to perform assigned duties, rather than broad or administrator-level access.

### 7. Three data-quality problems.
Examples: incorrect date of birth (accuracy); missing mandatory field (completeness); inconsistent spelling (consistency); delayed update (timeliness); invalid format (validity); duplicate patient record (uniqueness).

### 8. Why should an operator not independently merge duplicate patient records?
Merging can affect identity, encounter history, billing and clinical record links. It requires an authorised process and trained personnel to prevent information loss or misattribution.

### 9. What is an audit trail?
A system record of activity or changes, which may include user, time, affected record, action and previous/new values. It supports traceability and accountability.

### 10. Two checks before exporting a report.
Check the date range and filters; also verify status definitions, freshness, department scope and whether the user is authorised to export it.

### 11. Payment status and payment confirmation disagree.
Do not repeat payment or force the invoice status. Verify the transaction reference using approved sources, preserve evidence and follow the reconciliation procedure with the authorised cashier or finance supervisor.

### 12. Administrative role in a laboratory workflow.
The operator may perform permitted administrative routing, request tracking or status checks. The operator does not interpret, validate, alter or release clinical results unless separately authorised under a specific professional role.

### 13. Four confidential-information safeguards.
Examples: access only records needed for assigned work; use approved communication channels; protect screens and printouts; collect printouts promptly; do not photograph records; do not send data to personal accounts; securely dispose of confidential waste.

### 14. What happens to downtime records after HMIS returns?
Follow the approved reconciliation and data-entry procedure, check for duplicate transactions, verify completion and report unresolved mismatches. Secure temporary records according to policy.

### 15. Why must an operator not interpret or validate clinical results?
Interpretation and validation are clinical responsibilities requiring appropriate professional authority. The operator's administrative role is limited to permitted routing and status tasks.

## Practical assessment — marking guide

Suggested total: 20 marks. The instructor may adapt the score to local training requirements.

| Task | Marks | Evidence |
|---|---:|---|
| Correct patient master selected | 4 | UHID and required identity fields match |
| Correct encounter opened | 3 | Encounter reference, date and department match |
| Workflow traced correctly | 4 | Billing and diagnostic hand-offs assigned to responsible departments |
| Payment discrepancy handled safely | 3 | No duplicate payment or forced status; reconciliation escalated |
| Privacy-safe handover | 3 | Minimum necessary administrative details and approved channel |
| Secure sign-out | 3 | Record closed and session secured |

**Critical safety failure:** Sharing credentials, disclosing information without authority, changing clinical information, forcing a financial status or bypassing a required approval should trigger remediation regardless of the numerical score.

## Instructor review notes

- Use a sandbox or mock HMIS, not live patient records.
- Keep all examples fictional.
- Explain that actual module names, permissions and statuses vary.
- Confirm that learners understand patient, encounter and transaction identifiers.
- Assess safe escalation as well as technical navigation.
- Do not ask learners to perform clinical interpretation or clinical approvals.

**End of answer key.**
