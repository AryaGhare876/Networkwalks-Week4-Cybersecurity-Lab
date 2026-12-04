# Networkwalks-Week4-Cybersecurity-Lab
# Mediroza General Hospital – Penetration Testing

**Ethical Hacking | Week 4 | Batch B084**

## Project Overview

This project documents an educational penetration-testing assessment of the Mediroza General Hospital web application. The objective was to identify security vulnerabilities, understand their impact, perform the assigned security-testing activities, and document suitable remediation measures.

The practical was completed in four milestones:

1. Initial Access
2. Crack the Encryption
3. Deep Reconnaissance
4. Penetration Testing Report

## Tools and Technologies

- Kali Linux
- VMware Workstation
- Web Browser
- cURL
- wget
- qpdf
- ExifTool
- Wordlist-based password auditing

---

# Milestone 1 – Initial Access

The first milestone focused on reconnaissance and examining the hospital's patient portal.

### 1.1 Patient Portal Login Page

The patient login page was identified and opened in the browser.

![Patient Login Page](Week4-SS/LoginPage.png)

### 1.2 Testing the Login Form

The login form was tested using the inputs shown below. Different responses helped identify weaknesses in the authentication process, including username enumeration and SQL injection.

![Login Form Testing](Week4-SS/SigningIn.png)

### 1.3 Successful Access to the Patient Portal

After demonstrating the authentication vulnerability in the authorised lab, the patient portal became accessible. It displayed three encrypted pathology reports.

![Three Patient Reports](Week4-SS/3Pdf.png)

**Key observations:**
- The application revealed information through different login responses.
- SQL error messages exposed database query information.
- The authentication weakness allowed access to the patient reports in the lab.

---

# Milestone 2 – Crack the Encryption

The second milestone focused on evaluating the password protection of the three downloaded PDF reports.

PDF hashes were extracted and tested using the Networkwalks Password Cracker.

### 2.1 Patient Report 1

The password for the first PDF was successfully identified using the built-in wordlist.

**Password cracking result:**

![PDF 1 Password](Week4-SS/pdf1password.png)

**Cracking output:**

![PDF 1 Output](Week4-SS/pdf1output.png)

### 2.2 Patient Report 2

The second PDF was also successfully cracked using the built-in wordlist.

**Password cracking result:**

![PDF 2 Password](Week4-SS/pdf2password.png)

**Cracking output:**

![PDF 2 Output](Week4-SS/pdf2output.png)

### 2.3 Patient Report 3 – Initial Wordlist Failure

The third PDF could not be cracked using the default built-in wordlist. The tool exhausted the available passwords without finding a match.

![PDF 3 Initial Failure](Week4-SS/pdf3failure.png)

### 2.4 Using a Larger JTR Wordlist

A larger instructor-provided JTR wordlist was then used. This time, the password was successfully identified.

**Password cracking result:**

![PDF 3 Password](Week4-SS/pdf3password.png)

**Cracking output:**

![PDF 3 Output](Week4-SS/pdf3output.png)

### 2.5 Decrypting the Third PDF Using qpdf

After recovering the password, qpdf was installed in Kali Linux and used to create an unlocked copy of the third PDF.

The command used was:

```bash
qpdf --password='<recovered-password>' --decrypt patient_report_3.pdf report3_open.pdf
```

![qpdf Installation and Decryption](Week4-SS/SS1.png)

**Key learning:** A password-protected PDF is not necessarily secure if it uses a weak or predictable password. A larger wordlist may identify passwords that are absent from a smaller one.

---

# Milestone 3 – Deep Reconnaissance

The third milestone focused on extracting metadata from the unlocked PDF and connecting the discovered information with the earlier reconnaissance results.

### 3.1 PDF Metadata Analysis Using ExifTool

ExifTool was used to inspect the metadata of `report3_open.pdf`.

The metadata contained:
- An author field.
- A comment referring to a database backup stored in the `/old` directory.
- Information about the PDF creator and reporting software.

This provided an important clue for further investigation.

### 3.2 Identifying the Exposed Database Backup

The metadata clue was correlated with the `/old/` path previously identified in `robots.txt`.

The old directory contained an exposed SQL database backup named:

`mediroza_db_backup_2019.sql`

