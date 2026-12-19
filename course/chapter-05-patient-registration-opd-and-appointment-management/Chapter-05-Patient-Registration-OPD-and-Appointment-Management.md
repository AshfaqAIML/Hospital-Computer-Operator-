# Chapter 05 — Patient Registration, OPD and Appointment Management

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 05 of 12  
**Estimated duration:** 14 hours  
**Level:** Beginner to entry-level hospital administrative work  
**Primary work areas:** Reception, registration counter, OPD desk, appointment desk and patient help desk  
**Prerequisites:** Chapters 01–04, basic computer and typing skills, and introductory Word and Excel skills  
**Training data:** Fictional examples only  
**Separate answer key:** [Open the explained answer key](../answer-keys/Chapter-05-Patient-Registration-OPD-and-Appointment-Management-Answer-Key.md)  

---

## Chapter introduction

A patient may first meet a hospital through a reception counter, telephone, online appointment page, registration kiosk or outpatient department (OPD) desk. The first administrative interaction affects how easily the patient finds the correct service, how accurately the hospital identifies the record, and how smoothly the visit moves between departments.

**Patient registration** is the administrative process of recording or confirming a patient's identity and creating a visit record according to the hospital's approved procedure. **OPD registration** records an outpatient visit for a person who comes for consultation, assessment, investigation or another service without being admitted as an inpatient at that stage. **Appointment management** records a planned visit or service time, checks the authorised schedule and keeps the booking status up to date.

These tasks may look routine, but mistakes can cause duplicate records, incorrect patient slips, missed appointments, queue confusion, privacy incidents and delays. Accuracy matters more than typing speed alone.

This chapter follows the patient journey from the first enquiry through identity checking, registration, appointment handling, queue coordination and the administrative close of an OPD desk task. It uses vendor-neutral HMIS examples. Actual screens, labels, workflows and permissions differ between hospitals.

> **Important:** The computer operator supports administrative registration and routing. The operator does not diagnose, triage, select treatment, interpret symptoms, decide clinical priority, issue prescriptions or alter a clinician's record. Clinical assessment and decisions belong to authorised healthcare professionals.

## Why this chapter matters for employment

Hospitals need staff who can:

- Welcome patients and identify the service they are asking for without giving medical advice.
- Search for an existing hospital record before creating another one.
- Enter demographic and contact details accurately and respectfully.
- Use the hospital-issued patient identifier consistently.
- Register a new OPD visit or revisit using the authorised workflow.
- Book, confirm, reschedule and cancel appointments without inventing availability.
- Issue or confirm OPD slips, visit references and queue tokens.
- Give clear directions and coordinate administrative hand-offs.
- Recognise when the request is outside the registration desk's authority and escalate it.
- Protect the patient's information during conversations, screen use, printing and messaging.

These are transferable skills for public and private hospitals, clinics, nursing homes, medical colleges, specialty centres and diagnostic facilities. The exact forms and software vary, but the principles of identity checking, careful data entry, queue communication and confidentiality remain important.

## How to use this chapter

Read the lessons in order. Complete the practice after each lesson. The Excel practice workbook supplied with the chapter uses synthetic patient and appointment records; it is a training file, not a hospital information system. Do not enter real patient details into this workbook or upload it to a real hospital system.

The forms in this chapter are illustrative training templates. They are not prescribed national forms and must not replace the hospital's current approved forms, standard operating procedures (SOPs), fee schedules, appointment rules or emergency process.

## Prerequisite knowledge

Before beginning, the learner should be able to:

1. Use a Windows computer and sign in with an assigned account.
2. Create and save files in an approved folder.
3. Enter and edit text accurately in Word.
4. Enter, sort, filter and check basic data in Excel.
5. Use a mouse, keyboard, printer and scanner under supervision.
6. Explain the difference between an outpatient visit and an inpatient admission.
7. Explain why administrative and clinical responsibilities must remain separate.

## Learning objectives

By the end of this chapter, the learner should be able to:

- Describe the main stages of an outpatient visit and the registration desk's role in each stage.
- Distinguish a hospital UHID, visit ID, appointment ID, token number and ABHA identifier.
- Search for an existing patient record using multiple identity details before requesting a new UHID.
- Identify possible duplicate records and refer uncertain matches without merging or overwriting records independently.
- Complete a fictional OPD registration using the required fields in a sample workflow.
- Explain the difference between a new patient, a returning patient, an appointment and a walk-in visit.
- Create, confirm, reschedule and cancel a training appointment using an authorised slot list.
- Maintain a clear appointment register and a basic OPD activity log.
- Explain the safe process for token issue, queue updates and interdepartmental administrative referrals.
- Explain how ABHA and a hospital-issued UHID differ, and why ABHA information must not be forced into the workflow.
- Protect patient information at the counter and while using telephone, paper, screen and digital communication.
- Escalate urgent symptoms, incomplete clinical instructions, duplicate-record uncertainty and system failures to the correct authorised person.

## Important terms

| Term | Simple meaning |
|---|---|
| OPD | Outpatient Department; patients receive services without an inpatient stay at that stage. |
| Outpatient | A person attending a hospital or clinic for a service without being admitted as an inpatient at that time. |
| UHID | Unique Hospital Identification Number; the identifier issued by a hospital to identify a patient in that provider's records. |
| Patient master record | The main identity and demographic record maintained by the hospital for a patient. |
| Visit ID / Encounter ID | A reference for one particular visit or encounter. A patient may have several visits under one UHID. |
| Appointment ID | A reference for a scheduled booking. It is not the same as a patient identity. |
| Token number | A queue reference for a particular service or session. It is not a permanent patient identifier. |
| ABHA | Ayushman Bharat Health Account; a digital health identity used in the Ayushman Bharat Digital Mission ecosystem. |
| ABHA Address | A digital address associated with an ABHA account and used in supported digital health workflows. |
| HMIS | Hospital Management Information System; software used to support hospital operations and records. |
| Walk-in | A patient who arrives without a previously booked appointment, according to the hospital's walk-in process. |
| Revisit / Follow-up | A later visit by a patient who already has a hospital record. The clinical team determines whether the visit is a follow-up. |
| Referral | A direction from an authorised healthcare professional or service to another department or facility. |
| Queue | An ordered list of people waiting for a service. A queue token does not determine clinical urgency. |
| No-show | An appointment status used when a patient does not attend within the organisation's defined rules. |
| Audit trail | A record of who changed a record, what changed and when, where the system supports it. |
| SOP | Standard Operating Procedure; the approved step-by-step process used by an organisation. |
| Data minimisation | Collecting and using only the information needed for the stated, authorised purpose. |

## The OPD patient journey at a glance

![The OPD journey from enquiry to visit close, showing the separation between administrative registration and clinical assessment.](../../assets/images/patient-journey-registration-opd.svg)

A typical outpatient journey may include these stages:

1. The patient or representative asks for information or arrives at the facility.
2. The patient requests an appointment or follows the walk-in process.
3. The registration desk searches for and verifies the patient record.
4. The hospital records the current visit and issues the appropriate OPD slip or visit reference.
5. The patient receives a token or other queue instruction if the facility uses one.
6. The patient waits in the area assigned by the hospital.
7. An authorised clinician or clinical team performs assessment and makes clinical decisions.
8. The patient is directed to another service only according to an authorised instruction or the hospital's approved process.
9. The desk or relevant department updates the administrative status and protects the record.

Different facilities combine or reorder some administrative steps. For example, a patient may register online before arriving, use a QR-based process at a participating hospital, or complete identity checking at a separate counter. The operator follows the actual approved workflow instead of assuming that every hospital uses the same sequence.

---

# Lesson 05.01 — Understanding OPD Services and the Registration Desk

**Suggested time:** 90 minutes  
**Lesson outcome:** Explain the OPD service flow and identify the registration desk's responsibilities and limits.

## What is an outpatient department?

An **Outpatient Department (OPD)** is the part of a hospital that provides services to people who attend for consultation, assessment, investigation, treatment or follow-up without being admitted as inpatients at that stage. A person may visit an OPD for general medicine, paediatrics, orthopaedics, eye care, skin care, ENT, gynaecology or another specialty, depending on the services available at that facility.

An outpatient visit does not automatically mean that a person is well enough to wait in a routine queue. A person may arrive at an OPD and report an urgent problem. The operator must not assess the severity or decide the order of clinical care. The operator must know the hospital's emergency escalation route and alert the designated clinical or emergency staff promptly when a person reports an immediate danger or appears to need urgent help.

## OPD compared with IPD

| Point | OPD | IPD |
|---|---|---|
| Meaning | Outpatient service | Inpatient service |
| Typical visit | Consultation or service without admission at that stage | Patient is formally admitted and occupies an inpatient bed or care area |
| Common administrative records | OPD registration, visit reference, appointment, token | Admission record, bed allocation, inpatient file, transfer and discharge records |
| Main operator task in this chapter | Registration and appointment support | Covered in Chapter 06 |
| Clinical authority | Assessment and treatment by authorised clinical staff | Admission, treatment and discharge decisions by authorised clinical staff |

The operator must not decide that a patient needs admission or discharge. Those decisions are outside this role.

## What happens at a registration desk?

The registration desk is an administrative entry point. Depending on the organisation, it may:

- Answer general questions about clinic days, hours, locations and registration requirements.
- Search for a patient master record.
- Confirm identity details using the hospital's approved process.
- Create a new hospital record only when the approved search and registration process shows one is needed.
- Record a visit against the correct hospital identifier.
- Confirm an appointment or register a walk-in visit.
- Issue a printout, OPD card or token generated by the system.
- Explain where the patient should wait or where the service counter is located.
- Refer questions about clinical decisions, priority, treatment or results to an authorised professional.

