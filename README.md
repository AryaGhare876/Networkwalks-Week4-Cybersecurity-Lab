# Networkwalks-Week4-Cybersecurity-Lab
# Mediroza General Hospital – Web Application Penetration Testing

<p align="center">

**NetworkWalks | Cybersecurity Internship | Week 4**

**Ethical Hacking & Black-Box Security Assessment**

</p>

---

## 1. Executive Summary

This repository documents the Week 4 cybersecurity practical conducted as part of the NetworkWalks Cybersecurity Programme.

The objective of this exercise was to perform an authorised penetration-testing assessment of the Mediroza General Hospital training web application, identify security weaknesses, analyse exposed information, and document appropriate remediation measures.

The assessment was completed through four major milestones:

1. Initial Access
2. Crack the Encryption
3. Deep Reconnaissance
4. Penetration Testing Report

The exercise demonstrated how weaknesses in authentication, document security, metadata handling, and backup protection can combine to expose sensitive information.

**Assessment Target:** Mediroza General Hospital (Training Environment)  
**Assessment Type:** Educational Black-Box Penetration Testing  
**Module:** Ethical Hacking / Cybersecurity  
**Programme:** NetworkWalks  
**Week:** 4  
**Purpose:** Learning and authorised security assessment

> **Disclaimer:** This repository documents a fictional cybersecurity training exercise. All activities were performed within the assigned educational environment and authorised scope.

---

## 2. Assessment Objectives

The primary objectives of this practical were:

- Examine the patient portal and understand its authentication mechanism.
- Identify weaknesses in the login functionality.
- Access the assigned training reports through the demonstrated vulnerability.
- Analyse password-protected PDF documents.
- Understand PDF hash extraction and wordlist-based password auditing.
- Investigate document metadata for additional information.
- Identify exposed database backup material.
- Analyse the security implications of information disclosure.
- Prepare a penetration-testing report with suitable remediation recommendations.

---

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration-testing environment |
| VMware Workstation | Virtual machine environment |
| Web Browser | Accessing and examining the training application |
| cURL | HTTP request and response analysis |
| wget | Downloading assigned exercise files |
| qpdf | PDF decryption and document processing |
| ExifTool | Extracting PDF metadata |
| Wordlists | Password-strength assessment |
| NetworkWalks Password Cracker | Password auditing of exercise PDFs |
| John the Ripper (JTR) | Wordlist-based password auditing |

---

## 4. Methodology

The practical followed a structured penetration-testing workflow.

| Phase | Activity |
|---|---|
| 1 | Initial application access and authentication testing |
| 2 | PDF password assessment and document decryption |
| 3 | Metadata examination and database backup investigation |
| 4 | Vulnerability documentation and remediation planning |

Each milestone built upon the findings of the previous milestone.

---

# 5. Practical Implementation

## Milestone 1 – Initial Access

**Objective:** Examine the Mediroza General Hospital patient portal and identify authentication weaknesses.

### 5.1 Patient Portal Login Page

The patient portal login page was accessed through the web browser. The login interface was examined to understand the authentication process.

**Evidence – Login Page**

![Patient Login Page](Week4-SS/LoginPage.png)

### 5.2 Testing the Login Functionality

Different inputs were tested against the login form to observe its behaviour.

The responses helped identify weaknesses in the authentication mechanism, including username enumeration and SQL injection.

### 5.3 Successful Portal Access

After demonstrating the authentication vulnerability within the authorised training environment, access to the patient portal was obtained.

The portal displayed three encrypted pathology reports.

**Evidence – Portal Access**

![Signing In](Week4-SS/SigningIn.png)

**Evidence – Three PDF Reports**

![Three PDF Reports](Week4-SS/3Pdf.png)

### Key Observations

- Different login responses can reveal information about valid usernames.
- Database error messages can expose implementation details.
- Improperly handled SQL queries can compromise authentication.
- Protected resources may become accessible when authentication controls are bypassed.

---

## Milestone 2 – Crack the Encryption

**Objective:** Evaluate the password protection of the three assigned PDF reports.

The downloaded PDF files were examined by extracting their password hashes and performing wordlist-based password auditing.

### 5.4 Patient Report 1

The first PDF report was successfully assessed using the built-in NetworkWalks Password Cracker.

