# Chapter 06 — IPD, Admission, Bed Management and Discharge

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 06 of 12  
**Estimated duration:** 12 hours  
**Level:** Beginner to entry-level hospital administrative work  
**Primary work areas:** IPD admission desk, ward reception, bed-management office, discharge desk and hospital records office  
**Prerequisites:** Chapters 01–05; basic computer, Word, Excel, OPD registration and patient-identity skills  
**Training data:** Fictional examples only  
**Separate answer key:** [Open the explained answer key](../answer-keys/Chapter-06-IPD-Admission-Bed-Management-and-Discharge-Answer-Key.md)

---

## Chapter introduction

The **Inpatient Department (IPD)** is the part of a hospital that provides care to patients who are formally admitted and occupy an inpatient bed or an approved inpatient care space. The IPD administrative workflow connects the admission decision made by an authorised clinician, the hospital's registration and billing processes, the ward and bed-management team, and the final discharge process.

An IPD computer operator may enter an authorised admission, confirm identity, create or update an admission record, record the assigned ward and bed, maintain administrative status fields, prepare authorised documents, coordinate approved transfers and support the discharge desk. The operator must keep records accurate and communicate clearly. The operator does not decide whether a person needs admission, which ward is clinically suitable, whether a patient is stable, when a patient should be transferred, or whether the patient is ready for discharge.

This chapter follows the inpatient administrative journey from an authorised admission request to the administrative closure of a discharge. It uses vendor-neutral examples. Actual HMIS screens, forms, bed categories, deposit rules, approval levels and discharge procedures vary between hospitals.

> **Important professional boundary:** Only an authorised clinician or designated clinical authority makes clinical admission, transfer, treatment and discharge decisions. The operator records and coordinates approved instructions. Never delay an urgent clinical response to complete routine paperwork.

## Why this chapter matters for employment

A hospital may need an IPD computer operator to:

- Confirm the correct patient record before creating an admission encounter.
- Enter admission details only after receiving the required authorised instruction.
- Distinguish the patient's UHID from an admission number, bed number and billing reference.
- Check the administrative availability status of a bed without deciding clinical suitability.
- Record ward, room and bed allocation exactly as authorised.
- Update approved admission, transfer, discharge and bed-status fields.
- Coordinate communication between the admission counter, ward, billing desk and medical-records office.
- Prepare accurate census and occupancy reports from authorised system data.
- Protect patient information on screens, printouts, telephone calls and handovers.
- Recognise missing approvals, identity mismatches, system errors and urgent concerns and escalate them.

## How to use this chapter

Study the six lessons in order. Complete the practical exercises using the fictional examples. Templates and workflows are educational examples, not official hospital forms. The hospital's current approved standard operating procedures (SOPs), system permissions, tariff rules and escalation instructions always take priority.

## Learning objectives

By the end of this chapter, the learner should be able to:

1. Explain the difference between OPD and IPD and describe the administrative inpatient journey.
2. Distinguish UHID, admission number, encounter number, ward, room, bed and billing reference.
3. Describe the documents and approvals commonly checked during an admission without making clinical decisions.
4. Enter an authorised admission accurately and verify the administrative record.
5. Explain bed status terms such as occupied, vacant, reserved, blocked, cleaning and out of service.
6. Maintain a bed board and calculate basic occupancy using a defined reporting denominator.
7. Record an authorised ward or bed transfer while preserving the previous location and timestamps.
8. Coordinate the administrative stages of discharge without declaring a patient clinically fit for discharge.
9. Recognise pending clinical, pharmacy, billing, documentation and transport hand-offs and route them to the responsible teams.
10. Prepare a fictional IPD census and shift handover report.
11. Protect patient information and maintain an audit-friendly record.
12. Escalate discrepancies, urgent concerns and system downtime through the approved route.

## Important terms

| Term | Simple meaning |
|---|---|
| IPD | Inpatient Department; the hospital service for formally admitted patients. |
| Inpatient | A person formally admitted for inpatient care. |
| Admission order / authorisation | The documented instruction from an authorised clinician or authority that permits the admission workflow to proceed. |
| UHID | Unique Hospital Identification Number issued by a hospital for its patient record. |
| Admission number | A reference for one inpatient admission. A patient may have more than one admission over time. |
| Encounter | A recorded episode of care. The exact naming and structure depend on the HMIS. |
| Ward | A hospital area where inpatient care is organised. |
| Room | A room within a ward or unit. |
| Bed number | The identifier for a physical or configured inpatient bed. It is not a patient identifier. |
| Bed board | A system or controlled register showing bed locations and administrative status. |
| Bed occupancy | The number or proportion of defined beds occupied at a stated time or over a stated period. |
| Census | A count of inpatients at a defined reporting time, often with admissions, discharges and transfers summarised separately. |
| Transfer | An authorised movement from one ward, unit or bed to another. |
| Discharge order | The clinical or authorised instruction that permits the discharge process to proceed. |
| Discharge summary | A clinical document prepared and authenticated by authorised clinical staff. |
| No bed / bed unavailable | A bed cannot currently be assigned under the facility's administrative status rules. |
| Blocked bed | A bed intentionally made unavailable, for example for maintenance or an operational restriction. |
| Terminal cleaning | A cleaning process completed after a patient leaves, according to infection-prevention procedures. |
| Handover | Transfer of relevant work information and responsibility to the next authorised staff member. |
| Audit trail | A system record of who made a change, what was changed and when. |
| Downtime procedure | An approved process used when the computer system is unavailable. |

