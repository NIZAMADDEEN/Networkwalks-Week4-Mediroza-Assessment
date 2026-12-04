# Mediroza General Hospital – Web Application Security Assessment

![Networkwalks Logo](./networkwalks-logo.png)

**Networkwalks Cybersecurity Training – Week 4**  
**Batch:** B083  
**Project:** Web Application Security Assessment  
**Target:** Mediroza General Hospital  
**Assessment Approach:** Black-Box Security Assessment  
**Report Author:** Nizamaddeen Umar

---

## 1. Project Overview

This project documents a web application security assessment of the Mediroza General Hospital website, conducted as part of the Networkwalks Week 4 cybersecurity training programme.

The assessment focused on reviewing the publicly accessible web application, observing its authentication interface, examining available resources, reviewing PDF document metadata, and documenting potential security weaknesses.

The main objective was to identify potential security risks, understand their implications, and recommend appropriate measures to improve the confidentiality, integrity, and availability of information handled by the web application.

This repository contains the assessment report and selected supporting screenshots.

## 2. Assessment Information

| Item | Description |
|---|---|
| Project | Mediroza General Hospital Web Application Security Assessment |
| Programme | Networkwalks Cybersecurity Training |
| Week | Week 4 |
| Batch | B083 |
| Assessment Type | Black-Box Web Application Security Assessment |
| Target | `https://medirozahospital.com` |
| Report Author | Nizamaddeen Umar |
| Report Formats | Microsoft Word and PDF |

## 3. Assessment Objectives

The assessment aimed to:

- Review the publicly accessible web application.
- Observe the patient portal and authentication interface.
- Identify potential information disclosure risks.
- Examine accessible document resources and PDF metadata.
- Document reported web application security weaknesses.
- Evaluate the potential impact of identified issues.
- Recommend practical security improvements.

## 4. Scope and Rules of Engagement

The assessment was based on the scope described in the Networkwalks training assignment.

The target was the Mediroza General Hospital web application.

The documented assessment activities focused on the target website and the evidence collected during the exercise.

The following activities were outside the intended scope:

- Social engineering.
- Denial-of-service testing.
- Testing unrelated third-party systems.
- Accessing or disclosing information beyond the authorised assessment scope.

**Ethical consideration:** Security testing must only be conducted with appropriate written authorisation. Sensitive patient records, employee information, credentials, and database contents must not be publicly distributed.

## 5. Assessment Methodology

The project followed a structured assessment process.

### Phase 1: Reconnaissance

Initial information gathering was conducted to understand the target website and its publicly available infrastructure.

Activities included reviewing publicly available domain information and identifying relevant website entry points.

### Phase 2: Web Application Observation

The website and patient portal interfaces were reviewed to understand their visible functionality and authentication behaviour.

### Phase 3: Document and Metadata Review

Available PDF-related evidence was examined, including document metadata, to identify potential information disclosure concerns.

### Phase 4: Security Findings Documentation

The observations and reported weaknesses were organised into findings, considering their potential implications for application security and information confidentiality.

### Phase 5: Recommendations

Security recommendations were developed to address the reported weaknesses and improve the overall security posture of the application.

## 6. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Web Browser | Website and portal observation |
| WHOIS | Domain registration information review |
| DNS Utilities | Public DNS information review |
| ExifTool | PDF metadata examination |
| Kali Linux | Security assessment environment |
| Microsoft Word | Report preparation |
| GitHub | Project documentation and version control |

## 7. Reported Security Findings

The assessment report documents the following seven security findings.

| No. | Finding | Reported Severity |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection / Authentication Weakness | Critical |
| 3 | Laboratory Report Access and Protection | High |
| 4 | Weak PDF Password Protection | High |
| 5 | Sensitive PDF Metadata Exposure | Medium |
| 6 | Directory Listing / Legacy Directory Exposure | High |
| 7 | Exposed Database Backup | Critical |

*Note: These are qualitative severity assessments documented in the project report. They are not independently verified CVSS scores.*

### 7.1 Username Enumeration

The authentication interface was reported to provide different responses depending on the submitted username.

**Potential impact:** Different authentication responses may allow an unauthorised person to determine whether particular usernames exist.

**Recommendation:** Use consistent authentication error messages, apply rate limiting, and monitor repeated unsuccessful login attempts.

### 7.2 SQL Injection / Authentication Weakness

An SQL injection or authentication weakness was reported in the assignment findings.

**Potential impact:** If confirmed, this type of weakness may affect authentication security and expose application data.

**Recommendation:** Use parameterised queries, secure database access practices, server-side input validation, and appropriate database privileges.

### 7.3 Laboratory Report Access and Protection

The project documented concerns relating to access and protection of laboratory report resources.

**Potential impact:** Inadequately protected medical documents may expose confidential patient information.

**Recommendation:** Enforce server-side authorisation checks, restrict access to patient-specific records, and apply secure document storage and delivery controls.

### 7.4 Weak PDF Password Protection

Weak PDF password protection was reported as a security concern.

**Potential impact:** Inadequately protected documents may be vulnerable to unauthorised access or disclosure.

**Recommendation:** Do not rely on PDF passwords as the primary access-control mechanism. Protect documents through server-side authentication and authorisation.

### 7.5 Sensitive PDF Metadata Exposure

The project included metadata examination of selected PDF documents.