The exact list depends on the post, software permissions and local SOP. A computer operator should never use a higher-level account or another employee's login to complete a task.

## Administrative work and clinical work are different

| Administrative computer operator | Doctor, nurse or other authorised clinical professional |
|---|---|
| Enters verified demographic details | Takes clinical history and performs clinical assessment |
| Searches for a hospital record | Determines diagnosis or clinical impression |
| Records an appointment from the approved schedule | Decides clinical review interval or treatment plan |
| Prints the OPD slip or directs the patient to the named room | Prescribes medicines or orders clinical investigations |
| Records an authorised referral instruction | Decides whether a referral is clinically required and its urgency |
| Escalates urgent requests using the emergency process | Performs triage and clinical prioritisation under the hospital's protocol |
| Reports a record mismatch | Decides how a clinical record should be corrected |

![Administrative registration supports the patient journey while clinical staff retain responsibility for assessment and care.](../../assets/images/administrative-vs-clinical.svg)

## Public and private hospital workflow differences

There is no single registration screen or appointment policy used by every hospital. A public hospital may use a central registration counter, a daily OPD card, an online registration service, a token display or a department-specific arrangement. A private hospital may use a central reception, a call centre, an appointment desk, an insurance or billing counter and a hospital-branded patient portal. A smaller clinic may use a paper register or a simple software application.

The operator should learn:

1. Which counter handles first-time registration.
2. Which counter handles revisits or online registration printouts.
3. What identity details must be checked.
4. How a new UHID is issued.
5. Which services require an appointment.
6. How walk-ins are handled.
7. How emergency concerns are escalated.
8. Who approves changes to the schedule and patient record.
9. Which payment, insurance or scheme questions must be sent to the billing or eligibility team.
10. How the hospital handles a temporary HMIS or network outage.

Do not promise that a specific service is available until its current timetable and service status have been checked.

## Front-desk greeting and enquiry handling

A professional greeting should be calm, respectful and short. For example:

> “Good morning. Welcome to the hospital. How may I help you with registration or an appointment?”

The operator should listen first, avoid interrupting and use language the visitor understands. Where a patient needs language support, a hospital-approved interpreter or support person may be needed. Do not ask a relative to interpret sensitive information when the patient has requested another safe arrangement and the hospital has an approved alternative.

When the patient asks, “Which doctor should I see?”, the operator may explain the available departments and refer the person to the hospital's approved help desk or clinical triage route. The operator must not diagnose the patient from the symptoms and select a specialty as a clinical decision.

## Priority access and queue rules

The DGHS Hospital Manual (April 2025) describes OPD arrangements that include prominent service information, online/digital registration, UHID use and priority registration for certain groups such as persons with disabilities, senior citizens, pregnant women and specified beneficiary or interdepartmental-referral categories. The exact categories and process must be interpreted under the applicable hospital's current SOP and eligibility rules. The operator records or routes a request under that policy; the operator must not invent eligibility or override the queue based on personal judgement.

## Worked example — an OPD enquiry

A fictional visitor, Sana Qureshi, arrives at a training hospital and asks where to register for a general medicine appointment.

A suitable administrative response is:

1. Greet the visitor.
2. Confirm that the visitor is asking for an OPD appointment, not an emergency service.
3. Check the current approved OPD timetable or official display.
4. Explain the registration counter and any published appointment or walk-in procedure.
5. Avoid advising the visitor about what condition they have or which medicine to take.
6. If the visitor describes an immediate emergency or asks for urgent medical help, stop routine enquiry handling and alert the designated clinical/emergency team.

The operator's task is to help the visitor reach the appropriate authorised service, not to provide medical advice.

## Common mistakes

- Assuming every patient needs an appointment.
- Assuming every patient is a walk-in.
- Sending a visitor to a specialty based on the operator's personal interpretation of symptoms.
- Telling a patient to wait in a routine queue when they are asking for urgent help.
- Promising that a doctor is available without checking the approved schedule.
- Announcing sensitive information across a crowded waiting area.
- Treating a registration token as proof of a patient's identity.

## Professional tips

- Keep the current OPD timetable and counter map available through an approved source.
- Use short, neutral questions.
- Confirm the requested service before opening a record.
- Keep a clear route for patients who need help with mobility or language.
- Do not discuss one patient's visit in front of another patient.
- Learn the emergency escalation contact and backup route on the first day of work.

## Hands-on activity 05.01 — Map an OPD desk

Using a blank sheet or Word document, draw a simple visitor route from the main entrance to the registration counter, waiting area and OPD room. Add the locations of the help desk, accessible route and emergency contact point. Use only fictional locations and the training facility's supplied map if one is available.

**Deliverable:** One-page OPD navigation map and a list of five questions a new operator should ask the supervisor before working independently.

### Knowledge check

1. What does OPD stand for?
2. What is the difference between OPD and IPD?
3. Name two duties of a registration operator.
4. Who performs clinical assessment?
5. What should the operator do when a person asks for immediate emergency help?

---

# Lesson 05.02 — Patient Identity, UHID and Existing-Record Search

**Suggested time:** 120 minutes  
**Lesson outcome:** Search and verify an existing hospital record safely before requesting a new UHID.

## Why correct identification matters

A hospital may see the same person many times. A patient may visit different OPDs, return for follow-up, attend a diagnostic service or later be admitted. The hospital needs a reliable way to connect the correct administrative and clinical records to the correct person.

A spelling difference, a changed telephone number, a similar name or an incorrectly selected search result can create confusion. If a new record is created when an existing one already belongs to that patient, the hospital may end up with two records for one person. This is called a **duplicate patient record**.

A duplicate is not simply a formatting issue. It can separate information that should remain connected, cause staff to select the wrong record or create uncertainty about which history belongs to which person. The operator should follow the hospital's duplicate-search and escalation procedure carefully.

## Understand the different identifiers

![The UHID, visit ID, appointment ID, token and ABHA identifiers have different purposes.](../../assets/images/registration-identifiers-explained.svg)

| Identifier | What it identifies | Does it change? |
|---|---|---|
| UHID | The patient in the hospital's provider records | Normally remains the same across visits in that hospital's system |
| Visit ID | One encounter or visit | Normally a new reference for each visit |
| Appointment ID | One scheduled booking | May be cancelled, rescheduled or replaced under the system's rules |
| Token number | A place in a queue or session | Usually changes by service/session |
| ABHA number / address | A participant's digital health identity/address in the ABDM ecosystem | Exists separately from the hospital's own UHID |

**Do not use these identifiers interchangeably.** A token number is not a patient ID. An appointment ID does not prove that a person has attended. A UHID is not a diagnosis. An ABHA number does not automatically replace the hospital's own patient identifier.

## What is a UHID?

A **Unique Hospital Identification Number (UHID)** is issued by a hospital or healthcare provider to identify a patient in that provider's records. The DGHS Hospital Manual (April 2025) states that an OPD patient should be given a UHID through the HMIS, that the identifier should be used across hospital services and that OPD registration records should preferably be maintained electronically. It also describes using the same UHID on revisits.

The exact UHID format differs between institutions. It may contain numbers, letters or both. The operator must not invent the format or create an ID outside the authorised system.

## What details may be used to check identity?

The hospital's current registration policy determines the required identity details. The DGHS Hospital Manual describes using at least three identifiers from details such as the patient's name, age, gender, ABHA number, address and telephone number during registration. Other institutions may define additional or different matching rules.

For training, the following details can help distinguish similar records:

- Full name as stated by the patient or authorised representative.
- Date of birth or age, according to the system and the hospital's approved process.
- Sex/gender field as required by the hospital's registration template.
- Address or locality where required by the approved form.
- Contact number or other approved contact detail.
- Existing UHID or registration card, if presented.
- ABHA information only when the patient voluntarily shares it and the institution's approved digital workflow supports it.

Collect only the fields required for the service and the hospital's policy. A training example does not create a universal list of mandatory patient data.

## Before creating a new record: search first

![The identity-matching flow searches existing records and routes uncertain matches for review instead of merging them.](../../assets/images/identity-matching-uhid-workflow.svg)

Use the following general sequence. The exact search screen and permitted search fields depend on the HMIS.

1. Ask whether the patient has visited the hospital before.
2. Ask whether the patient has a hospital card, UHID or previous OPD slip.
3. Open the approved patient-search function using your own authorised account.
4. Search with the UHID if the patient provides it.
5. If the UHID is not available, use the approved combination of identifiers. Do not rely on a name-only match when the system provides safer alternatives.
6. Compare the returned record details with the patient or authorised representative using the institution's identity-check process.
7. If the match is confirmed, select the existing record and continue to the new visit-registration step.
8. If there is no matching record after the required checks, follow the new-registration workflow.
9. If two or more records appear similar or important details do not match, pause and refer the case to the authorised supervisor or medical-records team.
10. Do not merge, delete, overwrite or reassign records unless the system role and written SOP explicitly authorise you to do so.

## What to do when a possible duplicate appears

Suppose two training records appear:

| Search result | Name | Age | Locality | Existing UHID |
|---|---|---:|---|---|
| Record A | Sana Qureshi | 34 | Noorabad | HSP-TR-02041 |
| Record B | Sana Qureshi | 34 | Noorabad | HSP-TR-02410 |

