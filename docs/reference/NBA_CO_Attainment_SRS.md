Software Requirements Specification (SRS)
NBA – Automated CO Attainment, CO–PO/PSO Attainment and Gap Analysis System
Proposed application architecture
 Role-based secure system


I recommend developing this as a centralised NBA Outcome-Based Education (OBE) Management System, rather than just an Excel automation tool.

The application should automate the complete workflow from faculty uploading internal assessment marks to generating course-wise CO attainment, programme-level PO/PSO attainment, gap analysis and NBA-ready reports.

There is one particularly important design requirement in your case:

External examination marks must be handled through a strictly segregated examination-branch module. Faculty, HoD, NBA coordinators and other academic users must not be able to access individual external marks or download the original external marks Excel file.

The system can calculate external CO attainment in the backend and expose only the permitted aggregate attainment results to academic users.

I suggest the following architecture and specifications.
## PART A – APPLICATION OVERVIEW

1. Application objectives
The application should achieve the following:
1. Automate internal CO attainment calculations.
2. Enable faculty to upload Excel files containing student marks, question-wise marks and CO mappings.
3. Enable the examination branch to upload external examination marks through a separate secure interface.
4. Calculate external CO attainment automatically without exposing individual marks to faculty.
5. Calculate final CO attainment based on configurable internal/external weightages.
6. Calculate course-wise CO–PO/PSO attainment.
7. Consolidate PO/PSO attainment across all courses in a B.Tech programme.
8. Support direct and indirect PO/PSO attainment.
9. Provide configurable attainment thresholds and targets.
10. Perform CO-wise and PO-wise gap analysis.
11. Record corrective actions and continuous improvement.
12. Generate NBA-ready reports, matrices and downloadable Excel/PDF documents.
2. Recommended technology architecture
### Proposed system architecture

FRONTEND – WEB APPLICATION

React.js / Angular + TypeScript

Faculty | Exam Branch | HoD | NBA Coordinator | Admin

HTTPS / REST APIs
BACKEND – APPLICATION SERVICES

Java Spring Boot / ASP.NET Core

Authentication | Role Management | Excel Processing | Attainment Engine | Reports

PostgreSQL
Academic data, mappings, marks, attainment

Secure file storage
Encrypted Excel uploads and reports

Calculation engine
CO, PO, PSO and gap calculations

Security and audit
RBAC, encryption and activity logs



Recommended technology stack
| Layer | Recommended technology |
| --- | --- |
| Frontend | React.js + TypeScript |
| UI framework | Material UI |
| Backend | Java Spring Boot |
| Database | PostgreSQL |
| Excel processing | Apache POI |
| Authentication | Institutional SSO / Keycloak |
| Authorization | Role-based and attribute-based access control |
| File storage | Encrypted private object storage |
| Charts | Apache ECharts / Recharts |
| Reports | Apache POI, JasperReports |
| API | REST API |
| Deployment | Institutional server / private cloud |
| Reverse proxy | Nginx |
| Containerisation | Docker |

Java Spring Boot is a suitable choice for an institutional application requiring multiple modules, secure APIs, role management and transaction processing. ASP.NET Core is also a viable alternative if your institution has a Microsoft technology ecosystem.
## PART B – USER ROLES AND ACCESS CONTROL

3. User roles
I recommend five primary user roles.
1. Super Administrator
System configuration, user creation, academic year and programme management.

2. Faculty
Internal marks upload, CO mapping, internal attainment and permitted course reports.

3. Examination Branch
External marks upload, validation, submission and secure processing.

4. HoD
Department-level attainment, course monitoring, gap analysis and improvement review.

5. NBA Coordinator
Programme-level CO–PO/PSO consolidation, indirect attainment, reports and SAR preparation.


#### 3.1 Role-wise access matrix