## The inpatient journey at a glance

![Administrative stages of an inpatient journey, from authorised admission to discharge record closure.](../../assets/images/ipd-inpatient-journey.svg)

The diagram is an administrative overview. Clinical assessment, treatment, monitoring and decisions remain under authorised clinical staff.

---

# Lesson 1 — Understanding IPD and the Inpatient Journey

**Suggested time:** 1 hour 45 minutes

## What is IPD?

An inpatient is formally admitted to a hospital for care that requires an inpatient stay or an approved inpatient bed arrangement. The admission creates an inpatient administrative episode that is linked to the patient's hospital identity record.

An OPD visit and an IPD admission are not the same record. A person may attend OPD several times under one UHID and later be admitted under a separate admission number. The hospital's HMIS may link these records, but the operator must use the correct workflow and must not convert an OPD visit into an admission without the required authorisation.

## OPD compared with IPD

| Feature | OPD | IPD |
|---|---|---|
| Main purpose | Outpatient consultation or service | Formally admitted inpatient care |
| Stay | Usually no inpatient bed stay at that stage | Inpatient bed or approved inpatient care arrangement |
| Main reference | OPD visit / encounter ID | Admission number / inpatient encounter |
| Location | OPD clinic or service area | Ward, unit or approved inpatient location |
| Administrative work | Registration, appointment, token, visit record | Admission entry, bed allocation, ward record, transfer and discharge coordination |
| Clinical decision | Made by authorised clinical staff | Made by authorised clinical staff |

## Main stages of an inpatient administrative journey

1. **Admission request:** The request reaches the admission desk through the approved clinical or authorised route.
2. **Identity verification:** The operator searches for the existing patient record and follows the identity-matching SOP.
3. **Authorisation check:** Required admission instruction and approvals are checked for completeness and validity.
4. **Admission registration:** The operator creates the admission encounter and admission reference in the HMIS.
5. **Bed allocation:** The authorised bed-management process assigns an available, appropriate bed. The operator records the approved assignment.
6. **Ward handover:** The ward receives the required administrative information through the approved channel.
7. **Inpatient stay:** Approved administrative updates, transfers and census information are maintained.
8. **Discharge authorisation:** The responsible clinician or authorised authority issues the discharge instruction.
9. **Discharge coordination:** The relevant teams complete their respective clinical and administrative responsibilities.
10. **Record closure:** The operator completes permitted system fields, checks the final administrative status and files records according to policy.

![The administrative admission-to-bed allocation workflow.](../../assets/images/ipd-admission-workflow.svg)

## What the operator does — and does not do

| Operator may do when authorised | Operator must not do |
|---|---|
| Verify identity details against the approved process | Decide that a patient needs admission |
| Enter a valid admission instruction | Create an admission based on a verbal guess or personal judgement |
| Check the bed board's administrative status | Decide clinical suitability or priority of a bed |
| Record the approved ward and bed | Move a patient or change a bed assignment without authority |
| Route missing documents to the responsible team | Invent, sign or approve clinical orders |
| Record a transfer after receiving the authorised instruction | Decide that a patient is stable for transfer |
| Process administrative discharge fields after authorisation | Declare a patient fit for discharge |
| Prepare census totals from authorised data | Alter figures to make the ward appear compliant |

## Key identifiers and location fields

Never confuse these fields:

- **UHID:** identifies the patient in the hospital's patient master record.
- **Admission number:** identifies one inpatient admission.
- **Encounter number:** identifies a care episode in systems that use this term.
- **Ward / unit:** identifies the inpatient service area.
- **Room:** identifies the room within that area.
- **Bed number:** identifies the bed location.
- **Billing reference:** identifies a financial account or transaction according to the hospital's system.

A bed number is not a patient ID. A patient may change beds while the admission number remains the same. A patient may have a new admission number on a later hospital stay while keeping the same UHID.

## Worked example

A fictional patient already has UHID `H-20481`. An authorised admission instruction is received for a new inpatient stay. The hospital system creates admission number `ADM-260614-017`. The approved bed-management team allocates Ward `W-03`, Room `312`, Bed `B`.

The operator records:

