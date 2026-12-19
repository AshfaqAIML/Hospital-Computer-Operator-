# Chapter 09 — Laboratory, Radiology and Diagnostic Centre Coordination

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 09 of 12 | **Duration:** 10 hours | **Level:** Beginner to entry-level  
**Prerequisites:** Chapters 01–08 | **Training data:** Fictional examples only  
**Answer key:** [Open the separate explained answer key](../answer-keys/Chapter-09-Laboratory-Radiology-and-Diagnostic-Centre-Coordination-Answer-Key.md)

## Chapter introduction

Diagnostic departments help clinical teams obtain laboratory tests and imaging investigations. The administrative computer operator supports the movement of information: confirming identifiers, checking that an authorised request is present, coordinating appointments, recording status, tracking reports and routing questions to the correct department. A reliable operator helps reduce avoidable delays and mismatches without taking over clinical work.

Laboratory and radiology workflows differ. A laboratory request may involve specimen collection, labelling, transport, accessioning, analysis and validation. Imaging may involve scheduling, patient preparation instructions, safety screening by authorised staff, image acquisition, interpretation and report validation. The operator coordinates records and communication; clinical staff perform and approve clinical steps.

**Professional boundary:** This chapter does not train learners to collect, label, transport, process or dispose of specimens; operate imaging equipment; assess contrast or radiation risks; interpret results or images; change clinical orders; or provide medical advice. Such work requires role-specific training, authorisation and local SOPs. Follow infection-prevention, patient-identification, radiation-safety, accreditation and emergency procedures established by the facility.

## Learning objectives

By the end of this chapter, learners should be able to:
1. Describe the roles of laboratory, radiology and other diagnostic services.
2. Trace an authorised diagnostic request from order to report availability.
3. Verify patient and encounter identifiers before administrative entry.
4. Register and track laboratory requests using approved system fields.
5. Explain specimen-status terminology without handling specimens.
6. Coordinate imaging appointments and communicate approved preparation instructions accurately.
7. Track report status and route delays or critical-result notifications to authorised clinical personnel.
8. Maintain privacy, accurate timestamps and an auditable communication trail.
9. Complete an integrated fictional diagnostic coordination exercise.

## Key terms

| Term | Meaning |
|---|---|
| Diagnostic request | An authorised request for a test or investigation |
| Order | A clinical instruction entered by an authorised practitioner |
| Accession number | Laboratory identifier assigned to a registered request or specimen |
| Specimen | Material collected for laboratory examination; handling is outside this course |
| Collection status | System status indicating whether collection has been completed or is pending |
| Requisition | Request details transmitted to a diagnostic department |
| Modality | Imaging method, such as X-ray, ultrasound, CT or MRI |
| Appointment slot | Allocated date and time for a scheduled investigation |
| Preparation instruction | Approved information a patient may need before an investigation |
| Report status | Workflow state such as pending, preliminary, validated or released |
| Critical result | A result requiring prompt communication under clinical policy |
| Turnaround time | Time between defined workflow points, according to local measurement rules |
| Referral | Request or direction for a service from an authorised source |
| Audit trail | Traceable record of actions, changes and communications |

---

# Lesson 1 — Diagnostic Services, Departments and Patient Journey

**Suggested time:** 2 hours

## What diagnostic departments do

Diagnostic services provide information used by authorised clinicians in patient care. Common laboratory areas include haematology, biochemistry, microbiology, pathology and blood-bank services. Common imaging services include X-ray, ultrasound, CT and MRI. The exact departments, names, equipment and services differ between hospitals.

An administrative operator may work at a reception desk, central appointment desk, laboratory registration counter, radiology desk or HMIS workstation. Typical duties include receiving a request, checking administrative completeness, matching identifiers, entering approved information, scheduling, printing labels or documents only where the system and role permit, tracking status and directing enquiries.

![Diagnostic service coordination overview](../../assets/images/diagnostic-service-map.svg)

## Who is responsible for what?

