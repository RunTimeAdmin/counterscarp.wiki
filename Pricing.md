# Pricing

Sentinel Engine offers a 5-tier pricing structure designed to meet the needs of individual developers, professional auditors, teams, and enterprises.

---

## Quick Comparison

| Feature | Community | Developer | Pro | Team | Enterprise |
|---------|-----------|-----------|-----|------|------------|
| **Price** | Free | $49/mo | $149/mo | $399/mo | Custom |
| **Annual Discount** | - | 2 months free | 2 months free | 2 months free | Contact us |
| **Analyzers** | 14 | 16 | 21 | 21 | 21+ |
| **Machine Activations** | - | 1 | 3 | 10 | Unlimited |
| **Web App Scans** | - | 5/mo | Unlimited | Unlimited | Unlimited |
| **Support** | GitHub | Email | Priority (24hr) | Dedicated | CSM |

---

## Feature Breakdown by Tier

### Community (Free)

**Price:** Free forever  
**License:** MIT

**Includes:**
- 14 Free Analyzers:
  - Heuristic Scanner (31 EVM rules)
  - Slither integration
  - Liar Detector (NatSpec validation)
  - Access Matrix
  - Upgrade Diff
  - Supply Chain Check
  - Threat Intel
  - Knowledge Fetcher
  - Inflation Scaffold
  - Pipeline Generator
  - Report Generator (Markdown/JSON)
  - GUI
  - Plugin Manager
  - Foundry Fuzz wrapper
- CLI access
- Markdown and JSON reports
- GitHub Issues support

**Best for:** Individual developers, students, open-source projects

---

### Developer ($49/month or $490/year)

**Price:** $49/month or $490/year (2 months free)  
**Machine Activations:** 1

**Includes everything in Community, plus:**
- **Web App Access** — 5 scans per month at app.sentinel-engine.io
- **Solana Analyzer** — 35 Rust/Anchor security patterns
- **IDL Validator** — Anchor IDL constraint and CPI flow analysis
- **Branded HTML Reports** — Professional reports with logo
- **SARIF 2.1.0 Export** — GitHub Advanced Security integration
- **Email Support**

**Total Analyzers:** 16 (14 free + 2 Developer-tier)

**Best for:** Solo developers, small projects, Solana developers

---

### Pro ($149/month or $1,490/year)

**Price:** $149/month or $1,490/year (2 months free)  
**Machine Activations:** 3

**Includes everything in Developer, plus:**
- **AI Audit Copilot** — RAG-based knowledge retrieval with LLM integration
- **Attack Graph Visualization** — Interactive D3.js cross-contract attack graphs
- **Exploit PoC Generator** — Pattern-to-template exploit generation
- **Time-Travel Git Scanner** — Historical vulnerability tracking
- **Protocol Fingerprinting** — Protocol similarity detection
- **Medusa Fuzzing** — Coverage-guided fuzzing
- **Mythril Symbolic Execution** — Path exploration
- **Aderyn Integration** — Rust-based Solidity analyzer
- **Priority Support** — 24-hour response time

**Total Analyzers:** 21 (all available)

**Best for:** Professional auditors, security researchers, bug bounty hunters

---

### Team ($399/month or $3,990/year)

**Price:** $399/month or $3,990/year (2 months free)  
**Machine Activations:** 10

**Includes everything in Pro, plus:**
- **10 Team Members** — Shared license for up to 10 users
- **Shared Workspace** — Collaborative audit workspace
- **Shared Configurations** — Team-wide rule sets and templates
- **API Access** — Programmatic access to audit APIs
- **Dedicated Support** — Direct Slack/Discord channel

**Best for:** Security teams, audit firms, DeFi protocols

---

### Enterprise (Custom Pricing)

**Price:** Contact sales  
**Machine Activations:** Unlimited

**Includes everything in Team, plus:**
- **Unlimited Everything** — No scan limits, no activation limits
- **Custom Integrations** — Tailored to your workflow
- **Priority Feature Development** — Roadmap input
- **Customer Success Manager** — Dedicated account management
- **Custom SLAs** — Guaranteed response times
- **On-premise Deployment** — Self-hosted option
- **Training & Onboarding** — Team training sessions