| Field | Example |
|---|---|
| UHID | H-20481 |
| Admission number | ADM-260614-017 |
| Admission date/time | 14 June 2026, 10:25 |
| Ward | W-03 |
| Room | 312 |
| Bed | B |
| Admission status | Admitted — according to the configured workflow |
| Authorisation reference | AUTH-EX-0614-09 |

The example values are fictional. The operator should verify the actual authorised instruction and the correct patient record before saving.

## Common mistakes

- Creating a new patient master record when the patient already has a UHID.
- Reusing an old admission number for a new stay.
- Treating a bed number as a patient identifier.
- Selecting a bed based only on a vacant status without the approved allocation decision.
- Marking an admission complete before the required authorisation is checked.
- Sharing the ward or admission details with an unauthorised caller.

## Practice exercise

For each item, identify whether it is a patient identity, an admission/visit reference or a location:

1. UHID H-20481
2. Admission number ADM-260614-017
3. Ward W-03
4. Bed B
5. OPD Visit V-260610-088

**Expected classification:** UHID = patient identity; admission number and OPD visit = encounter references; ward and bed = locations.

---

# Lesson 2 — Admission Procedures and Inpatient Registration

**Suggested time:** 2 hours

## Before entering an admission

Use the hospital's approved checklist. The precise documents vary by facility, patient category and applicable rules. A typical administrative checklist may include:

- Correct patient identity and existing UHID search.
- Admission instruction or order from an authorised clinician or authority.
- Required demographic and contact details.
- Responsible attendant or contact details, when required by policy.
- Payer, scheme or billing category information, where applicable.
- Required consent or acknowledgement documents handled by the authorised staff.
- Approved ward or service request.
- Required administrative approvals or deposit/financial workflow, if applicable.
- A clear escalation route for missing, conflicting or incomplete information.

The operator must not create a clinical order, interpret a clinical instruction or pressure a patient to provide information that is not required by the approved process.

## Step-by-step administrative admission workflow

1. Receive the admission request through the approved channel.
2. Confirm that the request contains the required authorisation and patient details.
3. Search the existing patient master record using the required identifiers.
4. Compare the identifiers carefully. If the match is uncertain, stop and refer it to the authorised records team or supervisor.
5. Confirm whether the patient is already admitted. Do not create a duplicate active admission.
6. Open the admission-registration workflow permitted for your role.
7. Enter the authorised admission date/time, service, referring source and other required administrative fields.
8. Record the admission authorisation reference where the system requires it.
9. Save and check the admission number generated by the system.
10. Record the approved ward/bed assignment only after the authorised allocation is confirmed.
11. Verify the summary and print only the documents required by policy.
12. Route the patient and administrative record to the correct ward using the approved handover method.

![Identity verification and admission record creation with an authorisation checkpoint.](../../assets/images/ipd-identity-admission-check.svg)

## Illustrative admission register

This training template is not an official hospital form.

| Admission No. | UHID | Date/time | Ward | Bed | Admission status | Authorisation ref. |
|---|---|---|---|---|---|---|
| ADM-260614-017 | H-20481 | 14 Jun, 10:25 | W-03 | B | Admitted | AUTH-EX-0614-09 |
| ADM-260614-018 | H-20516 | 14 Jun, 11:10 | W-02 | A | Awaiting authorised bed confirmation | AUTH-EX-0614-11 |
| ADM-260614-019 | H-20527 | 14 Jun, 11:40 | — | — | Admission record pending review | AUTH-EX-0614-14 |

Do not use blank values as an excuse to guess. A missing bed assignment must remain pending until the approved team confirms it.

## Handling special administrative situations

### Patient has no known UHID

Follow the hospital's new-patient identity process. Check the minimum required identifiers, avoid duplicate creation and obtain help if the person cannot provide the usual information. Do not invent a name, age or identifier.

### Patient details do not match

Stop the transaction at the point of uncertainty. Do not overwrite the master record. Refer the discrepancy to the authorised registration or medical-records supervisor and follow the documented correction process.

### Admission authorisation is incomplete

Do not create an admission by assuming that a verbal statement is sufficient. Contact the designated authorised person or supervisor. Emergency situations must be escalated immediately through the hospital's emergency process; the operator must not delay clinical care while seeking routine paperwork.

### System is unavailable

Use only the approved downtime forms and numbering procedure. Keep paper records secure, record the time and staff details required by the SOP, and reconcile the temporary record into the HMIS only through the authorised process after restoration. Never create an unofficial parallel register on a personal device.

## Admission accuracy check

Before completing the task, confirm:

- Correct UHID and patient record.
- Correct admission reference.
- Required authorisation recorded.
- Correct date/time and administrative category.
- No duplicate active admission.
- Ward and bed copied from an authorised allocation.
- Required forms routed to the correct team.
- No unnecessary patient information exposed.

## Guided practical exercise

Using the fictional admission details below, complete the register row:

