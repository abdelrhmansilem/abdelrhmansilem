<p align="center">
  <img src="assets/profile.jpg" width="160" alt="Abdelrhman Silem" />
</p>

<h1 align="center">Abdelrhman Silem</h1>

<p align="center">
  <strong>Offensive Security Researcher · Web & API Security · Bug Bounty Hunter</strong><br>
  Computer Science Student · Egypt · <code>0x_s1lem</code>
</p>

<p align="center">
  <a href="https://abdelrhmansalim.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-0x__s1lem-2ea44f?style=flat-square" /></a>
  <a href="https://hackerone.com/0x_s1lem"><img alt="HackerOne" src="https://img.shields.io/badge/HackerOne-0x__s1lem-1f2a23?style=flat-square" /></a>
  <a href="https://bugcrowd.com/h/0x_s1lem"><img alt="Bugcrowd" src="https://img.shields.io/badge/Bugcrowd-0x__s1lem-f36c22?style=flat-square" /></a>
  <a href="https://medium.com/@0x_s1lem"><img alt="Medium" src="https://img.shields.io/badge/Medium-0x__s1lem-000000?style=flat-square" /></a>
</p>

<p align="center">
  <a href="https://abdelrhmansalim.vercel.app">Portfolio</a> ·
  <a href="https://hackerone.com/0x_s1lem">HackerOne</a> ·
  <a href="https://bugcrowd.com/h/0x_s1lem">Bugcrowd</a> ·
  <a href="https://www.linkedin.com/in/abdelrhman-silem-61050a384/">LinkedIn</a> ·
  <a href="https://x.com/0x_s1lem">X</a> ·
  <a href="https://medium.com/@0x_s1lem">Medium</a> ·
  <a href="https://profile.hackthebox.com/profile/019c3453-b8f9-73c8-8562-405e69c00f04">HackTheBox</a> ·
  <a href="https://tryhackme.com/p/s1lem">TryHackMe</a>
</p>

---

## About

Second-year Computer Science student at Suez Canal University (Faculty of Computers and Information), with a competitive-programming background (ICPC).

I focus on offensive web and API security — attack-surface mapping, JavaScript analysis, authentication/authorization testing, and business-logic flaws — and on vulnerability research in open-source packages, reported through coordinated disclosure (GitHub Security Advisories, maintainer email) and public bug bounty programs under the handle **0x_s1lem**. I also build tooling that uses AI agents to automate the repetitive parts of recon and triage.

### At a glance

- **40+** vulnerability reports tracked across HackerOne, Bugcrowd, GitHub Security Advisories, and private/email disclosure
- Multiple GitHub Security Advisories submitted — including one published and fixed (credited) and one accepted by the maintainer
- Active hunter on HackerOne and Bugcrowd; ongoing private coordinated disclosure to open-source maintainers
- Cybersecurity intern at **Dameg** — delivered analytical report that informed platform security strategy and framework enhancements

---

## Security Research
 
Credited findings in open-source packages, reported through coordinated disclosure (GitHub Security Advisories / direct to maintainers).
 
