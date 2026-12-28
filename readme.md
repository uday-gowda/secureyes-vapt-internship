# SecurEyes — Application VAPT Internship & Final Assessment

Portfolio documentation, 12-week learning curriculum, and final Vulnerability Assessment & Penetration Testing (VAPT) deliverables completed by **Uday Gowda M** during an **Application Security / VAPT Internship** at **SecurEyes Techno Services Pvt. Ltd.** (Bengaluru, India).

> **Authorized Lab Notice:** All testing documented in this repository was conducted strictly against an authorized, isolated local lab instance of **PHPGurukul Hostel Management System v3.0** (`Windows XAMPP` on `localhost`). No live production systems, third-party services, or real user data were targeted.

## Repository Contents

```text
secureyes-vapt-internship/
├── README.md
├── report/
│   ├── Hostel_MS_v3_VAPT_Final_Report.pdf            # 60-page Final Report v1.0 (PDF)
│   └── Hostel_MS_v3_VAPT_Final_Report.docx           # 60-page Final Report v1.0 (Word)
├── presentation/
│   └── Application_VAPT_Internship_Presentation.pptx # 8-slide internship & findings deck
└── docs/
    └── internship-completion-letter.pdf              # To be added upon completion (Jan 2027)
```

## Internship Overview

| Field | Details |
| --- | --- |
| **Organization** | SecurEyes Techno Services Pvt. Ltd. |
| **Role** | Web Application Security / VAPT Intern |
| **Internship Duration** | September 2026 – January 2027 |
| **Assessment Window** | December 14–18, 2026 *(Review: Dec 18–23, 2026)* |
| **Final Report Issued** | December 24, 2026 (`v1.0 — VAPT-HMS-v3-2026-FINAL`) |
| **Completion Letter** | Pending *(to be uploaded to `docs/` upon completion in January 2027)* |
| **Location** | Bengaluru, India |
| **Standards & Frameworks** | OWASP Top 10:2021 / 2025, OWASP WSTG v4.2, PTES, NIST SP 800-115, CWE, CVSS v3.1 |
| **Tooling** | Burp Suite (Proxy, Repeater, Intruder), Chrome DevTools, Wappalyzer, NVD, Snyk |

## Internship Completion Letter

- **Status:** Pending — internship runs through **January 2027**.
- **Target Path:** `docs/internship-completion-letter.pdf` *(will be published here upon official completion)*.

## 12-Week Learning Curriculum

| Week | Topics Covered | Key Deliverable |
| --- | --- | --- |
| **Week 1** | AppSec fundamentals, SDLC, HTTP/HTTPS, VAPT methodology, Burp Suite intro | Lab Setup Completed |
| **Week 2** | OWASP Top 10 (Part 1): Access Control, Crypto, Injection, Insecure Design, Misconfig | OWASP Labs & Notes |
| **Week 3** | OWASP Top 10 (Part 2): Vulnerable Components, Auth Failures, Integrity, Logging, SSRF | OWASP Exercises |
| **Week 4** | Reconnaissance & Attack Surface Mapping, endpoint discovery, tech fingerprinting | Attack Surface Doc |
| **Week 5** | Authentication & Session Management: MFA, password policy, session & cookie testing | Test Evidence |
| **Week 6** | Input Validation & Injection: SQLi, XSS, Command Injection, File Upload testing | Vulnerability Findings |
| **Week 7** | Authorization & Access Control: IDOR, Privilege Escalation, Forced Browsing, RBAC | Access Control Findings |
| **Week 8** | Business Logic Security: workflow manipulation, transaction bypass, abuse cases | Business Logic Findings |
| **Week 9** | API Security (OWASP API Top 10): REST APIs, JWT testing, OAuth, API authorization | API Security Report |
| **Week 10** | Advanced Web Testing: SSRF, Deserialization, Race Conditions, CORS, Security Headers | Advanced Findings |
| **Week 11** | End-to-End Application Assessment: full VAPT assessment of a demo application | Draft VAPT Report |
| **Week 12** | Retesting, validation, risk rating, remediation review, and report walkthrough | Final Report & Deck |

## Final Assessment Summary — PHPGurukul Hostel Management System v3.0

