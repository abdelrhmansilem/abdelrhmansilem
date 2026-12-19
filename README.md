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

Selected public or closed findings from open-source packages and libraries. Full write-ups are linked where available.

| Project / Package | Vulnerability | Root Cause | Impact | Affected Versions | Fixed Version | Severity | Disclosure Status | References |
|---|---|---|---|---|---|---|---|---|
| `@zone-eu/mailsplit` (npm), shipped in `mailparser` | Part body and attachment bytes truncated at a `boundary` parameter on a non-multipart part | `lib/mime-node.js` takes the `boundary` parameter from any `Content-Type` and computes `this.multipart` without using it; `lib/message-splitter.js` (`checkBoundary`) matches a delimiter line without asking whether the part is `multipart`. Any `text/html`, `text/plain` or `application/octet-stream` part carrying `boundary=` is cut at the first matching line. | A scanner and the recipient's client see different bytes: a 101-byte attachment is parsed as 45 bytes with no error and no defect, so filters, DLP and AV inspect only the truncated part. | `@zone-eu/mailsplit` <= 5.4.31; `mailparser` <= 3.15.5 | `@zone-eu/mailsplit` 5.4.32; `mailparser` 3.15.6 | Medium (CVSS 3.1: 5.3) | Fixed; advisory GHSA-pggg-4f59-cwj6 published with me as reporter; no CVE assigned | [GHSA-pggg-4f59-cwj6](https://github.com/zone-eu/mailsplit/security/advisories/GHSA-pggg-4f59-cwj6), [Write-up](https://medium.com/@abdelrhmansleem998/hiding-half-an-attachment-from-the-scanner-silent-mime-part-truncation-in-zone-eu-mailsplit-57bc0d356585) |
| `read-excel-file` (npm) | A row number in the sheet XML drives unbounded allocation and aborts the Node.js process (denial of service) | `xlsx/parseSheet.js` reads `Number(attributes.r)` with no validation and pads every gap with `while (state.rowNumber > prev + 1) rows.push([])`; `xlsx/parseCellAddress.js` derives the row number from the cell address with no cap. Nothing limits the row count or the total number of cells. | A 1,917-byte `.xlsx` drives a service that parses spreadsheets in-process to a 2,762 MB peak and kills it with `SIGABRT` (exit 134). The process dies instead of rejecting a promise, so the error cannot be caught, and every tenant on that process goes down with it. | `<= 9.3.29` (measured on 9.3.26; the same code is in 9.3.27, 9.3.28 and 9.3.29) | None | High (researcher's assessment; no CVSS assigned) | Public write-up; unfixed; closed as a duplicate of an earlier report; CVE requested from MITRE, no reply yet | [Write-up](https://medium.com/@abdelrhmansleem998/from-a-1-9-kb-xlsx-file-to-a-crashed-node-js-f6ecbf0811ff) |

## Bug bounty

Reports across public platforms (HackerOne, Bugcrowd) and private disclosures. A selection of the more interesting findings is below. Outcomes are stated as they currently stand.

| Target | Platform | Finding | Outcome |
|---|---|---|---|
| Lexzur | Private | Cross-tenant BOLA leaking JWTs between tenants (write-up on [Medium](https://medium.com/@abdelrhmansleem998)); CSRF + IDOR on user edit; anonymous Confluence REST API | Reported |
| Dameg | Private | Public `.git` directory on an admin subdomain allowing a full source dump, plus exposed Laravel logs | Reported, fixed |
| Khatwetk | Private | CORS wildcard with credentials, publicly readable S3 bucket, DOM open redirect, JWT in localStorage | Reported |
| Syfe | HackerOne | WAF bypass through an exposed origin IP with Laravel debug mode enabled; referral endpoint IDOR | Informative / Duplicate |
| Vodafone Egypt | HackerOne | OAuth authorization code leaking to a third-party domain through the `x-dtreferer` header | Informative (PKCE limits the impact) |
| Agoda | HackerOne | CORS origin reflection with credentials on sensitive endpoints (card deletion, name change) | Not accepted |
| FCI, Suez Canal University | Private | Review of the faculty platform together with a teaching assistant | Reported, closed |
| Okta (Auth0) | Bugcrowd | auth0-spa-js: user-switch cache clearing misses the refresh-token worker, exposing the previous user's access tokens | Duplicate |
| Zapier | HackerOne | 2FA bypass via session non-rotation (pre-auth session upgraded after 2FA); password reset token not invalidated after in-session password change (both found with a friend) | Waiting response / Duplicate |
| Arc | HackerOne | Unauthenticated plaintext signing oracle exposing the validator Ed25519 key; integer overflow panic in sync height validation | Duplicate / Informative |
| Netflix | HackerOne | Unescaped tag serialization in atlas-postgres CopyBuffer; silent stream takeover in atlas-lwcapi | Informative |
| Whatnot | HackerOne | Unauthenticated mass user enumeration via the GraphQL API | Duplicate |
| McGraw Hill | HackerOne | Unauthenticated AEM repository metadata disclosure via Sling selector chaining | Informative |
| OpenAI | Bugcrowd | Rate-limit bypass through the suggested follow-up flow | Not applicable |
| LaunchDarkly | Bugcrowd | Project-scoped API token can read and modify every other project | Submitted |
| @frontmcp/sdk | GitHub | Transparent-mode audience derived from the request Host header | Accepted |
| @zone-eu/mailsplit | GitHub | Silent MIME part truncation (see Security Research) | Resolved |

## Reverse engineering and mobile (basics)

- Android APK static analysis with JADX and apktool: manifest review, reading decompiled code, looking for hardcoded endpoints and secrets.
- Learning Frida and Ghidra. Solved two Hack The Box CTF challenges (one web/XXE, one reversing).

## AI and automation

- AI-assisted recon, JavaScript analysis, code review and report drafting. Every candidate still has to be reproduced by hand before I call it a finding.
- MCP integrations, including Burp Suite MCP for HTTP history analysis, and multi-agent workflows with agent skills.
- VirusAI (below) is where I put most of this into one tool.

## Learning

| What | Status |
|---|---|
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
