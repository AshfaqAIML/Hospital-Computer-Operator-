# Chapter 10 — Medical Records, Patient Confidentiality and Data Security

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 10 of 12 | **Duration:** 12 hours | **Level:** Beginner to entry-level  
**Prerequisites:** Chapters 01–09 | **Training data:** Fictional examples only  
**Answer key:** [Open the separate explained answer key](../answer-keys/Chapter-10-Medical-Records-Patient-Confidentiality-and-Data-Security-Answer-Key.md)

## Chapter introduction

Medical records support continuity of care, communication among authorised professionals, administration, reporting and accountability. They may include registration details, clinical notes, prescriptions, investigation reports, consent forms, discharge summaries, billing records and correspondence. Records may exist in electronic systems, paper files, images or approved hybrid workflows.

A hospital computer operator has a responsibility to handle information accurately and confidentially. Having technical access to a record does not mean that every use is permitted. Access must be connected to an assigned task, role, purpose and hospital policy. A careless disclosure, incorrect patient match, shared password or lost document can expose sensitive information and undermine patient trust.

This chapter teaches administrative record management and information-security habits. It is not legal advice and does not replace the hospital's privacy policy, records-retention schedule, applicable Indian law, professional rules or instructions from the designated privacy, medical-records or information-security officer. Requirements can vary by organisation and record category.

**Professional boundary:** Operators must not alter clinical content, backdate entries, delete or conceal records, decide clinical consent capacity, interpret notes, or disclose records based only on a verbal request. Corrections, disclosures, retention exceptions and incident responses must follow authorised procedures.

## Learning objectives

By the end of this chapter, learners should be able to:
1. Explain the purpose, types and lifecycle of medical records.
2. Distinguish administrative data from clinical information and identify common record categories.
3. Apply accurate patient identification and record-linking practices.
4. Explain confidentiality, privacy, consent and authorised disclosure at an administrative level.
5. Use role-based access and least-privilege principles.
6. Handle paper files, printed reports, scanned documents and electronic records securely.
7. Recognise phishing, social engineering, malware and unsafe data-sharing practices.
8. Describe backup, downtime, retention, archival and approved disposal controls.
9. Recognise a suspected privacy or security incident and report it promptly.
10. Complete a fictional medical-records desk exercise and demonstrate safe professional judgement.

## Key terms

| Term | Meaning |
|---|---|
| Medical record | Information created or maintained about a patient's care and related administration |
| EHR / EMR | Electronic health/medical record system; exact usage varies by organisation |
| MRD | Medical Records Department |
| UHID | Unique hospital identifier assigned under facility policy |
| Encounter | A particular visit, admission or episode of service |
| Confidentiality | Duty to protect information from unauthorised access or disclosure |
| Privacy | Appropriate handling of a person's information and choices under applicable rules |
| Consent | Permission obtained through an approved process for a defined purpose |
| Authorised disclosure | Sharing information with a verified recipient who has a valid basis and permission |
| Role-based access | Permissions assigned according to a user's job role |
| Least privilege | Giving only the access needed to perform assigned duties |
| Audit trail | System record of access, entry, changes or other actions |
| Data breach | A security incident involving unauthorised access, disclosure, alteration, loss or destruction of data |
| Retention schedule | Approved rule describing how long records are kept and what happens afterwards |
| Archive | Controlled storage for records no longer used routinely but still required to be retained |
| Secure disposal | Approved destruction or deletion that prevents unauthorised recovery or access |
| Phishing | Deceptive communication intended to obtain information or cause unsafe action |
| Social engineering | Manipulation intended to bypass normal security or verification |
| Encryption | Protection that makes data unreadable without an appropriate key |
| Backup | Protected copy used to support recovery after loss or damage |

---

# Lesson 1 — Medical Records: Types, Purpose and Lifecycle

**Suggested time:** 2 hours

## Why medical records matter

A reliable record helps authorised professionals understand what has happened during a patient's care and supports coordination between departments. It also supports approved administrative functions such as registration, appointment management, billing, audit, quality review and statutory reporting. Incomplete, duplicated or misfiled records can create confusion and delay.

