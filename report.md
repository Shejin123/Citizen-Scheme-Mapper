# CITIZEN SCHEME MAPPER
## An AI-Powered Government Scheme Discovery and Grievance Redressal Platform

A Project Report submitted in partial fulfillment of the requirements for the award of the degree of

BACHELOR OF ENGINEERING
in
COMPUTER SCIENCE AND ENGINEERING

by

SHEJIN (CSE-A)  
[REGISTER NUMBER]

STELLA MARY'S COLLEGE OF ENGINEERING  
(An Autonomous Institution, Affiliated to Anna University)

April 2026

---

# BONAFIDE CERTIFICATE

This is to certify that the project report entitled "Citizen Scheme Mapper: An AI-Powered Government Scheme Discovery and Grievance Redressal Platform" submitted by SHEJIN to Stella Mary's College of Engineering, in partial fulfillment of the requirements for the award of the Degree Bachelor of Engineering in Computer Science and Engineering, is a bonafide record of work carried out by the candidate under our guidance and supervision. The contents of this report, in full or in part, have not been submitted to any other Institute for the award of any Degree.

SIGNATURE OF THE HEAD OF THE DEPARTMENT: ____________________

NAME: ____________________  
DESIGNATION: ____________________  
DEPARTMENT OF COMPUTER SCIENCE AND ENGINEERING

SIGNATURE OF THE SUPERVISOR: ____________________

NAME: ____________________  
DESIGNATION: ____________________  
DEPARTMENT OF COMPUTER SCIENCE AND ENGINEERING

Submitted for the B.E viva-voce examination held at Stella Mary's College of Engineering on __________.

INTERNAL EXAMINER: ____________________

EXTERNAL EXAMINER: ____________________

---

# ACKNOWLEDGEMENT

I express my sincere gratitude to all those who supported me in completing this project successfully.

I thank the Management, Principal, and Head of the Department of Computer Science and Engineering, Stella Mary's College of Engineering, for providing the required facilities and encouragement throughout the project period.

I place my heartfelt thanks to my guide for valuable technical guidance, continuous motivation, and constructive feedback at every stage of design, implementation, and evaluation.

I also thank faculty members, friends, and classmates for their suggestions and support during testing and documentation.

Finally, I thank my parents and family members for their constant encouragement and support.

---

# ABSTRACT

Government welfare schemes in India are large in number and diverse in eligibility criteria, but citizens often fail to identify suitable schemes due to fragmented information and non-personalized portals. This project proposes and implements Citizen Scheme Mapper, an AI-powered full-stack web platform that helps citizens discover, understand, and access relevant government schemes while providing an integrated grievance redressal mechanism.

The system uses role-based access for Citizen, Officer, and Admin users. A profile-driven rule engine evaluates citizen eligibility against dynamic scheme rules such as age, income, category, education, BPL status, and disability. To improve explainability and usability, the platform integrates a Large Language Model via Cerebras API for AI-based recommendation summaries, chatbot assistance, grievance categorization support, and document checklist generation.

The platform is implemented using React with TypeScript on the frontend and Node.js, Express, and MongoDB on the backend. Security is enforced through JWT authentication, role-based authorization, password hashing, request rate limiting, and secure HTTP middleware.

The implemented modules demonstrate improved accessibility to scheme information, transparent grievance tracking with SLA deadlines, and stronger administrative visibility through analytics dashboards. The project presents a practical, scalable, and citizen-centric e-governance solution.

Keywords: E-Governance, Welfare Scheme Recommendation, LLM, Rule-Based Eligibility, Grievance Redressal, JWT, MERN.

---

# TABLE OF CONTENTS

Note: Page numbers are to be finalized during final formatting/printing as per college template.

