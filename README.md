# Web Application Security Assessment Using DVWA

## Overview
This project focuses on web application security assessment, vulnerability mitigation, and secure reconfiguration using DVWA, OWASP ZAP, Nikto, and Docker.

The project follows an OWASP-aligned methodology to identify, verify, mitigate, and re-scan common web application vulnerabilities in a controlled containerized environment.

## Project Topic
Web Application Security Assessment, Vulnerability Mitigation, and Secure Reconfiguration Using DVWA, OWASP ZAP, and Nikto in a Containerized Environment

## Project Goal
The goal of this project is to perform a practical security assessment on a vulnerable web application, apply security hardening, and verify that the security posture improved after mitigation.

## Tools Used
- DVWA
- Docker
- Docker Compose
- OWASP ZAP
- Nikto
- Apache
- Browser Developer Tools

## Security Concepts Covered
- OWASP Top 10
- SQL Injection
- Cross-Site Scripting
- Command Injection
- Brute Force Attacks
- Security Misconfiguration
- HTTP Security Headers
- Vulnerability Scanning
- Penetration Testing
- Secure Reconfiguration

## Methodology
The project follows a six-stage workflow:

1. Environment setup using Docker Compose
2. Manual vulnerability verification
3. Baseline automated scan using OWASP ZAP and Nikto
4. Security hardening using Apache headers and DVWA security settings
5. Post-fix manual verification
6. Post-fix scan and comparison

## Vulnerabilities Tested
The project tested and verified several vulnerabilities, including:

- SQL Injection
- Reflected XSS
- Brute Force
- Command Injection
- Missing HTTP Security Headers
- Directory Browsing
- Cookie Security Issues
- Server Version Disclosure

## Security Hardening Applied
The project applied security improvements such as:

- Raising DVWA security level from Low to High
- Enabling parameterized queries
- Applying output encoding
- Adding Apache security headers:
  - X-Content-Type-Options
  - X-Frame-Options
  - X-XSS-Protection
  - Content-Security-Policy

## Results
The security improvements reduced OWASP ZAP alerts from 11 alerts before hardening to 4 alerts after hardening.

| Metric | Before Hardening | After Hardening |
|---|---:|---:|
| ZAP Alerts | 11 | 4 |
| Reduction | - | ~64% |

## Key Findings
- SQL Injection was blocked after raising the DVWA security level.
- Reflected XSS payloads were escaped and no longer executed.
- Missing security header alerts were resolved.
- Directory browsing issues were fixed.
- Brute force and command injection attacks were mitigated.
- Some residual server-level issues require deeper Apache configuration changes.

## Files in This Repository
```text
Web-Application-Security-Assessment-DVWA/
│
├── Information system security_project.docx
└── README.md
