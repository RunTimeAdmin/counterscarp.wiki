# Getting Started with Sentinel Engine

> **Try it online:** [https://app.sentinel-engine.io](https://app.sentinel-engine.io) — Run audits in your browser, no installation required.

---

## Installation

### PyPI Package

Sentinel Engine is available on PyPI: [https://pypi.org/project/sentinel-engine/](https://pypi.org/project/sentinel-engine/)

**Requirements:**
- Python 3.10+ (3.10, 3.11, or 3.12)
- pip package manager

### Core Installation

```bash
pip install sentinel-engine
```

### Installation with Optional Features

```bash
# Web UI (FastAPI + uvicorn)
pip install "sentinel-engine[web]"

# AI/RAG enrichment (local embeddings, no API needed)
pip install "sentinel-engine[ai]"

# Everything at once
pip install "sentinel-engine[web,ai]"

# Development dependencies (pytest, mypy, benchmarks)
pip install "sentinel-engine[dev]"
```

### Docker Installation

```bash
# Build image
docker build -t sentinel-engine .

# Run audit
docker run --rm -v $(pwd):/scan sentinel-engine --target /scan
```

### Verify Installation

```bash
sentinel --help
# or
sentinel-engine --help
```

**Tip:** The `sentinel` and `sentinel-engine` commands are interchangeable aliases.

---

## Optional Dependencies

For full functionality, install these external tools:

### Slither (Static Analysis)
```bash
pip install slither-analyzer
solc-select install 0.8.19
solc-select use 0.8.19
```

### Aderyn (Rust-based Analyzer)
```bash
cargo install aderyn
```

### Medusa (Fuzzing)
```bash
go install github.com/crytic/medusa/cmd/medusa@latest
```

### Mythril (Symbolic Execution)
```bash
pip install mythril
```

### Foundry
```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

---

## First Audit in 60 Seconds

### 1. Scan a Solidity project

```bash
sentinel --target ./contracts
```

This runs the default pipeline: heuristic pattern scan + Slither static analysis + supply chain check.

### 2. Generate a professional report

```bash
sentinel --target ./contracts --report --project-name "MyProtocol"
```

This produces both an HTML and Markdown audit report with risk scoring.

### 3. Use a config file

```bash
sentinel --target ./contracts --config sentinel.toml
```

Create a `sentinel.toml` in your project root to customize rules, suppressions, and analysis behavior. See the [[Configuration]] guide for the full reference.

### Minimal Config Example

```toml
[engine]
name = "MyProtocol Audit"
fail_on_severity = "HIGH"

[heuristics]
enabled = true
```

---

## Understanding Output

**Output locations:**
- **Console:** Immediate findings printed to terminal
- **File:** `ACTION_PLAN_YYYYMMDD_HHMMSS.md` in your scanned directory
- **Reports:** `audit_report_*.html` and `audit_report_*.md` (with `--report` flag)

**Example report structure:**
```markdown
# SECURITY AUDIT REPORT

## Executive Summary
- **Critical:** 2 findings
- **High:** 5 findings  
- **Medium:** 12 findings

## Heuristic Scanner
[CRITICAL] UNCHECKED_EXTERNAL_CALL (Line 142)
  • External call without return value check
  • FIX: Wrap in require() or check success boolean

## Liar Detector
[MISMATCH] Line 67: emergencyWithdraw
  • Comment says "admin" but function is public with NO modifier
  • FIX: Add onlyOwner modifier
```

---

## Pro License Activation

Sentinel Engine ships with both free and pro features in a single package. Pro features require a valid license key to unlock.

### Setting Your License Key

**Option 1: Environment variable**

```bash
export SENTINEL_PRO_LICENSE=SE-PRO-XXXXXXXXXXXX
```

**Option 2: Configuration file**

Add a `[license]` section to your `sentinel.toml`:

```toml
[license]
key = "SE-PRO-XXXXXXXXXXXX"
```

The environment variable takes priority over the config file.

---

## Tier Overview

Sentinel Engine offers five license tiers:

| Tier | Price | Key Prefix | Features |
|------|-------|------------|----------|
| **Community** | Free | — | Core heuristic scanner, Slither, basic reports (Markdown/JSON), CLI |
| **Developer** | $49/mo | `SE-DEV-xxx` | Web app, Solana Analyzer, HTML/SARIF reports |
| **Pro** | $149/mo | `SE-PRO-xxx` | AI Copilot, Attack Graph, Exploit PoC, Time-Travel, Fingerprinting |
| **Team** | $399/mo | `SE-TEAM-xxx` | 10 seats, shared workspace, API access |
| **Enterprise** | Custom | `SE-ENT-xxx` | Unlimited seats, custom integrations, priority support |

### Tier Features

**Developer tier** unlocks:
- **Web App** — Full web-based audit interface at app.sentinel-engine.io
- **Solana Analyzer** — 35 Rust/Anchor security patterns with IDL validation
- **Branded HTML/SARIF Reports** — Professional branded audit report output

**Pro tier** unlocks (includes all Developer features):
- **AI Audit Copilot** — RAG-based vulnerability explanations and remediation guidance
- **Attack Graph Visualization** — Interactive D3.js cross-contract attack path graphs
- **Exploit PoC Generator** — Automatic Foundry exploit test case generation
- **Time-Travel Scanner** — Git-based historical vulnerability tracking
- **Protocol Fingerprinting** — Protocol similarity and inherited vulnerability detection

**Team tier** unlocks (includes all Pro features):
- **10 Seats** — Shared team access with centralized management
- **Shared Workspace** — Collaborative audit projects and findings
- **API Access** — Programmatic integration with CI/CD pipelines

### Getting a License

Visit [app.sentinel-engine.io/pricing](https://app.sentinel-engine.io/pricing) to purchase a Developer, Pro, Team, or Enterprise license.

---

## Next Steps

| Guide | Description |
|-------|-------------|
| [[CLI Reference\|CLI-Reference]] | All commands, flags, profiles, and exit codes |
| [[Configuration]] | Full sentinel.toml reference with examples |
| [[Web App Guide\|Web-App-Guide]] | Web UI features and API endpoints |
| [[Deployment]] | Production server setup with nginx + SSL |

---

*Sentinel Security Engine • sentinel-engine.io*