This is the proposed permission model.
| Function | Admin | Faculty | Exam branch | HoD | NBA coordinator |
| --- | --- | --- | --- | --- | --- |
| Create users | ✓ | – | – | – | – |
| Create courses | ✓ | – | – | – | – |
| Define COs | ✓* | ✓* | – | ✓* | View |
| CO–PO mapping | ✓* | ✓* | – | ✓* | View |
| Upload internal marks | – | ✓ | – | – | – |
| View internal marks | – | Own courses | – | Department policy | Aggregate |
| Upload external marks | – | – | ✓ | – | – |
| View external individual marks | – | – | ✓** | – | – |
| View external CO attainment | – | Own course | ✓ | ✓ | ✓ |
| Final CO attainment | – | Own course | – | ✓ | ✓ |
| Course-wise PO attainment | – | Own course | – | ✓ | ✓ |
| Programme-level PO attainment | – | – | – | ✓ | ✓ |
| Gap analysis | – | Own course | – | ✓ | ✓ |
| Action taken report | – | Own course | – | ✓ | ✓ |
| NBA reports | – | Own course | – | ✓ | ✓ |

\* Subject to the institution's approval workflow.

\** Examination branch access should be restricted to designated authorised examination personnel. If the requirement is that no user other than a specific exam custodian can view individual marks, implement a separate custodian permission as well.

Critical security decision: Faculty, HoD and NBA coordinators should receive only external CO attainment results, not student-wise external marks, question-wise external marks or the original external Excel file.

The backend calculation service can process the encrypted data without providing a marks-viewing interface to academic users.
## PART C – FRONTEND SPECIFICATIONS

4. Frontend module structure
The application should have separate dashboards depending on the login role.
#### 4.1 Super Administrator dashboard

dribbble.com


Features:
- Institution configuration.
- Academic year management.
- Department and programme management.
- B.Tech branch and semester configuration.
- Student master import.
- Faculty master import.
- Course allocation.
- User and role management.
- Attainment policy configuration.
- Target setting.
- Audit log access.
- System backup and restore monitoring.
#### 4.2 Faculty dashboard

versitylife.com


Faculty should see:
- Assigned courses.
- Academic year and semester.
- Section and student strength.
- Course outcomes.
- CO–PO mapping.
- Internal assessment upload.
- Excel upload validation.
- Internal CO attainment.
- External CO attainment as aggregate only.
- Final CO attainment.
- Course-wise PO/PSO contribution.
- Gap analysis.
- Action taken report.
Faculty workflow:
1. Login using institutional credentials.
2. Select academic year, semester, course and section.
3. Download the standard internal Excel template.
4. Fill student-wise marks and question-wise CO mapping.
5. Upload the completed Excel file.
6. View validation errors, if any.
7. Submit the file for processing.
8. View internal CO attainment.
9. After authorised external processing, view aggregate external CO attainment.
10. View final CO attainment and CO–PO attainment.
11. Enter gap analysis and corrective actions.

#### 4.3 Examination branch dashboard

apnaschool.site


This should be a completely separate module.

Features:
- Examination branch login.
- Course and semester selection.
- Examination session selection.
- External marks Excel upload.
- Question-wise marks validation.
- CO mapping verification against the approved examination blueprint.
- Student register number validation.
- Duplicate entry detection.
- Upload confirmation.
- Secure submission.
- Processing status.
- External CO attainment summary, if permitted by examination policy.
- Upload history and audit trail.
Restrictions:
- No faculty access to this dashboard.
- No HoD access to raw external marks.
- No NBA coordinator access to raw external marks.
- No API should return raw external marks to academic users.
- No original external marks Excel should be available through academic reports.
- No external marks should appear in browser logs, application logs or downloadable reports.
The examination branch should be able to correct or replace an upload only through a controlled amendment process with an audit trail.
#### 4.4 HoD dashboard

mastersoft.ai


The HoD dashboard should provide a department-wide overview.

Dashboard KPIs:
- Total number of courses.
- Courses with completed internal uploads.
- Courses with completed external processing.
- Courses with CO attainment below target.
- Courses with PO attainment below target.
- Courses requiring corrective action.
- Overall programme-level PO attainment.
- Semester-wise attainment comparison.
Possible visualisations:
1. CO attainment by course.
2. Internal versus external attainment.
3. Course-wise PO attainment.
4. PO-wise attainment across semesters.
5. Target versus actual attainment.
6. Previous academic year versus current academic year.
7. Gap analysis heatmap.
#### 4.5 NBA Coordinator dashboard