The information looks similar, but the operator cannot conclude that the records belong to the same person. There may be two people with the same name and age, or one record may have been duplicated. The correct action is to stop the new-registration task and request a supervisor/records-team review using the hospital's process.

**Never select a record only because the name looks familiar.**

## New patient versus returning patient

A **new patient** is a person who does not have a confirmed patient master record in the hospital's system after the approved search. A **returning patient** has an existing record and is now attending for another visit. A returning patient may need a new Visit ID even though the UHID remains the same.

Do not mark a person as new simply because they have lost a card or forgotten their UHID. Search using the approved process first.

## Handling spelling, age and contact corrections

A patient may report that their name has been misspelled, their address has changed or their contact information is outdated. The operator should:

1. Identify which field needs correction.
2. Check the current record and the information supplied by the patient.
3. Confirm whether the operator's role permits the change.
4. Follow the approved verification requirement.
5. Use the system's correction workflow so an audit trail is retained where applicable.
6. Record or route the request according to the SOP.
7. Refer any change to a clinical record, diagnosis, prescription or signed medical note to the authorised clinical professional or records officer.

Do not create a fresh patient record just to correct a spelling mistake. Do not erase a previous entry or change a clinical field.

## Minors and patients represented by another person

A child may attend with a parent or guardian. An adult may be accompanied by a relative or caregiver. The hospital has a policy for verifying the representative and recording the relationship where required.

The computer operator must not assume that every companion is authorised to receive information. Follow the hospital's identity and consent procedure. If the patient is able to communicate and the procedure requires their involvement, respect the hospital's process for speaking directly with the patient.

## Patients with unknown or incomplete identity details

Sometimes a person arrives with incomplete details, no documents or difficulty communicating. Do not invent information, use a guessed date of birth or create an arbitrary identity. Follow the hospital's approved registration and records policy, and ask the supervisor or authorised clinical staff for assistance.

In an emergency, paperwork must not delay urgent care. The DGHS Hospital Manual states that emergency treatment takes priority over paperwork. The operator should activate the emergency process and complete administrative documentation only as directed by the hospital.

## Worked example — search before creating a UHID

A fictional returning visitor, Imran Shah, says he visited the hospital last month but has lost his registration card.

1. Ask the patient for the identity details allowed by the hospital's search policy.
2. Search the patient master file using the approved combination.
3. Compare the returned details carefully with the details provided.
4. If one match is confirmed, use the existing UHID.
5. Create a new visit record for today's OPD attendance.
6. If two possible matches remain, stop and refer the issue; do not create a second record yet.

The objective is to identify the right hospital record, not to issue a new number as quickly as possible.

## Common mistakes

- Creating a new UHID for every visit.
- Using the appointment ID as the UHID.
- Using the token number to search for a patient in another session.
- Selecting the first name in the search results without checking other details.
- Changing a clinical field to make the registration screen look complete.
- Assuming a relative has authority to receive all patient information.
- Treating ABHA as a substitute for the hospital's own patient identifier.

## Professional tips

- Ask for a previous hospital card before starting a new record.
- Learn the system's exact duplicate-search process during supervised training.
- Do not read out a full address or other sensitive details in a crowded area.
- If a patient corrects a detail, repeat the corrected detail back quietly where appropriate.
- Record uncertainty as a pending verification issue under the local procedure; never hide it by guessing.

## Hands-on activity 05.02 — Patient identity matching

Open the companion workbook's `Patient_Master` sheet. Use the fictional patient names, training UHIDs and demographics to complete these tasks:

1. Find the confirmed record for `FARAH-TRAINING` using the UHID.
2. Find a record using the approved training search fields.
3. Identify the two similar-looking names in the duplicate-review exercise.
4. Mark the uncertain record for supervisor review; do not merge it.
5. Explain why the Visit ID must be different for a later visit while the UHID can remain the same.

### Knowledge check

1. What is the purpose of a UHID?
2. What is the difference between a UHID and a Visit ID?
3. Why should the operator search before creating a new record?
4. What should happen when two possible matches remain?
5. Can an operator merge two records just because the name and age are the same?

---

# Lesson 05.03 — OPD Registration and the Patient Visit Record

**Suggested time:** 120 minutes  
**Lesson outcome:** Complete an accurate administrative registration and distinguish the visit record from clinical documentation.

## What does an OPD registration create?

An OPD registration records that a patient is attending a hospital service on a particular date or session. Depending on the HMIS, the system may create a visit number, encounter number, OPD card, registration slip, token or other administrative reference.

The system should connect the visit to the patient's verified UHID. The visit details may include:

- Visit date and time.
- UHID or approved patient reference.
- Patient name and approved demographic fields.
- OPD or service requested/authorised.
- Appointment reference, where applicable.
- Assigned doctor, unit or room from the authorised schedule.
- Token or queue reference, if used.
- Visit type, such as new, revisit or follow-up where the system provides it.
- Registration status and the staff/time details recorded automatically by the system.

The hospital's approved form and data dictionary decide which fields are required. Do not add unnecessary information to an administrative register.

## A controlled registration sequence

![A six-step OPD registration sequence from confirming the visit to protecting the record.](../../assets/images/opd-registration-sequence.svg)

Use this general method while following the actual HMIS workflow.

### Step 1 — Confirm the service request

Ask whether the person has an appointment, is attending as a walk-in, is returning for a visit or is completing an instruction from another department. Do not interpret symptoms or decide the specialty clinically.

### Step 2 — Search and verify the UHID

Use the identity procedure from Lesson 05.02. If the patient is new, follow the approved new-registration process. If a possible duplicate appears, pause for review.

### Step 3 — Confirm administrative details

Check the approved demographic and contact fields. If a field is missing or inconsistent, do not guess. Ask the patient or authorised representative, or seek help according to policy. Use the correct spelling and digits. Read back key details when that is part of the hospital's process.

### Step 4 — Select the authorised OPD and slot

Use the department or appointment selected through the authorised schedule or instruction. If the patient does not know which department is appropriate, follow the help-desk or clinical guidance route. Never choose a department based on your own medical interpretation.

### Step 5 — Create the visit and issue the OPD slip

Confirm the selected patient record and visit date. Save the visit. Check the generated OPD slip or card before printing. Verify the UHID, patient name, visit date, OPD, room and token where applicable. Do not add a diagnosis or prescription yourself.

### Step 6 — Direct and close the desk task

Explain where the patient should wait or which counter to approach. Do not promise an exact consultation time unless the hospital's approved system provides it. Secure paper documents and close or lock the screen when the task is complete.

## New patient registration and returning patient registration

| Step | New patient | Returning patient |
|---|---|---|
| Search existing record | Search first to avoid a duplicate | Search and confirm existing UHID |
| Master details | Create only after approved checks | Review and update only through authorised correction steps |
| UHID | System issues a provider identifier | Use the existing confirmed UHID |
| Visit record | Create a new visit | Create a new visit linked to existing UHID |
| OPD slip | Generate according to workflow | Generate for the current visit |

A patient is not a new patient simply because they have a new phone number, new address or lost registration card.

## Example of a training OPD slip

The following is a fictional, non-official training example. It contains no diagnosis or treatment instruction.

| Field | Example value |
|---|---|
| Training hospital | North Valley Training Hospital |
| Patient name | Farah Mir — fictional |
| UHID | HSP-TR-03108 |
| Visit ID | VIS-TR-24051 |
| Visit date | Training date A |
| Visit type | Revisit |
| OPD | General Medicine — as selected in the training scenario |
| Appointment ID | APT-TR-01872 |
| Token | GM-014 |
| Room | Room 12 — training location |
| Registration status | Registered |

**Note:** The sample room, OPD and token are invented for instruction. A real operator uses the hospital's current schedule and system output.

## What should not be entered by the registration operator?

Do not invent or independently enter:

- Diagnosis or suspected disease.
- Symptoms interpreted as a clinical finding.
- Medication name, dose, route or frequency.
- Investigation request or result.
- Clinical urgency or triage category.
- Fitness, disability, pregnancy or other clinical status unless it is part of a verified, authorised administrative workflow and the operator is specifically assigned to record it.
- A doctor's signature, initials or approval.

If the system contains a field that appears clinical and the operator is unsure whether they are authorised to enter it, stop and ask the supervisor. Do not fill it with a guessed value merely to remove a warning.

## Registration details: accuracy checks

Before saving, check the key fields one by one:

| Check | What to verify |
|---|---|
| Patient identity | Correct existing UHID or approved new registration |
| Name | Spelling matches information supplied and approved identity process |
| Age / date of birth | Entered using the correct field and format |
| Contact detail | Digits and contact preference checked without reading private information aloud |
| Visit type | New, revisit or other approved value selected correctly |
| OPD / service | Matches the authorised schedule or instruction |
| Date and time | Correct current visit or approved appointment |
| Room / doctor | Pulled from the current approved schedule, not memory |
| Token | Matches the current service/session if one is issued |
| Printout | Correct page, correct patient, readable and handed to the right person |

## Special administrative situations

### Patient has no phone number

Do not force the patient to provide a phone number if the hospital's approved process allows another way to register or communicate. Record the approved status (for example, “not provided”) only if the system supports it and policy permits it. Do not enter a false number to pass a mandatory field.

### A field does not match the old record

Do not silently overwrite the old value. Follow the authorised correction and verification workflow. If the mismatch affects identity, refer to the supervisor or records team before continuing.

### The patient is not sure which doctor is booked