- Existing UHID: H-20601
- Admission reference generated by the training system: ADM-260614-021
- Authorisation reference: AUTH-EX-0614-18
- Admission date/time: 14 June 2026, 13:05
- Ward assignment: not yet confirmed

Correct response: create/record the authorised admission fields and leave the ward and bed pending. Do not allocate a bed yourself.

---

# Lesson 3 — Bed Management, Ward Allocation and Occupancy Records

**Suggested time:** 2 hours 15 minutes

## What is bed management?

Bed management is the coordinated administrative process for maintaining the current status and location of inpatient beds and recording authorised allocations. It helps the hospital understand which beds are occupied, vacant, reserved, blocked, awaiting cleaning or unavailable.

The computer operator may update a bed board based on approved instructions and verified events. The operator does not decide which patient clinically requires isolation, intensive care, a specialty ward or a particular level of monitoring. Those decisions belong to authorised clinical and bed-management personnel.

## Common bed statuses

| Status | Meaning | Administrative action |
|---|---|---|
| Occupied | A patient is currently assigned to the bed | Keep linked to the correct active admission |
| Vacant / Available | The bed is administratively available for allocation | Follow the authorised allocation process |
| Reserved | Held for a planned or approved allocation | Do not allocate to another patient without authority |
| Cleaning | Bed is awaiting or undergoing cleaning | Do not mark available until authorised clearance |
| Blocked | Temporarily unavailable for an operational reason | Record reason and authorised review route |
| Out of service | Not available for use | Keep unavailable until authorised status change |
| Pending confirmation | Status is not yet verified | Contact the responsible ward/bed team; do not guess |

![Bed board example with administrative statuses and the authorised allocation gate.](../../assets/images/ipd-bed-board-status.svg)

## Bed allocation workflow

1. Receive the allocation instruction from the authorised bed-management route.
2. Check the patient's admission reference and the destination requested by the authorised team.
3. Review the current bed-board status.
4. If the status is unclear, stale or contradictory, contact the responsible ward/bed-management staff.
5. Record the approved ward, room and bed against the correct admission.
6. Check that the old bed status and new bed status are updated through the authorised workflow.
7. Confirm the allocation to the responsible ward through the approved channel.
8. Retain the audit trail and required timestamps.

A bed showing “vacant” on an old printout is not proof that it is currently available. Use the live system or the authorised confirmation process.

## Bed board example

| Ward | Room | Bed | Status | Admission link | Last update |
|---|---|---|---|---|---|
| W-03 | 312 | A | Occupied | ADM-260614-017 | 10:31 |
| W-03 | 312 | B | Cleaning | — | 11:20 |
| W-03 | 313 | A | Available | — | 11:35 |
| W-02 | 205 | A | Reserved | — | 11:10 |
| W-02 | 205 | B | Out of service | — | 09:00 |

The admission link should contain only the reference needed for authorised operational use. Avoid displaying unnecessary personal details on a public-facing board.

## Understanding occupancy

A simple point-in-time occupancy percentage may be calculated as:

**Occupancy percentage = (Occupied beds ÷ Available-for-use bed capacity) × 100**

The denominator must be defined by the hospital's reporting policy. Some reports use staffed beds, sanctioned beds or another approved capacity definition. Do not mix definitions across reporting periods.

### Worked example

A ward has 30 beds in its approved reporting capacity. At the census time:

- Occupied: 24
- Vacant and available: 3
- Cleaning: 2
- Out of service: 1

If the reporting policy defines the denominator as all 30 beds in the approved capacity, the occupancy is:

(24 ÷ 30) × 100 = **80%**

If the policy excludes out-of-service beds from the denominator, the calculation may differ. The operator must use the hospital's defined formula and label the report clearly.

## Ward transfer and bed change

A transfer must be based on an authorised instruction. The administrative record should preserve:

- Patient UHID and current admission number.
- Previous ward, room and bed.
- New ward, room and bed.
- Effective transfer date/time.
- Authorised source or instruction reference.
- Staff member entering the change, according to system audit requirements.
- Confirmation that the previous bed status is updated through the approved workflow.

![A transfer keeps the admission reference while recording old and new bed locations.](../../assets/images/ipd-bed-transfer.svg)

Do not delete the previous location history to make the current bed look correct. A clear history supports continuity and audit review.

## Common bed-management errors

- Allocating a bed that is reserved, blocked or awaiting cleaning.
- Marking a bed vacant before the ward confirms that the patient has left and the approved status process is complete.
- Updating the bed board without linking the correct admission.
- Changing a patient's ward based on an unverified telephone request.
- Counting cleaning or out-of-service beds inconsistently in occupancy reports.
- Displaying patient names or clinical details on an open public board.

## Guided practical exercise

At the 18:00 census, a ward's defined capacity is 20 beds. The system shows 15 occupied, 2 available, 1 cleaning and 2 out of service. Calculate the occupancy using all 20 beds as the denominator.