| Role | Typical responsibility | Operator's boundary |
|---|---|---|
| Ordering clinician | Decides and authorises the investigation | Do not create or alter the clinical order |
| Laboratory professional | Performs authorised laboratory processes and validates results | Do not handle or process specimens unless separately trained and authorised |
| Radiographer / imaging professional | Performs imaging procedures under approved protocols | Do not operate equipment or make safety decisions |
| Radiologist / reporting clinician | Interprets images and validates reports | Do not interpret images or explain findings |
| Reception / computer operator | Administrative registration, scheduling and tracking | Verify, record and route; do not make clinical decisions |
| Department supervisor | Manages workflow and escalations under local policy | Follow the designated escalation chain |

## The patient journey through diagnostics

1. An authorised clinician places or signs the request according to local policy.
2. The patient is directed to the appropriate diagnostic desk or appointment channel.
3. The operator verifies the patient's identity using approved identifiers and checks the request is present.
4. The request is registered or matched in the approved system.
5. The diagnostic department manages clinical screening, specimen collection or imaging steps.
6. The system status is updated by the responsible role at each defined stage.
7. The responsible professional validates the result or report.
8. The report is released or routed according to policy.
9. The operator records administrative completion and directs clinical questions to authorised staff.

## Administrative completeness check

Check only the fields your role is authorised to verify: patient identifiers, encounter, requesting department or clinician, requested investigation, request date, priority field as entered by the clinician, contact or location details where required, and any required authorisation indicator. If a clinical field is missing, unclear or contradictory, do not guess. Return the request to the authorised source or contact the designated department.

## Practice activity

Using fictional records, sort 12 sample requests into laboratory, imaging and other diagnostic categories. For each, identify the administrative fields that can be checked and the questions that must be referred to clinical staff. Do not invent an investigation or clinical priority.

---

# Lesson 2 — Laboratory Registration, Requests and Specimen Tracking

**Suggested time:** 2 hours

## Laboratory request registration

Laboratory registration creates or confirms the administrative record that links a patient and encounter to an authorised test request. Depending on the facility, the request may arrive electronically, on an approved paper requisition or through an integrated HMIS/Laboratory Information System (LIS).

![Laboratory request and tracking workflow](../../assets/images/laboratory-request-workflow.svg)

Before saving, compare the patient identifiers and encounter on the request with the record selected in the system. Confirm the requested test names as written by the authorised requester. Check that required administrative fields are complete. If two records appear similar, stop and use the facility's identity-resolution process; never select the closest-looking patient.

## Accession and status tracking

An accession number or equivalent system reference helps trace a laboratory request. Record or retrieve it exactly as displayed. Do not create an unofficial number or reuse a number from another patient. The status vocabulary is system-specific; common examples include:

| Example status | Administrative meaning | Operator action |
|---|---|---|
| Ordered / received | Request entered or received | Confirm it is linked to the correct patient and encounter |
| Registered | Request recorded in the laboratory workflow | Note the official reference where permitted |
| Collection pending | Collection is not yet recorded as complete | Direct the patient to the designated clinical collection area |
| Collected | Responsible staff have recorded collection | Do not infer specimen suitability |
| Received in laboratory | Laboratory has recorded receipt | Track through the approved system |
| In process | Laboratory workflow is underway | Provide status only as authorised |
| Rejected / recollection required | Laboratory staff have recorded an issue | Refer the patient and question to laboratory staff; do not explain clinical reasons beyond approved wording |
| Validated / released | Authorised result workflow is complete | Follow the approved report-access process |

Status labels and transitions vary. Never manually advance a status to make a queue look complete. A status must reflect the action recorded by the responsible department.

## Specimen safety boundary

Specimen collection, labelling, packaging, transport, storage, rejection decisions and disposal are governed by clinical and laboratory SOPs. This course does not provide specimen-handling instructions. An operator who notices a mismatch, missing label, damaged container or other concern must not attempt to fix or assess it. Stop the administrative hand-off and alert the responsible laboratory professional immediately.

## Duplicate requests and corrections

Before entering a new request, search using the identifiers and encounter required by policy. A similar request may be a duplicate, a repeat test or a new order; the operator must not decide clinically. Ask the authorised requester or laboratory staff to clarify. Corrections to patient identity, test selection or order details must follow the approved amendment process and retain an audit trail.