| CHAPTER | TITLE | PAGE NO. |
|---|---|---|
| - | ABSTRACT | iii |
| - | LIST OF TABLES | iv |
| - | LIST OF FIGURES | v |
| - | LIST OF SYMBOLS, ABBREVIATIONS AND NOMENCLATURE | vi |
| 1 | INTRODUCTION | 1 |
| 1.1 | Basics of e-Governance and Scheme Access | 1 |
| 1.2 | Basics of Citizen Scheme Mapper | 4 |
| 1.3 | Objective | 6 |
| 1.4 | System Requirements | 7 |
| 2 | LITERATURE REVIEW | 9 |
| 2.1 | Introduction | 9 |
| 2.2 | AI and Recommendation Literature | 10 |
| 2.3 | E-Governance and Grievance Literature | 15 |
| 2.4 | Security and Architecture Literature | 18 |
| 3 | PROPOSED SYSTEM | 22 |
| 3.1 | Overview | 22 |
| 3.2 | Block Diagram | 23 |
| 3.3 | System Description | 27 |
| 4 | SYSTEM TESTING | 34 |
| 4.1 | Introduction to Testing | 34 |
| 4.2 | Module Testing | 35 |
| 4.3 | Integration Testing | 40 |
| 5 | RESULT AND DISCUSSION | 44 |
| 6 | CONCLUSION AND FUTURE ENHANCEMENT | 50 |
| 6.1 | Conclusion | 50 |
| 6.2 | Future Enhancement | 52 |
| - | REFERENCES | 54 |
| - | APPENDICES | 58 |
| - | LIST OF PAPERS PUBLISHED (IF ANY) | 62 |

---

# LIST OF TABLES

| Table No. | Title | Page |
|---|---|---|
| Table 1.1 | Hardware Requirement | 7 |
| Table 1.2 | Software Requirement | 8 |
| Table 2.1 | Literature Survey Summary | 20 |
| Table 3.1 | Module Description | 30 |
| Table 4.1 | Module Test Cases | 36 |
| Table 4.2 | Integration Test Cases | 41 |
| Table 5.1 | Performance and Outcome Summary | 47 |
| Table 5.2 | Comparative Study with Existing Methods | 48 |

---

# LIST OF FIGURES

| Figure No. | Title | Page |
|---|---|---|
| Fig. 3.1 | Overall Block Diagram | 23 |
| Fig. 3.2 | Citizen Module Block Diagram | 24 |
| Fig. 3.3 | Officer Module Block Diagram | 25 |
| Fig. 3.4 | Admin Module Block Diagram | 26 |
| Fig. 3.5 | ER Diagram | 28 |
| Fig. 3.6 | DFD Level 0 | 29 |
| Fig. 5.1 | Grievance Status Distribution | 45 |
| Fig. 5.2 | API Response Behavior (Observed) | 46 |

---

# LIST OF SYMBOLS, ABBREVIATIONS AND NOMENCLATURE

| Symbol / Abbreviation | Meaning |
|---|---|
| AI | Artificial Intelligence |
| API | Application Programming Interface |
| BPL | Below Poverty Line |
| CSM | Citizen Scheme Mapper |
| DFD | Data Flow Diagram |
| ER | Entity Relationship |
| HTTP | Hyper Text Transfer Protocol |
| JWT | JSON Web Token |
| LLM | Large Language Model |
| RBAC | Role-Based Access Control |
| SLA | Service Level Agreement |
| UI | User Interface |
| UX | User Experience |
| N | Number of active schemes |
| W | Total available score weight per scheme |
| S | Eligibility score |

---

# CHAPTER 1
# INTRODUCTION

## 1.1 Basics of e-Governance and Scheme Access

India has one of the largest welfare ecosystems in the world, with schemes addressing healthcare, education, employment, housing, women empowerment, and social justice. Although government portals publish scheme details, many citizens are still unable to identify the schemes that match their demographic and socio-economic profile [1], [2].

Most existing platforms provide scheme listings rather than intelligent eligibility guidance. This creates a practical gap between policy availability and policy access [3]. Citizens often depend on intermediaries or local offices, increasing delay, confusion, and exclusion.