The backup was downloaded during the lab exercise.

![Metadata Analysis and SQL Backup Download](Week4-SS/SS2.png)

### 3.3 Analysing the SQL Database

The SQL backup contained database records, including staff and shareholder tables. The data was examined to understand the information exposed through the publicly accessible backup.

**Staff Details**

![Staff Details](Week4-SS/StaffDetails.png)

**Shareholder Details**

![Shareholder Details](Week4-SS/Shareholders.png)

### 3.4 Connecting the Metadata Clue

The author information extracted from the PDF metadata was correlated with the relevant IT administrator record in the lab's staff data.

This connected the PDF metadata clue with the exposed backup directory and completed the reconnaissance trail described in the project solution.

**Key observations:**
- PDF metadata can unintentionally reveal internal information.
- Directory listing can expose files that should not be publicly accessible.
- Database backups stored in public directories can expose confidential information.
- Information discovered during one testing phase can help investigate another vulnerability.

---

# Milestone 4 – Penetration Testing Report

The final milestone involved consolidating the vulnerabilities discovered during the assessment and identifying their potential impact.

## Findings Summary

| No. | Vulnerability | Affected Location | Risk |
|---:|---|---|---|
| 1 | Username Enumeration | `patient/login.php` | Medium |
| 2 | SQL Injection Login Bypass | `patient/login.php` | Critical |
| 3 | Encrypted PDF Access Following Login Bypass | `patient/reports/` | High |
| 4 | Weak PDF Passwords | Patient PDF Reports | High |
| 5 | Sensitive PDF Metadata Exposure | `patient_report_3.pdf` | Medium |
| 6 | Exposed Backup Directory and Directory Listing | `/old/` | Critical |
| 7 | Confidential Database Information Exposure | SQL Backup File | Critical |

## Recommended Remediation

| Vulnerability | Recommended Solution |
|---|---|
| Username Enumeration | Display the same error message for invalid usernames and passwords. |
| SQL Injection | Use prepared statements and parameterised queries. |
| PDF Access Control | Store sensitive PDFs outside the public web root and enforce access controls. |
| Weak PDF Passwords | Use strong, unique passwords and appropriate encryption. |
| Metadata Exposure | Remove unnecessary metadata before distributing documents. |
| Directory Listing | Disable directory listing on web server directories. |
| Exposed Database Backup | Remove backups from public directories and restrict access to authorised users. |

---

# Key Learnings

Through this practical, I gained hands-on experience with:

- Web reconnaissance using `robots.txt`.
- Identifying username enumeration.
- Understanding SQL injection and authentication bypass.
- PDF hash extraction and wordlist-based password auditing.
- Using different wordlists when an initial attempt fails.
- Decrypting password-protected PDFs using qpdf.
- Extracting document metadata using ExifTool.
- Identifying exposed database backups.
- Understanding information disclosure vulnerabilities.
- Preparing vulnerability findings and remediation recommendations.

---

# Repository Structure

```text
Networkwalks-Week4-Cybersecurity-Lab/
│
├── README.md
│
└── Week4-SS/
    ├── LoginPage.png
    ├── SigningIn.png
    ├── 3Pdf.png
    ├── pdf1password.png
    ├── pdf1output.png
    ├── pdf2password.png
    ├── pdf2output.png
    ├── pdf3failure.png
    ├── pdf3password.png
    ├── pdf3output.png
    ├── SS1.png
    ├── SS2.png
    ├── StaffDetails.png
    └── Shareholders.png
```

---

# Conclusion

The Mediroza penetration-testing exercise demonstrated how multiple security weaknesses can combine to create serious risks for a web application.

Starting with basic reconnaissance, the assessment progressed through authentication testing, PDF password auditing, metadata inspection and database backup analysis. The findings highlighted the importance of secure authentication, parameterised queries, strong encryption, careful metadata handling and proper backup protection.

This practical strengthened my understanding of penetration-testing methodology and the importance of identifying, documenting and remediating security vulnerabilities.

---

**Project:** Mediroza General Hospital – Penetration Testing  
**Module:** Ethical Hacking / Cybersecurity  
**Batch:** B084 
**Practical:** Week 4  
**Purpose:** Educational and authorised security assessment