This module should consolidate the complete programme-level data.

Features:
- All course CO attainment.
- CO–PO/PSO mapping matrix.
- Course-wise PO/PSO contributions.
- Programme-level direct attainment.
- Indirect attainment.
- Overall PO/PSO attainment.
- Programme-level gap analysis.
- Continuous improvement records.
- NBA SAR report generation.
- Academic-year-wise comparisons.
## PART D – EXCEL UPLOAD SPECIFICATIONS

5. Internal marks Excel upload – Faculty module
This is the most important input mechanism because faculty should not manually enter marks into the application.

The application should generate a standard downloadable Excel template based on the course, COs and assessment structure.
#### 5.1 Proposed Excel workbook structure

The workbook should contain the following sheets:
Internal_Marks_Template.xlsx

**Sheet 1**

**Course Information**


Course code, semester, faculty, academic year, section and student list.


**Sheet 2**

**CO Master**


CO1, CO2, CO3 and corresponding descriptions.


**Sheet 3**

**Sessional 1**


Question-wise maximum marks, CO mapping and student marks.


**Sheet 4**

**Sessional 2**


Question-wise maximum marks, CO mapping and student marks.


**Sheet 5**

**Assessment Test 1**


Task/question-wise marks and CO mapping.


**Sheet 6**

**Assessment Test 2**


Task/question-wise marks and CO mapping.


**Sheet 7**

**Experiential Learning 1**


Rubric-wise marks and CO mapping.


**Sheet 8**

**Experiential Learning 2**


Rubric-wise marks and CO mapping.



#### 5.2 Example Excel structure – Sessional 1

| Register No. | Q1 (CO1) | Q2 (CO1) | Q3 (CO2) | Q4 (CO2) | Q5 (CO3) | Q6 (CO4) |
| --- | --- | --- | --- | --- | --- | --- |
| 24X01 | 4 | 5 | 4 | 3 | 4 | 5 |
| 24X02 | 3 | 4 | 5 | 4 | 3 | 4 |
| 24X03 | 5 | 5 | 4 | 5 | 5 | 4 |

The question-wise maximum marks and CO mappings should be available in the template header or in a separate protected question-mapping sheet.

For example:
| Question | Maximum marks | CO |
| --- | --- | --- |
| Q1 | 5 | CO1 |
| Q2 | 5 | CO1 |
| Q3 | 5 | CO2 |
| Q4 | 5 | CO2 |
| Q5 | 5 | CO3 |
| Q6 | 5 | CO4 |

The application must validate:
- Student register number.
- Course code.
- Assessment type.
- Question-wise maximum marks.
- CO mapping.
- Marks within permissible limits.
- Duplicate student records.
- Missing marks.
- Invalid data types.
- Unauthorised modifications to locked assessment definitions.
#### 5.3 Internal marks calculation engine

The backend should automatically calculate:
| Component | Maximum | Processing |
| --- | --- | --- |
| Sessional 1 | 30 | Store question-wise marks |
| Sessional 2 | 30 | Store question-wise marks |
| Sessional average | 30 | Average corresponding CO-wise marks |
| Assessment Test 1 | 5 | Store task-wise marks |
| Assessment Test 2 | 5 | Store task-wise marks |
| Assessment average | 5 | Average corresponding CO-wise marks |
| Experiential Learning 1 | 5 | Store rubric-wise marks |
| Experiential Learning 2 | 5 | Store rubric-wise marks |
| Experiential average | 5 | Average corresponding CO-wise marks |
| Internal total | 40 | Automatically calculated |

For example, for CO1:
\[
S_{CO1}=\frac{S_{1,CO1}+S_{2,CO1}}{2}
\]

\[
A_{CO1}=\frac{A_{1,CO1}+A_{2,CO1}}{2}
\]