In addition, grievance redressal for scheme-related issues is frequently disconnected from discovery and application workflows. Without a transparent tracking mechanism and SLA commitment, complaints remain unresolved for long periods [4].

Digital public service delivery requires systems that are transparent, personalized, secure, and explainable [5]. AI-enabled recommendation and structured workflow automation can directly improve citizen experience when combined with robust backend controls [6].

## 1.2 Basics of Citizen Scheme Mapper

Citizen Scheme Mapper (CSM) is a web-based platform that combines:

1. Citizen profile-based scheme eligibility mapping.
2. Role-based operations for officers and administrators.
3. AI-assisted explanation and guidance.
4. Grievance tracking with SLA-aware lifecycle.
5. Dashboard analytics for governance visibility.

The platform has three role-specific portals:

1. Citizen portal for registration, profile completion, eligible scheme discovery, application submission, AI assistant usage, and grievance filing.
2. Officer portal for viewing assigned grievances and applications, and updating resolution status.
3. Admin portal for scheme/user management, reporting, and system analytics.

A deterministic scoring model performs first-level eligibility matching. AI services then provide contextual recommendations and explanation summaries to improve readability and confidence.

## 1.3 Objective

The objectives of this project are:

1. To design a role-based digital platform for welfare scheme discovery and grievance redressal.
2. To implement profile-driven eligibility matching using dynamic rule definitions.
3. To provide AI-assisted recommendation and conversational support.
4. To improve grievance transparency through status timeline and SLA deadlines.
5. To provide administrative analytics and centralized management.
6. To ensure security through JWT, RBAC, validation, and request protection.

## 1.4 System Requirements

### 1.4.1 Hardware Requirement

| Component | Minimum Specification |
|---|---|
| Processor | Intel i5 / equivalent |
| RAM | 8 GB |
| Storage | 20 GB free |
| Network | Broadband internet for AI API calls |
| Display | 1366 x 768 or higher |

### 1.4.2 Software Requirement

| Component | Version / Tool |
|---|---|
| Operating System | Windows 10/11 or Linux |
| Frontend | React 18, TypeScript, Vite |
| Backend | Node.js, Express |
| Database | MongoDB with Mongoose |
| Security | jsonwebtoken, bcryptjs, helmet, express-rate-limit |
| API Client | Axios |
| Styling/UI | Tailwind CSS, Radix UI |
| Charts | Recharts |
| AI Provider | Cerebras API (Llama 3.1-8b) |
| IDE | Visual Studio Code |

---

# CHAPTER 2
# LITERATURE REVIEW

## 2.1 Introduction

This chapter critically evaluates prior work relevant to recommendation systems, LLMs, e-governance adoption, security architecture, and grievance management. The review identifies a research and implementation gap: most systems provide static information or isolated functionality, whereas practical citizen systems require integrated personalization, explainability, and operational accountability.

## 2.2 AI and Recommendation Literature

### 2.2.1 Transformer Foundation

Vaswani et al. introduced the transformer architecture and self-attention mechanism [7]. This work enabled scalable language representation and is foundational to current LLM-based assistance models.

### 2.2.2 Few-Shot Language Understanding

Brown et al. demonstrated that large models can solve domain tasks with prompt-based guidance [8]. This is directly relevant to CSM chatbot and recommendation explanation workflows.

### 2.2.3 Open LLM Ecosystem

Touvron et al. discussed the LLaMA model family and practical chat capability in open ecosystems [9]. This supports the viability of Llama-family models for public service assistants.

### 2.2.4 Recommender System Taxonomy

Ricci et al. categorize recommendation methods into collaborative, content-based, and hybrid methods [10]. CSM follows a hybrid practical approach: deterministic rule scoring plus AI summarization.

### 2.2.5 Explainable AI Need

Adadi and Berrada show why explainability is essential in high-impact decisions [11]. CSM aligns with this by returning recommendation reasoning and profile-based explanation.