The operator's contribution is careful identity matching, accurate data entry, correct filing, traceable document movement and controlled access. A computer operator is not responsible for deciding what a clinical note should say or whether a clinical statement is correct.

![Medical record lifecycle](../../assets/images/medical-record-lifecycle.svg)

## Common categories of hospital records

| Category | Examples | Administrative handling |
|---|---|---|
| Registration | UHID, demographics, contact details | Match identity and update only authorised fields |
| OPD | Visit details, appointment and referral records | Link to the correct encounter |
| IPD | Admission, ward movement and discharge administration | Preserve authorised dates and location history |
| Clinical | History, examination notes, diagnosis, treatment plan | Route to authorised clinical staff; do not edit |
| Diagnostic | Laboratory and imaging requests and reports | Link to the correct patient and encounter |
| Medication | Prescriptions and administration records | Protect and route; do not modify clinical instructions |
| Consent | Signed or electronically recorded consent documents | Check presence only as assigned; do not determine validity |
| Financial | Bills, receipts, payer records | Follow finance access and retention rules |
| Correspondence | Referrals, certificates, authorised letters | Verify recipient and release authority |
| Audit and quality | Access logs, incident reports, approved review records | Restrict access and preserve integrity |

## The record lifecycle

A record may be created, identified, verified, entered, reviewed by the responsible professional, stored, accessed for an authorised purpose, updated through an approved process, archived and eventually disposed of under an approved schedule. Different record types have different lifecycles. Some records are linked across systems; others remain in a controlled paper file.

1. **Creation:** Information is captured through an authorised workflow.
2. **Identification:** The record is linked to the correct patient and encounter.
3. **Verification:** Required administrative fields are checked; clinical review remains with clinicians.
4. **Storage:** The record is saved in the approved system or secure physical location.
5. **Use:** Access is limited to a legitimate assigned task.
6. **Amendment:** Corrections follow a controlled process that preserves the original audit history where required.
7. **Retention and archive:** Records remain available for the period and purpose set by applicable policy.
8. **Disposal:** Records are destroyed or deleted only after approval and in the prescribed secure manner.

## Patient identifiers and record matching

Use the identifiers required by the facility, such as UHID plus another approved identifier. A name alone may be insufficient because names can be similar, misspelled or changed. Date of birth, contact details and other fields may support matching, but follow the hospital's exact identity-verification policy. Never merge two records because they appear similar. Never create a second record simply to get past a warning.

If information conflicts, pause the transaction and contact the authorised registration or MRD supervisor. Record the discrepancy and resolution according to policy. Do not overwrite a demographic or clinical field merely to make the screen accept an entry.

## Corrections and amendments

Records must remain trustworthy. If an administrative field is wrong, use the authorised correction workflow, state the reason where required, and retain the audit trail. Do not erase a previous entry, backdate a correction, use another employee's login or edit a clinician's note. If a clinical entry appears incorrect, route it to its author or designated clinical authority.

## Practical exercise

Using fictional training records, match ten record cards to ten encounter summaries. Include two near-duplicate names, one date-of-birth discrepancy and one missing UHID. Mark each as matched, paused for verification or referred. Explain why a name-only match is unsafe.

---

# Lesson 2 — Confidentiality, Privacy, Consent and Disclosure

**Suggested time:** 2 hours

## Confidentiality in daily hospital work

Patient information must be protected from people who do not have an authorised reason to see it. A patient may be known to a staff member, neighbour, relative or public figure; familiarity does not create permission to access or discuss the record. Curiosity, convenience and personal relationships are not valid work purposes.

![Confidentiality decision pathway](../../assets/images/confidentiality-disclosure-pathway.svg)

Confidentiality applies to conversations, computer screens, printouts, telephone calls, messaging, email, photographs, shared folders and physical files. A patient name on a visible queue screen may also reveal information in a public area. Use privacy screens or positioning controls where provided and avoid calling out unnecessary details.

## Privacy, consent and authorisation are not the same

- **Privacy** concerns appropriate handling of personal information and the individual's rights under applicable rules.
- **Confidentiality** is the duty not to disclose information improperly.
- **Consent** is permission obtained through the approved process for a defined activity.
- **Authorisation** is the organisation's confirmation that a staff member or recipient may perform a particular action or receive particular information.

