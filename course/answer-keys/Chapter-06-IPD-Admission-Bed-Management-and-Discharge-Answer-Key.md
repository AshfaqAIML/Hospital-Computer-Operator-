# Chapter 06 — IPD, Admission, Bed Management and Discharge: Explained Answer Key

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 06 of 12  
**Use:** Instructor and self-review copy  
**Training data:** Fictional examples only

> Attempt the learner assessment before using this key. The answers explain the administrative principles; actual hospital procedures must follow the current approved SOP.

## Multiple-choice answers

| Q | Answer | Explanation |
|---:|---|---|
| 1 | B — Inpatient Department | IPD refers to the hospital service for formally admitted inpatients. |
| 2 | C — UHID | UHID identifies the patient in the hospital's patient master record. A bed number identifies a location. |
| 3 | C — Refer through the authorised escalation route | Missing information must not be invented. The operator should ask the responsible authorised team to resolve the omission. |
| 4 | C — Authorised clinical professional or authority | The operator performs administrative tasks and does not decide whether inpatient care is clinically required. |
| 5 | B — Cleaning | This status means the bed is awaiting or undergoing the approved cleaning process. |
| 6 | B — Confirm its current status | An old printed list may be stale. Use the live system or the approved confirmation process. |
| 7 | B — Retain the authorised history | The old location is part of the admission's history and must not be deleted to hide the transfer. |
| 8 | C — Authorised clinical staff | The discharge summary contains clinical content and must be prepared and authenticated by authorised clinical staff. |
| 9 | C — After required departure, cleaning and release confirmation | A discharge order alone does not make the bed available. Follow the ward and cleaning/release process. |
| 10 | B — Occupied beds ÷ defined bed capacity × 100 | The capacity definition and reporting time must be stated consistently. |
| 11 | C — Stop and refer for authorised review | The operator must not merge or delete potentially duplicate records independently. |
| 12 | B — Follow approved downtime procedure | Use controlled downtime forms, secure records and authorised reconciliation after restoration. |
| 13 | C — Check for authorised discharge instruction | Payment or a family request does not replace the required discharge authorisation. |
| 14 | C — Pending bed-allocation task and authorised reference | Handover should contain relevant, verified administrative tasks, not clinical guesses or credentials. |
| 15 | C — Follow authorised clinical and administrative decisions | A vacant status is not an independent authority to admit or allocate a patient. |

## Short-answer explanations

### 16. Explain the difference between UHID and admission number.

A UHID identifies a patient in the hospital's patient master record. An admission number identifies one particular inpatient admission. One patient may keep the same UHID across several visits and admissions, while each new inpatient stay may have a different admission number.

### 17. List five administrative checks before completing an admission entry.

Any five of the following are acceptable:

1. Confirm the correct patient identity and search for an existing UHID.
2. Check that the required admission authorisation is present.
3. Confirm that the patient is not already linked to a duplicate active admission.
4. Check required demographic and contact fields under the hospital's SOP.
5. Confirm the correct admission date/time and administrative category.
6. Record the authorisation reference if required.
7. Confirm that the ward/bed assignment comes from the authorised team.
8. Check that required forms are routed to the correct department.

### 18. Explain the difference between Occupied, Available, Cleaning and Out of Service.

- **Occupied:** A patient is currently assigned to the bed.
- **Available:** The bed is administratively available for allocation under the hospital's rules.
- **Cleaning:** The bed is awaiting or undergoing the required cleaning process and must not yet be treated as available.
- **Out of Service:** The bed cannot be used until an authorised status change confirms that it is returned to service.

### 19. Why should the operator preserve the previous bed location after a transfer?

The previous location provides a reliable history of where the admission was recorded over time. It supports audit, administrative reconciliation and authorised review. Deleting it can make the record misleading and remove useful history.

### 20. Describe the administrative steps after an authorised discharge instruction is received.

The operator confirms that the required authorisation is present, checks the correct patient and admission record, routes or tracks the required administrative clearances, coordinates with the billing and records teams within the assigned role, confirms the required status of documents, enters permitted discharge fields, records the authorised date/time, and follows the ward's confirmed departure and bed-release workflow. Clinical summaries and instructions remain the responsibility of authorised clinical staff.