\[
E_{CO1}=\frac{E_{1,CO1}+E_{2,CO1}}{2}
\]

\[
I_{CO1}=S_{CO1}+A_{CO1}+E_{CO1}
\]

The same calculation is performed for every CO and every student.

Important implementation detail: The Excel file should contain raw question-wise marks. Do not make the faculty manually calculate average marks or CO attainment in Excel. All calculations must happen in the backend.
6. External marks Excel upload – Examination branch module
This should be designed independently of the faculty upload module.
#### 6.1 External Excel template

The examination branch should receive a template with:
- Course code.
- Semester.
- Examination session.
- Academic year.
- Register number.
- Question-wise marks.
- Maximum marks.
- Question identifiers.
For example:
| Register No. | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 24X01 | 5 | 8 | 7 | 9 | 8 | 10 | 47 |
| 24X02 | 4 | 7 | 6 | 8 | 7 | 9 | 41 |
| 24X03 | 5 | 9 | 8 | 8 | 9 | 10 | 49 |

The question-to-CO mapping should be obtained from a pre-approved external examination blueprint.

Recommended workflow:
1. Faculty prepares the external question-wise CO mapping before the examination.
2. The mapping is submitted for approval and locked.
3. Examination branch uploads student-wise question marks.
4. Backend matches question IDs with the approved CO mapping.
5. Backend validates the uploaded marks.
6. External CO attainment is calculated.
7. Only aggregate external CO attainment is made available to authorised academic users.
This prevents faculty from accessing the examination marks while ensuring the question mapping is academically validated.
#### 6.2 External marks security architecture

### Restricted external marks zone


Examination branch login

Upload external marks Excel

Encrypted marks storage

Individual question-wise student marks

Isolated attainment calculation service

Calculates student-wise CO scores and aggregate CO attainment internally

Sanitised aggregate output

External CO1, CO2, CO3 attainment levels

Academic dashboard

Faculty / HoD / NBA coordinator see only permitted aggregate results

Conceptual separation of external marks from academic user interfaces and APIs.
#### 6.3 Security requirements

The following are essential:
| Security requirement | Implementation |
| --- | --- |
| Role-based access | RBAC with explicit deny rules |
| External marks database access | Restricted to exam service and designated exam custodians |
| Encryption at rest | AES-256 or equivalent approved encryption |
| Data transmission | HTTPS/TLS |
| Original Excel files | Private encrypted storage |
| Faculty API access | No external student marks endpoints |
| HoD API access | Aggregate data only |
| NBA coordinator API access | Aggregate data only |
| Audit trail | Log every upload, change and access |
| File download | Exam-branch-only permission |
| Backup | Encrypted backup with restricted access |
| Data retention | Institution-approved retention and archival policy |

An important security distinction: Hiding the external marks menu from faculty is not sufficient. The backend must enforce the restriction. The raw external marks should be protected at the database, storage, API and report-generation levels.

I would also recommend separate database schemas or an independently permissioned external-marks database, separate service credentials, and no general-purpose database access for academic roles.
## PART E – ATTAINMENT CONFIGURATION ENGINE

7. Configurable target setting
You specifically mentioned that targets should be changeable depending on institutional requirements.

I recommend developing a separate Attainment Policy Configuration Module.

The application must never hard-code attainment thresholds, weights or target levels.
#### 7.1 Configuration parameters

| Parameter | Example | Editable |
| --- | --- | --- |
| Number of COs | 5 | Yes |
| Maximum attainment level | 3 | Yes |
| CO marks target | 60% | Yes |
| Level 1 student threshold | 60% | Yes |
| Level 2 student threshold | 70% | Yes |
| Level 3 student threshold | 80% | Yes |
| Internal weightage | 40% | Yes |
| External weightage | 60% | Yes |
| Direct PO weightage | 80% | Yes |
| Indirect PO weightage | 20% | Yes |
| Course-wise PO aggregation method | Arithmetic mean | Yes |
| Programme-level aggregation method | Arithmetic mean | Yes |
| Target CO attainment | 2.0 | Yes |
| Target PO attainment | 2.0 | Yes |