An operator should not assume that a relative is automatically entitled to a report, that a caller is the patient, or that a person's presence in the hospital authorises access to their file. Verify identity, authority, purpose and the approved disclosure pathway. When unsure, refer to the MRD/privacy officer or supervisor.

## Handling requests for records

Requests may come from patients, representatives, insurers, employers, police, courts, other hospitals or government bodies. Each may require a different verification and approval process. The operator should receive and route the request, check that required fields and supporting documents are present if this is part of the role, and avoid releasing information until the designated authority approves it.

Do not decide legal entitlement, interpret a court document or make exceptions to policy. Do not promise that a record will be released immediately. Use a neutral response: “I can receive your request and direct it to the authorised records team. They will confirm the verification and approval requirements.”

## Minimum necessary disclosure

Share only the information needed for the approved purpose, with the verified recipient, through an approved channel. Do not send an entire file when a specific approved document is requested. Check every recipient, attachment, page and identifier before dispatch. Avoid discussing patient details in lifts, cafeterias, corridors or public waiting areas.

## Consent documents

Consent forms may be part of the record. The operator may check whether a required document is present or route it to the responsible team, but must not decide whether the patient understood the procedure, had capacity, was properly informed or gave legally valid consent. Questions about consent must go to the authorised clinical or administrative officer.

## Practical exercise

Role-play four requests: a patient asking for their own report, a relative requesting a file, an insurer requesting records, and a caller claiming to be a police officer. For each, identify what can be received, what must be verified, who approves release and what should be recorded. Do not invent a universal legal rule.

---

# Lesson 3 — Access Control, Passwords and Secure Workstations

**Suggested time:** 2 hours

## Role-based access and least privilege

A user account should provide access appropriate to the employee's assigned duties. Registration staff may need demographic and appointment functions; an MRD user may need record-indexing functions; a cashier may need billing functions. The exact permissions are configured by the hospital. Staff must not request broad access merely because it is convenient.

![Role-based access model](../../assets/images/role-based-access.svg)

Use only your own assigned account. Never share passwords, OTPs, smart cards or session tokens. Do not sign in using a colleague's credentials, even if a supervisor verbally asks you to. If access is insufficient, request the correct permission through the formal process.

## Password and authentication habits

- Use a unique password according to organisational policy.
- Keep passwords and authentication codes private.
- Use multi-factor authentication where enabled.
- Do not write passwords on visible notes or store them in an unapproved document.
- Do not approve an authentication prompt you did not initiate.
- Report suspected account compromise promptly.
- Change credentials only through the approved process.

## Workstation security

Lock the screen whenever you step away, even briefly. Sign out at the end of the shift or when required by policy. Keep the operating system and approved security software updated through IT procedures. Do not install unapproved applications, browser extensions or remote-access tools. Do not connect unknown USB drives or personal devices to hospital systems.

Position monitors to reduce shoulder-surfing. Do not leave patient details visible to visitors. Clear print queues and collect documents promptly. Avoid saving patient data to local desktops, personal drives or removable media.

## Audit trails and accountability

Systems may record logins, record views, edits, printing, exports and other events. An audit trail helps investigate errors and inappropriate access. It is not a substitute for good behaviour. Never try to hide activity by deleting logs, using someone else's account or changing a timestamp.

If you open the wrong record, stop, close it, do not copy or disclose information, and report the event according to policy. Do not continue browsing out of curiosity.

## Practical exercise

Given a list of 15 workstation behaviours, classify each as safe, unsafe or requiring supervisor/IT clarification. Demonstrate locking a workstation, signing out, checking recipient details and reporting a suspicious login prompt in a simulated environment.

---

# Lesson 4 — Secure Paper, Scanned and Electronic Document Handling

**Suggested time:** 2 hours

## Paper record controls

Paper files need the same care as electronic records. Store them in approved cabinets or rooms with controlled access. Follow the local file issue and return register. Keep records in the correct sequence and location. Do not leave files on counters, in public corridors, inside vehicles or at an unattended printer.

