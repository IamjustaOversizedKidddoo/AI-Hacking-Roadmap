# SCOPE.md — Rules of Engagement

> Every session confirms the target against this file before any active testing. This is the written authorization that keeps the work legal and ethical.

## In scope (authorized targets)

| Target | What it is | Access | Allowed |
|--------|------------|--------|---------|
| **NULL//VOID** | Intentionally vulnerable cyberpunk web app (Node/Express/SQLite), owned, run locally | `127.0.0.1:8080` inside Kali WSL (localhost-only) | Full testing incl. exploitation |
| Other self-hosted labs | DVWA, Juice Shop, etc. run on own hardware | localhost / isolated | Full testing |
| Named boxes / scopes | HTB, pentest-ground, or any scope explicitly handed over, per-session | per platform rules | Per the platform's own RoE |

## Out of scope (do NOT actively test)

- **`axiomforgeco.org`** and any other **real, external domain** — these are **passive-OSINT-only** unless written authorization is produced. Active scanning (Nmap, ffuf, Nuclei, sqlmap, brute-force) against infrastructure not owned/authorized is **illegal** (computer-misuse laws) regardless of intent or tooling.
- Any third-party infrastructure not explicitly listed above.
- Anything whose authorization is **unclear** → **STOP and ask** before running.

## Engagement rules

- **Passive recon** (OSINT, public records, cert transparency) — allowed on any target; no packets reach the target.
- **Active recon / enumeration** (port scan, tech fingerprint, content discovery) — allowed **only** on in-scope targets.
- **Intrusive actions** (exploit, upload, brute-force, dump, delete) — **pause for explicit human approval**, even on in-scope labs.
- **No destructive / persistent actions on shared infra.** Prove impact with the minimum; prefer read-only PoC.
- **Evidence** — capture raw command + output for every step; findings go in MIF format.

## Operator

- Work is driven through **Kali Linux (WSL)** via an MCP bridge (Claude Code as AI operator), user `redjohn`.
- Commands run as a normal user; anything needing root is flagged, not silently escalated.

---

_Last reviewed: 2026-12-18_
