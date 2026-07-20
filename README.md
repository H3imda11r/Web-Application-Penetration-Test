# Web Application Penetration Test — Methodology & Reporting

![Type](https://img.shields.io/badge/Type-Web%20App%20Pentest-red?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-OWASP%20Top%2010-000000?style=flat-square)
![Tooling](https://img.shields.io/badge/Tooling-OWASP%20ZAP%20%7C%20sqlmap-blue?style=flat-square)
![Scope](https://img.shields.io/badge/Engagement-Authorized-00EC00?style=flat-square)

An **authorized, scoped** penetration test of a production Next.js web application, run end-to-end:
scoping and rules of engagement, reconnaissance, automated and manual testing against the OWASP
Top 10, and a two-part deliverable — a **technical HTML report** for engineers and an **executive
summary** for stakeholders.

> **Responsible disclosure note:** This repo documents *methodology and process*, not live findings.
> Specific vulnerabilities, the target identity, and exploit details were delivered privately to the
> application owner and are intentionally omitted here. Testing was performed with explicit written
> authorization and a defined scope.

---

## Engagement flow

```mermaid
flowchart LR
    A[Scope &<br/>authorization] --> B[Recon &<br/>mapping]
    B --> C[Automated scan<br/>OWASP ZAP]
    C --> D[Manual verification<br/>+ business logic]
    D --> E[Triage &<br/>risk rating]
    E --> F[Technical report<br/>+ exec summary]
    F --> G[Remediation<br/>retest]
```

## Methodology

Testing was structured around the **OWASP Top 10** with a manual bias, because automated scanners
miss the classes of bug that matter most in modern app stacks — especially access-control and
business-logic flaws.

**Reconnaissance & mapping**
- Full crawl and endpoint enumeration; identifying auth flows, state-changing actions, and trust
  boundaries
- Reviewing client-side bundles for secrets, API keys, and internal endpoints exposed to the browser

**Automated baseline — OWASP ZAP**
- Spider + active scan against authenticated and unauthenticated contexts
- Passive analysis of headers, cookies (flags: `HttpOnly`, `Secure`, `SameSite`), and TLS posture

**Manual testing (the high-value part)**
- **Broken access control / IDOR** — object-reference tampering, horizontal/vertical privilege
  escalation, direct hits on privileged endpoints
- **Injection** — SQLi (`sqlmap` against candidate parameters), command/NoSQL injection where the
  data layer warranted it
- **Authentication & session** — password-reset flow, token entropy/expiration, MFA gaps, default
  credentials
- **Sensitive data exposure** — secrets in JS, verbose stack traces, error-based information leakage
- **CSRF / SSRF** — anti-CSRF token presence on state-changing requests; SSRF testing on any
  server-side fetch/webhook features (with attention to pivots toward internal network ranges)
- **File upload handling** — type restrictions, path traversal in filenames
- **Business logic** — rate limiting on auth and expensive endpoints, backend trust of client-side
  validation, deliberate error triggering

**Infrastructure-adjacent checks** (where the app shared hosting infra)
- Container run-as-root review, database exposure beyond the app network, reverse-proxy config and
  stray debug/admin endpoints

---

## Deliverables

| Deliverable | Audience | Contents |
|-------------|----------|----------|
| **Technical report (HTML)** | Engineers | Finding, severity, evidence, reproduction steps, remediation |
| **Executive summary** | Stakeholders | Risk posture, business impact, prioritized fixes, retest plan |

Findings were rated by severity (Critical → Informational) with likelihood × impact, and each carried
concrete, framework-specific remediation guidance rather than generic advice.

## What this demonstrates

- Running a **structured, authorized engagement** with proper scoping and rules of engagement
- **OWASP Top 10** fluency with a manual-testing mindset, not scanner-driven
- Practical tooling: **OWASP ZAP**, **sqlmap**, browser dev-tools for client-side review
- Understanding how a web flaw can **pivot into infrastructure** (SSRF → internal network)
- **Communicating risk to two audiences** — the skill that separates a report that gets read from
  one that gets ignored
- **Responsible disclosure** — keeping real findings private and publishing only process

## Tooling reference

`OWASP ZAP` · `sqlmap` · `Burp-style manual testing` · `curl` · browser dev-tools · `nmap`
(infra context) · macOS testing workstation
