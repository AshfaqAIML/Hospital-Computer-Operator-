# Chapter 07 — Hospital Management Information Systems (HMIS)

**Programme:** Hospital Computer Operator — Beginner to Job-Ready Training Programme  
**Chapter:** 07 of 12 | **Duration:** 14 hours | **Level:** Beginner to entry-level  
**Prerequisites:** Chapters 01–06 | **Training data:** Fictional examples only  
**Answer key:** [Open the separate explained answer key](../answer-keys/Chapter-07-Hospital-Management-Information-Systems-Answer-Key.md)

## Chapter introduction

A Hospital Management Information System (HMIS) is a coordinated information environment consisting of software, databases, devices, procedures and people. It supports hospital administration and operational information management. Depending on the facility and product, it may support patient registration, appointments, OPD encounters, admissions, bed management, billing, laboratory and radiology requests, pharmacy, inventory, medical records, reporting and administration.

An HMIS is not simply a computer screen or one application. It connects authorised users and workflows. A correct entry can help another department continue its work; an incorrect patient selection, duplicate record, wrong status or unauthorised disclosure can create operational, financial, privacy and safety risks.

This chapter is vendor-neutral. Screen names, modules, buttons, workflows, permissions, integrations and reports differ between hospitals. The hospital's approved SOP, configured system and supervisor instructions always take priority.

> **Professional boundary:** An administrative operator records and routes authorised information. The operator does not diagnose, prescribe, interpret results, triage, decide clinical priority, approve clinical orders or make treatment and discharge decisions.

## Learning objectives

By the end of this chapter, learners should be able to:
1. Define HMIS and distinguish it from a single module.
2. Describe common modules and the information they manage.
3. Explain patient master records, UHID, encounters and transaction references.
4. Follow a safe generic login-to-logout workflow.
5. Search, verify and select the correct patient record.
6. Explain how OPD, IPD, billing and diagnostic workflows connect.
7. Describe user roles, permissions and least-privilege access.
8. Recognise data-quality errors and describe safe correction practices.
9. Explain dashboards, operational reports and audit trails.
10. Apply privacy, password, workstation and printout safeguards.
11. Describe downtime and recovery responsibilities at an administrative level.
12. Complete a simulated HMIS administrative task using fictional data.

## Key terms

| Term | Meaning |
|---|---|
| HMIS | Hospital Management Information System supporting hospital information and operations |
| HIS | Hospital Information System; often used similarly or more broadly |
| Module | A functional part of a system, such as registration or billing |
| Patient master / MPI | Central patient identity record or master patient index |
| UHID | Unique Hospital Identification Number |
| Encounter | A particular episode of service, such as an OPD visit or IPD admission |
| Transaction | A recorded activity such as a bill, payment or test request |
| Role-based access | Permissions assigned according to a user's work role |
| Least privilege | Access limited to what is needed for assigned duties |
| Audit trail | Record of system access or changes, including user and time where configured |
| Interface | Connection that allows systems or modules to exchange information |
| Validation | A check that information meets defined rules |
| Duplicate record | More than one patient master record representing the same person |
| Data integrity | Information remains accurate, complete, consistent and protected from unauthorised change |
| Dashboard | Visual summary of selected operational information |
| Downtime | Period when a system or service is unavailable |
| Reconciliation | Comparing records to identify and resolve differences |
| MFA | Multi-factor authentication, an additional verification method beyond a password |

---

# Lesson 1 — HMIS Foundations and System Components

**Suggested time:** 2 hours

## What does an HMIS do?

An HMIS supports the collection, storage, retrieval, processing and controlled sharing of information required for hospital administration and service coordination. It helps departments work from linked records instead of relying only on disconnected registers.

Typical objectives include reducing repeated manual entry where safe, improving traceability, supporting patient flow, recording authorised financial transactions, coordinating diagnostic requests and producing operational summaries for authorised managers.

An HMIS does not automatically guarantee correct information. Output quality depends on accurate data entry, suitable configuration, user training, reliable integration and proper oversight.

