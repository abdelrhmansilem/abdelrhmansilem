<p align="center">
  <img src="assets/profile.jpg" width="170" alt="Abdelrhman Silem" />
</p>

<h1 align="center">Abdelrhman Silem</h1>
<p align="center"><strong>Web & API security researcher · Bug bounty hunter</strong><br />Computer Science student · Egypt</p>

<p align="center">
  <a href="https://abdelrhmansalim.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-virusboda-2ea44f?style=flat-square" /></a>
  <a href="https://hackerone.com/virusboda"><img alt="HackerOne" src="https://img.shields.io/badge/HackerOne-virusboda-1f2a23?style=flat-square" /></a>
  <a href="https://bugcrowd.com/h/virusboda"><img alt="Bugcrowd" src="https://img.shields.io/badge/Bugcrowd-virusboda-f36c22?style=flat-square" /></a>
</p>

<p align="center">
  <a href="https://abdelrhmansalim.vercel.app">Portfolio</a> ·
  <a href="https://hackerone.com/virusboda">HackerOne</a> ·
  <a href="https://bugcrowd.com/h/virusboda">Bugcrowd</a> ·
  <a href="https://www.linkedin.com/in/abdelrhman-silem-61050a384/">LinkedIn</a> ·
  <a href="https://x.com/SilemAbdelrhman">X</a> ·
  <a href="https://medium.com/@abdelrhmansleem998">Medium</a>
</p>

## About

Second-year Computer Science student at Suez Canal University (Faculty of Computers and Information), with a background in competitive programming (ICPC). I focus on offensive web and API security: mapping the attack surface, reading JavaScript, and testing authentication, authorization and business logic by hand. I hunt on HackerOne and Bugcrowd as **virusboda**, and I also build tooling that uses AI agents for the repetitive parts of recon and triage.

## Security Research

Selected findings in open-source packages (public or closed).