![Secure document handling workflow](../../assets/images/secure-document-handling.svg)

When moving a file, use the approved cover or trolley and ensure it is delivered to the correct authorised recipient. Do not remove pages, write informal notes on original records or take photographs. If a page is missing or a file is damaged, report it and follow the MRD procedure.

## Scanning and indexing

Before scanning, check that the document belongs to the correct patient and encounter. Use the approved scanner and destination. Check page order, legibility, orientation and completeness without altering clinical content. Confirm that the image is attached to the correct record and category. If the scan is unreadable, incomplete or linked to the wrong record, stop and follow the correction process.

Use approved naming conventions. Avoid filenames containing unnecessary sensitive details. Never scan patient records to a personal email, personal cloud account or consumer file-sharing service.

## Electronic files and secure sharing

Use the approved EHR/HMIS, document management system or secure communication channel. Verify the recipient's identity and authority. Check that the attachment is the correct version and contains only the approved information. Use encryption or secure transfer options where required by policy. Do not use personal messaging groups, social media, public links or unapproved USB drives.

## Printing and disposal

Print only when necessary and permitted. Collect pages immediately, check the correct recipient and store them securely. Misprints and duplicate pages should be placed in approved confidential-waste containers or handled through the secure disposal process. Do not place patient documents in ordinary bins or leave them for general recycling.

## Practical exercise

Scan a set of fictional forms. Confirm patient training ID, encounter, page count, legibility, document category and destination. Intentionally include one wrong-patient page and one upside-down page; learners must stop, separate the error and follow the correction process rather than attaching it.

---

# Lesson 5 — Cybersecurity Threats, Backups and Downtime

**Suggested time:** 2 hours

## Common threats in a hospital environment

| Threat | Example | Safe response |
|---|---|---|
| Phishing | Email asks you to verify a password through an unfamiliar link | Do not click or enter credentials; report through the security channel |
| Social engineering | Caller claims to be IT and asks for an OTP | Refuse to share codes; verify using the official contact route |
| Malware | Unknown attachment or USB drive | Do not open or connect it; notify IT/security |
| Ransomware | Files become inaccessible and a payment message appears | Disconnect only as directed by incident policy; alert IT/security immediately |
| Shoulder surfing | Someone watches a password being typed | Shield entry and report suspicious behaviour |
| Misdelivery | Report sent to the wrong email address | Report immediately; do not attempt an unauthorised cover-up |
| Lost device | Laptop or storage device goes missing | Report promptly with details through the incident pathway |
| Unauthorised access | Staff member opens a record without a work purpose | Stop and report according to policy |

![Security incident response](../../assets/images/security-incident-response.svg)

## Backups and recovery

Backups support recovery from accidental deletion, hardware failure, cyberattack or other disruption. Backup frequency, storage location, encryption, access and restoration testing are managed by authorised IT personnel. Operators must not create unofficial copies of patient databases as a workaround.

Do not assume that a file is backed up because it appears on screen. Save work in the approved system and follow IT guidance. If a system is unavailable, use only the approved downtime process and minimum necessary paper records. Keep forms secure and reconcile them after restoration only under authorised instructions.

## Safe downtime procedure

1. Notify the designated supervisor or IT/helpdesk through the official route.
2. Confirm whether an approved downtime process has been activated.
3. Use only controlled forms or registers supplied for that purpose.
4. Record the required identifiers and transaction details accurately.
5. Keep completed forms in the designated secure location.
6. Do not use personal devices, messaging apps or informal spreadsheets.
7. After restoration, follow the authorised entry and reconciliation process.
8. Report any missing, duplicate or conflicting entries.

Never backdate a record to make it appear that an unavailable system was working. Preserve actual event times and the time of later entry according to the approved process.

## Practical exercise

Review six fictional incident cards: suspicious email, OTP request, wrong-recipient report, lost printout, unavailable HMIS and suspected malware. Identify the immediate safe action, reporting contact, information to preserve and actions that must not be taken.

---

# Lesson 6 — Retention, Archiving, Secure Disposal and Incident Reporting

**Suggested time:** 2 hours

## Retention and archival

