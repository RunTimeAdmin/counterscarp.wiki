# Security and Licensing

This page covers Counterscarp Engine's security policy, vulnerability reporting procedures, and licensing information.

---

## Security Policy

### Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 3.x.x   | Yes               |
| < 3.0   | No                |

### Reporting a Vulnerability

If you discover a security vulnerability in Counterscarp Engine, please report it responsibly.

**Do NOT open a public GitHub issue for security vulnerabilities.**

Instead, please email us at: **contact@counterscarp.io**

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response Timeline

- **Acknowledgment**: Within 48 hours
- **Initial Assessment**: Within 5 business days
- **Fix Timeline**: Depends on severity
  - Critical: 24-72 hours
  - High: 1-2 weeks
  - Medium/Low: Next release cycle

### Scope

The following are in scope:
- Counterscarp Engine core analyzers and scanning logic
- License validation and key management
- Web application (app.counterscarp.io)
- CLI tools and report generation

The following are out of scope:
- Third-party dependencies (report to the respective maintainer)
- Social engineering attacks
- Denial of service attacks

### Recognition

We appreciate responsible disclosure and will credit reporters in our release notes (unless they prefer to remain anonymous).

---

## Licensing

### 5-Tier Overview

Counterscarp Engine uses a dual-license model:

| Tier | License | Features |
|------|---------|----------|
| **Community** | MIT | 14 free analyzers, CLI, Markdown/JSON reports |
| **Developer** | Pro EULA | + Solana Analyzer, HTML/SARIF reports, Web App (5 scans/mo) |
| **Pro** | Pro EULA | + AI Copilot, Attack Graphs, Exploit Generator, Time-Travel Scanner, Protocol Fingerprinting |
| **Team** | Pro EULA | + 10 seats, shared workspace, API access |
| **Enterprise** | Custom | Unlimited everything, custom integrations |

### Pro EULA Summary

The Pro features are governed by the End User License Agreement (EULA). Key points:

#### Grant of License

- **Non-exclusive, non-transferable, revocable license** for internal business purposes
- Valid only during the subscription period
- Limited to the number of machines specified by your tier
- Personal to the licensee — no sublicensing or transfer without written consent

#### Machine Activation

Each License Key may be activated on up to the number of Machines specified by your subscription tier:

| Tier | Machine Activations |
|------|---------------------|
| Developer | 1 |
| Pro | 3 |
| Team | 10 |
| Enterprise | Unlimited |

A Machine is uniquely identified by a hardware fingerprint comprising hostname, MAC address, and operating system identifiers.

#### Data Collection

During license validation, the Software transmits:
- License Key value
- Machine fingerprint (hostname, MAC address, operating system)
- Product version
- Timestamp of the validation request

**Data NOT collected:** Source code, audit results, contract files, vulnerability findings, or any personal data beyond the Machine fingerprint.

#### Restrictions

Licensee shall not:
- Share, redistribute, or disclose any License Key
- Resell, sublicense, lease, or transfer access to Pro features
- Circumvent or bypass the license validation system
- Reverse engineer or decompile the license validation system
- Use a single License Key across more Machines than authorized
- Use automated tools to brute-force License Keys

### Pro Features by Tier

#### Developer Tier ($49/month or $490/year)

- **Web Application** — Access to app.counterscarp.io for up to 5 scans per month
- **Solana Analyzer** — 35 Rust/Anchor security pattern detectors, IDL constraint validation, CPI flow tracing
- **Branded HTML/SARIF Reports** — Professional branded reports with risk scoring and remediation steps

#### Pro Tier ($149/month or $1,490/year)

Includes all Developer tier features plus:
- **AI Audit Copilot** — RAG-based knowledge retrieval with LLM integration
- **Attack Graph Visualization** — Interactive D3.js force-directed graphs
- **Exploit PoC Generator** — Pattern-to-template exploit generation
- **Time-Travel Git History Scanner** — Git-based historical vulnerability tracking
- **Protocol Fingerprinting** — Protocol similarity detection with inherited vulnerability reporting

#### Team Tier ($399/month or $3,990/year)

Includes all Pro tier features plus:
- **Multiple Seats** — License key valid for up to 10 team members
- **Shared Workspace** — Collaborative audit workspace with shared configurations
- **API Access** — Programmatic access to Counterscarp Engine audit APIs

#### Enterprise Tier (Custom pricing)

Includes all features:
- **All Pro Features** — Unlimited access to all Pro features
- **Unlimited Usage** — No scan limits or activation restrictions
- **Custom Integrations** — Tailored integrations and priority feature development

### Refund Policy

- Full refund within **14 calendar days** of initial purchase
- Applies only to first purchase (not renewals)
- After 14 days, all fees are non-refundable

### Contact

For licensing questions or support:

**Email:** contact@counterscarp.io  
**Website:** https://counterscarp.io

---

## Related Pages

- [[Pricing]] — Full pricing comparison and feature breakdown
- [[FAQ]] — Common licensing questions