**Password Assessment**

![PDF 1 Password](Week4-SS/pdf1password.png)

**Evidence – Successful Output**

![PDF 1 Output](Week4-SS/pdf1output.png)

### 5.5 Patient Report 2

The second PDF report was also successfully assessed using the available wordlist.

**Password Assessment**

![PDF 2 Password](Week4-SS/pdf2password.png)

**Evidence – Successful Output**

![PDF 2 Output](Week4-SS/pdf2output.png)

### 5.6 Patient Report 3 – Initial Attempt Failure

The third PDF could not be accessed using the default built-in wordlist.

The available password combinations were exhausted without finding a match.

**Evidence – Initial Failure**

![PDF 3 Failure](Week4-SS/pdf3failure.png)

### 5.7 Using a Larger JTR Wordlist

A larger instructor-provided John the Ripper wordlist was used for further password auditing.

This attempt successfully identified the password.

**Evidence – Password Assessment**

![PDF 3 Password](Week4-SS/pdf3password.png)

**Evidence – Successful Output**

![PDF 3 Output](Week4-SS/pdf3output.png)

### 5.8 PDF Decryption Using qpdf

After recovering the password, qpdf was used in Kali Linux to generate an unlocked copy of the third PDF report.

Command used:

```bash
qpdf --password='<recovered-password>' --decrypt patient_report_3.pdf report3_open.pdf
```

### Key Observations

- Password-protected documents can be vulnerable to offline password auditing.
- Small wordlists may not contain every possible password.
- Larger wordlists can improve password recovery attempts.
- qpdf can process password-protected PDF documents when the correct password is available.

**Learning Outcome:** Understood PDF hash extraction, wordlist-based password auditing, and PDF decryption.

---

## Milestone 3 – Deep Reconnaissance

**Objective:** Examine the decrypted PDF report, extract metadata, and investigate additional information exposed through the training application.

### 5.9 PDF Metadata Analysis Using ExifTool

ExifTool was used to examine the metadata of the decrypted PDF document.

The metadata contained useful information, including:

- Author information.
- A comment referring to database backup material.
- PDF creator and reporting software details.

This information provided clues for further investigation.

**Supporting Evidence 1**

![Deep Reconnaissance Evidence 1](Week4-SS/SS1.png)

**Supporting Evidence 2**

![Deep Reconnaissance Evidence 2](Week4-SS/SS2.png)

### 5.10 Identifying the Exposed Database Backup

The metadata clue was correlated with the previously identified `/old/` directory mentioned in `robots.txt`.

The directory contained an exposed SQL database backup named:

`mediroza_db_backup_2019.sql`

The backup was downloaded as part of the assigned exercise.

### 5.11 Analysing the SQL Database

The SQL backup was examined to understand the information stored within the database.

The analysis identified records associated with staff and shareholders.

**Evidence – Staff Details**

![Staff Details](Week4-SS/StaffDetails.png)

**Evidence – Shareholder Details**

![Shareholder Details](Week4-SS/Shareholders.png)

### Key Observations

- PDF metadata can reveal information that is not visible in the document itself.
- Information from one assessment phase can help guide further investigation.
- Exposed directories may reveal files that should not be publicly accessible.
- Publicly accessible database backups can result in sensitive information disclosure.
- Metadata and backup security are important parts of information security.

**Learning Outcome:** Understood metadata extraction, information correlation, directory exposure, and database backup security.

---

## Milestone 4 – Penetration Testing Report

**Objective:** Consolidate the identified vulnerabilities, assess their potential impact, and recommend appropriate security measures.

### 5.12 Vulnerability Assessment Summary

The following security weaknesses were identified during the training exercise.

| No. | Identified Vulnerability | Risk Level |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Login Bypass | Critical |
| 3 | Encrypted PDF Access Following Login Bypass | High |
| 4 | Weak PDF Passwords | High |
| 5 | Sensitive PDF Metadata Exposure | Medium |
| 6 | Exposed Backup Directory and Directory Listing | Critical |
| 7 | Confidential Database Information Exposure | Critical |

### 5.13 Security Findings and Impact

**1. Username Enumeration**

- **Risk:** Medium
- **Impact:** Different authentication responses may help attackers identify valid usernames.
- **Recommendation:** Use generic authentication error messages for invalid usernames and passwords.