**Best for:** Large organizations, exchanges, institutional DeFi

---

## Analyzer Count by Tier

| Tier | EVM Analyzers | Solana Analyzers | External Tools | Total |
|------|---------------|------------------|----------------|-------|
| **Community** | 14 | - | - | 14 |
| **Developer** | 14 | 2 | - | 16 |
| **Pro** | 14 | 2 | 5 | 21 |
| **Team** | 14 | 2 | 5 | 21 |
| **Enterprise** | 14 | 2 | 5+ | 21+ |

### External Tools (Pro+)

The following external tool integrations require Pro tier or higher:

1. **Medusa** — Coverage-guided fuzzing
2. **Mythril** — Symbolic execution
3. **Aderyn** — Rust-based analyzer
4. **AI Copilot** — RAG + LLM integration
5. **Attack Graph** — Cross-contract visualization

---

## Machine Activation Explained

Each tier includes a specific number of machine activations:

| Tier | Activations | Description |
|------|-------------|-------------|
| Community | 0 | No license key required |
| Developer | 1 | Personal workstation |
| Pro | 3 | Work + laptop + CI server |
| Team | 10 | Distributed team |
| Enterprise | Unlimited | Organization-wide |

A "Machine" is uniquely identified by a hardware fingerprint (hostname, MAC address, OS). You can deactivate a machine to free up a slot for another.

### Managing Activations

To deactivate a machine and free up a slot:
1. Log into your account at app.sentinel-engine.io
2. Go to "License Management"
3. Click "Deactivate" next to the machine you want to remove
4. Or contact support@sentinel-engine.io

---

## Annual Pricing Discounts

Save 2 months when paying annually:

| Tier | Monthly | Annual | Savings |
|------|---------|--------|---------|
| Developer | $49/mo | $490/yr | $98 |
| Pro | $149/mo | $1,490/yr | $298 |
| Team | $399/mo | $3,990/yr | $798 |

---

## How to Purchase

1. Visit [app.sentinel-engine.io/pricing](https://app.sentinel-engine.io/pricing)
2. Select your tier
3. Complete checkout via Stripe
4. Receive your license key via email
5. Activate using one of the methods below

---

## License Activation

### Method 1: Environment Variable

```bash
export SENTINEL_PRO_LICENSE=your-key-here
sentinel-engine --target ./contracts --rag --report html
```

### Method 2: Configuration File

Add to `sentinel.toml`:

```toml
[license]
key = "your-key-here"
```

### Method 3: Web App

Enter your license key in the web app settings at app.sentinel-engine.io

---

## 14-Day Money-Back Guarantee

We offer a full refund within 14 days of your initial purchase if you're not satisfied. No questions asked.

- Applies to first purchase only
- Does not apply to renewals
- Refund processed within 5 business days

To request a refund, email support@sentinel-engine.io with your order details.

---

## Frequently Asked Questions

**Q: Can I upgrade my tier later?**  
A: Yes, you can upgrade at any time. The remaining balance from your current subscription will be prorated toward the new tier.

**Q: What happens when my subscription expires?**  
A: The software reverts to Community tier. All Pro features will display an upgrade prompt instead of executing.

**Q: Can I share my license key?**  
A: No, license keys are personal and tied to your machine activations. Sharing violates the EULA and may result in key revocation.

**Q: Do you offer educational discounts?**  
A: Yes, contact support@sentinel-engine.io with your .edu email for a 50% student discount.

**Q: Is there a free trial?**  
A: The Community tier is free forever and includes 14 analyzers. Try it before upgrading.

---

## Contact

For pricing questions or custom enterprise quotes:

**Email:** support@sentinel-engine.io  
**Website:** https://sentinel-engine.io

---

## Related Pages

- [[Security-and-Licensing]] — Full EULA and security policy
- [[FAQ]] — Common questions about licensing and usage
