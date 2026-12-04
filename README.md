# Mediroza General Hospital – Web Application Security Assessment

![Networkwalks Logo](networkwalks-logo.png)

**Networkwalks | Week 4 Cybersecurity Project | Batch B083**

![Assessment](https://img.shields.io/badge/Assessment-Black--Box%20Security%20Assessment-blue)
![Report](https://img.shields.io/badge/Report-Final%20Documentation-success)
![Classification](https://img.shields.io/badge/Classification-Educational%20Project-orange)

## 1. Project Overview

This repository documents the Networkwalks Week 4 cybersecurity project, focusing on a black-box web application security assessment of **Mediroza General Hospital**.

The project examines the security of a hospital web application through reconnaissance, patient portal observation, PDF document review, metadata inspection, and analysis of reported security weaknesses.

The work also considers the potential confidentiality implications of exposed documents and legacy database backup material.

The repository contains the project report and selected, redacted screenshots supporting the assessment activities.

## 2. Assessment Information

| Item | Details |
|---|---|
| Project | Networkwalks Week 4 |
| Target Organisation | Mediroza General Hospital |
| Target Website | https://medirozahospital.com |
| Assessment Type | Black-Box Web Application Security Assessment |
| Assessment Scope | Target domain only |
| Duration | Five days, as specified in the assignment |
| Methodological Reference | OWASP Web Security Testing Guide |
| Programme | Networkwalks |
| Batch | B083 |
| Prepared By | Nizamaddeen Umar |
| Report Version | 1.0 |

## 3. Assessment Objectives

The project focused on the following objectives:

- Review publicly available domain and DNS information.
- Observe the patient portal and its authentication behaviour.
- Examine the three laboratory PDF reports supplied in the assignment.
- Review PDF metadata for possible information disclosure.
- Examine the reported exposure of legacy database backup material.
- Identify potential security and confidentiality risks.
- Document findings and recommend appropriate security improvements.

## 4. Scope and Rules of Engagement

The assessment scope was limited to:

`medirozahospital.com`

The assignment specified the following restrictions:

- No social engineering.
- No Denial-of-Service testing.
- No testing outside the agreed scope.
- Written authorisation was stated in the assignment materials.

The assessment documentation covers reconnaissance, application observation, document analysis, reported vulnerability identification, and reporting.

## 5. Assessment Methodology

The project followed five broad assessment phases.

### Phase 1 – Passive Reconnaissance

Review of publicly available information, including:

- WHOIS information.
- DNS A records.
- DNS MX records.
- DNS NS records.
- Public domain and hosting information.

### Phase 2 – Active Reconnaissance

The project materials document:

- Service and technology identification.
- Website inspection.
- Review of publicly accessible resources.
- Examination of relevant application paths.

### Phase 3 – Vulnerability Identification

The assessment reviewed or documented concerns involving:

- Patient portal authentication.
- Username enumeration.
- Reported SQL injection weakness.
- PDF document protection.
- PDF metadata disclosure.
- Directory listing.
- Database backup exposure.

### Phase 4 – Impact Assessment

The reported findings were considered in relation to potential risks to:

- Patient confidentiality.
- Employee information.
- Organisational records.
- Application and database security.

### Phase 5 – Reporting and Remediation

The final phase involved documenting the reported findings, assessing their potential impact, and recommending corrective security measures.

## 6. Tools Documented

| Tool | Documented Purpose |
|---|---|
| Nmap | Network service identification |
| WAFW00F | Web Application Firewall detection |
| WhatWeb | Website technology fingerprinting |
| Gobuster | Directory and file enumeration |
| Burp Suite | HTTP traffic analysis |
| cURL | HTTP response and header inspection |
| ExifTool | PDF metadata examination |
| PDF analysis utilities | Document protection assessment |
| John the Ripper | Offline password-security analysis |
| Web Browser | Manual application inspection |

## 7. Evidence and Screenshots

The following images provide selected supporting evidence from the project. Screenshots containing confidential patient, employee, or internal information must be redacted before publication.

### 7.1 Patient Portal

![Patient Portal](01-patient-portal.png)

*Figure 1. Patient portal displaying laboratory report entries.*

### 7.2 Downloads Directory

![Downloads Directory](02-downloads-directory.png)

*Figure 2. Project Downloads directory showing the laboratory PDF files.*

### 7.3 PDF Metadata Inspection

**Laboratory Report 1**

![Metadata Report 1](03-report1-metadata.png)

**Laboratory Report 2**

![Metadata Report 2](04-report2-metadata.png)

**Laboratory Report 3**

![Metadata Report 3](05-report3-metadata.png)

*Figures 3–5. PDF metadata inspection evidence. Confidential metadata values should remain redacted.*

### 7.4 Laboratory Report Previews

**Report Preview 1**

![Laboratory Report 1](06-lab-report-preview-1.png)

**Report Preview 2**

![Laboratory Report 2](07-lab-report-preview-2.png)

**Report Preview 3**

![Laboratory Report 3](08-lab-report-preview-3.png)

*Figures 6–8. Redacted laboratory report previews. Patient identities and clinical information are not published.*

## 8. Summary of Reported Findings

The assignment solution and assessment report document seven principal findings.

| No. | Finding | Proposed Severity |
|---:|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection / Authentication Weakness | Critical |
| 3 | Laboratory Report Access and Protection | High |
| 4 | Weak PDF Password Protection | High |
| 5 | Sensitive PDF Metadata | Medium |
| 6 | Directory Listing / Legacy Directory Exposure | High |
| 7 | Exposed Database Backup | Critical |

**Note:** These are qualitative severity ratings presented in the project report. They are not independently validated CVSS scores or confirmation that the vulnerabilities remain present.

## 9. Database Backup Exposure – Security Implications

The supplied assignment evidence included a SQL backup extract describing internal staff and shareholder database tables.

The database structure indicated that the records included categories of information such as:

- Staff names and job titles.
- Departments and contact information.
- National identification fields.
- Monthly salary information.
- Shareholder names and shareholding details.

The presence of these fields in the supplied backup material illustrates the potential consequences of inadequate backup protection.

For confidentiality reasons, the actual SQL backup, personal records, and sensitive values are deliberately excluded from this repository.

## 10. Remediation Recommendations

The project recommends the following security improvements.

### Immediate Priorities

- Replace unsafe database queries with parameterised queries and prepared statements.
- Remove sensitive database backups from publicly accessible locations.
- Review relevant access logs.
- Disable detailed database error messages in production.

### Short-Term Priorities

- Use consistent authentication error messages.
- Introduce authentication rate limiting.
- Strengthen PDF document protection.
- Ensure patients can access only their own reports.
- Remove unnecessary metadata from documents.

### Medium- and Long-Term Improvements

- Disable directory listing.
- Apply least-privilege database and application permissions.
- Implement multi-factor authentication for sensitive accounts.
- Establish secure backup storage and retention procedures.
- Conduct regular authorised security assessments.
- Maintain incident-response and security-monitoring procedures.

## 11. Project Reports

The repository includes the final assessment documentation in two formats.

- [View the Word Report](Mediroza_Hospital_Penetration_Test_Report_B083.docx)
- [View the PDF Report](Mediroza_Hospital_Penetration_Test_Report_B083.pdf)

The reports contain the assessment narrative, methodology, findings, evidence figures, risk discussion, and remediation recommendations.

## 12. Repository Structure

All project files are organised directly in the repository root.

```text
Networkwalks-Week4-Mediroza-Assessment/
│
├── README.md
├── networkwalks-logo.png
│
├── Mediroza_Hospital_Penetration_Test_Report_B083.docx
├── Mediroza_Hospital_Penetration_Test_Report_B083.pdf
│
├── 01-patient-portal.png
├── 02-downloads-directory.png
├── 03-report1-metadata.png
├── 04-report2-metadata.png
├── 05-report3-metadata.png
├── 06-lab-report-preview-1.png
├── 07-lab-report-preview-2.png
└── 08-lab-report-preview-3.png
```

## 13. Ethical Considerations and Confidentiality

This repository is intended for educational and cybersecurity documentation purposes.

The original assignment materials contain confidential patient and employee information. Therefore:

- Patient names, identifiers, and medical results must not be published.
- Employee personal information and national identification details must be excluded.
- Salaries and shareholder records must not be reproduced.
- Passwords, credentials, and confidential database contents must not be uploaded.
- Screenshots must be reviewed and redacted before publication.
- Only evidence authorised for sharing should be included.

The raw SQL backup and unredacted laboratory reports are intentionally excluded.

## 14. Disclaimer

This repository documents the project activities and findings as presented in the supplied assignment materials.

The reported vulnerabilities and severity ratings have not been independently validated through a current retest. This repository does not establish the current security condition of the target website.

The project does not imply an affiliation with or endorsement by Mediroza General Hospital.

---

**Project:** Networkwalks Week 4 – Web Application Security Assessment  
**Programme:** Networkwalks  
**Batch:** B083  
**Prepared by:** Nizamaddeen Umar  
**Report Version:** 1.0  
**Classification:** Educational Project Documentation