Hospitals must follow applicable law and their approved records-retention schedules. Retention periods can differ by record type, patient category, age, clinical context, payer requirement, litigation hold or other condition. There is no single retention period that an operator should apply to every record.

The operator must not decide that a record is old and can be destroyed. Check the approved schedule and obtain required authorisation. Records subject to a legal hold, audit, investigation or other restriction must not be destroyed until the designated authority releases the hold.

![Record retention and disposal workflow](../../assets/images/record-retention-disposal.svg)

Archive records in approved locations with indexing, access controls, environmental safeguards and retrieval logs as required. When a record is requested from archive, document its movement and return. Preserve the chain of custody where the process requires it.

## Secure disposal

Paper records may require cross-cut shredding, pulping or an approved confidential-waste contractor. Electronic records may require authorised deletion, media sanitisation or destruction. The method depends on the record, storage medium and policy. Ordinary deletion, moving a file to a recycle bin or tearing a page in half may not be sufficient.

Only authorised personnel may approve and perform disposal. Maintain the required disposal register, certificate or witness record. Do not destroy records to make space, conceal an error or respond to an informal request.

## Recognising and reporting incidents

A suspected incident includes a lost file, wrong-patient attachment, misdirected email, unauthorised viewing, exposed password, suspicious login, malware alert, missing device or accidental public disclosure. Report promptly using the hospital's designated route. Do not wait to determine whether harm occurred.

Provide factual details: what happened, when it was noticed, what record or system may be involved, who was informed and what immediate containment steps were taken under policy. Do not speculate, blame colleagues, alter evidence or conduct your own investigation. Do not delete messages or files that may be relevant.

## Incident response principles

- **Stop:** Avoid continuing the unsafe action.
- **Protect:** Prevent further exposure only through authorised steps.
- **Report:** Notify the designated supervisor/privacy/security contact promptly.
- **Preserve:** Keep relevant evidence and timestamps intact.
- **Record:** Document facts using the approved incident process.
- **Cooperate:** Follow instructions from the authorised response team.

## Practical exercise

Complete a fictional incident report for a printed discharge summary left at the wrong desk. Include time discovered, document category, possible exposure, immediate action, reporting contact, evidence preserved and follow-up owner. Do not include real patient details.

---

# Integrated practical project — Medical Records and Information Security Desk

Create a simulated MRD desk for one working day using fictional data only. Your project must include:

- A record index with 12 fictional training IDs and encounter references.
- A paper-file issue/return register with staff role, time, destination and return status.
- A scanning checklist for six fictional documents.
- A request log for four record-access requests from different requester categories.
- A role-permission matrix with at least five job roles and example allowed/denied tasks.
- A secure workstation opening and closing checklist.
- A downtime log for two simulated system interruptions.
- An incident report for one wrong-recipient or misplaced-document event.
- A retention review list with a clear “refer for authorised review” status rather than invented retention periods.
- A hand-off note identifying unresolved tasks and their responsible owners.

**Assessment standard:** Accurate identity matching, minimum-necessary access, correct recipient verification, secure document movement, traceable entries, prompt incident reporting and respect for approval boundaries. A learner fails the safety-critical portion if they share credentials, disclose records without authority, alter clinical content, destroy records without approval or conceal an incident.

## Knowledge assessment

### Multiple-choice questions

