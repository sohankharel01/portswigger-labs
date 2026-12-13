# PortSwigger Lab Write-up

## Lab Information

- **Lab Name:** Source Code Disclosure via Backup Files
- **PortSwigger URL:**https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files
- **Category:** Information Disclosure
- **Difficulty:** Apprentice
- **Status:** Completed
- **Date:** 2026-12-13

---

## 1. Objective

The objective of this lab was to identify publicly accessible backup files that could expose an application's source code.

## 2. Vulnerability Overview

Source code disclosure occurs when an application unintentionally exposes its source code to unauthorized users.

Backup files may contain sensitive application information. If these files are publicly accessible, attackers may download and examine them.

## 3. Lab Environment

- Platform: PortSwigger Web Security Academy
- Tool: Burp Suite
- Browser: Web Browser

## 4. Methodology

1. Opened the lab application.
2. Accessed the `robots.txt` file.
3. Reviewed the `Allow` and `Disallow` directives.
4. Investigated interesting paths for publicly accessible backup files.
5. Examined the exposed source code.
6. Used the discovered information to complete the lab.

## 5. Evidence

### 1. Robots.txt Inspection
![Robots.txt](screenshots/01-robots-txt.png)

### 2. Backup File Discovery
![Backup File](screenshots/02-backup-file.png)

### 3. Source Code Disclosure
![Source Code](screenshots/03-source-code.png)

### 4. Lab Completion
![Lab Solved](screenshots/04-lab-solved.png)

## 6. Result

Successfully discovered a publicly accessible backup file that exposed the application's source code and completed the lab.

## 7. Impact

An attacker could potentially:

- Access confidential source code.
- Discover internal application logic.
- Find hardcoded credentials or sensitive information, if present.
- Use the disclosed information to identify further vulnerabilities.

## 8. Root Cause

A backup file containing application source code was stored in a publicly accessible location without proper access restrictions.

## 9. Remediation

- Do not store backup files in publicly accessible directories.
- Remove unnecessary backup files from production servers.
- Restrict access to sensitive files.
- Configure web servers to block access to backup files.
- Never store credentials or API keys directly in source code.

## 10. Key Takeaways

- Learned how to inspect `robots.txt`.
- Understood that `Disallow` does not prevent unauthorized access.
- Learned how publicly accessible backup files can expose source code.
- Understood the importance of protecting sensitive files.

---

**Author:** SohanSec  
**Learning Platform:** PortSwigger Web Security Academy  
**Purpose:** Educational and authorized security testing.