## 2.3 E-Governance and Grievance Literature

### 2.3.1 E-Government Adoption Factors

Weerakkody et al. identify trust, usability, and access as key adoption determinants in e-governance [12]. CSM addresses these through simplified workflows and role-specific dashboards.

### 2.3.2 Chatbot Support in Governance

Dahiya highlights practical value and limitations of chatbots in governance workflows [13]. Scope control and domain grounding are critical.

### 2.3.3 Public Service Delivery Gap

National and policy reports indicate persistent information asymmetry in welfare delivery [1], [2], [3]. This confirms the need for profile-driven digital assistance.

### 2.3.4 SLA and Service Accountability

SLA best practices emphasize measurable accountability in support workflows [14]. This informs CSM grievance deadlines and status progression.

## 2.4 Security and Architecture Literature

### 2.4.1 RBAC

Sandhu et al. formalized RBAC models for scalable authorization [15]. CSM applies role checks for all protected routes.

### 2.4.2 JWT Standard

RFC 7519 defines secure token claims and validation [16]. CSM uses signed JWT bearer tokens for stateless authentication.

### 2.4.3 Web Application Security Baselines

OWASP Top 10 identifies common web vulnerabilities and controls [17]. The platform applies validation, headers, and route protection to address major classes.

### 2.4.4 Document Databases for Dynamic Domain Models

MongoDB literature supports flexible schemas for rapidly changing business rules [18]. CSM uses dynamic eligibility rules in scheme documents.

## 2.5 Literature Gap and Positioning

Based on reviewed works [7]-[18], the practical gap is not in isolated algorithms but in integrated deployment architecture that combines:

1. Rule-based eligibility logic,
2. Explainable AI assistance,
3. Role-specific operational workflows,
4. SLA-backed grievance lifecycle,
5. Secure web engineering controls.

CSM is positioned as an implementation-focused contribution addressing this gap.

### Table 2.1: Literature Survey Summary

| Ref | Focus | Limitation in Prior Work | Relevance to CSM |
|---|---|---|---|
| [7], [8], [9] | LLM/NLP | Not domain-integrated by default | AI assistant and explanation layer |
| [10], [11] | Recommendation and explainability | Generic model focus | Hybrid recommendation workflow |
| [12], [13] | E-governance usability | No full implementation model | Citizen-centric UI and chatbot |
| [14] | SLA operations | Not scheme-specific | Grievance deadline design |
| [15], [16], [17] | Security | Conceptual standards only | JWT-RBAC-security middleware stack |
| [18] | Data model flexibility | Generic usage | Dynamic eligibility rule storage |

---

# CHAPTER 3
# PROPOSED SYSTEM

## 3.1 Overview

Citizen Scheme Mapper is designed as a three-tier web platform:

1. Presentation layer: React TypeScript application.
2. Application layer: Express REST API.
3. Data layer: MongoDB with Mongoose.

An external AI service layer is integrated through Cerebras API for selected intelligence features.

## 3.2 Block Diagram

### 3.2.1 Overall Block Diagram

Fig. 3.1: Overall Block Diagram

```text
+------------------------------+
| Frontend (React + TS + Vite) |
| Citizen | Officer | Admin     |
+--------------+---------------+
               |
               v
+------------------------------+
| Backend (Node.js + Express)   |
| Auth | Users | Schemes | AI   |
| Grievance | Reports | Feedback|
+--------------+---------------+
               |
               v
+------------------------------+
| MongoDB (Mongoose Models)     |
| User | Scheme | Application   |
| Grievance | Feedback           |
+--------------+---------------+
               |
               v
+------------------------------+
| Cerebras AI (Llama 3.1-8b)    |
+------------------------------+
```

### 3.2.2 Modules Block Diagram

#### 3.2.2.1 Citizen Module

Fig. 3.2: Citizen Module Block Diagram