## Common system components

| Component | Function | Example |
|---|---|---|
| Application | Provides screens and workflows | Registration screen |
| Database | Stores structured records | Patient master and encounters |
| User interface | Allows interaction | Search box and forms |
| Network | Connects approved devices and services | Hospital local network |
| Hardware | Provides access and printing | Desktop, server, scanner, printer |
| Identity service | Authenticates users and applies permissions | Individual operator login |
| Interfaces | Exchange information | Lab system receiving an authorised request |
| Procedures | Define how work is completed | SOP for demographic correction |
| People | Enter, verify, approve and use information | Operator, clinician, cashier, IT staff |

## Common HMIS modules

- **Patient registration:** patient master records, demographic information and identifiers.
- **Appointment and OPD:** appointment slots, visit registration, queue or token information and encounter administration.
- **IPD and bed management:** admission records, ward/bed location and administrative transfer status.
- **Billing and cashier:** authorised charges, invoices, receipts, refunds and reconciliation.
- **Laboratory:** authorised test requests, specimen tracking and result status.
- **Radiology:** imaging requests, scheduling and report availability.
- **Pharmacy:** prescriptions entered by authorised clinicians, dispensing records and stock.
- **Inventory and stores:** purchase, receipt, issue, stock balance and reorder information.
- **Medical records:** document indexing, retrieval, retention and authorised release workflows.
- **Administration and HR:** staffing, rosters and administrative records.
- **Reporting:** census, workload, revenue, turnaround and other permitted summaries.

Some modules contain clinical information. An administrative operator may only see a limited status or routing view. Do not open, interpret or change clinical content outside your assigned role.

![Overview of common HMIS modules and their relationships.](../../assets/images/hmis-module-map.svg)

## Patient master, encounters and transactions

The patient master contains identity and demographic information. An encounter records a particular visit or admission. A transaction records an activity such as an invoice, receipt or diagnostic request. These references serve different purposes.

![Illustrative relationship between a patient master and multiple encounters.](../../assets/images/hmis-patient-record-structure.svg)

A fictional patient may have UHID H-73018, an OPD encounter OPD-260701-044 and a later IPD admission ADM-260715-006. The UHID identifies the patient record; the encounter identifies a service episode. A patient may have several encounters while retaining the same UHID.

## Integrated versus separate systems

Some hospitals use one integrated product. Others use separate registration, laboratory, radiology, pharmacy and finance products linked through interfaces or manual reconciliation. Integration may reduce duplicate entry, but it creates dependencies: network failure, delayed updates, incorrect identifier mapping or a transaction that appears in one module but not another.

Never assume a task has completed merely because it was entered in one screen. Check the status or confirmation required by the SOP.

## Exercise 1

Classify each item as patient identity, encounter, location or transaction: UHID, OPD visit number, bed number, invoice number, admission number and receipt number. Explain why a bed number must not be used as a patient identifier.

---

# Lesson 2 — Login, Navigation and Safe Record Handling

**Suggested time:** 2 hours

## Before opening the system

1. Use only an approved workstation and network.
2. Check that the workstation is in a suitable private work area.
3. Use your own authorised account.
4. Never use another employee's account, even if offered.
5. Report unusual login prompts or unexpected security warnings.
6. Keep patient screens away from public view where possible.

## Safe generic session workflow

![Generic HMIS session workflow from sign-in to secure sign-out.](../../assets/images/hmis-session-workflow.svg)

1. Open the approved HMIS shortcut or address supplied by IT.
2. Enter your own credentials using the approved method.
3. Complete MFA if required.
4. Confirm that the displayed user role and facility context are correct.
5. Open only the module required for the assigned task.
6. Search using approved identifiers.
7. Review the minimum necessary information to confirm the record.
8. Enter or update only permitted fields from an authorised source.
9. Save and check the system confirmation or status.
10. Close the record and sign out when finished or when leaving the workstation.

This is a safe sequence, not a universal click-by-click guide. Screen layouts differ.

## Navigation concepts