Search the appointment record using its approved identifiers. Confirm the schedule from the system. Do not assign the patient based on a remembered doctor name.

### The system is slow or unavailable

Use only the authorised downtime procedure. Do not create an unofficial spreadsheet containing real patient details, personal notes or uncontrolled copies. The downtime process should state who approves paper records, how duplicate risk is managed, how emergency requests are handled, and how records are entered after restoration.

## Worked example — correct a registration slip before issue

A fictional slip shows `HSP-TR-03180`, but the patient card and approved HMIS screen show `HSP-TR-03108`.

1. Do not hand over the incorrect slip.
2. Reopen the current visit under your assigned account.
3. Check the selected UHID against the verified patient record.
4. Correct the selection only if the system permits the operator to do so.
5. Regenerate the slip.
6. Check the new printout and dispose of the spoiled printout using the hospital's confidential-waste process.
7. If the mistake may have created a visit under another patient's record, stop and escalate it; do not delete it independently.

## Common mistakes

- Registering the patient under a similar name.
- Reusing a previous appointment ID as a new visit ID.
- Selecting a department from memory.
- Printing before checking the patient and visit reference.
- Writing a diagnosis on the OPD slip based on what the patient says.
- Saving a local copy of the registration list to a personal device.
- Correcting a clinical field without authority.

## Professional tips

- Slow down for the identity check; speed cannot compensate for a wrong record.
- Use the system's search and review functions before creating a new UHID.
- Keep the OPD timetable open only from the approved source.
- Review the slip preview before printing where the software supports it.
- Use the hospital's approved process for spoiled printouts and cancelled visits.

## Hands-on activity 05.03 — Register a fictional OPD visit

In the workbook's `OPD_Registration_Log` sheet:

1. Find the training patient using the UHID field.
2. Register a new training visit using a new Visit ID.
3. Select the OPD and appointment/walk-in status from the sample lists.
4. Add the generated training token to the register.
5. Use the data dictionary to check that no diagnosis or treatment field is being entered.
6. Review the record for incorrect or missing values.

### Knowledge check

1. What is the purpose of an OPD visit record?
2. Name four administrative fields that may appear on an OPD slip.
3. Why must the operator not enter a diagnosis?
4. What should the operator do if an HMIS field appears clinical and its authority is unclear?
5. Why should a printout be checked before it is handed to a patient?

---

# Lesson 05.04 — Appointment Booking, Rescheduling and Cancellation

**Suggested time:** 150 minutes  
**Lesson outcome:** Maintain accurate appointment records using only authorised schedules and available slots.

## What is an appointment?

An **appointment** is a planned booking for a patient to attend a clinic, consultation, diagnostic service or other hospital activity at a specified date or time. The appointment helps the service plan its workload. It is not a guarantee that a consultation will begin at the exact minute written on the booking.

An appointment is different from an OPD visit. A person may book an appointment and not attend. Another person may arrive without an appointment and follow the walk-in procedure. A booked patient still needs the required identity and attendance checks on arrival.

## Understand the appointment schedule

An authorised clinic schedule may contain:

- Date and session.
- Department or service.
- Doctor, unit or other authorised provider name.
- Start and end time.
- Slot capacity or appointment limits.
- Appointment type, if the service distinguishes new and follow-up visits.
- Whether the slot is open, held, booked, blocked or cancelled.
- Special instructions approved by the department.

The appointment desk must use the current schedule. Do not create an extra slot, shorten the appointment interval or extend clinic hours without approval.

## The appointment lifecycle

![Appointment booking from enquiry through verification, approved slot selection, confirmation and attendance or change.](../../assets/images/appointment-management-lifecycle.svg)

A controlled appointment workflow can be described in six stages:

1. **Request:** Patient or representative asks for an appointment.
2. **Verify:** Confirm the patient identity and the type of service requested under the approved workflow.
3. **Check:** Open the current authorised schedule and check the actual available slot.
4. **Book:** Create the booking and note the appointment reference.
5. **Confirm:** Give the date, time, location and reference using an approved communication method.
6. **Update:** Mark arrival, rescheduling, cancellation or no-show according to system rules.

## Step-by-step: booking a new appointment

1. Greet the patient and confirm the service they are asking to book.
2. Search for the existing UHID or follow the new-patient process if required.
3. Check whether the requested service requires an appointment.
4. Open the current approved provider or department schedule.
5. Confirm available dates and time slots.
6. Explain the available choices clearly; do not promise a slot that is not listed as available.
7. Select the slot requested by the patient and permitted by the system.
8. Enter the required booking fields accurately.
9. Save the appointment and note the system-generated appointment ID.
10. Repeat the date, time, department, location and any approved preparation instruction exactly as supplied by the department.
11. Provide the confirmation or printout using the hospital's approved process.
12. Do not add private clinical details to an SMS or reminder unless the hospital has explicitly approved that content and communication channel.

## New appointment, follow-up appointment and service appointment

These labels are determined by the hospital's workflow and clinical/service instructions.

- A **new appointment** may be used for a person attending that service for the first time.
- A **follow-up appointment** may be used when an authorised clinician has instructed a return visit.
- A **service appointment** may be used for a diagnostic, therapy or other scheduled service.

The registration operator must not decide that a patient needs a follow-up interval. Use the appointment type provided by the authorised source or system rule. If the instruction is missing or unclear, refer it to the appropriate department.

## Step-by-step: rescheduling an appointment

1. Search for the booking using its appointment ID or other approved matching fields.
2. Verify that the booking belongs to the correct patient and service.
3. Confirm the patient's request to change the booking.
4. Check the cancellation or rescheduling policy and whether approval is required.
5. Open the current schedule and choose from actual available slots.
6. Update the booking using the system's reschedule action, if authorised.
7. Check whether the system has retained the old booking history and created the new date/time correctly.
8. Confirm the updated appointment details with the patient.
9. If the patient asks for a clinically different appointment type or urgency, refer the request to the department rather than deciding it yourself.

Do not simply type over the date in a free-text note and leave the original slot booked. That can cause two appointments to appear active.

## Step-by-step: cancellation

1. Locate the correct appointment.
2. Verify the patient and booking details.
3. Confirm that the patient or authorised representative is requesting cancellation, or follow the hospital's authorised cancellation instruction.
4. Select the cancellation reason only from the approved options.
5. Save the cancellation and verify the resulting status.
6. Follow the local rule for releasing the slot.
7. If the patient wants a new appointment, book a new slot rather than silently reactivating the cancelled record.
8. Provide a neutral confirmation if the hospital's communication policy allows it.

Never cancel an appointment because the patient has not arrived a few minutes after the slot time unless the hospital's stated rules require that status change and the assigned user is authorised to make it.

## Walk-ins and waiting lists

A **walk-in** arrives without a previously booked slot. Some services accept walk-ins; others require a booking or referral. The operator should check the published procedure.

A **waiting list** may be used when no appointment slot is immediately available. It must be managed under a written process that defines order, contact method, slot release and approval. Do not promise that a waiting-list place guarantees an appointment by a particular date.

## No-show and late arrival

A **no-show** is a status used by the organisation when a booked patient does not attend within the defined rules. A **late arrival** is a patient who reaches the desk after the scheduled time.

The operator should:

- Check the current time and the hospital's grace-period rule.
- Check whether the patient has already informed the department.
- Apply only the status options allowed by the system and SOP.
- Avoid marking no-show prematurely.
- Ask the supervisor or department when late attendance needs a decision.
- Never tell a patient that they have lost clinical access solely on the operator's own judgement.

## Doctor or clinic schedule changes

A provider may become unavailable due to leave, an emergency or an operational change. The appointment desk must use the department's authorised update and communication process.

The operator should not independently choose a substitute clinician, change the clinical service, or promise that another provider can review the patient. If the schedule change affects a patient already booked, notify the designated coordinator and follow the approved contact process. Record the administrative outcome accurately.

## Appointment reminder messages

A reminder should contain only the information approved by the hospital. A neutral example may be:

> “Reminder from North Valley Training Hospital: an appointment is recorded for the date and time shown on your confirmation. Please use the hospital's official contact channel if you need to change it. This is a training example.”

A real reminder must follow the hospital's consent, contact-preference and messaging policy. Avoid placing sensitive diagnosis, test result, specialty detail or other private information in a message that may be seen by someone else. Verify the intended recipient and use only approved messaging channels.

## Worked example — find an available slot

A fictional patient asks for a General Medicine appointment. The approved sample schedule shows:

| Slot | Status |
|---|---|
| 09:00 | Booked |
| 09:30 | Available |
| 10:00 | Booked |
| 10:30 | Available |

The patient requests 10:00. The operator must explain that the listed slot is not available and offer the available times. The operator must not double-book 10:00 or add a new slot without approval.

## Worked example — appointment change

A fictional patient has appointment `APT-TR-01872` and asks to move it from 10:30 to 11:00. The new slot is available in the approved schedule.

A good operator:

1. Verifies the booking and patient.
2. Checks the current schedule.
3. Uses the authorised reschedule option.
4. Confirms the old booking is no longer active.
5. Confirms the new appointment reference/date/time.
6. Records the change in the system's history.

## Common mistakes

- Booking a slot because it is convenient for the desk rather than available.
- Double-booking a provider.
- Confusing a booking with an attended OPD visit.
- Changing a time without releasing the old slot.
- Cancelling before confirming the patient's request.
- Recording a no-show before the local grace period has passed.
- Sending an appointment message to an unverified number.
- Promising a consultation start time that the hospital cannot guarantee.