15 ÷ 20 × 100 = **75%**.

Add a note that the denominator is the ward's defined capacity of 20 beds.

---

# Lesson 4 — Patient Transfer, Ward Coordination and Administrative Handover

**Suggested time:** 1 hour 30 minutes

## What is an inpatient transfer?

A transfer is an authorised change in the patient's location, such as a move between wards, units or beds. A transfer may involve clinical planning, transport and handover by authorised staff. The computer operator's responsibility is the administrative record and communication that falls within the operator's assigned role.

## Transfer workflow

1. Receive the transfer instruction from the authorised clinical or bed-management source.
2. Verify the patient and active admission number.
3. Confirm the destination as stated in the authorised instruction.
4. Check that the receiving location has been confirmed by the responsible team.
5. Record the transfer reference and effective time.
6. Update the current location using the approved HMIS transfer function.
7. Confirm the prior location history remains visible in the system.
8. Notify the relevant administrative or ward desk through the approved channel.
9. Escalate any mismatch between the instruction, patient record and bed board.

## Administrative handover

A useful handover is factual, brief, secure and relevant to the receiving staff member's role. It may include:

- Admission number and the minimum identity reference required by policy.
- Current ward/room/bed.
- Confirmed transfer or discharge status.
- Pending administrative documents.
- Pending billing or records-office task, where relevant to the receiving role.
- System issue or downtime reconciliation item.
- Name/role of the responsible contact or team, where permitted.
- Time of handover and unresolved item.

Do not include diagnosis, treatment details or sensitive clinical information unless the receiving person is authorised and the information is required for the assigned task. Clinical handover must be performed by authorised clinical staff.

## Shift handover example

| Item | Status | Action for next shift |
|---|---|---|
| Admission ADM-260614-017 | Active, W-03/312/A | No pending administrative action |
| Admission ADM-260614-018 | Ward allocation pending | Follow up with authorised bed-management desk |
| Transfer ADM-260614-019 | Destination confirmation pending | Do not update location until confirmation |
| Downtime record DT-0614-03 | Reconciliation pending | Refer to supervisor and approved reconciliation list |

## Communication principles

- Use the approved internal telephone, messaging or HMIS channel.
- State the minimum information needed to identify the task.
- Repeat back critical identifiers when policy requires.
- Do not send patient details to personal email, social-media accounts or unapproved messaging groups.
- Do not leave printed lists unattended.
- Record the handover or unresolved task in the approved log.

---

# Lesson 5 — Discharge Procedures, Documentation and Billing Coordination

**Suggested time:** 2 hours

## What does discharge mean?

Discharge is the formal end of an inpatient admission according to the hospital's approved process. The clinical decision to discharge a patient is made by the responsible authorised clinician or authority. The computer operator must not decide that a patient is ready to leave because a bed is needed, a bill is paid or a family member requests it.

The administrative discharge process begins only after the required discharge authorisation is received through the approved route.

## Typical discharge coordination stages

1. **Authorised discharge instruction:** Confirm that the required discharge order or authorisation has been issued.
2. **Clinical documentation:** The responsible clinical team prepares and authenticates the discharge summary and required instructions.
3. **Departmental clearances:** Relevant teams complete their assigned tasks under the hospital's SOP. This may include pharmacy, diagnostics, nursing, records or other departments.
4. **Billing coordination:** The billing team prepares and verifies the account, payments, adjustments and any applicable scheme or payer documentation.
5. **Patient/attendant communication:** Authorised staff explain the required administrative steps and provide approved documents.
6. **Final administrative checks:** The operator verifies that required system fields and acknowledgements are complete for the operator's role.
7. **Discharge status entry:** Record the authorised discharge date/time and status in the correct admission record.
8. **Bed status update:** The bed is changed to the next status only according to the ward's confirmed departure and cleaning/clearance workflow.
9. **Record filing:** Store and route documents according to retention, privacy and access rules.

![Discharge coordination across clinical, billing, records and ward teams.](../../assets/images/ipd-discharge-coordination.svg)

## Discharge checklist — administrative view

This is a training checklist, not a substitute for the hospital's official discharge form.

| Check | Responsible area | Operator's administrative role |
|---|---|---|
| Discharge order authorised | Responsible clinician / authorised team | Confirm required authorisation is present |
| Discharge summary completed | Clinical team | Check the required document status; do not write clinical content |
| Prescriptions and clinical advice | Authorised clinical staff | Route documents as instructed; do not interpret or alter them |
| Departmental clearance | Relevant departments | Track the status only if assigned |
| Final bill | Billing/accounts | Route account query to authorised billing staff |
| Payment / scheme paperwork | Billing/accounts / payer desk | Record permitted status and reference |
| Patient documents | Records / ward / authorised staff | Hand over only through approved process |
| Admission closure | Authorised system role | Complete permitted administrative fields |
| Bed status | Ward / housekeeping / bed management | Update only after confirmed departure and status instruction |

