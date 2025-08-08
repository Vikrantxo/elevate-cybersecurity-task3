
# Task 3: Vulnerability Scan Report

## Objective
The objective of this task was to use a free vulnerability scanner to identify common vulnerabilities on a local computer, review the generated report, and research potential mitigations. This task was completed using Tenable Nessus Essentials.

## Process
1.  Installed and configured Nessus Essentials on a Kali Linux virtual machine.
2.  Set up and launched a "Basic Network Scan" targeting the local machine (`localhost` - 127.0.0.1).
3.  Waited for the scan to complete and then exported the results.
4.  Reviewed the generated report to identify and document the most critical vulnerabilities based on their severity and CVSS scores.

## Scan Summary
The scan successfully identified a total of 81 issues on the host. The vulnerabilities were prioritized by severity as follows:

* **Critical:** 2
* **High:** 3
* **Medium:** 6
* **Low:** 0
* **Informational:** 70

The most severe vulnerabilities were found in outdated versions of Node.js and SQLite.

*(It is recommended to add a screenshot here of your Nessus scan's results dashboard.)*
![Nessus Scan Summary](./scan_dashboard.png)

## Analysis of Critical Vulnerabilities

As required, here is a detailed analysis of the most significant vulnerabilities identified in the scan.

### 1. Node.js - Multiple Vulnerabilities
* **Severity:** Critical (CVSS Score: 9.8)
* **Description:** The scan detected an outdated version of Node.js (20.11.0). This version is affected by multiple critical vulnerabilities, as detailed in the February 14, 2024 Security Release.
* **Potential Risk:** According to the report, these vulnerabilities could allow an unprivileged user to inject code and gain elevated privileges (CVE-2024-21892) or allow a remote attacker to cause a Denial of Service (DoS) (CVE-2024-22019).
* **Recommended Mitigation:** The clear solution is to patch the software by upgrading to Node.js version 20.11.1 or later.

### 2. SQLite - Multiple Vulnerabilities
* **Severity:** High
* **Description:** The scan identified an outdated version of SQLite (3.46.1).
* **Potential Risk:** This vulnerability could be triggered to cause a Heap Buffer Overflow, potentially leading to arbitrary code execution (CVE-2025-3277). This is a serious risk as it could allow an attacker to take control of the system.
* **Recommended Mitigation:** The recommended solution is to upgrade to SQLite version 3.49.1 or later.

## Key Learnings
* **Vulnerability Scanning** is an automated process for identifying known security weaknesses in systems. It is different from **Penetration Testing**, which is a more manual and active process of trying to exploit those weaknesses.
* **CVSS (Common Vulnerability Scoring System)** is a critical industry standard for rating the severity of vulnerabilities. The 9.8 score for the Node.js issue immediately signals it as a top priority for remediation.
* **Prioritization** is key. Based on the CVSS scores, the Critical Node.js vulnerability should be fixed before the High SQLite vulnerability, and both should be addressed before any Medium or Low issues.