## Professional tips

- Read back the date and time to reduce misunderstanding.
- Use the appointment ID when searching for an existing booking.
- Confirm whether the patient needs the main OPD, a diagnostic service or another counter.
- Follow the same process for every patient; do not make private arrangements outside the system.
- Ask the department how schedule changes should be communicated.

## Hands-on activity 05.04 — Manage a sample appointment day

Use the workbook's `Appointment_Schedule` sheet. Complete these tasks:

1. Identify an open slot for a fictional patient.
2. Enter the appointment ID and booking status in the training register.
3. Reschedule a booking to an available slot.
4. Cancel a different booking and confirm that its status changes.
5. Mark one booking as arrived.
6. Explain why a booked appointment and a completed OPD visit must not be counted as the same thing.

### Knowledge check

1. What is the difference between an appointment and an OPD visit?
2. Who determines the approved slot capacity?
3. What is the correct method for rescheduling a booking?
4. Why should a no-show status not be applied too early?
5. Name three details that should be confirmed to a patient after booking.

---

# Lesson 05.05 — Token, Queue and Interdepartmental Coordination

**Suggested time:** 120 minutes  
**Lesson outcome:** Manage token and queue administration and perform an accurate hand-off without making clinical decisions.

## What is a token?

A **token number** is a short reference used to organise the order in which people are called for a service or session. A token can help a clinic manage a queue, but it is not a permanent identity number and does not automatically indicate clinical urgency.

A token may be generated by HMIS, a queue display system or a manual process approved by the hospital. It may include a department prefix, date or session code. The operator must follow the exact system rather than invent a format.

![Token and queue management includes an emergency escalation route separate from ordinary token handling.](../../assets/images/opd-token-queue-flow.svg)

## Typical token workflow

1. Confirm that the patient has a valid visit or appointment for the service.
2. Check whether the system automatically creates a token or requires the operator to issue one.
3. Confirm that the token is for the correct department and session.
4. Give the patient the token or explain the display/call process.
5. Direct the patient to the approved waiting area.
6. If the token is missed, late or duplicated, follow the queue policy.
7. Keep the token register or system status accurate.
8. Protect the token display so it does not reveal unnecessary personal or clinical information.

## Queue communication

A patient should understand where to wait and how they will know when to proceed. Use short, clear instructions:

- “Please wait in the seating area for General Medicine. Your token will be displayed on the screen.”
- “The staff will call your token when the room is ready.”
- “The appointment time is a scheduled time; the consultation may start later depending on the clinic's workflow.”

Do not shout names, diagnoses or private details across the waiting area. If the hospital calls names rather than tokens, use the exact local policy and only the minimum information required.

## If the patient misses a token

The patient may be in the washroom, at the pharmacy, speaking to another counter or delayed for an accessibility reason. The operator should follow the published queue rule. Depending on the system, staff may recall the token, place it in a pending status or refer the person to the queue supervisor.

Do not promise that the patient will automatically move to the front of the queue. Do not punish the patient by changing the token without authority.

## Priority registration and accessibility

The DGHS Hospital Manual (April 2025) describes priority registration arrangements for specified groups, including persons with disabilities, senior citizens and pregnant women, as well as certain beneficiaries and interdepartmental referrals. The exact categories, documents and queue method must follow the facility's current policy and applicable instructions.

The operator should:

- Ask whether the patient needs assistance, without making assumptions about disability.
- Explain the accessible route or help desk.
- Follow the hospital's documented priority procedure.
- Request supervisor guidance if eligibility is unclear.
- Avoid asking the patient to disclose more personal information than required for the approved process.

## Urgent situations at the counter

A registration operator is not a triage nurse. The operator must not assess vital signs, assign an emergency category, determine the severity of symptoms or decide whether the patient can wait.

If a person reports severe symptoms, collapse, breathing difficulty, heavy bleeding, loss of consciousness or another immediate danger, or asks for urgent medical help:

1. Stop the routine registration or queue discussion.
2. Activate the hospital's emergency/help process immediately.
3. Alert the designated nurse, emergency staff or clinician according to the local SOP.
4. Give the location and any information directly observed, without adding a diagnosis.
5. Do not delay the clinical team's response to complete normal paperwork.
6. Resume or complete administrative records only when directed and appropriate.

The DGHS Hospital Manual states that emergency treatment must take priority over paperwork. This chapter therefore teaches escalation, not clinical triage.

## Interdepartmental referral: who decides and who records?

A patient may be directed from one OPD to another, from OPD to radiology, or from one support service to another. In a clinical referral, the authorised clinician or department decides the destination and any clinical priority. The registration operator supports the administrative hand-off by checking the referral instruction, recording permitted details and explaining where the patient should go.

![The clinician approves the referral, the operator checks and records the administrative hand-off, and the receiving service follows its own workflow.](../../assets/images/opd-referral-handoff.svg)

A referral hand-off may require:

- Patient UHID or visit reference.
- Date and time of referral.
- Referring department or provider.
- Destination department/service.
- The authorised instruction or referral reference.
- Contact or location information necessary for hand-off.
- Administrative status such as sent, acknowledged or pending.

The registration operator should not add a diagnosis, select a test or increase the urgency. If the referral is missing, illegible, unsigned where signature is required or unclear, seek clarification from the issuing department.

## Worked example — patient sent to another OPD

A fictional patient presents an authorised referral slip from General Medicine to Ophthalmology. The slip states the destination and contains the required identifiers.

The operator should:

1. Match the UHID and visit details.
2. Check the referral instruction and required approval.
3. Record the administrative hand-off according to the system or register.
4. Explain the location of Ophthalmology.
5. Confirm whether the patient must obtain a separate token or attend a separate counter.
6. Avoid interpreting the clinical reason for referral.

## Common mistakes

- Treating the token number as a UHID.
- Assuming the lowest token number always has highest clinical priority.
- Reassigning queue positions without authority.
- Making clinical referrals based on symptoms.
- Sending a patient to another department without an authorised instruction where one is required.
- Asking a patient to wait for a token when urgent help is being requested.
- Displaying a full name plus sensitive visit information on a public screen.

## Hands-on activity 05.05 — Queue and referral exercise

Using the workbook's `OPD_Registration_Log` sheet:

1. Filter the fictional entries by department.
2. Identify the token numbers for a single session.
3. Mark one patient as arrived and one as waiting using the permitted status list.
4. Locate the authorised training referral in the `Exercises` sheet.
5. Record the destination and referral reference without adding any diagnosis.
6. Write the emergency escalation sequence in five steps.

### Knowledge check

1. What does a token number represent?
2. Does a token decide clinical urgency?
3. Who approves an interdepartmental clinical referral?
4. What should the operator do if an urgent medical concern is reported at the counter?
5. Why must a public queue screen display only necessary information?

---

# Lesson 05.06 — Digital Registration, ABHA and Responsible Patient Communication

**Suggested time:** 120 minutes  
**Lesson outcome:** Explain digital registration options and handle ABHA-related information without coercion or unauthorised disclosure.

## Digital registration options

Depending on the hospital's technology, a patient may register through:

- A hospital website or patient portal.
- A mobile application.
- A registration kiosk.
- An online booking page.
- A QR-based process at a participating facility.
- A central HMIS registration counter.

The patient may still need to visit a counter to verify details, obtain an OPD slip, pay an authorised charge or receive directions. The existence of an online booking does not automatically mean the patient has completed every registration or attendance step.

The DGHS Hospital Manual (April 2025) describes provision for online/digital registration and a separate counter for printing OPD cards for online registrants. A facility may implement this differently according to its system and approved process.

## What is ABHA?

**ABHA** stands for Ayushman Bharat Health Account. It is part of the Ayushman Bharat Digital Mission (ABDM), India's digital health ecosystem. An ABHA number and ABHA address are separate from the hospital's own UHID.

A hospital may use an ABDM-enabled system to support identity linking and digital exchange of health information. The operator must follow the approved workflow, including any verification and patient sharing/consent steps presented by the system.

![ABHA and the hospital UHID serve different purposes and may coexist when the patient voluntarily shares ABHA information through an approved workflow.](../../assets/images/abha-and-hospital-uhid.svg)

## Is ABHA the same as the hospital UHID?

No.

- The **hospital UHID** is the hospital's own provider-issued identifier.
- The **ABHA number/address** is used in the ABDM digital health ecosystem.
- A patient may have a hospital UHID without using ABHA.
- A patient may voluntarily share ABHA details in an approved workflow, while the hospital continues to maintain its own UHID.

The official ABDM Health Information Provider/Health Information User guidance says that collecting or sharing ABHA information is voluntary and that a healthcare provider should continue to maintain its own patient-issued ID. Government explanations of ABDM also describe the ecosystem as voluntary. The latest official workflow and the institution's current instructions must be checked before work is performed.

## How to handle ABHA at the counter

If the patient voluntarily presents an ABHA card, QR code or address:

1. Follow the hospital's current ABDM-enabled workflow.
2. Explain the purpose of the request in simple language if the patient asks.
3. Do not pressure the patient to create an ABHA or share it.
4. Use only the system's approved validation and linking method.
5. Complete the hospital's own patient-search and UHID process as well.
6. Record the status only in the approved field.
7. Do not photograph, copy or store the patient's ABHA details on a personal device or outside the authorised system.
8. If the patient declines, follow the available non-ABHA registration route and local policy. Do not independently deny service or treatment because the patient does not provide ABHA.