## Practice activity

Create a fictional tracking register with columns for patient training ID, encounter ID, request reference, test name, request date/time, current system status, last update, responsible department and follow-up note. Enter eight simulated requests. Use no real patient information.

---

# Lesson 3 — Laboratory Workflow, Reports and Escalation

**Suggested time:** 2 hours

## Following a request without interpreting it

The operator's task is to see whether the administrative workflow is progressing and whether a report is available through the approved channel. The operator must not infer a result from a status, comment on a value, compare results, explain a diagnosis or tell a patient that a result is normal or abnormal.

![Laboratory status and report hand-off](../../assets/images/laboratory-status-report.svg)

Track only defined milestones: request registered, collection status recorded by responsible staff, laboratory receipt, processing status, validation, release and report routing. Use the LIS/HMIS timestamp and status rather than personal estimates. If a request remains unchanged beyond the department's stated service target, contact the designated laboratory desk or supervisor and document the follow-up.

## Critical-result notifications

Some laboratory results require prompt communication to a responsible clinician under the hospital's critical-result policy. A computer operator must not interpret a result or decide whether it is critical. If an authorised laboratory professional communicates that a critical result needs escalation, promptly follow the documented contact pathway, record the notification details as policy permits, and confirm that the responsible clinical recipient or escalation point has been reached. Do not leave such a message in an unattended inbox or delay it for routine batch processing.

If a patient asks what a result means, respond neutrally: “I can help check whether the report has been released, but a qualified clinician must explain the medical meaning. I will direct your question to the appropriate team.”

## Report access and release

Reports may be available in the LIS, HMIS, a secure portal or an authorised printed format. Verify identity and access permissions before releasing, printing or directing someone to a report. Do not send reports to personal email, messaging accounts or an unverified phone number. Do not photograph screens or leave printed reports unattended. If the system shows a preliminary or unvalidated report, follow policy; do not present it as final.

## Delay and exception handling

Examples requiring referral include a missing request, unmatched patient identity, duplicate order, collection status not updated, request rejected by the laboratory, system outage, report not released within the department's target, or a notification that requires urgent clinical escalation. Record what happened, when, whom you contacted and the next agreed administrative action. Avoid speculation about the cause.

## Practice activity

Use six fictional requests to practise tracking. Two are delayed, one has an identity mismatch, one is marked rejected by the laboratory, one is validated and one has a critical-result escalation notification from an authorised professional. State the correct administrative action for each without interpreting any result.

---

# Lesson 4 — Radiology Scheduling, Preparation and Report Tracking

**Suggested time:** 2 hours

## Imaging services and scheduling

Radiology departments may provide X-ray, ultrasound, CT, MRI and other modalities. The request must come from an authorised source. The operator checks the administrative record, modality name, requesting department, patient identifiers and appointment availability. The operator must not choose a modality, substitute an investigation or change clinical priority.

![Radiology appointment and report workflow](../../assets/images/radiology-appointment-workflow.svg)

Scheduling may depend on equipment availability, staff availability, inpatient or outpatient location, urgency as entered by the clinician, and department-specific preparation requirements. Enter the appointment exactly as confirmed by the radiology department. Provide the patient only the current approved instructions for that investigation. If the instruction is missing, conflicting or unclear, refer the patient to radiology or the ordering clinician.

## Preparation instructions and safety screening

Some investigations have preparation requirements or safety screening steps. These may relate to food or drink, medicines, previous procedures, implants, pregnancy possibility, allergies, kidney function or other clinical factors. The operator must never independently assess these factors, advise a patient to stop medication, decide whether contrast is suitable, or clear a patient for imaging. Use only approved patient-facing wording and direct questions to trained radiology staff.

Radiation protection and MRI safety are specialist responsibilities. Never bypass a screening step, enter a controlled area without permission, or reassure a patient that a device or implant is safe. Escalate questions to authorised personnel.

## Appointment changes and missed appointments

Record cancellations, rescheduling and non-attendance using the correct system status and reason category where authorised. Confirm the revised appointment with the department before informing the patient. Do not delete the original record or conceal a missed appointment. Where an inpatient is being sent for imaging, coordinate the approved transport and ward communication pathway; clinical readiness and transfer decisions remain with responsible staff.