## Billing coordination: what an operator must understand

The billing team may need to reconcile room charges, services, consumables, deposits, adjustments, insurance or scheme documentation and payments. The operator should not calculate or change charges unless that task is explicitly assigned, trained and authorised.

When a patient or attendant disputes a bill:

- Listen respectfully.
- Do not promise a discount, refund or waiver.
- Do not change a charge to resolve an argument.
- Refer the query to the authorised billing supervisor.
- Record only the required query reference and status.
- Protect the patient's financial and personal information.

## Discharge status and bed status are different

A patient can have a discharge order while the administrative discharge record or physical departure is still pending. A bed should not automatically become available just because the discharge order has been entered. The ward's confirmation and the hospital's cleaning and bed-release workflow determine the next bed status.

## Discharge example

A fictional patient is linked to UHID H-20481 and admission ADM-260614-017. The responsible clinician issues an authorised discharge order. The ward confirms that the patient has left at 16:40. The billing team confirms its assigned clearance, and the operator records the permitted discharge status using the authorised workflow.

The bed is not marked immediately available unless the ward/housekeeping status process confirms cleaning and release. It may first show **Cleaning** and later **Available**.

## Common discharge mistakes

- Entering a discharge without the required authorisation.
- Changing a clinical discharge summary or prescription.
- Marking the patient discharged only because the bill is paid.
- Promising a refund or changing charges without authority.
- Marking a bed available before the ward confirms departure and cleaning clearance.
- Closing the wrong admission record when a patient has multiple historical admissions.
- Leaving an unresolved handover or pending record without notifying the responsible team.

---

# Lesson 6 — IPD Registers, Daily Reports and Practical Competency

**Suggested time:** 2 hours 30 minutes

## Common IPD administrative registers

Hospitals may maintain digital or paper registers for:

- Admission and discharge activity.
- Current ward census.
- Bed status and allocation.
- Ward and bed transfers.
- Pending administrative documentation.
- Downtime and later reconciliation.
- Shift handover and unresolved tasks.

The exact fields and retention periods must follow the hospital's approved process. Avoid creating unofficial duplicate patient lists.

## Daily IPD census

A census is a count of inpatients at a defined time. A daily report may also show admissions, discharges and transfers during a period. These are different measures and should not be added together as if they were the same thing.

### Fictional census example

**Reporting time:** 20:00  
**Ward capacity definition:** 30 beds

| Measure | Count |
|---|---:|
| Inpatients present at census time | 23 |
| Admissions during the reporting day | 5 |
| Discharges during the reporting day | 4 |
| Transfers into the ward | 2 |
| Transfers out of the ward | 1 |
| Beds available | 3 |
| Beds cleaning | 2 |
| Beds out of service | 2 |

The figures are fictional. A census is a snapshot; daily admissions and discharges are period activity. The report should define its time window and bed-capacity basis.

## Basic report checks

Before sharing a report:

1. Confirm the report date and census time.
2. Confirm the ward/unit filter.
3. Check that the report uses the approved bed-capacity definition.
4. Check that admissions and discharges are counted in the correct reporting period.
5. Check that transfers are not double-counted as new admissions or discharges unless the report definition explicitly says so.
6. Compare totals with the authorised source register or HMIS report.
7. Remove unnecessary patient-level details.
8. Send only to authorised recipients.
9. Record the report version or generation time where required.

## Daily opening checklist

- Sign in with the assigned account.
- Check that the correct department and date are selected.
- Confirm the current bed-board source and update time.
- Check the approved handover log for unresolved tasks.
- Confirm printer/scanner availability where needed.
- Keep blank forms and controlled stationery in the approved location.
- Do not use another staff member's account.

## Daily closing checklist

- Complete assigned entries and verify saved statuses.
- Route unresolved items to the next shift.
- Secure printed lists and forms.
- Log out or lock the workstation.
- Return controlled documents to the approved storage.
- Do not leave patient details visible on the screen.
- Report system or access problems through the approved route.

## Practical laboratory

Use fictional records only.

### Task A — Admission record

Create a sample admission row with:

- UHID: H-20770
- Admission number: ADM-260615-004
- Authorisation reference: AUTH-EX-0615-04
- Admission time: 15 June 2026, 09:15
- Ward/bed: pending allocation

Save the record and confirm that the ward and bed remain blank/pending until the authorised allocation arrives.

### Task B — Bed board update

The bed-management team authorises Ward W-04, Room 401, Bed A for admission ADM-260615-004. Update the training bed board and verify that the bed is linked to the correct admission.

### Task C — Transfer

The authorised team later approves a move to Ward W-05, Room 502, Bed B. Record the effective time, source reference and new location. Preserve the previous location in the history.

### Task D — Discharge coordination

