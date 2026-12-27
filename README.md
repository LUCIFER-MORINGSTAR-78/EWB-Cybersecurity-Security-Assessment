# EWB Cybersecurity Security Assessment

**EWB AI-Powered Cybersecurity Internship — Batch 4**  
**Project:** Authorized Security Assessment of a Metasploitable 2 lab environment using Kali Linux.

## Project overview

This mini project documents a controlled security assessment performed against a Metasploitable 2 virtual machine in an isolated VirtualBox Host-Only network. The work covers reconnaissance, TCP port and service enumeration, web-service checks, vulnerability research, evidence collection, risk assessment, and remediation recommendations.

## Scope and authorization

- **Assessment system:** The user's own Metasploitable 2 virtual machine.
- **Assessment workstation:** Kali Linux.
- **Network:** Isolated VirtualBox Host-Only lab (192.168.56.0/24).
- **Target:** 192.168.56.101.
- **Testing boundary:** Discovery and non-exploitative validation only.
- No exploitation, password attacks, unauthorized access, or testing of third-party systems was performed.

## Tools used

- Nmap
- WhatWeb
- Nikto
- SearchSploit
- curl
- Kali Linux and Oracle VirtualBox

## Key observations

The assessment identified exposed legacy services and configurations requiring attention, including anonymous FTP access, a broadly configured NFS export, plaintext Telnet, outdated web and database services, and web-server configuration concerns.

Potential CVE matches were treated as research leads rather than confirmed vulnerabilities unless the relevant build or configuration could be verified. The assessment deliberately stopped before exploitation.

## Deliverables

The project submission archive is intended to contain:

- **Security_Assessment_Report.pdf** — an 8-page security assessment report.
- **Screenshots S1–S6** — the six primary evidence screenshots.
- **Supporting evidence images** — supplementary scan and validation screenshots.
- **Text and JSON outputs** — reconnaissance, scan, and analysis results.

The archive is named `MahendranK_MiniProject.zip`.

## Risk and remediation

The report prioritizes reducing unnecessary network exposure, disabling insecure or unused legacy services, restricting NFS exports, removing anonymous FTP where not required, replacing Telnet with SSH, and upgrading unsupported software. Detailed findings, evidence, limitations, and remediation guidance are documented in the PDF report.

## Disclaimer

This repository documents an educational assessment conducted only in an intentionally vulnerable virtual lab owned and controlled by the project author. Do not scan or test systems without explicit authorization.