- **Home page:** landing page after login.
- **Module menu:** functions available to the user.
- **Search field:** locates records using approved criteria.
- **Filter:** narrows a list by date, department or status.
- **Record view:** displays one patient, encounter or transaction.
- **Action button:** performs an operation such as save, submit, print or cancel.
- **Status indicator:** shows a workflow state.
- **Notification:** communicates an alert or system message.

Read labels carefully. Similar buttons can perform different actions. If a button or status is unclear, ask the supervisor or system support contact before using it.

## Save, submit, approve and close are different

- **Save** may store a draft or entered data.
- **Submit** may send a task to another user or queue.
- **Approve** is a controlled action reserved for an authorised role.
- **Close** may end an encounter or transaction and can be difficult to reverse.
- **Cancel** may void a task, appointment or transaction under a defined procedure.

Never click approve, close, cancel, refund, delete or overwrite simply to clear a warning. Confirm the meaning and authority first.

## Patient search and identity matching

Search using identifiers and matching rules approved by the hospital. A name alone may not uniquely identify a patient. Before selecting a record, compare the required identity details. If details conflict, stop and follow the identity discrepancy SOP. Do not guess, create a new record to bypass the mismatch, or merge records yourself unless specifically authorised and trained.

![Identity verification and record-selection decision process.](../../assets/images/hmis-identity-verification.svg)

## Duplicate patient records

Duplicates may arise from spelling differences, missing identifiers, hurried registration, changed contact details or incorrect search. They can split a patient's history across records and create billing or coordination problems.

Safe response:
1. Search according to policy before creating another record.
2. Do not independently merge or delete records.
3. Report suspected duplicates to the designated registration supervisor or master-patient-index team.
4. Provide only the minimum details required through an approved secure channel.
5. Continue after the authorised team resolves or instructs the workflow.
6. Verify the final record link according to the SOP.

## Common status labels

Labels vary but may include draft, pending, submitted, in progress, completed, cancelled, rejected, on hold or failed. A status is a system state, not proof that a clinical action occurred. If the status is unclear, consult the module guide or supervisor.

## Exercise 2

Using a fictional training environment, sign in with a training account, identify the modules visible to your role, locate a fictional patient by UHID, open the correct encounter and record its displayed status. Do not change data. Sign out and note unclear labels for discussion.

---

# Lesson 3 — Patient Registration, OPD and IPD Workflows

**Suggested time:** 2 hours

## Patient master workflow

1. Receive the registration request through the approved desk.
2. Search the patient master using approved criteria.
3. Compare identity details and resolve discrepancies through the proper route.
4. Create a new patient master only when the SOP confirms that no matching record exists.
5. Enter demographic fields from the authorised source.
6. Review spelling, dates and contact details.
7. Save and note the generated identifier.
8. Open the correct encounter type.
9. Verify date, department and encounter status.
10. Provide the reference or token through the approved process.

## OPD encounter

An OPD encounter may include department, clinician or clinic, appointment/arrival information, queue number, visit status and billing links. The operator must follow appointment and queue rules. The operator must not select a clinician or clinical priority based on personal judgement.

## IPD admission encounter

An IPD admission is a separate encounter linked to the patient master. The operator records authorised admission information and approved location details. Admission instructions and bed-allocation decisions must come from authorised staff.

## Updating demographic information

Before changing a field, confirm the requester's authority and approved evidence, check that the field is editable by your role, follow the correction workflow and preserve history as required. Do not overwrite a record because a spelling or date merely appears unusual. Escalate conflicts and possible identity errors.

## Encounter status and closure

A visit may show registered, arrived, in progress, completed or cancelled. Exact labels differ. Update a status only when the workflow and your role permit it. Do not mark a consultation complete because the patient has left the waiting area; follow the system's defined event and authorised process.

## Exercise 3 — Select the correct encounter

| Row | UHID | Encounter | Department | Status |
|---|---|---|---|---|
| A | H-73018 | OPD-260701-044 | Medicine OPD | Registered |
| B | H-73018 | OPD-260702-012 | Eye OPD | Completed |
| C | H-73081 | OPD-260701-045 | Medicine OPD | Registered |