An authorised discharge order is received. The ward confirms physical departure, and the bed status is changed to Cleaning. Do not mark the bed Available until the authorised cleaning/release status is confirmed.

### Task E — Daily census

Using a ward capacity of 24 beds and 18 occupied beds, calculate the occupancy percentage using the defined capacity as the denominator:

18 ÷ 24 × 100 = **75%**.

Add the reporting time and capacity definition to the report.

---

## Chapter-end knowledge assessment

Attempt the questions before opening the separate answer key.

### Multiple-choice questions

**1. What does IPD stand for?**

A. Internal Patient Database  
B. Inpatient Department  
C. International Patient Desk  
D. Immediate Procedure Division

**2. Which identifier normally identifies the patient in the hospital's patient master record?**

A. Bed number  
B. Room number  
C. UHID  
D. Queue token

**3. What should an operator do when an admission instruction is incomplete?**

A. Guess the missing information  
B. Create the admission anyway  
C. Refer it through the authorised escalation route  
D. Use another patient's previous admission

**4. Who decides whether a patient requires admission?**

A. Computer operator  
B. Billing clerk  
C. Authorised clinical professional or authority  
D. Security guard

**5. Which status means a bed is awaiting cleaning?**

A. Occupied  
B. Cleaning  
C. Available  
D. Reserved

**6. A bed appears vacant on an old printed list. What should the operator do?**

A. Allocate it immediately  
B. Confirm its current status through the approved source  
C. Delete the previous patient record  
D. Mark it out of service

**7. What should happen to the previous bed location when a patient is transferred?**

A. It should be deleted  
B. It should be retained in the authorised history  
C. It should replace the UHID  
D. It should be sent to an unauthorised group

**8. Who prepares and authenticates the clinical discharge summary?**

A. Computer operator  
B. Billing clerk  
C. Authorised clinical staff  
D. Reception security

**9. When can a bed be marked available after discharge?**

A. As soon as the bill is paid  
B. As soon as a discharge order is entered  
C. After the required departure, cleaning and release confirmation under the hospital SOP  
D. When another patient asks for it

**10. Which is the correct simple occupancy formula?**

A. Available beds ÷ occupied beds × 100  
B. Occupied beds ÷ defined bed capacity × 100  
C. Admissions + discharges  
D. Total staff ÷ occupied beds

**11. What should the operator do if two records may belong to the same patient?**

A. Merge them without review  
B. Delete one record  
C. Stop and refer the possible duplicate for authorised review  
D. Create a third record

**12. What is the correct approach during HMIS downtime?**

A. Use a personal spreadsheet with patient details  
B. Follow the approved downtime procedure and secure the records  
C. Share passwords with a colleague  
D. Stop all emergency escalation

**13. A family member asks the operator to discharge a patient because the bill is paid. What should the operator do?**

A. Discharge the patient immediately  
B. Ask the family to sign the clinical order  
C. Check for the authorised discharge instruction and follow the approved process  
D. Delete the admission

**14. Which item is appropriate for an administrative shift handover?**

A. An unverified diagnosis  
B. A colleague's password  
C. A pending bed-allocation task and its authorised reference  
D. A personal opinion about the patient's condition

**15. Which statement about admission and bed allocation is correct?**

A. A vacant bed automatically means the patient can be admitted there  
B. The operator independently chooses the ward  
C. Admission and bed allocation follow authorised clinical and administrative decisions  
D. Bed numbers are permanent patient identifiers

### Short-answer questions

16. Explain the difference between UHID and admission number.

17. List five administrative checks before completing an admission entry.

18. Explain the difference between Occupied, Available, Cleaning and Out of Service bed statuses.

19. Why should the operator preserve the previous bed location after a transfer?

20. Describe the administrative steps after an authorised discharge instruction is received.

21. Why is the bed not automatically marked Available when the discharge order is entered?

22. Explain how to calculate occupancy for 18 occupied beds out of a defined capacity of 24.

23. What should the operator do if the patient identity details on the admission instruction do not match the HMIS record?

24. List four items that may be included in a secure administrative shift handover.

25. State three tasks that an IPD computer operator must not perform because they are clinical decisions.

### Practical assessment

**Scenario:** You are working at a fictional hospital admission desk. An authorised admission request arrives for UHID H-20770. The system generates admission number ADM-260615-004. The bed-management team has not yet confirmed the destination.

Demonstrate the following:

- Search and verify the existing patient record.
- Check the required authorisation.
- Create the admission record.
- Keep the bed allocation pending.
- Record the later authorised ward/bed allocation.
- Complete a sample transfer while preserving the old location.
- Process a sample discharge only after the authorised discharge instruction.
- Keep the bed in Cleaning status until release is confirmed.
- Prepare a concise, privacy-conscious shift handover.

**Suggested assessment:** 50 marks. A learner should correct any critical safety or privacy error before being assessed as competent.

---

## Chapter summary