## Imaging report tracking

Track whether the study is scheduled, attended, completed, awaiting interpretation, validated and released according to the system's workflow. An image being acquired does not mean a report is ready. Do not interpret images or offer a preliminary explanation. Route report enquiries and clinical concerns to the radiology department or responsible clinician.

## Practice activity

Prepare a fictional appointment list for five patients across two modalities. Include confirmed slot, location, approved preparation note, contact status and exception field. Add one reschedule, one missing instruction and one patient question requiring referral. Explain the safe administrative response.

---

# Lesson 5 — Integrated Diagnostic Coordination, Privacy and Job Readiness

**Suggested time:** 2 hours

## Coordinating across departments

Patients may have several investigations during one encounter. A coordinator needs a clear view of what has been requested, which department owns the next step, what status is officially recorded and whether an administrative follow-up is due. A dashboard or register should not replace the source system or clinical hand-off.

![Integrated diagnostic coordination and escalation](../../assets/images/diagnostic-coordination-handoffs.svg)

Use a structured hand-off: identify the patient using approved identifiers; state the request reference and department; describe the recorded status and timestamp; explain the administrative question or delay; state whom you contacted; and record the next action and owner. Share only the minimum necessary information with authorised recipients.

## Privacy and information security

- Access only records required for your assigned task.
- Verify identity and authority before discussing appointments or reports.
- Keep screens locked when leaving the workstation.
- Never share passwords or use another employee's login.
- Do not discuss patient investigations in public waiting areas.
- Do not use personal messaging, email or cloud storage for patient information.
- Check recipients and attachments before using an approved communication channel.
- Follow retention, printing, disposal and breach-reporting procedures.

## Downtime and recovery

If the LIS, RIS or HMIS is unavailable, notify the designated supervisor or IT/helpdesk according to policy. Use only approved downtime forms and registers. Record the minimum required details securely, maintain a traceable sequence, and enter or reconcile records after restoration only under the authorised recovery procedure. Never invent results, backdate actions or use an unofficial spreadsheet containing identifiable patient data.

## Service communication

Use calm, factual language. Give only confirmed information: “The system currently shows the request as received by the laboratory at the recorded time. The laboratory team can confirm the next step.” Avoid promises about report timing unless the department has confirmed them. Do not speculate about clinical reasons for delay.

## Integrated practical project

Create a fictional diagnostic coordination desk for one working day. Include:
- A request register with 10 fictional patient training IDs and encounter references.
- Six laboratory requests and four imaging requests.
- Correct department, request reference, official status, timestamp and next administrative owner.
- One duplicate-looking request requiring clarification, one identity mismatch, one delayed report, one rescheduled scan and one critical-result escalation notification from an authorised laboratory professional.
- A hand-off log recording contact, time, recipient role and next action.
- A privacy and access checklist.

Assessment is based on correct identity matching, accurate transcription, traceable status updates, appropriate escalation, privacy and respect for clinical boundaries. A learner fails the safety-critical portion if they invent an order, alter a clinical priority, interpret a result, bypass screening or release information to an unauthorised person.

## Knowledge assessment

### Multiple-choice questions