- **Overall Security Posture:** **CRITICAL**
- **Target Scope:** Student Portal (`/hostel/`) and Admin Panel (`/hostel/admin/`) on an isolated local Windows XAMPP lab (`Apache/2.4.71`, `PHP/8.3.37`, `OpenSSL 3.5.9`, `MySQL`, `jQuery 1.10.2`, `DataTables 1.10.11`)
- **Methodology:** Grey-box manual testing following scoping, reconnaissance, vulnerability analysis, controlled benign PoC validation, and structured reporting

### Findings by Severity (`32` Total)

| Severity | Count | Share | Finding IDs | Remediation Window |
| --- | --- | --- | --- | --- |
| **Critical** | 4 | 12% | `VAPT-01` – `VAPT-04` | Immediate (0–7 days) |
| **High** | 6 | 19% | `VAPT-05` – `VAPT-07`, `VAPT-14`, `VAPT-20`, `VAPT-26` | Short-Term (7–30 days) |
| **Medium** | 12 | 38% | `VAPT-08` – `VAPT-10`, `VAPT-15` – `VAPT-17`, `VAPT-21`, `VAPT-23` – `VAPT-25`, `VAPT-27`, `VAPT-28` | Medium-Term (30–60 days) |
| **Low** | 9 | 28% | `VAPT-11`, `VAPT-12`, `VAPT-18`, `VAPT-19`, `VAPT-22`, `VAPT-29` – `VAPT-32` | Planned Hardening (60–90 days) |
| **Informational** | 1 | 3% | `VAPT-13` | Next Maintenance Cycle |

### Findings by OWASP Top 10:2021 Category

| Category | Count |
| --- | --- |
| A07: Auth & Session Failures | 11 |
| A05: Security Misconfiguration | 6 |
| A06: Outdated Components | 3 |
| A03: Injection / XSS | 3 |
| A02: Cryptographic Failures | 3 |
| A01: Broken Access Control | 3 |
| A09: Logging & Monitoring | 1 |
| A08: Integrity Failures | 1 |
| Defense-in-Depth (Info) | 1 |

### Complete Findings Index