- IPD is the hospital service for formally admitted inpatients.
- OPD visits and IPD admissions are different administrative encounters.
- UHID identifies the patient; an admission number identifies one inpatient admission.
- Ward, room and bed are location fields, not patient identifiers.
- An admission must follow the authorised clinical and administrative process.
- Search for the existing patient record before creating another identity record.
- Never invent missing details or resolve uncertain matches by guessing.
- Bed statuses must reflect current, verified information.
- A vacant bed is not automatically suitable or authorised for a particular patient.
- Record approved ward and bed allocations accurately.
- Preserve the old location history when recording a transfer.
- A discharge order is a clinical/authorised instruction; the operator does not decide discharge readiness.
- Clinical summaries and prescriptions must be prepared and authenticated by authorised clinical staff.
- Billing queries must be referred to authorised billing personnel.
- A bed becomes available only after the required departure, cleaning and release process.
- Census and occupancy reports must define their time and capacity basis.
- Use secure handovers, minimum necessary information and approved downtime procedures.

## Chapter competency checklist

- [ ] I can explain IPD and how it differs from OPD.
- [ ] I can distinguish UHID, admission number and bed number.
- [ ] I can check an admission instruction for required administrative completeness.
- [ ] I can search an existing record before creating a new one.
- [ ] I can identify a possible duplicate and refer it for review.
- [ ] I can enter an authorised admission.
- [ ] I can explain the main bed statuses.
- [ ] I can record an authorised bed allocation.
- [ ] I can calculate occupancy using a defined denominator.
- [ ] I can record an authorised transfer and preserve the previous location.
- [ ] I can coordinate administrative discharge steps without making clinical decisions.
- [ ] I can keep a bed in Cleaning status until release is confirmed.
- [ ] I can prepare a privacy-conscious IPD handover.
- [ ] I can follow the approved downtime process.
- [ ] I can protect patient information and use only my assigned account.

## Instructor's practical assessment rubric

| Skill area | Marks | Evidence |
|---|---:|---|
| Patient identity and admission authorisation | 10 | Correct identity search and authorisation check |
| Admission entry | 8 | Correct admission reference and administrative fields |
| Bed board and occupancy | 10 | Correct status, allocation and calculation |
| Transfer and location history | 7 | Authorised transfer and preserved history |
| Discharge coordination | 8 | Correct authorisation and administrative hand-off |
| Privacy, escalation and handover | 7 | Secure handling and correct escalation |
| **Total** | **50** | |

**Suggested course benchmark:** 40/50, with mandatory correction of any critical safety or privacy error. This is an educational benchmark, not a government examination or hospital certification.

## Instructor's quality-control checklist

- [ ] All patient and staff examples are fictional.
- [ ] UHID, admission number, encounter and bed/location references are distinguished.
- [ ] Admission is shown as requiring authorised instruction.
- [ ] No lesson assigns clinical admission, transfer or discharge decisions to the operator.
- [ ] Bed statuses and occupancy formula are clearly defined.
- [ ] The reporting denominator is stated in the occupancy example.
- [ ] Transfer examples preserve previous location history.
- [ ] Discharge examples distinguish clinical authorisation from administrative closure.
- [ ] Bed availability follows the hospital's cleaning/release confirmation.
- [ ] Billing and clinical-document tasks are assigned to authorised teams.
- [ ] Emergency escalation is not delayed for routine paperwork.
- [ ] All embedded diagrams resolve to local SVG assets.
- [ ] The assessment and separate answer key match exactly.
- [ ] PDF pagination, tables, images and text have been inspected before claiming visual verification.

## Reference and further reading

The chapter provides vendor-neutral administrative training. It does not replace a hospital's SOP, clinical instructions, legal obligations or system-specific training. Before using any process at work, follow the current policies of the employing hospital.

1. **Directorate General of Health Services, Ministry of Health and Family Welfare, Government of India. _Hospital Manual_, April 2025.** Use the relevant inpatient, admission, ward, records and discharge sections as general hospital-administration context. [Official hospital manual PDF](https://vmmc-sjh.mohfw.gov.in/sites/default/files/Hospital%20Manual%2C%20April%202025%2C%20DGHS%2C%20MoHFW%20-%2001.04.2025.pdf).
2. **National Accreditation Board for Hospitals & Healthcare Providers (NABH).** Consult the current applicable hospital accreditation standards and facility policies for patient care, information management, patient rights, safe handover and records. [NABH official website](https://nabh.co/).
3. **Ministry of Health and Family Welfare, Government of India.** Consult current national and state guidance and the hospital's approved policies for patient records, confidentiality, inpatient documentation and discharge.
4. **Hospital's own SOPs and HMIS user manuals.** These are the controlling operational sources for bed status, admission authorisation, transfer, discharge, billing and downtime procedures.

**End of Chapter 06 — IPD, Admission, Bed Management and Discharge.**