A task instruction names UHID H-73018 and encounter OPD-260701-044. Identify the correct row. Explain why selecting row C based only on the similar number is unsafe.

---

# Lesson 4 — Department Modules and Information Exchange

**Suggested time:** 2 hours

## Billing and cashier

Billing may record authorised service charges, invoices, discounts, deposits, receipts, refunds and balances. Use approved tariffs, service codes and permission levels. Never invent a charge, alter a tariff, issue an unauthorised discount or process a refund without approval.

An invoice records charges billed or due. A receipt records money received. A balance is calculated according to the financial system's rules. If a cashier screen and payment terminal disagree, do not mark payment successful by assumption or create another payment. Follow reconciliation procedures.

## Laboratory

A laboratory workflow may include an authorised request, specimen collection, receipt, processing, validation by authorised laboratory staff and result release. Administrative operators may be able to view request or status information, but must not interpret, edit, validate or communicate clinical results outside their authority.

## Radiology

A radiology workflow may include an authorised imaging request, appointment or scheduling, examination status, image storage and report availability. The operator supports scheduling and administrative coordination. Clinical appropriateness and interpretation belong to authorised clinical professionals.

## Pharmacy

A pharmacy module may link an authorised prescription with dispensing, stock and billing records. An administrative operator must not create or change a prescription, substitute a medicine or advise a patient about dosage. Route prescription questions to the authorised prescriber or pharmacist.

## Inventory and stores

Inventory systems may track item codes, batches, expiry dates, quantities, receipts, issues and stock balances. Enter only approved transactions within assigned permissions. Do not adjust stock figures to hide a discrepancy; report mismatches and follow stock-verification procedures.

## Interfaces and hand-offs

![Illustrative exchange of administrative information between HMIS modules.](../../assets/images/hmis-module-handoffs.svg)

A hand-off should have a defined sender, receiver, reference, status and escalation route. When an item appears missing:
1. Confirm the correct patient and encounter.
2. Check the originating module's status and reference.
3. Check the destination module if your role allows.
4. Record the error message without exposing patient data in an unapproved channel.
5. Contact the designated support team or department.
6. Do not repeat a transaction unless the SOP confirms it is safe; duplicate orders or charges may result.

## Reconciliation example

A fictional invoice INV-260701-092 appears pending, while an approved payment terminal shows a successful transaction. Do not create another payment or force the invoice to paid. Preserve the transaction reference and follow the reconciliation SOP with the authorised cashier or finance supervisor.

## Exercise 4

For each case, identify the responsible module and safe response:
- A test request is not visible in the laboratory queue.
- A receipt is missing although the payment terminal reports success.
- A pharmacy stock count differs from the system balance.
- A radiology report is marked pending.
- An operator is asked to change a prescription dose.

---

# Lesson 5 — User Roles, Data Quality, Reports and Audit Trails

**Suggested time:** 2 hours

## Role-based access control

Users should receive access based on their job responsibilities. Roles may include registration operator, cashier, laboratory staff, pharmacist, clinician, medical-records officer, supervisor and system administrator. Actual roles and permissions depend on the facility.

Least privilege means a user receives only the access needed for assigned work. A registration operator should not need administrator rights for routine registration. A cashier must not use a clinician's account to view or modify clinical records.

Rules:
- Use your own account.
- Never share passwords or MFA codes.
- Do not leave an authenticated session open for another person.
- Request access through the approved supervisor/IT process.
- Report unexpected access, suspicious prompts or suspected account compromise.
- Do not bypass permissions.

## Data-quality dimensions

| Dimension | Question | Example problem |
|---|---|---|
| Accuracy | Is the value correct? | Incorrect date of birth |
| Completeness | Are required fields present? | Missing mandatory identifier |
| Consistency | Do records agree? | Different spelling across linked records |
| Timeliness | Was it entered at the appropriate time? | Delayed status update |
| Validity | Does it follow accepted rules? | Invalid date format |
| Uniqueness | Is there only one intended record? | Duplicate patient master |