```text
Register/Login -> Profile -> Eligible Schemes -> Apply
                               |
                               v
                         AI Assistant
                               |
                               v
                       Grievance + Tracking
```

#### 3.2.2.2 Officer Module

Fig. 3.3: Officer Module Block Diagram

```text
Officer Login -> Assigned Grievances -> Status Update
                      |
                      v
              Application Review
```

#### 3.2.2.3 Admin Module

Fig. 3.4: Admin Module Block Diagram

```text
Admin Login -> Dashboard -> Scheme Management
                        -> User/Officer Management
                        -> Reports and Analytics
```

## 3.3 System Description

### 3.3.1 Module Description

Table 3.1: Module Description

| Module | Description | Main Outputs |
|---|---|---|
| Authentication | Registration/login/reset with JWT | Authenticated sessions |
| Profile Engine | Citizen profile capture and updates | Structured eligibility input |
| Eligibility Engine | Rule-based score computation | Ranked eligible schemes |
| AI Layer | Recommendation explanation, chatbot, checklist | Explainable guidance |
| Application Module | Scheme application lifecycle | Status transitions |
| Grievance Module | Filing, assignment, timeline, SLA | Transparent complaint tracking |
| Officer Module | Application and grievance review | Operational resolution actions |
| Admin Module | CRUD and analytics | Governance visibility |

### 3.3.1.1 Module 1: Authentication and Authorization

1. JWT-based authentication.
2. bcrypt password hashing.
3. Role guards for citizen/officer/admin.
4. Auth route rate limiting.

### 3.3.1.2 Module 2: Eligibility and Recommendation

1. Dynamic eligibility rules stored per scheme.
2. Weighted score-based deterministic filtering.
3. AI-generated recommendation summaries.

### 3.3.1.3 Module 3: Grievance Lifecycle

1. Citizen grievance creation.
2. Department-wise officer assignment.
3. SLA deadline by priority.
4. Timeline updates with remarks and actor details.

### 3.3.2 Overall Description

The platform follows secure API interaction patterns, componentized UI, and role-specific workflows. All major business operations are logged through model state transitions and reflected in dashboards.

### 3.4 ER Diagram

Fig. 3.5: ER Diagram (textual)

```text
USER (1) ----< APPLICATION >---- (1) SCHEME
USER (Citizen) ----< GRIEVANCE >---- USER (Officer)
USER (Citizen) ----< FEEDBACK
SCHEME (1) ----< APPLICATION
```

### 3.5 DFD

Fig. 3.6: DFD Level 0 (textual)

```text
Citizen/Officer/Admin -> CSM System -> Database/AI Service -> Response
```

---

# CHAPTER 4
# SYSTEM TESTING

## 4.1 Introduction to Testing

Testing was performed to validate functionality, role-based access, workflow correctness, and integration behavior. The project uses scenario-based testing across citizen, officer, and admin modules.

## 4.2 Module Testing

### 4.2.1 Citizen Module Testing

1. Registration and login validation.
2. Profile save and retrieval.
3. Eligible scheme generation.
4. Application submission.
5. Grievance creation and timeline visibility.

### 4.2.2 Officer Module Testing

1. Officer authentication.
2. Assigned grievance retrieval.
3. Status and remarks update.
4. Application review update.

### 4.2.3 Admin Module Testing

1. Admin login and dashboard load.
2. Scheme CRUD operations.
3. Officer/user list and updates.
4. Reports and feedback retrieval.

Table 4.1: Module Test Cases

| Test ID | Module | Input / Action | Expected Output | Result |
|---|---|---|---|---|
| T1 | Auth | Valid citizen login | JWT + user data | Pass |
| T2 | Profile | Update 16 key fields | Data persisted | Pass |
| T3 | Eligibility | Get eligible schemes | Ranked list with scores | Pass |
| T4 | Grievance | Submit grievance | Officer assignment + SLA date | Pass |
| T5 | Officer | Update grievance status | Timeline appended | Pass |
| T6 | Admin | Create scheme | Scheme available in listing | Pass |
| T7 | AI | Request recommendation | AI summary returned | Pass |
| T8 | Security | Citizen to admin route | Access denied (403) | Pass |

