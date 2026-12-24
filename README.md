# Governed Agent Blueprints (`governed-agent-blueprints`)

Vendor-neutral **Reference Agent Blueprints** (`.yaml`) and sanitized **Starter Templates** (`.json` + `.md`) for running multi-agent AI operations around enterprise systems of record without surrendering write control, auditability, or blast-radius isolation.

Published by **Edmund "Ted" Skeen** ([ai.skeen.biz](https://ai.skeen.biz)) · Architectural overview at [**ai.skeen.biz/dream-team#reference-blueprints**](https://ai.skeen.biz/dream-team#reference-blueprints) and [**ai.skeen.biz/how-we-build**](https://ai.skeen.biz/how-we-build).

---

## Core Architectural Principle: Breaking the "Lethal Trifecta"

Autonomous agents fail enterprise security reviews when a single runtime simultaneously combines:
1. **Untrusted Inbound Content** (external emails, attachments, webhooks, free-text database columns, or network banners),
2. **Privileged Internal Credentials** (database write roles, cloud IAM mutation tokens, or broad API keys), and
3. **Autonomous External Egress** (sending messages, mutating production tables, or modifying infrastructure without human sign-off).

Every blueprint and starter template in this repository enforces **strict blast-radius partitioning**, **per-origin loopback credential isolation**, and a deterministic **T1 / T2 / T3 Human-Approval State Machine**:

```text
[ Untrusted Input / System Telemetry ]
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Tier 1: T1_READ_ONLY (Autonomous Inspection & Diffing)   │
│ • Enforced GET-only API tokens / SELECT-only DB roles    │
│ • Ed25519 signed scope verification before probing       │
│ • Untrusted payloads isolated inside explicit fences     │
└──────────────────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Tier 2: T2_STAGED_DRAFT (Internal Review Queue / Git PR) │
│ • Structured decision packs with SHA-256 evidence hashes │
│ • Candidate PL/SQL patches + utPLSQL tests + rollbacks   │
│ • Zero external transmission or production mutation      │
└──────────────────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────┐
│ Tier 3: T3_HUMAN_GATE (Explicit Operator Sign-Off)       │
│ • Human approves, edits, or declines staged artifact     │
│ • Declined/expired items halt immediately (no retries)   │
└──────────────────────────────────────────────────────────┘
```

---

## Repository Contents

### 1. Vendor-Neutral YAML Reference Agent Blueprints (`./blueprints/`)

These four declarative `AgentBlueprint` (`architecture.skeen.biz/v1alpha1`) specifications correspond directly to the reference architecture published at [**ai.skeen.biz/dream-team#reference-blueprints**](https://ai.skeen.biz/dream-team#reference-blueprints):

| Blueprint | File | Specialist Lane | Primary Governance Control |
| :--- | :--- | :--- | :--- |
| **01. Chief-of-Staff Triage & Human-Approval Router** | [`blueprints/chief-of-staff-router.yaml`](./blueprints/chief-of-staff-router.yaml) | `executive-routing` | Receives normalized handoff packs (never raw untrusted payloads); requires a non-expired human approval token matching the SHA-256 payload digest before any outbound action. |
| **02. Read-Only Edge, DNS & Certificate Watch** | [`blueprints/zero-trust-edge-watch.yaml`](./blueprints/zero-trust-edge-watch.yaml) | `edge-and-systems-watch` | Enforces `GET`/`HEAD`-only edge control-plane monitoring; compares live state against a canonical baseline snapshot and alerts only on verified state transitions. |
| **03. Cryptographically Signed Security Posture Runner** | [`blueprints/scope-signed-posture-runner.yaml`](./blueprints/scope-signed-posture-runner.yaml) | `security-posture-discovery` | Hard pre-flight `Ed25519` signature and time-window verification gate on the scope manifest; aborts immediately on unsigned or out-of-window targets. |
| **04. Systems-of-Record Schema & Reconciliation Specialist** | [`blueprints/enterprise-data-reconciliation.yaml`](./blueprints/enterprise-data-reconciliation.yaml) | `enterprise-data-and-schema` | Inspects Oracle, PostgreSQL, ETL (Informatica / OWB / ODI / OBIEE), and EAM (IBM Maximo / Oracle Utilities WAM) metadata via `SELECT_CATALOG_ROLE`; stages PL/SQL + `utPLSQL` + rollback PRs and verifies `.age` backups in ephemeral containers. |

---

### 2. Sanitized Starter Templates (`./templates/`)

Ready-to-adapt JSON governance contracts (`template.json`) and system operating prompts (`README.md`) for Model Context Protocol (MCP) and tool-calling runtimes:

| Starter Template | Directory | Maps To Blueprint(s) | Included Artifacts |
| :--- | :--- | :--- | :--- |
| **Human-Gated Executive Operations & Intake Triage** | [`templates/human-gated-triage/`](./templates/human-gated-triage/) | `chief-of-staff-router.yaml` | [`template.json`](./templates/human-gated-triage/template.json) · [`README.md`](./templates/human-gated-triage/README.md) |
| **Enterprise Data & EAM Exception Triage Specialist** | [`templates/eam-data-reconciler/`](./templates/eam-data-reconciler/) | `enterprise-data-reconciliation.yaml` | [`template.json`](./templates/eam-data-reconciler/template.json) · [`README.md`](./templates/eam-data-reconciler/README.md) |
| **Scope-Signed Security Posture & Backup Verifier** | [`templates/posture-briefing/`](./templates/posture-briefing/) | `scope-signed-posture-runner.yaml`, `zero-trust-edge-watch.yaml` | [`template.json`](./templates/posture-briefing/template.json) · [`README.md`](./templates/posture-briefing/README.md) |

---

## Deployment & Adaptation Checklist

1. **Replace Placeholders Only at the Runtime Boundary:** Keep `{{ORG_NAME}}`, `{{READONLY_DB_DSN}}`, and `{{SIGNED_SCOPE_MANIFEST_PATH}}` bound inside your local loopback proxy (`127.0.0.1`) or secret manager—never hardcode credentials or inject write-capable tokens into prompt context.
2. **Enforce Read-Only Roles at the Engine Layer:** Do not rely on prompt instructions alone to prevent writes. Bind database connections to a `SELECT`-only role (`RO_AGENT_DIAG_ROLE` / `SELECT_CATALOG_ROLE`) and scope API tokens to `GET` endpoints.
3. **Verify Backups by Restoring, Not by Checking File Size:** Pair schema reconciliation with automated ephemeral container restores (`--network=none --rm`) of `age`-encrypted archives verified against expected table and row counts.

## License

Released under the [MIT License](./LICENSE). Copyright (c) 2026 Edmund "Ted" Skeen