Some institutions or special programmes may have additional data capture procedures or instructions. The operator must follow the applicable current official direction and hospital policy. If those instructions appear to conflict with the general ABDM voluntary workflow or the patient's access to care, refer the question to the supervisor or designated ABDM/privacy officer. The operator must not resolve a policy conflict by inventing a rule.

## QR-based registration and consent

In participating facilities, a QR-based process may allow a patient to scan the facility's code through an ABDM-enabled application and share approved profile information after the required consent step. The exact screens and technical process depend on the current application and integration.

A safe administrative approach is:

- Explain that the QR process is an optional digital route when that is how the facility has implemented it.
- Let the patient operate their own phone where possible.
- Do not request the patient's phone PIN, password or one-time password (OTP).
- Do not scan a code or approve data sharing without the patient's participation and the system's required consent.
- Check that the correct patient profile is shared and linked.
- Continue the hospital's own registration and UHID procedure.

## Telephone and reminder communication

A hospital may use telephone calls or messages for appointment confirmation, schedule changes or general instructions. The content and channel must follow institutional policy and the patient's recorded communication preference.

Before contacting a person:

1. Use only the approved calling or messaging system.
2. Verify that the contact destination matches the approved record.
3. Share only the minimum information needed for the administrative purpose.
4. Use neutral wording unless the hospital has approved more specific content.
5. Do not disclose a diagnosis, test result, treatment or other sensitive clinical information in a message that might be viewed by someone else.
6. Record the communication outcome in the approved system if required.

Example of a neutral training message:

> “Your appointment at North Valley Training Hospital is recorded for the date and time on your appointment confirmation. Please contact the hospital through its official number if you need assistance.”

This message is a sample only. Real messages must be approved and follow the facility's current communication policy.

## Privacy at the registration counter

![Privacy controls apply to the screen, spoken conversation, paper, messaging and user access.](../../assets/images/privacy-at-opd-registration-desk.svg)

A front desk is a public area, so patient information can be overheard or seen easily. Use these basic controls:

| Area | Safer practice |
|---|---|
| Screen | Position it away from public view; lock it when leaving. |
| Voice | Speak quietly; do not announce private details. |
| Paper | Keep forms face down; collect printer output promptly. |
| Telephone | Confirm the recipient before sharing information; use neutral content. |
| Messages | Use approved systems and contact preferences. |
| Access | Open only the record needed for assigned work. |
| Corrections | Follow the authorised correction trail; do not erase history. |
| Disposal | Use the hospital's confidential disposal method. |

## Data protection rules and timing note

India's Digital Personal Data Protection Act, 2023 and Digital Personal Data Protection Rules, 2025 were notified with phased commencement dates in official Gazette notifications. Not every provision commenced on the same date. As at the reference date for this chapter (19 December 2026), do not assume that all substantive provisions had already commenced. Organisations should verify the latest Gazette notifications, applicable sectoral requirements and their legal/privacy advice before relying on any legal interpretation.

This training chapter does not provide legal advice. Regardless of the exact commencement date of a particular provision, operators must follow current hospital privacy, security, access-control, records and communication policies, and must escalate suspected disclosures or misdirected records promptly.

## Worked example — patient declines ABHA sharing

A fictional patient says, “I already have a hospital card, but I do not want to share my ABHA information today.”

The operator should:

1. Acknowledge the patient's preference respectfully.
2. Avoid pressuring the patient to scan a QR code or create an account.
3. Continue the hospital's approved patient-search and registration workflow.
4. Use the existing UHID if the identity match is confirmed.
5. Refer any system or policy restriction to the supervisor rather than making an independent decision.

## Common mistakes

- Treating ABHA as the hospital UHID.
- Forcing a patient to create or share ABHA information.
- Asking a patient for their OTP or password.
- Saving ABHA details in a personal phone or notebook.
- Sending clinical information in an unapproved reminder message.
- Leaving a registration screen open when away from the desk.
- Saying that a patient cannot be registered because they declined a digital process without first checking the approved alternate route.

## Professional tips

- Explain digital options in neutral language.
- Never handle the patient's personal phone more than the approved process requires.
- Keep the patient involved in a consent-driven digital transaction.
- Use the hospital's official help desk for technical issues.
- Report a suspected disclosure or misdirected message immediately.

## Hands-on activity 05.06 — Digital workflow and privacy

For the training scenarios in the workbook:

1. Identify the hospital UHID and the ABHA field as separate identifiers.
2. Mark the sample ABHA-sharing choice as `Voluntary - shared` or `Not shared` only according to the scenario.
3. Write a neutral appointment reminder.
4. Remove diagnosis and test details from the message.
5. Identify three risks in a public registration area and one practical control for each.

### Knowledge check

1. What does ABHA stand for?
2. How is an ABHA number different from a hospital UHID?
3. What should an operator do if a patient declines to share ABHA information?
4. Why should the operator never ask for a patient's OTP or password?
5. Name three ways to protect privacy at a crowded registration desk.

---

# Lesson 05.07 — End-to-End OPD Desk Practice and Administrative Reporting

**Suggested time:** 120 minutes  
**Lesson outcome:** Complete a simulated OPD desk session, maintain a simple administrative register and check the work before handover.

## The complete OPD desk cycle

The registration desk does not operate in isolation. It coordinates with the information counter, appointment desk, OPD room, queue coordinator and medical-records team. The operator must keep the administrative facts clear and pass unresolved matters to the appropriate person.

![The patient journey diagram summarises the administrative stages and the separate clinical assessment stage.](../../assets/images/patient-journey-registration-opd.svg)

A complete desk cycle includes:

1. Prepare the authorised timetable and work area.
2. Sign in to the correct user account.
3. Receive the patient or representative and identify the administrative request.
4. Search and verify the UHID.
5. Create or confirm the visit record.
6. Book or confirm the appointment if required.
7. Issue or confirm the OPD slip and token.
8. Explain the waiting area or next administrative step.
9. Record a cancellation, reschedule, referral hand-off or system issue correctly.
10. Keep the counter, printer, screen and paper records secure.
11. Reconcile the daily administrative counts using the authorised report.
12. Sign out or lock the system and hand over pending matters securely.

## Daily opening checklist

- Confirm the desk is in the correct room and the public-facing information is current.
- Check the approved OPD timetable and any authorised schedule updates.
- Check printer paper, toner and the correct print queue.
- Check that the approved system is available.
- Use your own authorised login.
- Confirm the escalation contact for urgent requests.
- Check that the patient waiting area and access routes are clearly indicated.
- Do not download a patient list to an uncontrolled local folder to prepare for the day.

## Daily closing and handover checklist

- Complete only the records that you are authorised to complete.
- Verify that appointment, arrival, cancellation and referral statuses are saved.
- Identify incomplete or uncertain records and hand them over using the approved secure method.
- Reconcile the system's permitted daily totals; do not change the source data to make the totals match.
- Secure paper registers and forms.
- Collect printouts from the printer and handle spoiled pages confidentially.
- Sign out or lock the workstation.
- Hand over pending schedule or system issues to the designated supervisor.

## Simple administrative report

A daily OPD activity report may include administrative totals such as:

- Number of new patient registrations.
- Number of returning-patient visits.
- Number of appointments booked.
- Number of patients marked as arrived.
- Number of walk-in visits.
- Number of cancellations and reschedules.
- Number of pending identity or duplicate reviews.
- Number of system issues escalated.

These figures must come from the authorised system report and the hospital's definitions. Do not infer patient attendance from appointment count. Do not include diagnoses or unnecessary patient names in a general daily totals report.

## Workplace template — patient registration form (training copy)

> **Illustrative training form only — not a mandatory national form.** Actual field labels and requirements are set by the hospital's approved form and current policy.

| Field | Training entry |
|---|---|
| Training facility | North Valley Training Hospital |
| Patient full name | __________________________________ |
| Existing UHID (if available) | __________________________________ |
| New registration required after search? | Yes / No / Supervisor review |
| Date of birth / age | __________________________________ |
| Contact detail (if required) | __________________________________ |
| Address / locality (if required) | __________________________________ |
| ABHA shared voluntarily? | Yes / No / Not applicable to this workflow |
| Verification status | Confirmed / Pending supervisor review |
| Registration date and time | __________________________________ |
| Staff reference | Assigned staff ID / system audit reference |

Do not record a diagnosis, prescription or clinical opinion in this administrative form.

## Workplace template — appointment register (training copy)

> **Illustrative training register.** Use the hospital's authorised appointment system and approved status values in real work.

All appointments below refer to **Training date A**. The entries are invented and show a compact, illustrative register.

| Appointment ID | UHID | OPD | Time | Status |
|---|---|---|---|---|
| APT-TR-01872 | HSP-TR-03108 | Gen. Medicine | 09:30 | Arrived |
| APT-TR-01873 | HSP-TR-03109 | Orthopaedics | 10:00 | Booked |
| APT-TR-01875 | HSP-TR-03110 | Eye OPD | 11:30 | Booked |

The separate booking history shows that APT-TR-01874 was rescheduled to APT-TR-01875. The training register uses the UHID as the patient-record reference and leaves out patient names to keep the example compact. A real report should display patient details only when the user is authorised and the purpose requires them.

## Workplace template — OPD desk activity log

The following compact report groups activity by department for **Training date A**. A real hospital may keep separate date and session fields in its approved register.

| Department | New | Revisits | Appointments attended | Walk-ins | Pending reviews |
|---|---:|---:|---:|---:|---:|
| General Medicine | 12 | 18 | 20 | 10 | 1 |
| Orthopaedics | 5 | 11 | 9 | 7 | 0 |
| Eye OPD | 4 | 8 | 7 | 5 | 0 |