## 4.3 Integration Testing

Integration tests focused on complete cross-module flows:

1. Citizen onboarding -> eligibility -> application.
2. Grievance filing -> officer update -> citizen tracking.
3. Admin scheme change -> citizen listing update.
4. Auth + role middleware + protected route control.

Table 4.2: Integration Test Cases

| IT ID | Integrated Flow | Expected Behavior | Result |
|---|---|---|---|
| IT1 | Auth + Profile + Eligibility | Personalized scheme list generated | Pass |
| IT2 | Grievance + Officer actions | Correct assignment and timeline | Pass |
| IT3 | Admin CRUD + public listing | Active schemes updated | Pass |
| IT4 | AI + scheme context | Contextual recommendations | Pass |
| IT5 | Middleware + routing | Role-based denial/enforcement | Pass |

---

# CHAPTER 5
# RESULT AND DISCUSSION

The developed system was evaluated through module tests, integrated workflows, and observed runtime behavior.

## 5.1 Result Highlights

1. Role-specific workflows executed correctly for citizen, officer, and admin.
2. Eligibility engine generated deterministic ranked outputs based on profile completeness.
3. AI module provided recommendation summaries, chatbot responses, and checklist outputs.
4. Grievance workflow maintained status traceability and SLA mapping.
5. Dashboard endpoints produced meaningful aggregate metrics.

## 5.2 Performance and Outcome Summary

Table 5.1: Performance and Outcome Summary

| Parameter | Observation |
|---|---|
| Non-AI API behavior | Stable and responsive in local testing |
| AI API behavior | Higher latency due to external model call |
| Security checks | Unauthorized access blocked consistently |
| Data consistency | Profile/scheme/grievance states persisted correctly |
| Workflow completeness | End-to-end role workflows validated |

## 5.3 Comparative Study

Table 5.2: Comparative Study with Existing Methods

| Aspect | Conventional Portal Flow | Proposed CSM Flow |
|---|---|---|
| Scheme search | Manual and generic | Profile-driven and ranked |
| Eligibility understanding | Citizen interprets criteria manually | Rule + AI explanation |
| Grievance transparency | Partial/fragmented | Unified timeline with SLA |
| Citizen guidance | Limited FAQ | Interactive AI assistant |
| Admin visibility | Basic counters | Structured operational analytics |

## 5.4 Discussion

The system demonstrates practical value in reducing citizen effort and improving clarity. Deterministic logic ensures consistency, while AI improves understandability. Integration quality is strong for a UG-level full-stack project and can be extended toward production with deployment, monitoring, and formal load testing.

---

# CHAPTER 6
# CONCLUSION AND FUTURE ENHANCEMENT

## 6.1 Conclusion

This project successfully designed and implemented a complete citizen-centric digital platform for welfare scheme discovery and grievance redressal. The main objectives were achieved:

1. Secure role-based architecture was implemented.
2. Profile-driven eligibility computation was operationalized.
3. AI-assisted recommendation and chatbot support were integrated.
4. Grievance lifecycle with SLA-aware workflow was implemented.
5. Admin-facing management and reporting were delivered.

Citizen Scheme Mapper demonstrates how modern web technologies and AI can be combined for socially relevant e-governance solutions.

## 6.2 Future Enhancement

1. Integration with official government APIs for live scheme updates.
2. Aadhaar/eKYC-based verification with privacy and consent controls.
3. OCR-based document validation.
4. Multilingual support expansion.
5. Mobile app version with offline-first support.
6. Automated notification system (SMS/Email/WhatsApp).
7. Advanced analytics and predictive grievance prioritization.

---

# REFERENCES

IEEE style is used consistently.

