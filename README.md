# Networkwalks-BO84E-week-04-Penetration-Testing-Report-
Penetration-testing and Vulnerability Assessment Report 
# Penetration Testing & Vulnerability Assessment Report
**Client:** Mediroza General Hospital
**Target Infrastructure:** [https://medrozahospital.com](https://medrozahospital.com)
**Assessment Type:** Black Box Penetration Test
**Assessment Duration:** 3 Days
**Date:** November 26, 2026
## 1. Executive Summary
A 3-day Black Box Penetration Test was conducted against Mediroza General Hospital’s web infrastructure ([https://medrozahospital.com](https://medrozahospital.com)) to evaluate its security posture, identify exploitable vulnerabilities, and assess the confidentiality and integrity of sensitive patient and corporate data.
The engagement revealed **Critical** security flaws across authentication/access controls, document encryption practices, and server-side file exposure. By chaining these vulnerabilities, an external attacker with no prior credentials could gain unauthorized access to restricted web directories, extract and decrypt confidential patient medical lab reports, uncover hidden file metadata leading to exposed server resources, and exfiltrate sensitive internal records—specifically complete employee salary schedules and hospital shareholder ownership details.
**Overall Risk Posture:** **CRITICAL**
Immediate remediation is strongly advised to prevent severe regulatory penalties, patient privacy breaches, and operational or reputational harm.
## 2. Scope and Methodology
### Scope & Rules of Engagement
 * **In-Scope Target:** [https://medrozahospital.com](https://medrozahospital.com)
 * **Testing Approach:** Black Box (zero prior internal knowledge or credentials provided).
 * **Constraints & Restrictions:** Testing was strictly confined to the target domain over a 3-day window. Social engineering, Denial-of-Service (DoS/DDoS) attacks, and testing against out-of-scope third-party infrastructure were explicitly excluded.
### Assessment Methodology
 1. **Reconnaissance & Enumeration:** Passive and active discovery of web endpoints, directories, parameters, and authentication entry points.
 2. **Vulnerability Analysis & Exploitation (M1):** Testing authentication mechanisms, input validation, and access controls to gain unauthorized access to restricted resources.
 3. **Cryptographic & File Analysis (M2):** Inspecting retrieved encrypted files, analyzing encryption schemes, and performing targeted password recovery.
 4. **Post-Exploitation & Metadata Pivoting (M3):** Deep inspection of file metadata, embedded properties, and server paths to identify secondary critical data exposures.
 5. **Reporting & Remediation (M4):** Documenting technical evidence, assigning risk ratings, and providing actionable fixes.
### Tools & Environment
 * **Web Proxy & Exploitation:** [Insert tools used, e.g., Burp Suite, OWASP ZAP, curl, SQLmap]
 * **Reconnaissance & Directory Brute-Forcing:** [Insert tools used, e.g., Gobuster, ffuf, Nmap]
 * **Password Cracking & Metadata Inspection:** [Insert tools used, e.g., John the Ripper (pdf2john), Hashcat, ExifTool, strings]
## 3. Findings and Proof of Exploitation
### Finding 1 (M1): Unauthorized Access to Restricted Patient Lab Reports
 * **Severity:** High / Critical
 * **Affected Endpoint:** [Insert vulnerable URL/endpoint, e.g., /portal/login or /reports/]
 * **Vulnerability Description:** Weaknesses in authentication and input handling ([specify exact flaw exploited, e.g., SQL Injection authentication bypass / IDOR / exposed directory listing]) allowed an unauthenticated attacker to bypass access controls and retrieve three confidential patient laboratory reports in PDF format.
 * **Extracted Files:**
   1. [Filename_1.pdf] — Patient Lab Report 1
   2. [Filename_2.pdf] — Patient Lab Report 2
   3. [Filename_3.pdf] — Patient Lab Report 3
 * **Proof of Exploitation:**
   * [Insert Screenshot 1: Reconnaissance / Exploitation payload showing access bypass]
   * [Insert Screenshot 2: Listing or download confirmation of the 3 retrieved PDF files]
### Finding 2 (M2): Weak Encryption on Confidential Patient PDF Files
 * **Severity:** High
 * **Affected Assets:** The 3 retrieved patient PDF lab reports
 * **Vulnerability Description:** Although the three patient PDF reports were password-protected, cryptographic analysis revealed distinct, recoverable password mechanisms across the files rather than strong, uniformly enforced encryption standards. Using tailored wordlist attacks and format-specific cracking techniques ([specify exact methods used per file, e.g., dictionary attack with rockyou.txt, mask attack, metadata-derived password]), the encryption on all three documents was broken.
 * **Recovered Contents Summary:**
   * **File 1 ([Filename_1.pdf]):** Password cracked ([Insert password or redact partially per policy]). Contains [summarize patient lab data uncovered].
   * **File 2 ([Filename_2.pdf]):** Password cracked ([Insert password or redact partially]). Contains [summarize patient lab data uncovered].
   * **File 3 ([Filename_3.pdf]):** Password cracked ([Insert password or redact partially]). Contains [summarize patient lab data uncovered].
 * **Proof of Exploitation:**
   * [Insert Screenshot 3: Hash extraction / cracking output for all 3 PDFs]
   * [Insert Screenshot 4: Decrypted PDF contents confirming full read access]
### Finding 3 (M3): Critical Server Data Exposure (Employee Salaries & Shareholder Records)
 * **Severity:** Critical
 * **Affected Endpoint:** [Insert exposed server path / hidden URL discovered from file properties]
 * **Vulnerability Description:** A thorough inspection of the non-visible file properties and embedded metadata ([specify exact artifact, e.g., Author/Comment fields, embedded URL, internal server path in ExifTool]) within the decrypted documents revealed a reference pointing to an unprotected internal directory/resource on the Mediroza General Hospital web server. Accessing this endpoint exposed highly confidential corporate records without authentication.
 * **Summary of Exposed Confidential Data:**
   1. **Employee Salary Records ([Insert source filename]):**
     * Complete payroll/compensation breakdown across hospital staff ([Insert total employee count, key roles/departments, and salary range/summary uncovered]).
   2. **Hospital Shareholder Details ([Insert source filename]):**
     * Full ownership registry detailing shareholder names, equity percentages, share counts, and contact/investment records ([Insert summary of shareholders and ownership stakes uncovered]).
 * **Proof of Exploitation:**
   * [Insert Screenshot 5: Metadata/file property inspection revealing the hidden server path]
   * [Insert Screenshot 6: Access to the exposed employee salary records]
   * [Insert Screenshot 7: Access to the exposed hospital shareholder details]
## 4. Risk Rating Matrix
| ID | Finding Title | Milestone | Risk Rating | Justification |
|---|---|---|---|---|
| **VULN-01** | Unauthorized Access to Patient Lab Reports | M1 | **Critical** | Unauthenticated attackers can bypass access controls to exfiltrate protected health information (PHI), leading to direct patient privacy violations and legal liability. |
| **VULN-02** | Weak / Recoverable PDF Encryption | M2 | **High** | Predictable or low-entropy passwords allow offline cracking of sensitive medical records once files are obtained. |
| **VULN-03** | Unauthenticated Server Exposure of Payroll & Shareholder Data | M3 | **Critical** | Internal metadata leakage combined with missing server-side access controls exposes sensitive financial, HR, and corporate governance records to the public internet. |
## 5. Recommendations and Remediation
### 1. Enforce Strong Authentication & Server-Side Access Controls (VULN-01 & VULN-03)
 * **Fix Authentication & Input Handling:** Remediate the entry-point vulnerability ([e.g., implement parameterized queries / prepared statements to eliminate SQL injection, enforce strict session validation, and fix IDOR checks]) so every request verifies user authorization before serving files.
 * **Restrict Sensitive Directories:** Move all patient reports, payroll spreadsheets, and corporate governance documents outside the public web root (public_html / www). Serve authorized files exclusively through an authenticated backend API with role-based access control (RBAC) and disable directory indexing across the web server.
### 2. Upgrade Document Encryption & Key Management Standards (VULN-02)
 * **Strong Encryption & Entropy:** Enforce AES-256 encryption for all exported sensitive documents and require high-entropy, randomly generated passwords (minimum 14–16 characters) transmitted out-of-band rather than predictable or reused passwords.
### 3. Strip Metadata Before File Distribution (VULN-03)
 * **Automated Metadata Scrubbing:** Implement an automated sanitization pipeline (e.g., using ExifTool or PDF sanitization libraries) to strip author names, internal file paths, revision histories, and custom properties from all documents before storage or external delivery.