| Package | Vulnerability | Severity | Outcome |
|---|---|---|---|
| [`@zone-eu/mailsplit`](https://github.com/zone-eu/mailsplit) (via `mailparser`) | Silent truncation of non-multipart MIME parts/attachments when a `boundary` parameter is present | Medium · CVSS 5.3 | **Fixed** in 5.4.32 / mailparser 3.15.6 — [advisory](https://github.com/zone-eu/mailsplit/security/advisories/GHSA-pggg-4f59-cwj6), [write-up](https://medium.com/@0x_s1lem/hiding-half-an-attachment-from-the-scanner-silent-mime-part-truncation-in-zone-eu-mailsplit-57bc0d356585) |
| [`@frontmcp/sdk`](https://github.com/agentfront/frontmcp) | Token minted for one service accepted by another when request `Host` names the first (transparent-mode audience derived from attacker-controlled Host) | Medium | **Fixed** in 1.13.0 — [advisory](https://github.com/agentfront/frontmcp/security/advisories/GHSA-vcv8-59gp-hwv6), [write-up](https://medium.com/@0x_s1lem/the-patch-moved-the-bug-cross-service-token-replay-in-frontmcp-sdk-47f9b1b1381e) |
| [`verdaccio`](https://github.com/verdaccio/verdaccio) | Login/signup endpoints accepted non-pending sessions and failed to handle unexpected errors consistently | Medium | **Fixed** — [PR #6620](https://github.com/verdaccio/verdaccio/pull/6620) (co-authored) |
| [`read-excel-file`](https://www.npmjs.com/package/read-excel-file) | Unbounded allocation via crafted row numbers in XLSX → Node.js process crash (DoS) | High | Closed as duplicate (pre-existing report) · CVE requested — [write-up](https://medium.com/@0x_s1lem/from-a-1-9-kb-xlsx-file-to-a-crashed-node-js-f6ecbf0811ff) |
| [WP Data Access](https://wordpress.org/plugins/wp-data-access/) | Unauthenticated disclosure of full user list, roles, admin URLs and table names via `table/meta` REST endpoint | Medium · CVSS 5.3 | **Fixed** in 5.5.98 (after incomplete 5.5.97) — [write-up](https://medium.com/@0x_s1lem/no-login-no-nonce-how-a-wordpress-plugin-handed-out-the-sites-user-list-ea24259c16e5) |
 
A dozen-plus other GitHub Security Advisories and private maintainer disclosures (authorization bypasses, SSRF, client-side ReDoS, command injection, path traversal) are currently under maintainer review — shared publicly once fixed or published.

---

## Bug Bounty

Active hunter on **HackerOne** and **Bugcrowd** (`0x_s1lem`).

**Focus areas**
- Authentication & session management
- Access control (IDOR / BOLA, privilege escalation)
- Business logic flaws
- API & GraphQL misconfigurations
- Supply-chain and open-source package research

Beyond platform reports, a significant share of the work is private coordinated disclosure — direct to maintainers and through GitHub Security Advisories — covering authorization bypasses, SSRF, client-side DoS, command injection, and parser flaws across web applications and npm packages. Several reports have been accepted or resolved; most current activity is under private review or awaiting maintainer response.

---

## Projects

**VirusAI** — Offensive-security workspace for bug bounty and pentesting  
Currently `v0.1.0-beta.1` (Windows installer + portable) · Landing page: [virusai-web.vercel.app](https://virusai-web.vercel.app)  
Stack: Go engine · Electron desktop · Next.js web · embedded PostgreSQL 16  
Features: integrated editor + multi-shell terminal + instrumented browser, Burp-style proxy workbench with a fail-closed scope gate, an AI agent with a skill library, disposable mailboxes with OTP extraction, and a findings engine.

**Rofixa** — Construction finishing cost estimator & contractor marketplace for Egypt/MENA  
Live at [rofixa.vercel.app](https://rofixa.vercel.app)

**Other** — XSS scanner (mitmproxy + LLM-based classification), attack-surface mapping / bug-bounty recon pipelines.

---

## Skills

**Security** — Web & API pentesting (REST/GraphQL) · Authentication & session testing · Access control (IDOR/BOLA, RBAC, privilege escalation) · Business logic & race conditions · Recon (subdomain/JS endpoint discovery, fingerprinting, OSINT)
 
**Tools** — Burp Suite · Nmap · Nuclei · Subfinder · Amass · httpx · Waymore · Gospider · LinkFinder · Shodan · Censys
 
**Programming & Systems** — Python · Bash · C++ · Java · JavaScript · SQL · Linux (Kali/Ubuntu/WSL) · AWS EC2 basics · networking fundamentals
 
**Also exploring** — Node.js/Express · Active Directory · malware analysis basics
 
**Vulnerability classes:** XSS, SQLi, XXE, SSTI, command injection, CSRF, IDOR/BOLA, SSRF, LFI, file upload, CORS, open redirect, API misconfiguration, business logic flaws

---

## Learning

| Track | Progress |
|-------|----------|
| PortSwigger Web Security Academy | In progress |
| TryHackMe / Hack The Box | In progress |
| AWS Cloud Practitioner (CLF-C02) | Studying |
| Google Cybersecurity Certificate | 1/9 courses complete |
| OSCP syllabus | Reviewing curriculum |

---

## Languages

- Arabic — native  
- English — professional working proficiency  
- German — beginner

---

## Contact

- Portfolio → [abdelrhmansalim.vercel.app](https://abdelrhmansalim.vercel.app)  
- LinkedIn → [abdelrhman-silem](https://www.linkedin.com/in/abdelrhman-silem-61050a384/)  
- X → [@0x_s1lem](https://x.com/0x_s1lem)  
- Medium → [@0x_s1lem](https://medium.com/@0x_s1lem)  
- HackTheBox → [0x_s1lem](https://profile.hackthebox.com/profile/019c3453-b8f9-73c8-8562-405e69c00f04)  
- TryHackMe → [s1lem](https://tryhackme.com/p/s1lem)
