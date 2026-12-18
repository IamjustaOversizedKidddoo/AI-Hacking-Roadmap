# AI-Hacking-Roadmap — Learning Journal

> A day-by-day, **proof-first** record of my journey from solid pentest base → senior-depth skill with an **AI-hacking edge**, targeting Fortune 500 offensive-security roles in 2027.
>
> Two arms: **(1) Hack _with_ AI** (agentic frameworks, MCP, autonomous recon/exploit) and **(2) Hack AI _itself_** (LLM / agent / MCP red teaming).

This repo is my engagement journal. Every session is captured in full — **exact commands, raw tool output, interpretation, and findings in MIF format (Mechanism / Impact / Fix + Severity + CVSS)** — so anyone reading can follow exactly what was done and why.

---

## 📈 Progress at a glance

| Day | Focus | Status | Session log |
|----:|-------|:------:|-------------|
| **1** | Recon & Web core — dig/whois, Nmap, WhatWeb, Gobuster, Nikto, Nuclei, Burp, Wireshark | 🟢 Complete | [day-01](days/day-01-recon-web-core/README.md) |
| 2 | Exploitation & AD — Nessus/Greenbone, Metasploit, NetExec, BloodHound, Impacket, PEAS, Hashcat | ⬜ Not started | — |
| 3 | Appsec depth — manual web (PortSwigger-style), Postman/API, Semgrep (SAST) | ⬜ Not started | — |
| 4 | Cloud — Prowler, ScoutSuite, Pacu (AWS); S3/IAM/metadata-SSRF | ⬜ Not started | — |
| 5 | Containers/Mobile — Trivy, kube-bench; MobSF, Frida | ⬜ Not started | — |
| 6 | ★ Hack AI — OWASP LLM Top 10; Garak, PyRIT, Promptfoo, DeepTeam | ⬜ Not started | — |
| 7 | ★ Agentic / MCP security — MITRE ATLAS, prompt injection, tool-abuse | ⬜ Not started | — |
| 8 | AI-assisted pentest — Strix, PentestGPT, HexStrike (MCP) | ⬜ Not started | — |
| 9 | Build — ReconBLADE / REVENANT as MCP servers | ⬜ Not started | — |
| 10 | Reporting & portfolio — client-grade report, ATLAS-mapped AI assessment | ⬜ Not started | — |

**Legend:** 🟢 done · 🟡 in progress · ⬜ not started

> Full plan: [ROADMAP.md](ROADMAP.md) · Live status detail: [PROGRESS.md](PROGRESS.md) · Rules of engagement: [SCOPE.md](SCOPE.md)

---

## 🧭 How each session is run (method)

`Scope → Recon → Enumerate → Exploit → Post-exploit → Report → Retest`

For every tool/topic, the journal records, in order:
1. **Concept** — what it is + why it exists (mechanism, not just the name).
2. **Company reality** — how it's used on real engagements, where it fits.
3. **Commands** — each command with every flag explained + expected output.
4. **Hands-on** — the authorized-lab task actually performed.
5. **Interpretation** — reading the raw output line by line.
6. **AI layer** — how an AI agent speeds the tool up.
7. **MIF** — any vuln as Mechanism / Impact / Fix + Severity + CVSS.

**Core principles (non-negotiable):**
- **Authorized targets only** — own labs or written scope. See [SCOPE.md](SCOPE.md).
- **Human-in-the-loop** — recon/enum auto; exploit/brute/upload/dump pauses for explicit go.
- **Verify, don't trust** — AI (and scanners) hallucinate; every finding is confirmed by hand before it's reported.

---

## 🗂 Repo layout

```
README.md         ← you are here (overview + progress)
ROADMAP.md        ← the full roadmap (10-day sprint + phases + milestones)
PROGRESS.md       ← running status log
SCOPE.md          ← rules of engagement / authorization
days/
  day-01-recon-web-core/
    README.md      ← full session journal
    artifacts/     ← raw tool output (nmap scans, etc.)
```

---

## 🧰 Primary environment

- **Kali Linux (WSL2)** driven by **Claude Code** over an MCP bridge (the "AI operator").
- Practice targets are **self-hosted, authorized labs** — primarily **NULL//VOID** (an intentionally vulnerable cyberpunk web app, localhost-only).

*This is a personal learning portfolio. Everything here was performed against targets I own or am explicitly authorized to test.*