| ID | Finding Title | Severity | CWE / OWASP | Affected Scope |
| --- | --- | --- | --- | --- |
| `VAPT-01` | Vertical Privilege Escalation / Forced Browsing | Critical | CWE-862 / CWE-269 · A01:2021 | `/hostel/admin/*` |
| `VAPT-02` | Plaintext Password Storage | Critical | CWE-256 · A02:2021 | Backend credential store |
| `VAPT-03` | Cleartext Password Disclosure in Response | Critical | CWE-200 · A02:2021 | `forgot-password.php` |
| `VAPT-04` | Weak Password Recovery (No OTP/Token) | Critical | CWE-640 · A07:2021 | `forgot-password.php` |
| `VAPT-05` | Stored XSS — Complaint Registration | High | CWE-79 · A03:2021 | `register-complaint.php` |
| `VAPT-06` | Stored XSS — Student Profile (`fname` / `mname`) | High | CWE-79 · A03:2021 | `my-profile.php` |
| `VAPT-07` | Cross-Role `PHPSESSID` Session Collision | High | CWE-384 · A07:2021 | `/hostel/`, `/hostel/admin/` |
| `VAPT-08` | Cross-Site Request Forgery (CSRF) | Medium | CWE-352 · A01:2021 | State-changing forms |
| `VAPT-09` | Missing Login Brute-Force Rate Limiting | Medium | CWE-307 · A07:2021 | `index.php`, `/hostel/admin/` |
| `VAPT-10` | Weak Password Policy | Medium | CWE-521 · A07:2021 | `registration.php`, `change-password.php` |
| `VAPT-11` | Missing CAPTCHA on Login | Low | CWE-799 · A07:2021 | `index.php`, `/hostel/admin/` |
| `VAPT-12` | Server & PHP Version Header Disclosure | Low | CWE-200 · A05:2021 | HTTP response headers |
| `VAPT-13` | Missing Password-Change Notification | Informational | Defense-in-Depth | `change-password.php` |
| `VAPT-14` | Outdated Apache HTTP Server (`2.4.71`, e.g., `CVE-2026-137827`) | High | CWE-1104 · A06:2021 | Web server (`Apache 2.4.71`) |
| `VAPT-15` | Outdated jQuery Library (`1.10.2`, incl. `CVE-2020-11023` KEV) | Medium | CWE-1104 · A06:2021 | Frontend JavaScript |
| `VAPT-16` | Outdated DataTables Library (`1.10.11`, `CVE-2020-28458`) | Medium | CWE-1321 · A06:2021 | Frontend JavaScript |
| `VAPT-17` | Missing `HttpOnly` Flag on `PHPSESSID` | Medium | CWE-1004 · A05:2021 | `PHPSESSID` cookie |
| `VAPT-18` | Missing `Secure` Flag on `PHPSESSID` | Low | CWE-614 · A05:2021 | `PHPSESSID` cookie |
| `VAPT-19` | Missing `SameSite` Attribute on `PHPSESSID` | Low | CWE-1275 · A05:2021 | `PHPSESSID` cookie |
| `VAPT-20` | Cleartext Credential Transmission (HTTP) | High | CWE-319 · A02:2021 | `index.php` (port 80) |
| `VAPT-21` | Improper Input Validation & Filtering | Medium | CWE-20 · A03:2021 | Student & admin input forms |
| `VAPT-22` | Predictable Sequential IDs in URL (`?id=1`) | Low | CWE-639 · A01:2021 | `/hostel/admin/edit-room.php` |
| `VAPT-23` | Missing Multi-Factor Authentication (MFA) | Medium | CWE-308 · A07:2021 | `index.php`, `/hostel/admin/` |
| `VAPT-24` | Missing Re-Authentication (Sensitive Actions) | Medium | CWE-306 · A07:2021 | `my-profile.php`, `edit-room.php` |
| `VAPT-25` | Insufficient Session Expiration (41-min idle test) | Medium | CWE-613 · A07:2021 | `/hostel/`, `/hostel/admin/` |
| `VAPT-26` | Session Fixation (No ID Regeneration) | High | CWE-384 · A07:2021 | `index.php`, `dashboard.php`, `/hostel/admin/` |
| `VAPT-27` | Active Sessions Persist After Password Change | Medium | CWE-613 · A07:2021 | `change-password.php` |
| `VAPT-28` | Account Enumeration (Password Reset) | Medium | CWE-204 · A07:2021 | `forgot-password.php` |
| `VAPT-29` | Missing HTTP Security Headers & Clickjacking | Low | CWE-693 · A05:2021 | `/hostel/admin/dashboard.php` |
| `VAPT-30` | External CDN (jsDelivr) Missing SRI | Low | CWE-353 · A08:2021 | `dashboard.php` (`bootstrap.bundle.min.js`) |
| `VAPT-31` | Insufficient Security Logging & Alerting | Low | CWE-778 · A09:2021 | `/hostel/admin/access-log.php` |
| `VAPT-32` | Verbose PHP Error & File-Path Disclosure | Low | CWE-209 · A05:2021 | `index.php` (line 25) |

### Verified Mitigated Controls (`8`)

- **SQL Injection Prevention** (Login authentication) — Mitigated
- **Horizontal IDOR Protection** (Profile updates & complaint details) — Mitigated
- **File Upload Restriction** (Complaint `.php` upload) — Mitigated
- **Server-Side Fee Validation** (`book-hostel.php` `fpm` tampering) — Mitigated
- **Single-Booking Constraint** (`book-hostel.php` reservation logic) — Enforced
- **Current Runtime Patch Level** (`PHP 8.3.37`, `OpenSSL 3.5.9`) — Up to date
- **Cache-Control on Auth Pages** (`/hostel/admin/dashboard.php`) — Mitigated (`no-store, no-cache, must-revalidate`)
- **Server-Side Logout Invalidation** (`dashboard.php` after Logout) — Mitigated

## Related Public Security Work

- **Live Website Security Audit:** [heepa-web-security-audit](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fuday-gowda%2Fheepa-web-security-audit) — Defensive security header audit, Cloudflare edge hardening, and live retest report for `heepa.in`.

## Disclaimer

This repository is published strictly for educational and portfolio demonstration purposes. All testing used controlled dummy accounts and benign proof-of-concept values inside an isolated local environment. Do not attempt unauthorized security testing against systems you do not own or have explicit permission to assess.

## Author

- **Uday Gowda M** — [github.com/uday-gowda](https://github.com/uday-gowda) · [linkedin.com/in/udaygowdam](https://www.linkedin.com/in/udaygowdam/)