These are illustrative initial values, not mandatory NBA settings.
#### 7.2 Target setting interface

The administrator should be able to configure different targets at different levels.
### Attainment policy configuration – sample

CO marks threshold
60%


CO attainment level thresholds
Level 1 – Students

60%


Level 2 – Students

70%


Level 3 – Students

80%


Internal / external weightage
Internal 40%
External 60%

Direct / indirect PO weightage
Direct 80%
Indirect 20%

Illustrative policy settings
A production implementation should validate that level thresholds are ordered correctly, the weights sum to 100%, and the policy is approved before activation.

#### 7.3 Policy version management

This is particularly important for NBA.

Suppose the institution changes the attainment policy in 2027–28.

The application should not overwrite the 2026–27 attainment calculations.

Instead:
- Policy Version 1: 2026–27.
- Policy Version 2: 2027–28.
- Policy Version 3: 2028–29.
Every attainment calculation should retain the exact policy version used.

The application should support:
- Effective academic year.
- Effective semester.
- Policy approval authority.
- Approval date.
- Previous and revised values.
- Change reason.
- Recalculation history.
A revised policy should not silently alter previously approved reports.
## PART F – BACKEND SPECIFICATIONS

8. Backend modules
I recommend the following service/module structure.
| Module | Main responsibility |
| --- | --- |
| Authentication Service | Login, password, SSO and sessions |
| User Management Service | Roles and permissions |
| Academic Master Service | Programmes, courses, semesters and sections |
| CO Management Service | Course outcomes |
| PO/PSO Management Service | Programme outcomes |
| Mapping Service | CO–PO/PSO and assessment–CO mappings |
| Internal Assessment Service | Faculty marks uploads |
| External Assessment Service | Secure examination marks uploads |
| Excel Processing Service | Excel parsing and validation |
| CO Attainment Engine | Internal, external and final CO calculations |
| PO Attainment Engine | Course-wise and programme-level PO calculations |
| Indirect Assessment Service | Survey processing |
| Gap Analysis Service | Target versus actual attainment |
| Continuous Improvement Service | Action plans and evidence |
| Reporting Service | Excel, PDF and SAR reports |
| Audit Service | User activities and change history |

9. Database design
I recommend PostgreSQL with relational database design.

The following are the principal entities.
| Table | Important fields |
| --- | --- |
| users | user_id, username, email, role_id, status |
| roles | role_id, role_name |
| departments | dept_id, dept_name |
| programmes | programme_id, programme_name |
| academic_years | year_id, year_name |
| semesters | semester_id, semester_number |
| courses | course_id, course_code, course_name, credits |
| course_offerings | offering_id, course_id, semester_id, year_id, section_id |
| students | student_id, register_no, programme_id |
| course_enrolments | student_id, offering_id |
| course_outcomes | co_id, course_id, co_number, description |
| programme_outcomes | po_id, programme_id, po_number, description |
| psos | pso_id, programme_id, pso_number, description |
| co_po_mappings | co_id, po_id, mapping_level |
| assessment_components | assessment_id, course_id, type, max_marks |
| assessment_questions | question_id, assessment_id, max_marks, co_id |
| internal_marks | student_id, question_id, marks |
| external_exam_blueprints | blueprint_id, course_id, exam_id, status |
| external_question_mappings | question_id, blueprint_id, co_id |
| external_marks | student_id, question_id, encrypted_marks |
| attainment_policies | policy_id, version, effective_year |
| attainment_thresholds | policy_id, level, student_threshold |
| attainment_results | course_id, co_id, assessment_type, result |
| po_attainment_results | course_id, po_id, result |
| surveys | survey_id, programme_id, survey_type |
| survey_responses | survey_id, respondent_id, po_id, score |
| gap_analysis | entity_id, target, actual, gap |
| improvement_actions | gap_id, action, owner, due_date, status |
| audit_logs | user_id, action, timestamp, entity_id |

The external marks tables should reside in a restricted schema or separate database, with database permissions that prevent ordinary academic application services from querying them.