[1] NITI Aayog, "Social Sector Service Delivery Report," Government of India, 2023.

[2] Ministry of Electronics and Information Technology, "Digital India Programme Overview," Government of India, 2023.

[3] National e-Governance Division, "MyScheme Portal," [Online]. Available: https://www.myscheme.gov.in

[4] G. Blokdijk, SLA Management Best Practices. 2008.

[5] V. Weerakkody, M. Janssen, and Y. K. Dwivedi, "Transformational change and business process reengineering in public services," Gov. Inf. Q., vol. 28, no. 3, pp. 320-328, 2011.

[6] A. Adadi and M. Berrada, "Peeking inside the black-box: A survey on explainable artificial intelligence," IEEE Access, vol. 6, pp. 52138-52160, 2018.

[7] A. Vaswani et al., "Attention Is All You Need," in Proc. NeurIPS, 2017, pp. 5998-6008.

[8] T. Brown et al., "Language Models are Few-Shot Learners," in Proc. NeurIPS, 2020.

[9] H. Touvron et al., "LLaMA 2: Open Foundation and Fine-Tuned Chat Models," arXiv:2307.09288, 2023.

[10] F. Ricci, L. Rokach, and B. Shapira, Recommender Systems Handbook. Springer, 2011.

[11] A. Adadi and M. Berrada, "Explainable AI in high-impact systems," IEEE Access, vol. 6, pp. 52138-52160, 2018.

[12] V. Weerakkody, Y. Dwivedi, and M. Janssen, "Moving from e-government to t-government," Gov. Inf. Q., vol. 29, no. 4, pp. 1-10, 2011.

[13] M. Dahiya, "A tool of conversation: Chatbot," Int. J. Comput. Sci. Eng., vol. 5, no. 5, pp. 158-161, 2017.

[14] ITIL Foundation, IT Service Management Best Practices, 2019.

[15] R. Sandhu, E. Coyne, H. Feinstein, and C. Youman, "Role-based access control models," IEEE Comput., vol. 29, no. 2, pp. 38-47, 1996.

[16] M. Jones, J. Bradley, and N. Sakimura, "JSON Web Token (JWT)," RFC 7519, 2015.

[17] OWASP Foundation, "OWASP Top 10 Web Application Security Risks," 2021.

[18] K. Chodorow, MongoDB: The Definitive Guide, 2nd ed. O'Reilly, 2013.

[19] M. Fowler, Refactoring: Improving the Design of Existing Code, 2nd ed. Addison-Wesley, 2018.

[20] E. Gamma, R. Helm, R. Johnson, and J. Vlissides, Design Patterns. Addison-Wesley, 1994.

[21] React Team, "React Documentation," [Online]. Available: https://react.dev

[22] Express.js Foundation, "Express Documentation," [Online]. Available: https://expressjs.com

---

# APPENDICES

## Appendix 1: API Route Groups

1. /api/auth
2. /api/users
3. /api/schemes
4. /api/grievances
5. /api/officer
6. /api/admin
7. /api/ai
8. /api/reports
9. /api/feedback
10. /api/stats/public

## Appendix 2: Test User Roles for Demo

1. Admin account
2. Officer account(s)
3. Citizen account(s)

Use department-approved secure sharing procedures for credentials.

## Appendix 3: Suggested Final Submission Attachments

1. Source code print or repository archive reference.
2. Deployment/startup instructions.
3. Sample UI screenshots for each module.
4. Test case evidence sheets.
5. Plagiarism report copy (mandatory as final page).

## Appendix 4: Plagiarism Compliance Note

Permissible similarity index is <= 20%. If similarity exceeds the threshold, content must be revised and resubmitted.

---

# LIST OF PAPERS PUBLISHED (IF ANY)

No paper has been published from this project at the time of report submission.

If published before final submission, update in this format:

1. Author(s), "Paper Title," Conference/Journal Name, Month Year, DOI/ISBN (if available).