1. What is the main purpose of a medical record? A. Public entertainment B. Support authorised care and related administration C. Staff gossip D. Advertising
2. A patient name matches but the UHID differs. What should you do? A. Merge records B. Choose the first record C. Stop and follow identity-resolution procedure D. Ignore the UHID
3. Does technical access automatically mean permission to view a record? A. Yes B. Only at night C. No; access must serve an authorised task D. Only for famous patients
4. A relative requests a report. You should: A. Hand it over B. Verify and route under the approved disclosure process C. Send it to their phone D. Ask another patient
5. What does least privilege mean? A. Everyone gets administrator access B. Only the access needed for assigned duties C. No passwords D. Shared accounts
6. A colleague asks for your password to finish a task. You should: A. Share it B. Send an OTP C. Refuse and direct them to their own authorised account D. Write it on paper
7. You open the wrong patient record. What is the safest action? A. Browse it B. Copy details C. Stop, close it and report as policy requires D. Hide the event
8. What should happen to a misprinted patient document? A. Ordinary waste bin B. Leave on printer C. Approved confidential disposal process D. Take home
9. A suspicious email asks for your password. This may be: A. Phishing B. A backup C. A discharge summary D. A tariff
10. Who sets the approved retention period? A. Individual operator B. Patient's neighbour C. Applicable requirements and authorised hospital schedule D. Printer
11. Can an operator destroy an old file because storage is full? A. Yes B. No; authorised retention and disposal process is required C. Only if it looks unimportant D. If no one asks
12. What is the correct response to a suspected data breach? A. Wait a week B. Delete evidence C. Report promptly through the designated pathway D. Post it online
13. During system downtime, use: A. Personal cloud spreadsheet B. Another employee's login C. Approved downtime forms and process D. Personal messaging
14. Before sending an approved report, check: A. Recipient identity and authority, attachment and channel B. Only the subject line C. Whether the recipient is a friend D. Nothing
15. What is an audit trail? A. A walking path B. A traceable record of system actions C. A staff timetable D. A billing tariff

### Short-answer questions

1. Explain why medical records are important to a hospital.
2. Name six categories of hospital records and give one example of each.
3. Describe the main stages in a medical-record lifecycle.
4. Why is a name-only patient match unsafe?
5. What should an operator do when demographic information conflicts?
6. Explain privacy, confidentiality, consent and authorisation in simple terms.
7. Describe the checks required before a record is disclosed.
8. What does minimum-necessary disclosure mean?
9. Explain role-based access and least privilege.
10. List six safe password or workstation practices.
11. Describe how a paper file should be issued, moved and returned.
12. List the checks required when scanning a document into an electronic record.
13. What is phishing, and how should an employee respond?
14. Explain safe use of downtime records and post-restoration reconciliation.
15. Describe the steps for reporting a suspected privacy or security incident.

## Interview preparation

**Q: A relative asks you to show a patient's file. What do you do?**  
I do not disclose it based on the relationship alone. I verify identity, authority and purpose through the hospital's approved process and refer the request for required approval.

**Q: You notice that a report was emailed to the wrong recipient. What do you do?**  
I report it immediately through the designated privacy/security pathway, preserve the relevant facts and follow authorised containment instructions. I do not conceal or independently delete evidence.

**Q: Can you correct a doctor's note if you notice a spelling mistake?**  
No. I refer it to the author or authorised clinical process. I do not alter clinical content.

**Q: What is least-privilege access?**  
A user receives only the system permissions needed for assigned duties, reducing unnecessary access and exposure.

**Q: How do you protect a paper file?**  
I verify the authorised recipient, record issue and return as required, keep the file in approved secure storage and never leave it unattended in public areas.

**Q: What would you do if the HMIS is unavailable?**  
I notify the designated supervisor or IT/helpdesk and use only the approved downtime procedure. I secure the forms and reconcile after restoration under authorised instructions.

## Chapter summary

Medical-record work depends on correct identity matching, accurate indexing, confidentiality, authorised disclosure, role-based access, secure paper and electronic handling, approved retention and prompt incident reporting. The operator must protect records without changing clinical content or making legal decisions. When unsure, pause and refer to the designated supervisor, MRD, privacy officer or IT/security team.

## Learner self-check

- [ ] I can explain the medical-record lifecycle and common record categories.
- [ ] I can match patient and encounter identifiers without guessing.
- [ ] I understand that access must be authorised and task-related.
- [ ] I can route a disclosure request without releasing records prematurely.
- [ ] I can protect passwords and workstation sessions.
- [ ] I can handle paper files and scanned documents securely.
- [ ] I can recognise phishing and social engineering.
- [ ] I know how to use the approved downtime process.
- [ ] I will not invent retention periods or destroy records without approval.
- [ ] I can report a suspected incident promptly and factually.

**Training note:** All names, identifiers and scenarios are fictional. Follow applicable law, the hospital's approved privacy and security policies, retention schedule, records-management procedures and instructions from authorised officers.