| Package | Vulnerability | Severity | Status | Links |
|---------|---------------|----------|--------|-------|
| [`@zone-eu/mailsplit`](https://github.com/zone-eu/mailsplit) <br>(via `mailparser`) | Silent truncation of non-multipart MIME parts / attachments when a `boundary` parameter is present | Medium<br>CVSS 5.3 | **Fixed** in 5.4.32 / mailparser 3.15.6<br>GHSA published, credited | [Advisory](https://github.com/zone-eu/mailsplit/security/advisories/GHSA-pggg-4f59-cwj6) · [Write-up](https://medium.com/@abdelrhmansleem998/hiding-half-an-attachment-from-the-scanner-silent-mime-part-truncation-in-zone-eu-mailsplit-57bc0d356585) |
| [`read-excel-file`](https://www.npmjs.com/package/read-excel-file) | Unbounded allocation via crafted row numbers in XLSX → process crash (DoS) | High | Unfixed · Closed as duplicate<br>CVE requested | [Write-up](https://medium.com/@abdelrhmansleem998/from-a-1-9-kb-xlsx-file-to-a-crashed-node-js-f6ecbf0811ff) |

## Bug bounty

Reports across public platforms (HackerOne, Bugcrowd) and private disclosures. Selection of notable findings:

| Target | Platform | Finding | Outcome |
|--------|----------|---------|---------|
| Lexzur | Private | Cross-tenant BOLA (JWT leakage) + CSRF/IDOR | Reported |
| Dameg | Private | Public `.git` + Laravel logs on admin subdomain | Reported, fixed |
| Khatwetk | Private | CORS + credentials, open S3, DOM open redirect | Reported |
| Syfe | HackerOne | Origin IP WAF bypass + referral IDOR | Informative / Duplicate |
| Vodafone Egypt | HackerOne | OAuth code leak via `x-dtreferer` | Informative |
| Agoda | HackerOne | CORS origin reflection with credentials | Not accepted |
| Okta (Auth0) | Bugcrowd | auth0-spa-js refresh-token cache miss on user switch | Duplicate |
| Zapier | HackerOne | 2FA session non-rotation + password-reset token reuse | Waiting / Duplicate |
| Arc | HackerOne | Unauthenticated Ed25519 signing oracle + integer overflow | Duplicate / Informative |
| Netflix | HackerOne | Unescaped tag serialization + stream takeover | Informative |
| Whatnot | HackerOne | Unauthenticated GraphQL user enumeration | Duplicate |
| McGraw Hill | HackerOne | AEM repository metadata disclosure | Informative |
| OpenAI | Bugcrowd | Rate-limit bypass via suggested follow-ups | Not applicable |
| LaunchDarkly | Bugcrowd | Project-scoped token can read/modify other projects | Submitted |
| @frontmcp/sdk | GitHub | Host-header-derived audience in transparent mode | Accepted |
| @zone-eu/mailsplit | GitHub | Silent MIME part truncation | Resolved |

## Reverse engineering and mobile (basics)

- Android APK static analysis with JADX and apktool: manifest review, reading decompiled code, looking for hardcoded endpoints and secrets.
- Learning Frida and Ghidra. Solved two Hack The Box CTF challenges (one web/XXE, one reversing).

## AI and automation

- AI-assisted recon, JavaScript analysis, code review and report drafting. Every candidate still has to be reproduced by hand before I call it a finding.
- MCP integrations, including Burp Suite MCP for HTTP history analysis, and multi-agent workflows with agent skills.
- VirusAI (below) is where I put most of this into one tool.

## Learning

| What | Status |
|------|--------|
| PortSwigger Web Security Academy | In progress |
| TryHackMe, Hack The Box | In progress |
| AWS Cloud Practitioner (CLF-C02) | Studying, exam not taken |
| Google Cybersecurity Professional Certificate | Course 1 of 9 completed, paused |
| CS50 | Self-study, most weeks done, no certificate |
| OSCP syllabus | Theory only, no certification |
| Cloud security | Fundamentals |

## Skills

- **Web and API security:** web application pentesting, REST and GraphQL testing, authentication and session testing, access control (IDOR / BOLA, RBAC, privilege escalation), business logic, race conditions, manual validation and reporting
- **Recon:** subdomain and URL discovery, JavaScript endpoint discovery, technology fingerprinting, OSINT
- **Tools:** Burp Suite, Nmap, Nuclei, Subfinder, Amass, httpx, Waymore, Gospider, LinkFinder, Shodan, Censys, cURL
- **Programming:** Python, Bash, C++, Java, C, JavaScript, HTML/CSS, SQL
- **Systems:** Linux (Kali, Ubuntu, WSL), AWS EC2, networking basics, Windows Server administration basics
- **Beginner level:** Node.js / Express, Active Directory, malware analysis (static and dynamic concepts and tools)

**Vulnerability classes I have worked on:** XSS (reflected, stored, DOM), SQLi, XXE, SSTI, command injection, CSRF, IDOR / BOLA, broken access control, authentication and 2FA flaws, SSRF, LFI, file upload, CORS, open redirect, information disclosure, API misconfiguration, business logic flaws.

## Projects

- **VirusAI** — an offensive-security workspace for bug bounty and pentesting, currently `v0.1.0-beta.1` (Windows installer and portable build). Source is private; the landing page is at [virusai-web.vercel.app](https://virusai-web.vercel.app). Built on top of several open-source projects, including ARTEX, and licensed AGPL-3.0.
  - **Stack:** Go engine, Electron desktop app, Next.js web interface, embedded PostgreSQL 16 (no Docker needed)
  - **Workspace:** code editor, multi-shell terminal (PowerShell and WSL side by side) and an instrumented browser in one window
  - **Proxy workbench:** Burp-style intercept and repeater, with a fail-closed scope gate that blocks out-of-scope requests before any connection is made
  - **AI agent:** reads the active terminal, editor, browser DOM and proxy flows, and runs from a bundled library of 10 skills (recon, code audit and others)
  - **Extras:** disposable mailboxes with automatic OTP extraction, and a findings and reporting engine
- **Rofixa** ([rofixa.vercel.app](https://rofixa.vercel.app)) — construction finishing cost estimation and contractor marketplace for Egypt and MENA. The frontend is deployed; the backend is still local.
- **XSS scanner** — Python, mitmproxy plus a Groq-hosted model to classify reflection contexts.
- **ASM / bug bounty pipeline** — Bash-based recon and attack surface monitoring.

## Languages

- Arabic: native
- English: comfortable reading technical material, still improving at writing and speaking
- German: just started learning

## Contact

- Portfolio: [abdelrhmansalim.vercel.app](https://abdelrhmansalim.vercel.app)
- LinkedIn: [abdelrhman-silem](https://www.linkedin.com/in/abdelrhman-silem-61050a384/)
- X: [@SilemAbdelrhman](https://x.com/SilemAbdelrhman)
- Medium: [@abdelrhmansleem998](https://medium.com/@abdelrhmansleem998)