Additional tables will be required for upload batches, file metadata, approvals, calculation versions, assessment attempts and report snapshots.
10. Calculation engine – backend logic
This is the core of the entire application.

It should work in a defined sequence.
#### Engine 1: Internal CO attainment

Input:
- Internal marks Excel.
- Course CO definitions.
- Assessment-wise question mapping.
- Approved attainment policy.
Processing:
1. Parse uploaded Excel.
2. Validate student register numbers.
3. Validate question-wise marks.
4. Match question IDs to COs.
5. Calculate sessional averages.
6. Calculate assessment-test averages.
7. Calculate experiential-learning averages.
8. Calculate student-wise CO marks.
9. Calculate percentage of students meeting the configured target.
10. Assign attainment levels.
11. Save the results with the policy version.
#### Engine 2: External CO attainment

Input:
- Examination branch Excel.
- Approved external question–CO blueprint.
- Student master.
- Approved attainment policy.
Processing:
1. Validate external upload.
2. Match register numbers.
3. Match question IDs.
4. Aggregate question-wise marks for each CO.
5. Calculate the student-wise CO percentage.
6. Count students meeting the target.
7. Calculate percentage achievement.
8. Assign attainment levels.
9. Save aggregate CO attainment.
10. Publish only the approved aggregate output.
#### Engine 3: Final CO attainment

\[
CO_{\text{final}}=
(w_i\times CO_{\text{internal}})
+(w_e\times CO_{\text{external}})
\]

Where:
- \(w_i\) = configured internal weight.
- \(w_e\) = configured external weight.
- \(w_i+w_e=1\).
#### Engine 4: Course-wise PO/PSO attainment

\[
PO_j=
\frac{\sum_i(CO_i\times M_{ij}/3)}
{N_j}
\]

Where:
- \(CO_i\) = final attainment of CO \(i\).
- \(M_{ij}\) = mapping level between CO \(i\) and PO \(j\).
- \(N_j\) = number of COs mapped to PO \(j\).
The institution should be able to select and document its approved aggregation method.
#### Engine 5: Programme-level PO/PSO attainment

\[
PO_{\text{direct}}=
\frac{\sum PO_{\text{course}}}
{\text{Number of contributing courses}}
\]

The contributing courses must be selected based on the approved curriculum and PO/PSO mapping.
#### Engine 6: Overall PO/PSO attainment

\[
PO_{\text{overall}}=
(w_d\times PO_{\text{direct}})
+(w_{id}\times PO_{\text{indirect}})
\]

Where the two weights are configurable.
#### Engine 7: Gap analysis

\[
Gap=Target-Actual
\]

The engine should generate a list of all COs, POs and PSOs that are below their targets.
## PART G – GAP ANALYSIS AND CONTINUOUS IMPROVEMENT MODULE

11. Gap analysis dashboard
This should be a dedicated module, not merely an additional column in the attainment report.
pedagogysuite.com


The dashboard should provide three levels of analysis.
#### 11.1 CO-level gap analysis

| CO | Target | Actual | Gap | Action required |
| --- | --- | --- | --- | --- |
| CO1 | 2.0 | 2.65 | -0.65 | No |
| CO2 | 2.0 | 2.35 | -0.35 | No |
| CO3 | 2.0 | 1.40 | 0.60 | Yes |
| CO4 | 2.0 | 0.55 | 1.45 | Yes |

#### 11.2 PO-level gap analysis

| PO | Target | Actual | Gap | Status |
| --- | --- | --- | --- | --- |
| PO1 | 2.0 | 2.34 | -0.34 | Achieved |
| PO2 | 2.0 | 1.90 | 0.10 | Gap |
| PO3 | 2.0 | 1.69 | 0.31 | Gap |

#### 11.3 Continuous improvement tracking