## Data-entry checklist

Before saving, check the correct patient and encounter; module and transaction type; required fields; dates and times; approved department or service code; duplicate risk; supporting instruction or reference; and final save confirmation/status.

## Correcting an error

Do not silently overwrite or delete an error. Follow the approved correction process. Depending on the system, correction may require a supervisor, reason code, amendment entry or audit note. Preserve traceability. Never change an entry to make a report look better.

## Dashboards and reports

A dashboard summarises selected indicators. Reports may support daily operations, staffing, workload, bed occupancy, appointment activity, billing reconciliation, diagnostic turnaround or inventory monitoring.

Before using a report, identify its title and purpose, date range and time zone, department/location filter, status inclusion rules, whether it is live or delayed, and whether you are authorised to view or export it.

### Worked report example

A fictional OPD report shows 120 registered encounters for one date: 95 completed, 15 cancelled and 10 pending. The totals reconcile: 95 + 15 + 10 = 120. Do not describe all 120 as completed consultations.

If the approved report defines completion rate as completed encounters divided by registered encounters:

Completion rate = (95 ÷ 120) × 100 = 79.17%

This is an illustrative administrative calculation, not a measure of clinical quality.

## Audit trails

An audit trail may record the user account, date/time, record or transaction affected, action performed, previous and new values, and reason or approval reference where configured. Never remove or manipulate audit history. If you make an error, report it and use the authorised correction process.

## Exercise 5

A monthly report contains 500 registered OPD encounters, 420 completed, 50 cancelled and 30 pending. Calculate the completion rate using the definition above. State two reasons to check the report date range and status definitions before comparing it with another month.

---

# Lesson 6 — Privacy, Security, Downtime and Recovery

**Suggested time:** 2 hours

## Patient information is confidential

Patient identity and health information must be accessed and shared only for authorised work. Privacy includes how staff speak, print, store, send and dispose of information.

Safe habits:
- Open only records needed for assigned work.
- Verify the identity and authority of a person requesting information.
- Use approved communication channels.
- Keep screens and printouts away from public view.
- Collect printouts immediately from shared printers.
- Do not photograph screens or records with a personal phone.
- Do not send patient information to personal email, messaging apps or cloud storage.
- Dispose of confidential waste using the approved process.
- Do not discuss patient details in public areas.

Follow applicable law and the hospital's privacy and records policies. This chapter is educational and does not replace legal advice or local policy.

## Password and workstation security

Use a strong, unique password according to policy and MFA where provided. Never write passwords on visible notes. Do not install unauthorised software or connect unknown USB devices. Lock the workstation before stepping away, sign out at the end of the session and report suspicious emails, pop-ups, links and unexpected login prompts. Do not disable security controls to make a task easier.

## Phishing and social engineering

A caller may claim to be a manager, IT technician or clinician and ask for a password, OTP or patient list. Do not provide credentials or bypass the normal process. Verify the request using the organisation's approved contact method and report suspicious attempts.

## Backups and recovery

Backups are managed by authorised IT or service teams. Operators should know the approved downtime contact, follow the current downtime form/register procedure, record only minimum necessary information in approved temporary records, keep downtime documents secure, avoid unofficial parallel databases, and enter or reconcile transactions after recovery only as directed.

Do not attempt server restoration, database repair or backup manipulation unless that is your authorised technical role.

## Downtime procedure

![Administrative actions during HMIS downtime and recovery.](../../assets/images/hmis-downtime-recovery.svg)

When HMIS is unavailable:
1. Confirm whether the issue is local or wider using the approved support route.
2. Inform the supervisor and IT/help desk.
3. Follow the hospital's approved downtime procedure.
4. Use only approved numbered forms or registers, if instructed.
5. Protect temporary records and restrict access.
6. Record time, reference and responsible staff as required.
7. When service returns, follow controlled reconciliation and data-entry steps.
8. Verify completion and report unresolved mismatches.