Counts are invented. The categories are illustrative and must be defined consistently by the hospital. Do not combine appointments booked with visits attended.

## Workplace template — administrative referral hand-off

| Field | Training entry |
|---|---|
| UHID / visit reference | __________________________________ |
| Referral reference | __________________________________ |
| Referring service | __________________________________ |
| Destination service | __________________________________ |
| Date/time received | __________________________________ |
| Issuing clinician / department reference | __________________________________ |
| Administrative action | Checked / directed / pending clarification |
| Receiving counter / location | __________________________________ |
| Staff reference | __________________________________ |

The template does not replace the clinician's referral document. Do not create or modify the clinical reason for referral.

## Practical laboratory — complete a fictional OPD session

**Training scenario:** North Valley Training Hospital is running a morning OPD session. You are assigned to the registration counter. All data in the accompanying workbook are fictional.

### Task A — identity search and registration

1. Open the `Patient_Master` sheet.
2. Search for the returning patient using the UHID supplied in the exercise.
3. Compare at least three identifiers as shown in the training record.
4. Identify the record that requires supervisor review because it may be a duplicate.
5. Enter a new visit reference in `OPD_Registration_Log` for a confirmed patient.
6. Do not create or change a clinical field.

### Task B — appointment handling

1. Open the `Appointment_Schedule` sheet.
2. Find the correct department and time slot.
3. Book one available training slot.
4. Reschedule one booking to an available slot.
5. Cancel one booking using the approved sample reason list.
6. Confirm the appointment statuses after the changes.

### Task C — queue and referral

1. Confirm that each training visit has the correct token reference.
2. Filter the log by department.
3. Locate the authorised training referral.
4. Record the destination service, but do not select or alter the clinical reason.
5. In a written response, describe how you would escalate a patient who reports an immediate medical emergency.

### Task D — daily report and closing

1. Review the workbook's `OPD_Summary` sheet.
2. Compare the totals with the detailed registration log.
3. Identify any booking that has not yet become an attended visit.
4. Prepare a brief administrative summary without diagnosis or clinical details.
5. Complete the daily closing checklist.

## Common mistakes during the complete workflow

- Opening the wrong patient record.
- Registering the appointment but forgetting the visit-arrival step.
- Treating a token as a patient identifier.
- Marking cancelled bookings as attended.
- Reporting all bookings as patient attendance.
- Omitting an uncertain identity match from the handover.
- Keeping a local unprotected copy of the daily patient list.
- Completing clinical fields outside the operator's authority.

## Hands-on activity 05.07 — competency demonstration

Complete the workbook exercise and present:

- One correctly matched returning patient record.
- One correctly created new visit.
- One valid appointment booking.
- One rescheduled and one cancelled booking.
- One correctly linked token.
- One referral hand-off record.
- One daily administrative summary.
- One completed opening/closing checklist.

The instructor should use the rubric at the end of this chapter. The proposed marks are a course assessment design, not a government or hospital certification standard.

### Knowledge check

1. Why should appointment bookings and attended visits be counted separately?
2. Name four items to check before opening the registration counter.
3. What should be included in a secure handover?
4. Why should a daily activity report avoid unnecessary patient-level details?
5. What should the operator do after an error may have linked a visit to the wrong UHID?

---

## Chapter assessment

Attempt the questions without opening the separate answer key. All names, UHIDs and situations below are fictional.

### Part A — Multiple-choice questions

**Choose one best answer for each question.**

1. What is the main purpose of a hospital UHID?
   - A. To show a patient's place in a queue
   - B. To identify a patient within the hospital's records
   - C. To record the amount paid at the cash counter
   - D. To show the time of a doctor's appointment

2. A returning patient has lost their hospital card. What should the operator do first?
   - A. Create a completely new UHID immediately
   - B. Search the existing patient record using approved identifiers
   - C. Use the token number from another patient
   - D. Ask the patient to choose a new number

3. Which identifier is normally created for a single visit rather than the patient's permanent hospital identity?
   - A. UHID
   - B. Visit ID
   - C. Hospital name
   - D. Department code

4. Two records have the same name and age but different UHIDs. What is the safest action?
   - A. Merge them immediately
   - B. Delete the older record
   - C. Pause and request authorised duplicate review
   - D. Select whichever record appears first

5. Which person is responsible for clinical assessment?
   - A. The registration operator
   - B. The queue display operator
   - C. An authorised clinical professional
   - D. The printer operator

6. An appointment slot is marked as booked. The patient asks for that exact time. What should the operator do?
   - A. Double-book the slot
   - B. Change the schedule without approval
   - C. Explain the slot is not available and offer listed alternatives
   - D. Create a token for the same time

7. A patient asks to move an appointment to another day. Which action is appropriate?
   - A. Edit a free-text note only
   - B. Use the authorised rescheduling process and verify the old and new status
   - C. Delete the patient master record
   - D. Create a second UHID

8. A token number is best described as:
   - A. A permanent patient identifier
   - B. A clinical diagnosis
   - C. A queue reference for a service/session
   - D. A replacement for the hospital UHID

9. A patient tells the operator that they are having severe breathing difficulty and need immediate help. What should the operator do?
   - A. Ask them to take a routine token and wait
   - B. Complete all registration fields before alerting anyone
   - C. Activate the hospital's emergency escalation process immediately
   - D. Decide the patient's clinical priority personally

10. Who should decide whether a patient needs a clinical referral to another specialty?
    - A. The registration operator based on symptoms
    - B. An authorised clinician or department under hospital policy
    - C. The person waiting behind the patient
    - D. The queue display system

11. Which of the following is true about ABHA and a hospital UHID?
    - A. They are always the same number
    - B. ABHA replaces the need for a hospital patient record
    - C. They serve different purposes and may coexist
    - D. The operator should create an ABHA for every patient without asking

12. A patient declines to share ABHA information. What should the operator do?
    - A. Refuse to search for the hospital's existing UHID
    - B. Follow the approved non-ABHA or alternate workflow and seek guidance if unclear
    - C. Enter a random ABHA number
    - D. Use another patient's ABHA number

13. Which detail is most suitable for a neutral appointment reminder?
    - A. A diagnosis and medication list
    - B. A test result
    - C. Appointment date/time and official contact route, as approved
    - D. A staff member's personal mobile number

14. Which action best protects privacy at the front desk?
    - A. Read the patient's full details aloud
    - B. Leave the record open for the next shift
    - C. Keep the screen away from public view and lock it when leaving
    - D. Photograph the screen for later reference

15. A patient says their phone number has changed. What should the operator do?
    - A. Create a new UHID automatically
    - B. Follow the authorised verification and correction process
    - C. Overwrite every old record without review
    - D. Enter a made-up number

16. What is the correct distinction between an appointment and an attended visit?
    - A. They always mean the same thing
    - B. An appointment is planned; an attended visit records that the patient arrived/registered under the hospital's workflow
    - C. A visit is a queue number only
    - D. An appointment is a diagnosis

17. Which task is outside the usual registration operator's authority?
    - A. Searching for an existing UHID
    - B. Printing an authorised OPD slip
    - C. Deciding a diagnosis and entering it as a clinical finding
    - D. Confirming the displayed room number

18. A clinician's referral instruction is missing its destination. What should the operator do?
    - A. Guess a department
    - B. Send the patient to the nearest department
    - C. Request clarification from the issuing department or supervisor
    - D. Add a diagnosis to complete the form

19. Which statement about a no-show status is safest?
    - A. Mark every patient no-show five minutes after slot time
    - B. Apply it only according to the hospital's defined rule and authorised system workflow
    - C. Delete the appointment and the patient record
    - D. Convert the token to a UHID

20. A daily OPD summary should primarily report:
    - A. Unnecessary patient diagnoses and private details
    - B. Authorised administrative totals and clearly defined statuses
    - C. The operator's guesses about clinical outcomes
    - D. Patient passwords and OTPs

### Part B — True or false

1. A UHID and token number serve the same purpose.
2. A new visit can be linked to an existing UHID.
3. A similar name alone is enough to merge two patient records.
4. The appointment schedule must be checked before booking a slot.
5. The operator may decide clinical urgency based on a short conversation.
6. ABHA and the hospital UHID are separate identifiers.
7. The operator should ask for a patient's OTP to complete a QR-based registration.
8. A cancellation should be recorded through the authorised workflow.
9. A daily activity report should distinguish bookings from attended visits.
10. Emergency care should not be delayed by routine registration paperwork.

### Part C — Short-answer questions

1. Explain the difference between a UHID, Visit ID, Appointment ID and token number.
2. Why is it important to search for an existing record before creating a new patient record?
3. List five administrative details that may appear on an OPD slip under a hospital's approved format.
4. Describe the steps for rescheduling an appointment safely.
5. Explain why the operator must not diagnose or decide clinical priority.
6. What should the operator do when the patient declines to share ABHA information?
7. Give four ways to protect patient privacy at a crowded OPD registration counter.
8. Explain the difference between a booked appointment and an attended visit in a daily report.

### Part D — Practical computer tasks

**Task 1 — Identity search and duplicate review (10 marks)**

Using the fictional `Patient_Master` sheet, search for a returning patient, compare multiple identifiers and identify a possible duplicate. Do not merge the records. Record the case for supervisor review.

**Task 2 — OPD visit registration (10 marks)**

