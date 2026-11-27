#### Penetration Testing Report — Mediroza General Hospital

**Prepared By:** Bigyan Tamang
**Program:** NetworkWalks Cybersecurity Academy — Capstone Assessment
**Target:** https://medirozahospital.com (Lab Environment)
**Assessment Type:** Black-Box Web Application Penetration Test
**Duration:** 5 Days 


This repository contains a black-box web application penetration testing report for **Mediroza General Hospital**. The objective of the 5-day engagement was to simulate an external, unauthenticated attacker and evaluate the exposure of patient pathology reports, staff PII, and corporate records. 

**[Read the Full Penetration Testing Report (PDF)](Mediroza_General_Hospital_Pentest_Report_Bigyan_Tamang.pdf)** 

####  Key Findings

IDVulnerabilitySeverityImpact
****M1****
Exposed Database Backup (/old/)**Critical**Publicly accessible mediroza_db_backup_2019.sql leaking employee PII, national IDs, salaries, and shareholder records.
****M2****
Weak PDF Password Protection**High**Encrypted patient pathology reports cracked offline via pdfcrack using weak passwords (123456, password, !@#$%^&*).
****M3****
Directory Listing Enabled**Medium**Open directory indexing on /patient/ and /staff/ exposing internal PHP endpoints and login portals.
****M4****
PDF Document Metadata Leak**Low**pdfinfo revealed internal CMS versioning (Mediroza CMS 1.4.2) and staff username (j.malik).
****M5****
Exposed Server Error Logs**Low**Publicly readable 251 KB error_log file inside /patient/.

 Key Findings
Export to Sheets

Export to Sheets

Exporting to Google Sheets…

Created a new spreadsheet

Open Sheets.

Failed to export table. Try again later.

####  Tools Used

* **Reconnaissance:** Firefox (Kali Linux 2026.3), Manual Directory Enumeration
* **Cryptographic Analysis:** pdfcrack, qpdf, NetworkWalks Hash Calculator
* **Metadata Inspection:** pdfinfo

####  Remediation Summary

1. **Remove Public Backups:** Delete /old/mediroza_db_backup_2019.sql from the web root and store backups in encrypted, access-controlled storage.
2. **Enforce Strong Passwords:** Replace weak dictionary PDF passwords with randomly generated 12–16+ character secrets.
3. **Disable Directory Indexing:** Apply Options -Indexes globally across the web server configuration.
4. **Sanitize PDF Metadata:** Strip Author, Creator, and Producer fields before generating patient reports.
5. **Restrict Log Access:** Move error_log outside the public web directory and block HTTP access to *.log files.

#### ⚠️ Disclaimer

*This assessment was performed strictly within an authorized educational lab environment provided by NetworkWalks Cybersecurity Academy. All data, patient names, and records referenced in this report are simulated for training purposes.*
