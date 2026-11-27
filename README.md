# NETWORKWALKS-B084-WK4-PENETRATION-TESTING---Mediroza-hospital

🛡️ Mediroza General Hospital – Penetration Testing & Vulnerability Assessment

An Authorized Black-Box Web Application Security Assessment

📌 Project Overview

This project documents an authorized black-box penetration testing and vulnerability assessment conducted against the Mediroza General Hospital web application.

The assessment focused on identifying security weaknesses in authentication mechanisms, encrypted PDF documents, directory access controls, sensitive metadata, and database backup exposure.

The engagement demonstrated how multiple security weaknesses could be chained together to expose confidential patient-related documents, employee information, and corporate records.

The assessment was conducted over a five-day period as part of NETWORKWALKS – Week 4, Batch B084.

🎯 Assessment Objectives

- Identify authentication vulnerabilities in the patient portal.
- Evaluate SQL injection risks in login mechanisms.
- Assess the security of encrypted PDF documents.
- Identify weak and default document passwords.
- Examine exposed directories and backup files.
- Analyze PDF metadata for sensitive information disclosure.
- Evaluate the potential impact of discovered vulnerabilities.
- Provide practical remediation recommendations.

🏢 Target Information

| Parameter | Details |
| :--- | :--- |
| **Client** | Mediroza General Hospital |
| **Target Website** | [https://medirozahospital.com](https://medirozahospital.com) |
| **Target IP Address** | `199.188.201.16` |
| **Assessment Type** | Black-Box Web Application Penetration Test |
| **Assessment Duration** | 5 Days |
| **Batch** | B084 |
| **Organization** | NETWORKWALKS |
| **Report Date** | 27 November 2026 |
| **Authorization** | Written Permission Granted |



🧰 Tools & Technologies Used

| Tool | Purpose |
| :--- | :--- |
| **Kali Linux** | Security Testing Environment |
| **cURL** | HTTP Requests and Reconnaissance |
| **SQL Injection Payloads** | Authentication Security Testing |
| **John the Ripper** | Offline Password Auditing |
| **PDF2John** | PDF Password Hash Extraction |
| **JTR Wordlist** | Password Auditing |
| **qpdf** | PDF Decryption and Analysis |
| **ExifTool** | PDF Metadata Extraction |
| **Web Browser** | Web Application Assessment |


🔬 Project Modules

M1 – Initial Access & Authentication Testing

Objective: Identify weaknesses in the patient portal authentication mechanism.

Activities:

- Performed initial web reconnaissance.
- Inspected "robots.txt" for exposed directory references.
- Identified the patient portal login endpoint.
- Tested login input handling for SQL injection.
- Evaluated authentication bypass possibilities.
- Reviewed the accessible patient lab report listing.

Key Finding: SQL Injection Authentication Bypass (F1 – Critical).


<img width="1345" height="621" alt="1000163846" src="https://github.com/user-attachments/assets/123b57f5-0962-4225-80e7-02635bb32db0" />


M2 – Data Extraction & Information Disclosure

Objective: Identify sensitive information exposed through publicly accessible resources.

Activities:

- Inspected legacy directories.
- Identified directory listing misconfiguration.
- Located an exposed SQL database backup.
- Reviewed database table structures and records.
- Examined employee and shareholder information.
- Identified sensitive operational metadata in PDF documents.

Key Findings:

- Full Database Backup Exposure (F2 – Critical).
- Directory Listing Enabled (F4 – High).
- Sensitive PDF Metadata Disclosure (F5 – Medium).
- Sensitive Directory Disclosure (F6 – Low).


<img width="783" height="446" alt="1000163853" src="https://github.com/user-attachments/assets/4ab3e503-b991-40e6-a74f-fa7e1ba91bb7" />


M3 – Password Cracking & PDF Security Analysis

Objective: Evaluate the strength of password protection applied to encrypted pathology reports.

Activities:

- Extracted password hashes from encrypted PDF documents using PDF2John.
- Audited password strength using John the Ripper.
- Used a predefined wordlist containing 3,556 entries.
- Identified weak and predictable passwords.
- Decrypted authorized test documents using qpdf.
- Examined document metadata using ExifTool.

Key Finding: Weak and Default PDF Passwords (F3 – High).

<img width="961" height="607" alt="1000163850" src="https://github.com/user-attachments/assets/70c7d7cf-0c4a-4863-967e-a687640d3564" />

<img width="1366" height="643" alt="1000163949" src="https://github.com/user-attachments/assets/7e562616-3b1f-4f7a-b5b2-9584aaaa5459" />


M4 – Penetration Testing Report & Risk Assessment

Objective: Consolidate the assessment results and provide actionable security recommendations.

Activities:

- Documented identified vulnerabilities.
- Evaluated severity and potential business impact.
- Mapped the attack chain.
- Prepared prioritized remediation recommendations.
- Compiled the final penetration testing report.

Overall Risk Rating: CRITICAL

📊 Vulnerability Assessment Summary


| ID | Vulnerability | Severity |
| :--- | :--- | :--- |
| **F1** | SQL Injection Authentication Bypass | 🔴 Critical |
| **F2** | Full Database Backup Exposure | 🔴 Critical |
| **F3** | Weak & Default PDF Passwords | 🟠 High |
| **F4** | Directory Listing Enabled | 🟠 High |
| **F5** | Sensitive PDF Metadata Disclosure | 🟡 Medium |
| **F6** | Sensitive Directory Disclosure via robots.txt | 🟢 Low |


🔗 Attack Chain Overview

The assessment identified the following sequence of security weaknesses:

1. Reconnaissance: Discovered sensitive directory references through "robots.txt".
2. Initial Access: Identified an SQL injection authentication bypass in the patient portal.
3. Document Analysis: Identified weak passwords protecting encrypted pathology reports.
4. Metadata Analysis: Discovered internal operational information within PDF metadata.
5. Directory Enumeration: Identified an exposed legacy directory with directory listing enabled.
6. Data Exposure: Discovered an SQL database backup containing employee and shareholder records.

🛠️ Recommended Security Improvements

| Area | Recommended Action |
| :--- | :--- |
| **Authentication** | Implement parameterized SQL queries and secure authentication controls. |
| **Database Security** | Remove publicly accessible database backups. |
| **Password Security** | Enforce strong, unique document passwords. |
| **Web Server** | Disable directory listing and indexing. |
| **PDF Security** | Remove sensitive metadata before document distribution. |
| **Information Disclosure** | Protect sensitive directories using proper access controls. |
| **Incident Response** | Review potential data exposure and applicable breach notification obligations. |



📸 Project Screenshots

This section contains visual evidence collected during the authorized assessment.

1. Initial Access

<img width="1345" height="621" alt="1000163846" src="https://github.com/user-attachments/assets/e65f461a-f9b0-4bd4-9549-a7868d4a0e6a" />

<img width="1345" height="593" alt="1000163847" src="https://github.com/user-attachments/assets/32881d89-5697-4740-bc12-65ebac9ac3aa" />


2. Data Extraction

<img width="1240" height="611" alt="1000163851" src="https://github.com/user-attachments/assets/e9ccb528-270a-4779-a490-7ff65066a2ff" />

<img width="783" height="446" alt="1000163853" src="https://github.com/user-attachments/assets/22feedfc-1f10-4a3a-bf30-48920416319e" />

3. Password Cracking

<img width="974" height="623" alt="1000163848" src="https://github.com/user-attachments/assets/33af8163-6df4-4e86-96ba-61b9f5f44578" />

<img width="972" height="619" alt="1000163849" src="https://github.com/user-attachments/assets/0f27541a-ca98-4744-a41b-b4d4f83578ef" />

<img width="961" height="607" alt="1000163850" src="https://github.com/user-attachments/assets/a64ed1d0-ad1e-4954-a80c-dd96a9b96deb" />

4. Vulnerability Assessment
   
<img width="1366" height="643" alt="1000163948" src="https://github.com/user-attachments/assets/0946f3bc-6d32-444d-9d18-e99ace6b13ea" />

<img width="1366" height="643" alt="1000163949" src="https://github.com/user-attachments/assets/3b669b13-796f-49de-8e3e-c2bb66910a39" />


5. Final Penetration Testing Report

The complete penetration testing report documents:

- Executive Summary
- Scope and Methodology
- Vulnerability Findings
- Proof of Exploitation
- Extracted Data Analysis
- Attack Chain Summary
- Risk Assessment
- Prioritized Remediation Roadmap

📚 Key Learning Outcomes

- Practical understanding of black-box web application penetration testing.
- Identification and analysis of SQL injection vulnerabilities.
- Understanding authentication bypass techniques.
- Hands-on experience with PDF password auditing.
- Database exposure and information disclosure analysis.
- Understanding the importance of secure file storage and access controls.
- Professional vulnerability reporting and remediation planning.

⚠️ Disclaimer

This project is documented for educational and authorized cybersecurity assessment purposes only.

All testing activities were conducted under written authorization and within the agreed scope and rules of engagement. The target information, findings, and evidence are confidential. 

🙏 Acknowledgement

Grateful to NETWORKWALKS for providing the opportunity to gain practical exposure to penetration testing and vulnerability assessment.

✍️ Author 

Siva Bharathi R | Cybersecurity intern. 