Create a new training visit in `OPD_Registration_Log`, link it to the correct UHID, select the authorised OPD and visit type, and check the token and registration status.

**Task 3 — Appointment management (10 marks)**

Book one available slot, reschedule one existing appointment and cancel another. Confirm that the final statuses and appointment references are correct.

**Task 4 — Queue and daily report (10 marks)**

Filter the training log by department, confirm token references, identify appointments that are not attended visits and prepare a small administrative summary without diagnosis or clinical details.

### Part E — Workplace scenario

A patient arrives at the OPD desk. They say they have visited the hospital before but have lost their card. They give a name and age that match two records in the system. While the operator is checking, the patient says they feel much worse and need immediate medical help. The patient also declines to share ABHA information.

Write the correct sequence of actions. Your answer should cover immediate escalation, identity uncertainty, the patient's ABHA choice, routine paperwork and the operator's professional limits.

---

## Interview preparation

### Common hospital computer operator interview questions

**1. What is patient registration?**  
Patient registration is the administrative process of identifying or creating the correct hospital record and recording the visit according to the hospital's approved procedure.

**2. What is UHID?**  
UHID means Unique Hospital Identification Number. It is the hospital-issued identifier used to connect a patient's records within that provider's system.

**3. What is the difference between UHID and Visit ID?**  
UHID identifies the patient in the hospital's system. A Visit ID identifies one particular attendance or encounter. The same patient may have many Visit IDs linked to one UHID.

**4. Why should you search before creating a new patient record?**  
To reduce duplicate records and avoid separating information that should belong to the same patient. I would use the hospital's identity-check rules and ask a supervisor to review uncertain matches.

**5. What is OPD?**  
OPD means Outpatient Department. It provides services to people who attend without being admitted as inpatients at that stage.

**6. What is the difference between a walk-in and an appointment?**  
An appointment is booked for a planned date/time. A walk-in arrives without a prior booking and follows the hospital's walk-in process.

**7. What would you do if two records look similar?**  
I would compare the required identifiers and refer the case to the authorised records team or supervisor if uncertainty remains. I would not merge or delete records on my own.

**8. How do you book an appointment?**  
I verify the patient, check the authorised schedule, select an available slot, enter the required details, save the booking and confirm the date, time and location.

**9. What would you do if a patient arrives late?**  
I would follow the hospital's late-arrival and queue policy, check whether the department needs to approve the next step and explain the process respectfully.

**10. What is ABHA?**  
ABHA is Ayushman Bharat Health Account, used within India's digital health ecosystem. It is distinct from a hospital UHID and must be handled through the approved voluntary sharing and verification workflow.

**11. What would you do if someone asks for another patient's appointment details?**  
I would not disclose information until the person's authority and the hospital's disclosure rules have been checked. I would refer uncertain requests to the supervisor.

**12. What would you do during an HMIS outage?**  
I would report the outage, use only the hospital's approved downtime process, protect any paper records and reconcile them through the authorised process when the system is restored.

**13. What would you do if a patient reports an emergency at the registration counter?**  
I would stop routine desk work and alert the designated emergency or clinical staff immediately. I would not try to diagnose or triage the person.

**14. How do you avoid registration mistakes?**  
I search first, compare the required identifiers, enter data carefully, verify the OPD and visit details, check the printout and refer uncertain cases rather than guessing.

**15. Why is confidentiality important at reception?**  
The reception area is public and patient information can be seen or heard by others. I use only the information needed for my assigned task, protect the screen and paper records and follow the hospital's access and communication policies.

---

## Chapter summary

- OPD registration records an outpatient visit; it is not the same as inpatient admission.
- The registration operator has an administrative role and must not diagnose, triage or prescribe.
- Search for an existing patient record before creating a new UHID.
- Use multiple identifiers according to the hospital's approved matching process.
- Do not merge, delete or overwrite uncertain records without authority.
- Keep the UHID, Visit ID, Appointment ID and token number separate.
- Create a new visit against the correct patient record for each attendance.
- Book appointments only from an authorised, current schedule.
- Use the formal reschedule and cancellation workflow so old and new statuses remain clear.
- Apply token, queue and priority rules under the hospital's SOP.
- A clinical referral must come from an authorised clinical source; the operator supports the administrative hand-off.
- Urgent concerns must be escalated immediately; emergency care must not be delayed for routine paperwork.
- ABHA and UHID are different identifiers. Handle ABHA information through the approved voluntary and consent-based workflow.
- Protect patient information in conversations, screen use, paper records and messages.
- Keep daily activity reports limited to authorised administrative information and clearly defined totals.

## Chapter competency checklist

Mark each item only after demonstrating it correctly.

- [ ] I can explain the OPD patient journey and the role of the registration desk.
- [ ] I can identify the difference between a UHID, Visit ID, Appointment ID and token.
- [ ] I can search an existing record using the required identifiers.
- [ ] I can identify a possible duplicate and refer it without merging records.
- [ ] I can create a new visit using the correct confirmed UHID.
- [ ] I can check an OPD slip before issuing it.
- [ ] I can book an appointment from an authorised schedule.
- [ ] I can reschedule and cancel a booking using the approved process.
- [ ] I can explain the token and queue process without making clinical priority decisions.
- [ ] I can handle an administrative referral hand-off using an authorised instruction.
- [ ] I can escalate an urgent concern immediately.
- [ ] I can explain the difference between ABHA and a hospital UHID.
- [ ] I can protect privacy at a public registration desk.
- [ ] I can prepare an administrative daily activity report without unnecessary patient-level detail.
- [ ] I can complete the daily opening and closing checks.

## Instructor's practical assessment rubric

The following 50-mark rubric is an educational assessment design for this course. It is not a government examination or formal hospital certification.

| Skill area | Marks | Evidence |
|---|---:|---|
| Identity search and record matching | 10 | Uses required identifiers and recognises a possible duplicate |
| OPD visit registration | 10 | Correct UHID, visit reference, service and status |
| Appointment booking and changes | 10 | Uses authorised availability and correct status workflow |
| Token, referral and communication | 8 | Correct administrative hand-off and neutral queue guidance |
| Privacy and escalation | 8 | Protects information and escalates urgent concerns correctly |
| Accuracy and handover | 4 | Checks totals, unresolved items and secure sign-out |
| **Total** | **50** | |

**Suggested course benchmark:** 40/50, with mandatory correction of any critical safety error. This is a teaching benchmark only. A learner who discloses private information, creates or merges records without authority, or delays emergency escalation should repeat the affected practice before being assessed as competent.

## Instructor's quality-control checklist

- [ ] All patient and staff examples are fictional.
- [ ] Every example keeps UHID, Visit ID, Appointment ID and token distinct.
- [ ] No lesson assigns diagnosis, triage or treatment decisions to the operator.
- [ ] The UHID search and duplicate workflow is taught before new-record creation.
- [ ] Appointment examples use only available slots and formal status changes.
- [ ] Emergency escalation is clear and does not delay urgent clinical care.
- [ ] ABHA is distinguished from the hospital-issued patient identifier.
- [ ] The chapter does not state that every section of the DPDP Act/Rules is already in force as of the reference date.
- [ ] Every embedded diagram resolves to a local asset.
- [ ] The workbook contains fictional, non-contactable training records only.
- [ ] Assessment questions align with the taught lessons and answer key.
- [ ] PDF pagination, tables, images and text have been inspected.

## Reference and further reading

The operational examples in this chapter are training adaptations, not a substitute for a hospital's own SOP. Official documents were reviewed for the relevant topics. The user and employer should check for later amendments and institution-specific instructions before applying any process at work.

1. **Directorate General of Health Services (DGHS), Ministry of Health and Family Welfare, Government of India. _Hospital Manual_, April 2025.** The outpatient-services chapter describes registration, online/digital OPD registration, patient UHID use, OPD record fields, priority-registration arrangements and post-registration workflow. The emergency-services chapter states that emergency treatment takes priority over paperwork. [Official hospital manual PDF](https://vmmc-sjh.mohfw.gov.in/sites/default/files/Hospital%20Manual%2C%20April%202025%2C%20DGHS%2C%20MoHFW%20-%2001.04.2025.pdf).
2. **National Health Authority / Ayushman Bharat Digital Mission. _Health Information Provider and Health Information User Guidelines_.** The guidance describes the provider-issued patient identifier and voluntary ABHA-related sharing/linking. [Official ABDM guideline PDF](https://abdm.gov.in/strapicms/uploads/HIP_HIU_Guidelines_f85df336ec.pdf).
3. **Press Information Bureau, Government of India. _Update on Ayushman Bharat Digital Mission_.** The government describes ABDM as voluntary and outlines adoption across healthcare facilities. [PIB update](https://www.pib.gov.in/Pressreleaseshare.aspx?PRID=2085201&lang=2&reg=48).
4. **Press Information Bureau, Government of India. _Scan and Register_ update.** The release describes QR-based registration at participating facilities after patient consent. [PIB release](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2295972&lang=1&reg=1).
5. **Ministry of Electronics and Information Technology, Government of India. Digital Personal Data Protection Act, 2023 — commencement notification G.S.R. 843(E), 13 November 2025.** The notification provides for phased commencement. [Official Gazette PDF](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf).
6. **Ministry of Electronics and Information Technology, Government of India. Digital Personal Data Protection Rules, 2025 — G.S.R. 846(E), 13 November 2025.** The Rules also contain phased commencement provisions. [Official Gazette PDF](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf).

**End of Chapter 05 — Patient Registration, OPD and Appointment Management.**