**2. SQL Injection Login Bypass**

- **Risk:** Critical
- **Impact:** Improper SQL query handling can allow authentication controls to be bypassed.
- **Recommendation:** Implement parameterised queries, prepared statements, and proper server-side input validation.

**3. Encrypted PDF Access Following Login Bypass**

- **Risk:** High
- **Impact:** Unauthorised access to the patient portal may expose protected reports.
- **Recommendation:** Store sensitive documents securely and enforce server-side authorisation for every document request.

**4. Weak PDF Passwords**

- **Risk:** High
- **Impact:** Weak passwords may be recovered through offline wordlist-based attacks.
- **Recommendation:** Use strong, unique passwords and appropriate encryption.

**5. Sensitive PDF Metadata Exposure**

- **Risk:** Medium
- **Impact:** Metadata may reveal internal information and provide clues for further investigation.
- **Recommendation:** Remove unnecessary metadata and embedded comments before distributing documents.

**6. Exposed Backup Directory and Directory Listing**

- **Risk:** Critical
- **Impact:** Publicly accessible directories may expose files that should remain private.
- **Recommendation:** Disable directory listing and restrict access to sensitive directories.

**7. Confidential Database Information Exposure**

- **Risk:** Critical
- **Impact:** Exposed SQL backups may disclose confidential staff, shareholder, and other database information.
- **Recommendation:** Store database backups outside the public web root and enforce access controls.

### 5.14 Remediation Priorities

| Priority | Recommended Action |
|---|---|
| Immediate | Fix SQL injection vulnerabilities using prepared statements. |
| Immediate | Remove exposed database backups from public directories. |
| High | Enforce proper authentication and authorisation checks. |
| High | Strengthen PDF password protection. |
| Medium | Remove unnecessary document metadata. |
| Medium | Disable directory listing and restrict sensitive resources. |

---

## 6. Key Learnings

Through this practical, I gained hands-on experience in:

- Understanding web application authentication mechanisms.
- Identifying username enumeration and SQL injection vulnerabilities.
- Understanding authentication bypass.
- Extracting PDF password hashes.
- Performing wordlist-based password auditing.
- Using different wordlists for password recovery.
- Decrypting password-protected PDF files using qpdf.
- Extracting document metadata using ExifTool.
- Investigating exposed directories and database backups.
- Understanding sensitive information disclosure.
- Preparing vulnerability reports and remediation recommendations.

---

## 7. Repository Structure

```text
Networkwalks-Week4-Cybersecurity-Lab/
│
├── README.md
│
└── Week4-SS/
    │
    ├── LoginPage.png
    ├── SigningIn.png
    ├── 3Pdf.png
    │
    ├── pdf1password.png
    ├── pdf1output.png
    │
    ├── pdf2password.png
    ├── pdf2output.png
    │
    ├── pdf3failure.png
    ├── pdf3password.png
    ├── pdf3output.png
    │
    ├── SS1.png
    ├── SS2.png
    ├── StaffDetails.png
    └── Shareholders.png
```

---

## 8. Conclusion

The NetworkWalks Week 4 penetration-testing exercise provided practical exposure to identifying and understanding security vulnerabilities in a web application.

The assessment progressed from initial portal access and authentication testing to PDF password auditing, metadata extraction, and investigation of exposed database backup material.

The exercise demonstrated how individual security weaknesses can combine to create larger security risks. It also highlighted the importance of secure authentication, strong document protection, careful metadata handling, and proper backup management.

Overall, this practical strengthened my understanding of ethical hacking, black-box penetration testing, vulnerability assessment, and security remediation.

---

## 9. Ethical Considerations

All activities documented in this repository relate to the assigned educational training environment.

- Testing was limited to the authorised exercise scope.
- No unrelated systems were targeted.
- Sensitive information should be redacted before public sharing.
- Recovered passwords, credentials, and confidential database records should not be published.

**Project:** Mediroza General Hospital – Penetration Testing  
**Programme:** NetworkWalks Cybersecurity Programme  
**Module:** Ethical Hacking / Cybersecurity  
**Practical:** Week 4  
**Assessment:** Four Milestones  
**Repository Purpose:** Educational Documentation