**Potential impact:** Document metadata may reveal unnecessary information about document creation, software, authorship, or internal processes.

**Recommendation:** Review document metadata before publication and remove unnecessary internal information.

### 7.6 Directory Listing / Legacy Directory Exposure

The assessment documented a reported directory listing or legacy directory exposure issue.

**Potential impact:** Unintended directory access may reveal filenames, document locations, or resources that should not be publicly accessible.

**Recommendation:** Disable directory indexing, remove unnecessary legacy resources, and restrict access to sensitive directories.

### 7.7 Exposed Database Backup

An exposed database backup was reported in the project findings.

**Potential impact:** An accessible database backup may expose sensitive organisational information and create significant confidentiality risks.

**Recommendation:** Remove database backups from publicly accessible directories, restrict backup access, encrypt backups, and establish secure backup retention procedures.

## 8. Evidence and Screenshots

The following screenshots provide visual supporting evidence for the observations documented in this assessment.

### 8.1 Patient Portal Dashboard

![Figure 1 – Patient Portal Dashboard](./Dashboard.PNG)

*Figure 1: Patient portal dashboard interface.*

### 8.2 Downloads Directory Observation

![Figure 2 – Downloads Directory](./decripted%20Pdfs.PNG)

*Figure 2: Downloads directory observation.*

### 8.3 PDF Metadata Examination

The following screenshots document the metadata examination of the selected PDF files.

**Metadata – Patient Report 1**

![Figure 3 – Metadata Patient Report 1](./Meta%20Patient_report_1.PNG)

*Figure 3: Metadata examination of Patient Report 1.*

**Metadata – Patient Report 2**

![Figure 4 – Metadata Patient Report 2](./Meta%20Patient_report_2.PNG)

*Figure 4: Metadata examination of Patient Report 2.*

**Metadata – Patient Report 3**

![Figure 5 – Metadata Patient Report 3](./Meta%20Patient_report_3.PNG)

*Figure 5: Metadata examination of Patient Report 3.*

### 8.4 Laboratory Report Evidence

The following images provide supporting visual evidence relating to the laboratory report documents.

**Patient Report 1**

![Figure 6 – Patient Report 1](./Patient_report_1.PNG)

*Figure 6: Patient Report 1 evidence.*

**Patient Report 2**

![Figure 7 – Patient Report 2](./Patient_report_2.PNG)

*Figure 7: Patient Report 2 evidence.*

**Patient Report 3**

![Figure 8 – Patient Report 3](./Patient_report_3.PNG)

*Figure 8: Patient Report 3 evidence.*

## 9. Recommendations Summary

The following measures are recommended:

1. Implement secure authentication and consistent error handling.
2. Use parameterised database queries.
3. Enforce server-side authorisation for patient records.
4. Protect medical documents through appropriate access controls.
5. Remove unnecessary sensitive PDF metadata before publication.
6. Disable directory indexing and remove exposed legacy resources.
7. Store database backups outside publicly accessible web directories.
8. Apply regular security reviews and vulnerability assessments.
9. Monitor application logs for suspicious access attempts.
10. Establish procedures for protecting confidential information.

## 10. Project Reports

The complete assessment report is available in two formats:

- **Microsoft Word:** `Mediroza_Hospital_Penetration_Test_Report_B083 (3).docx`
- **PDF:** `Mediroza_Hospital_Penetration_Test_Report_B083 (3).pdf`

The reports provide the detailed assessment discussion, findings, supporting evidence, and recommendations.

## 11. Repository Structure

The repository contains the assessment report, supporting screenshots, and project documentation.

```text
Networkwalks-Week4-Mediroza-Assessment/
│
├── README.md
├── networkwalks-logo.png
│
├── Mediroza_Hospital_Penetration_Test_Report_B083 (3).docx
├── Mediroza_Hospital_Penetration_Test_Report_B083 (3).pdf
│
├── Dashboard.PNG
├── decripted Pdfs.PNG
│
├── Meta Patient_report_1.PNG
├── Meta Patient_report_2.PNG
├── Meta Patient_report_3.PNG
│
├── Patient_report_1.PNG
├── Patient_report_2.PNG
└── Patient_report_3.PNG
```

## 12. Ethical Considerations and Confidentiality

This project was prepared for cybersecurity learning and assessment documentation.

All security assessment activities must be performed within an explicitly authorised scope. Findings should be communicated responsibly to the appropriate system owner.

Because the project concerns a healthcare environment, patient confidentiality and the protection of personal information are particularly important.

The repository must not contain:

- Unredacted patient medical records.
- Patient names or identifying information.
- Passwords, credentials, or authentication secrets.
- Staff national identification numbers or private contact information.
- Confidential shareholder or employee records.
- Raw database backups or sensitive database extracts.

Only appropriately redacted evidence should be shared.

## 13. Disclaimer

This repository documents a cybersecurity training project. The findings and severity ratings represent the observations and reported results recorded in the accompanying assessment report.

They should not be interpreted as confirmation that every reported issue has been independently reproduced, validated, or remains present.

The project is intended for educational and responsible security assessment purposes only.

---

**Prepared by:** Nizamaddeen Umar  
**Programme:** Networkwalks Cybersecurity Training  
**Batch:** B083  
**Project:** Week 4 – Mediroza General Hospital Web Application Security Assessment
