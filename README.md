# Vulnerability reports

Security findings I have reported and published. Each report, with its proof of concept, is an issue in this repository.

| CVE | Advisory | Product | Vulnerability | Report |
|---|---|---|---|---|
| [CVE-2026-19230](https://nvd.nist.gov/vuln/detail/CVE-2026-19230) | [GHSA-395c-4p59-c3px](https://github.com/advisories/GHSA-395c-4p59-c3px) | SourceCodester Photo Share Website 1.0 | Stored XSS in `/social/ajax.php?action=save_upload` | [#1](https://github.com/Andyov0/cve/issues/1) |
| [CVE-2026-19231](https://nvd.nist.gov/vuln/detail/CVE-2026-19231) | [GHSA-6xff-q3mm-r426](https://github.com/advisories/GHSA-6xff-q3mm-r426) | SourceCodester Simple Doctor's Appointment System 1.0 | SQL injection in `/doctors/admin/ajax.php?action=delete_appointment` | [#3](https://github.com/Andyov0/cve/issues/3) |
| [CVE-2026-90856](https://nvd.nist.gov/vuln/detail/CVE-2026-90856) | [GHSA-43c6-993w-2c32](https://github.com/advisories/GHSA-43c6-993w-2c32) | SourceCodester College Notes Gallery Management System 1.0 | Unauthorised administrator account creation in `signup.php` | [#4](https://github.com/Andyov0/cve/issues/4) |
| — | — | SourceCodester Simple Doctor's Appointment System 1.0 | SQL injection in `/doctors/admin/ajax.php?action=login` | [#2](https://github.com/Andyov0/cve/issues/2) |

All testing was done against local installations of the affected software.