1. Who may authorise a diagnostic investigation?  A. Any receptionist  B. An authorised clinician under hospital policy  C. The patient-record operator  D. The cashier
2. What should you do if two patient records appear similar?  A. Choose the first  B. Merge them  C. Stop and follow identity-resolution procedure  D. Use the newest name
3. What is an accession number used for?  A. Staff payroll  B. Tracing a laboratory request or specimen  C. Bed allocation  D. Cash reconciliation
4. A collection status is still pending. What is the safest action?  A. Mark collected  B. Ask the patient to collect it  C. Direct to designated staff and follow the official workflow  D. Delete the request
5. Who decides whether a specimen is suitable?  A. Computer operator  B. Laboratory professional  C. Security guard  D. Cashier
6. A patient asks whether a result is dangerous. You should:  A. Interpret the value  B. Compare it with a website  C. Refer to an authorised clinician  D. Guess from the status
7. A laboratory professional notifies you of a critical-result escalation. You should:  A. Wait until shift end  B. Follow the immediate approved escalation pathway  C. Tell other patients  D. Change the result
8. A validated report is ready. Before release you must:  A. Verify identity and access permission  B. Send it to any phone number  C. Leave it at reception  D. Post it in a group
9. Who determines imaging modality?  A. Operator  B. Patient transporter  C. Authorised requester / clinical pathway  D. Cashier
10. A patient asks whether an implant is safe for MRI. You should:  A. Reassure them  B. Search social media  C. Refer to trained MRI safety staff  D. Cancel the request yourself
11. Preparation instructions are unclear. You should:  A. Invent simple instructions  B. Ask radiology or ordering clinician for clarification  C. Ignore them  D. Copy an old patient's instructions
12. An imaging study is completed but no report is released. This means:  A. The operator should interpret images  B. The report workflow may still be pending  C. The patient is cleared  D. The request is invalid
13. During system downtime, use:  A. Personal notes app  B. Unofficial cloud spreadsheet  C. Approved downtime process  D. Another person's login
14. What should a hand-off include?  A. Rumours  B. Patient identifiers, reference, status, time, recipient and next action  C. Diagnosis guesses  D. Password
15. What is the best privacy practice?  A. Share login for speed  B. Discuss reports in public  C. Access only records needed for assigned work  D. Photograph the screen

### Short-answer questions

1. Explain the administrative role of a diagnostic centre computer operator.
2. List six administrative fields to check when registering a diagnostic request.
3. Explain why patient identity must be matched before saving a request.
4. Describe how an accession reference supports traceability.
5. What should an operator do when a specimen mismatch or concern is noticed?
6. Explain the difference between a completed test and a validated, released report.
7. Describe the correct response to a critical-result escalation notification.
8. List five safe steps for coordinating an imaging appointment.
9. What should an operator do when preparation instructions are unclear?
10. Describe how to document a delayed report and hand it over safely.
11. Give four privacy controls for diagnostic records.
12. Explain how approved downtime records should be handled after system restoration.
13. Why must an operator avoid interpreting laboratory or imaging results?
14. Describe the contents of a useful diagnostic hand-off.
15. Give an example of a service response that is factual but does not make a clinical promise.

## Interview preparation

**Q: What would you do if a patient says their report is delayed?**  
Check the official status and timestamp, contact the responsible department through the approved channel, document the follow-up and communicate only confirmed information. Do not speculate about the result or promise an unconfirmed release time.

**Q: What if the patient name on a request differs from the HMIS record?**  
Stop the transaction, do not guess or edit clinical details, and follow the hospital's identity-resolution and correction process with the authorised department.

**Q: Can a computer operator explain a laboratory report?**  
No. The operator can assist with approved report access and direct medical questions to an authorised clinician.

**Q: What if a critical-result notification is received?**  
Follow the hospital's immediate escalation pathway, contact the designated clinical recipient, and document the notification and hand-off as required. Do not interpret the result.

**Q: What makes diagnostic coordination reliable?**  
Correct identity matching, accurate records, current status, timely follow-up, privacy, clear hand-offs and strict respect for clinical responsibilities.

## Chapter summary

Diagnostic coordination connects authorised requests, patient identity, laboratory and imaging workflows, appointment management, report release and communication. The operator's value lies in accurate administrative records and dependable hand-offs—not in clinical judgement. Use official system statuses, approved instructions and documented escalation routes. When uncertain, stop and refer to the responsible professional.

## Learner self-check

- [ ] I can describe the diagnostic patient journey.
- [ ] I can match patient and encounter identifiers without guessing.
- [ ] I can register and track an authorised request.
- [ ] I understand laboratory status terms and the limits of my role.
- [ ] I can coordinate an imaging appointment using approved instructions.
- [ ] I can route critical-result notifications promptly under policy.
- [ ] I can track reports without interpreting them.
- [ ] I can protect diagnostic information and complete a safe hand-off.

**Training note:** All names, identifiers, requests and scenarios in this chapter are fictional. Facility SOPs, applicable law, accreditation requirements and instructions from authorised clinical professionals take precedence.