Never invent a downtime process. The hospital's documented procedure controls.

## Incident reporting

Report promptly if information is sent to the wrong recipient, a printout is lost or exposed, a record appears to belong to another patient, someone requests your password or MFA code, your account is used without your knowledge, a suspicious link is opened, a transaction is duplicated or changed incorrectly, or an outage affects assigned work. Do not conceal the incident or attempt an unauthorised fix.

## Exercise 6

A workstation is left logged in at a public-facing counter. What should you do? A caller asks you to read out a patient's details and gives a senior employee's name. What checks are required before disclosure? HMIS is down during a busy period. Which approved resources and people should you contact?

---

# Lesson 7 — Integrated HMIS Practical and Job Readiness

**Suggested time:** 2 hours

## Practical scenario

You are a trainee operator in a fictional hospital. Your supervisor provides an authorised training task involving a patient master and OPD encounter. Use only the fictional training environment and permissions provided.

| Field | Fictional value |
|---|---|
| Patient name | Amina Rahim |
| UHID | H-73018 |
| Date of birth | 12-03-1998 |
| Encounter | OPD-260701-044 |
| Department | Medicine OPD |
| Visit date | 01-07-2026 |
| Encounter status | Registered |
| Billing reference | INV-260701-092 |
| Payment status | Pending verification |

### Task A — Record verification
Search by UHID, confirm the matching patient master using required fields, open the specified encounter and verify department, date and status. Do not edit clinical information.

### Task B — Workflow tracing
Write a process note showing how the encounter may connect to billing and an authorised diagnostic request. Mark each hand-off and identify which department owns the next action.

### Task C — Status discrepancy
The billing reference is pending verification. Write safe next steps. Do not mark it paid or create another receipt.

### Task D — Privacy
Prepare a short handover message with only the minimum necessary administrative reference and task status. Do not include unnecessary personal or clinical information.

### Task E — Sign-out
Close the record, sign out and confirm that no printout or patient screen is left exposed.

## Practical competency checklist

| Competency | Pass criteria |
|---|---|
| Login | Uses own training account and approved authentication |
| Patient search | Selects the correct patient master using approved identifiers |
| Encounter selection | Opens the exact requested encounter |
| Data accuracy | Reads fields carefully and avoids unauthorised changes |
| Workflow awareness | Identifies the correct module and responsible department |
| Status handling | Does not assume completion or force a transaction |
| Privacy | Uses minimum necessary information and approved channels |
| Escalation | Routes mismatch or uncertainty to the designated person |
| Session security | Signs out and protects workstation/printouts |

## Job interview preparation

**What is an HMIS?**  
An HMIS is a hospital information environment supporting administrative and operational processes such as patient registration, appointments, admissions, billing, diagnostic coordination, records and reporting.

**What is the difference between UHID and an encounter number?**  
UHID identifies the patient master record. An encounter number identifies a particular visit or episode of service.

**Why should operators use individual accounts?**  
Individual accounts apply role permissions and support accountability through audit records. Shared accounts weaken security and traceability.

**What would you do if you found two possible records for the same patient?**  
Stop before creating another record, follow the identity-matching SOP and escalate the suspected duplicate to the authorised registration or master-patient-index team. Do not merge or delete records yourself.

**What if a payment status did not update?**  
Verify the transaction reference and status using approved sources, avoid repeating the payment, and follow the reconciliation procedure with the authorised cashier or finance supervisor.

**Can a computer operator interpret a laboratory result?**  
No. The operator may perform permitted administrative routing or status checks but must not interpret or validate clinical results.

**What is an audit trail?**  
A record of system activity or changes that supports accountability and traceability.

**What should you do during HMIS downtime?**  
Inform the supervisor and IT/help desk, follow the approved downtime procedure, secure temporary records and complete controlled reconciliation after recovery.

## Chapter summary