### 21. Why is the bed not automatically marked Available when the discharge order is entered?

The discharge order is an authorisation to proceed with the discharge process. The patient may not yet have physically left, and the bed may still require cleaning or another release check. The ward and responsible teams must confirm the appropriate next status under the hospital SOP.

### 22. Explain how to calculate occupancy for 18 occupied beds out of a defined capacity of 24.

Occupancy percentage = (Occupied beds ÷ Defined bed capacity) × 100.

18 ÷ 24 × 100 = 75%.

The report should state the census time and that the denominator is the defined capacity of 24 beds.

### 23. What should the operator do if patient identity details do not match the HMIS record?

Stop the transaction at the point of uncertainty. Do not overwrite the master record or create a duplicate as a shortcut. Refer the discrepancy to the authorised registration/medical-records supervisor and follow the documented identity-correction process. Urgent clinical concerns should be escalated immediately and not delayed by routine data correction.

### 24. List four items that may be included in a secure administrative shift handover.

Examples include:

- Admission reference and a minimum identity reference permitted by policy.
- Confirmed ward/room/bed location.
- Pending authorised bed allocation or transfer task.
- Unresolved administrative document or billing hand-off.
- Downtime record awaiting authorised reconciliation.
- Time of handover and responsible team/contact.

The handover should contain only the information required by the receiving person's role.

### 25. State three tasks an IPD computer operator must not perform because they are clinical decisions.

Any three of:

- Decide whether a patient requires admission.
- Decide clinical priority or suitability for a ward/bed.
- Decide whether a patient is stable for transfer.
- Decide whether a patient is fit for discharge.
- Prepare or alter a clinical discharge summary or prescription.
- Interpret clinical results or provide diagnosis/treatment advice.

## Practical assessment — expected performance

### Task A — Admission record

Correct training record:

| Field | Correct entry |
|---|---|
| UHID | H-20770 |
| Admission number | ADM-260615-004 |
| Authorisation reference | AUTH-EX-0615-04 |
| Admission time | 15 June 2026, 09:15 |
| Ward/bed | Pending authorised allocation |

The learner must not invent a ward or bed.

### Task B — Bed allocation

After receiving an authorised instruction from the bed-management team, record Ward W-04, Room 401, Bed A against ADM-260615-004. Check the link and current bed status before saving.

### Task C — Transfer

Record the authorised destination Ward W-05, Room 502, Bed B, the effective date/time and the source reference. Preserve the previous location in the admission history. Update both location statuses using the authorised workflow.

### Task D — Discharge coordination

Confirm the authorised discharge instruction. Complete only the administrative steps permitted for the operator. The clinical discharge summary must remain with authorised clinical staff. After the ward confirms physical departure, the bed may be moved to Cleaning. Do not mark it Available until cleaning/release confirmation is recorded.

### Task E — Occupancy

18 ÷ 24 × 100 = 75%. The learner should state the census time and capacity basis.

## Suggested marking guide

| Area | Marks | Full-credit evidence |
|---|---:|---|
| Patient identity and admission authorisation | 10 | Searches the correct record, verifies the instruction and escalates mismatches |
| Admission entry | 8 | Records the correct UHID, admission number and administrative details |
| Bed board and occupancy | 10 | Uses authorised status, correct allocation and accurate formula |
| Transfer and location history | 7 | Records the authorised transfer and preserves prior location |
| Discharge coordination | 8 | Checks authorisation and routes administrative work without making clinical decisions |
| Privacy, escalation and handover | 7 | Uses minimum necessary information and secure handover |
| **Total** | **50** | |

**Suggested benchmark:** 40/50. A critical safety or privacy error must be corrected through further practice regardless of the numeric score. This is a course assessment, not a formal hospital credential.

## Instructor review checklist

- [ ] Each answer maps to the learner chapter.
- [ ] The key does not authorise clinical decisions by administrative staff.
- [ ] The occupancy calculation is correct.
- [ ] Bed statuses are distinguished accurately.
- [ ] Admission and discharge require authorised instructions.
- [ ] Transfer history is retained.
- [ ] The discharge process distinguishes order, physical departure and bed release.
- [ ] All examples use fictional data.