For every gap, the system should allow the faculty member to enter:
- Identified problem.
- Possible reason for low attainment.
- Corrective action.
- Action implementation date.
- Faculty responsible.
- Evidence uploaded.
- Review date.
- Next assessment result.
- Improvement status.
Suggested workflow:
1. System identifies CO/PO below target.
2. Faculty enters gap analysis.
3. HoD reviews and approves the proposed action.
4. Faculty implements the corrective action.
5. Supporting evidence is uploaded.
6. Next assessment cycle is processed.
7. System compares previous and current attainment.
8. HoD/NBA coordinator records improvement effectiveness.

A useful feature would be an automated reminder for pending corrective actions, with escalation to the HoD when the review date is missed.
## PART H – REPORTING AND EXPORT

12. Reports to be generated
The system should automatically generate the following reports.
| Report | Format | Access |
| --- | --- | --- |
| Internal marks summary | Excel/PDF | Faculty |
| Internal CO attainment | Excel/PDF | Faculty, HoD |
| External CO attainment summary | Excel/PDF | Faculty, HoD, NBA coordinator |
| Final CO attainment | Excel/PDF | Faculty, HoD, NBA coordinator |
| CO–PO mapping matrix | Excel/PDF | Academic users |
| Course-wise PO attainment | Excel/PDF | Faculty, HoD, NBA coordinator |
| Programme-level PO attainment | Excel/PDF | HoD, NBA coordinator |
| Indirect attainment | Excel/PDF | HoD, NBA coordinator |
| Gap analysis | Excel/PDF | Faculty, HoD, NBA coordinator |
| Continuous improvement report | Excel/PDF | Faculty, HoD, NBA coordinator |
| NBA SAR consolidated report | Excel/PDF | NBA coordinator |

External data restriction: The external marks report should never be included in a general NBA report. Only aggregate external CO attainment results should be included.

The application should support a downloadable consolidated report containing:
1. Course information.
2. CO statements.
3. CO–PO/PSO mapping.
4. Internal CO attainment.
5. External CO attainment.
6. Final CO attainment.
7. Course-wise PO/PSO attainment.
8. Gap analysis.
9. Corrective actions.
10. Continuous improvement evidence.
## PART I – API AND SYSTEM INTEGRATION

13. Suggested REST API structure
The backend should expose independent APIs for each module.
| API endpoint | Method | Purpose |
| --- | --- | --- |
| /api/auth/login | POST | User authentication |
| /api/users | GET/POST | User management |
| /api/programmes | GET/POST | Programme management |
| /api/courses | GET/POST | Course management |
| /api/cos | GET/POST | CO management |
| /api/pos | GET/POST | PO management |
| /api/mappings/co-po | POST | CO–PO mapping |
| /api/templates/internal | GET | Download internal template |
| /api/internal/upload | POST | Faculty internal marks upload |
| /api/internal/validate | POST | Validate internal Excel |
| /api/exam/upload | POST | Examination branch upload |
| /api/exam/validate | POST | Validate external marks |
| /api/attainment/internal | GET | Internal CO attainment |
| /api/attainment/external | GET | Aggregate external CO attainment |
| /api/attainment/final | GET | Final CO attainment |
| /api/attainment/course-po | GET | Course-wise PO attainment |
| /api/attainment/programme-po | GET | Programme-level PO attainment |
| /api/gap-analysis | GET | Gap analysis |
| /api/improvement-actions | POST | Corrective action submission |
| /api/reports | GET | Report generation |

These are proposed API contracts. The external endpoint must return only the aggregate information authorised for the requesting role. The raw external marks endpoints must not be part of the academic API gateway.
14. Important backend validations
The application must not accept an Excel file simply because the file format is correct.

Implement the following validations:

Academic validation
- Course must exist.
- Faculty must be assigned to the course.
- Academic year and semester must be active.
- COs must be approved.
- Assessment mapping must be complete.
- Assessment maximum marks must match the approved configuration.
Marks validation
- Marks must not exceed question maximum marks.
- Negative marks should be rejected unless explicitly supported by the examination scheme.
- Duplicate register numbers must be rejected.
- Missing marks must be flagged.
- Absent, withheld and malpractice cases must be handled according to the institutional examination regulations.
- Student records must be checked against course enrolment.
Upload validation
- Only approved templates should be accepted.
- The upload must be associated with a specific course offering and assessment.
- The system should identify duplicate uploads.
- Re-upload should require a reason and approval.
- Every upload must have a unique batch ID.
Calculation validation
- Internal and external weightages must total 100%.
- CO attainment thresholds must be in valid order.
- All assessment components must be accounted for.
- CO–PO mappings must be within the configured scale.
- PO aggregation must exclude unmapped courses/COs.
- Calculations must retain precision internally and apply documented rounding only for display.
## PART J – SECURITY, AUDITING AND NON-FUNCTIONAL REQUIREMENTS