- HMIS supports connected hospital information and administrative workflows.
- Modules and screen names differ by product and facility.
- Patient master, encounter and transaction references identify different things.
- Correct patient selection and accurate data entry are essential.
- Each user must use an individual account with least-privilege access.
- Workflow status must be checked rather than assumed.
- Duplicate records and errors require authorised correction procedures.
- Reports require careful interpretation of dates, filters and status definitions.
- Audit trails support accountability and must not be manipulated.
- Patient information must be protected on screens, printouts and communication channels.
- Downtime and recovery must follow the hospital's documented process.
- Administrative operators do not make clinical decisions.

## Knowledge assessment

Answer without consulting the answer key.

1. Define HMIS in your own words.
2. Name six common HMIS modules and state one function of each.
3. Explain the difference between a patient master and an encounter.
4. Why is a UHID not the same as an admission number?
5. State five safe steps before saving a patient-related transaction.
6. What does least-privilege access mean?
7. Give three examples of data-quality problems.
8. Why should an operator not independently merge duplicate patient records?
9. What is an audit trail?
10. State two checks to make before exporting a report.
11. What should an operator do when a payment status and payment confirmation disagree?
12. What is the administrative role in a laboratory workflow?
13. Give four examples of confidential-information safeguards.
14. What should happen to downtime records after the HMIS becomes available?
15. Why must an operator not interpret or validate clinical results?

## Multiple-choice questions

1. Which item normally identifies the patient master record? A. Bed number B. UHID C. Invoice number D. Receipt number
2. Which item identifies one particular visit or service episode? A. Encounter number B. Printer ID C. Ward name D. User password
3. What is the safest response to a suspected duplicate patient record? A. Delete one record B. Merge immediately C. Escalate through the approved process D. Ignore it
4. What does least privilege mean? A. Everyone has administrator access B. Users receive only the access needed for their duties C. Passwords are shared D. All records are public
5. Which action is unsafe? A. Locking a workstation B. Signing out C. Sharing an OTP with a caller D. Reporting suspicious prompts
6. What does an audit trail support? A. Concealing edits B. Accountability and traceability C. Automatic diagnosis D. Unrestricted access
7. A receipt is a record of: A. Money received B. Clinical diagnosis C. Bed allocation D. Staff attendance
8. A pending laboratory status means the operator should: A. Interpret the result B. Change the result C. Follow permitted status/routing steps D. Tell the patient a diagnosis
9. If payment confirmation and HMIS status disagree, the operator should: A. Create another payment B. Force status to paid C. Follow reconciliation procedure D. Delete invoice
10. During downtime, an operator should: A. Invent a spreadsheet database B. Follow the approved downtime process C. Share credentials D. Disable security
11. Which is a data-quality dimension? A. Accuracy B. Decoration C. Screen brightness D. Font size
12. Before exporting a report, the operator should check: A. Date range and filters B. Personal preference only C. Desktop wallpaper D. Printer colour
13. Which action is appropriate when leaving a workstation? A. Leave the patient record open B. Lock or sign out according to policy C. Share the session D. Disable screen lock
14. Which role normally validates a clinical laboratory result? A. Any operator B. Authorised laboratory professional C. Visitor D. Cashier
15. A system module is best described as: A. A functional part of the HMIS B. A patient identifier C. A password D. A paper clip

## Instructor quality-assurance checklist

- [ ] Learner can explain HMIS and identify common modules.
- [ ] Learner distinguishes patient master, encounter and transaction references.
- [ ] Learner follows a safe generic session workflow.
- [ ] Learner describes patient search and duplicate-record escalation.
- [ ] Learner understands module hand-offs and status checks.
- [ ] Learner applies least privilege and protects credentials.
- [ ] Learner identifies data-quality issues and avoids unauthorised edits.
- [ ] Learner understands reports and audit trails.
- [ ] Learner describes privacy safeguards and downtime escalation.
- [ ] Learner completes the integrated practical without making clinical decisions.

**Completion standard:** The learner should correctly complete the practical task, achieve the institution's required assessment score and demonstrate safe privacy and escalation behaviour. The instructor or employer should set the passing score and local workflow criteria.

**End of Chapter 07.**