15. Security requirements
For an institution-wide application, I would consider the following mandatory design requirements.
| Requirement | Specification |
| --- | --- |
| Authentication | Institutional SSO or secure login |
| Password storage | Strong salted password hashing if local authentication is used |
| Authorisation | RBAC + course-level access restrictions |
| External data isolation | Separate restricted database schema/service |
| Encryption | TLS in transit and strong encryption at rest |
| Audit logging | All uploads, downloads, changes and approvals |
| Session security | Secure session management and timeout |
| Excel security | File type validation, malware scanning and size limits |
| Database security | Least-privilege service accounts |
| API security | Authentication, authorisation and rate limiting |
| Backups | Encrypted and regularly tested backups |
| Data retention | Institution-approved policy |
| Report security | Role-specific report generation and access control |

A further important requirement: audit logs must not record actual external marks or contain copies of uploaded spreadsheets.

The external marks service should also prevent:
- Unauthorised SQL access.
- Bulk export by academic users.
- Direct object-storage access.
- Access through guessed URLs.
- Marks exposure through error messages.
- Marks appearing in browser developer tools through an incorrectly designed API.
- Unauthorised access through report downloads.
For a high-security deployment, consider dual approval for external marks uploads and amendments.
16. Non-functional requirements
| Parameter | Proposed specification |
| --- | --- |
| Availability | Target 99.5% or institution-approved SLA |
| Concurrent users | Initial design for 200–500 users |
| Scalability | Support additional departments and programmes |
| Performance | Standard dashboard responses within 3 seconds under normal load |
| Excel processing | Asynchronous processing for large uploads |
| Data integrity | Database transactions and validation |
| Auditability | Complete traceability of calculations |
| Maintainability | Modular backend architecture |
| Browser support | Current Chrome, Edge and Firefox |
| Accessibility | Keyboard navigation and readable contrast |
| Backup | Automated scheduled encrypted backups |
| Disaster recovery | Tested recovery procedures |

The proposed performance figures are engineering targets, not NBA requirements. They should be validated against the institution's actual student strength and infrastructure.
## PART K – RECOMMENDED DEVELOPMENT PHASES

17. Implementation roadmap
I would not recommend developing every feature simultaneously. Build the application in stages.
1. Phase 1 – Academic master and user management
   - Departments and programmes
   - Academic years and semesters
   - Courses and COs
   - PO/PSO master
   - CO–PO mapping
   - User roles and permissions
   Foundation
2. Phase 2 – Internal marks automation
   - Excel template generation
   - Faculty upload
   - Question-wise CO mapping
   - Excel validation
   - Internal CO attainment
   - Faculty dashboard
   Priority 1
3. Phase 3 – External marks secure module
   - Separate exam-branch login
   - External Excel upload
   - External marks isolation
   - Question-to-CO blueprint
   - External CO attainment
   - Aggregate-only output
   Security-critical
4. Phase 4 – Final CO and PO/PSO calculations
   - Internal/external weightage
   - Final CO attainment
   - Course-wise PO attainment
   - Programme-level PO attainment
   - Direct and indirect attainment
5. Phase 5 – Target setting and gap analysis
   - Configurable targets
   - Configurable attainment thresholds
   - Gap analysis
   - Corrective action workflow
   - Continuous improvement tracking
6. Phase 6 – Reports and NBA consolidation
   - Excel reports
   - PDF reports
   - CO/PO matrices
   - Programme-level dashboards
   - NBA SAR-ready exports
