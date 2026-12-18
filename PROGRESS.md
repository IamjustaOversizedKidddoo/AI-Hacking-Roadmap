# Progress Log

Running record of sessions. Newest first. Each entry links to the full journal.

---

## Session 1 — 2026-12-18 · Day 1: Recon & Web core 🟡

**Target:** NULL//VOID lab (`127.0.0.1:8080`, own, localhost-only) + `scanme.nmap.org` (Nmap-authorized) + `nmap.org` (passive).
**Journal:** [days/day-01-recon-web-core](days/day-01-recon-web-core/README.md)
**Mode:** learner runs every command by hand; AI teaches + interprets.

Covered:
- ✅ Scope set — NULL//VOID + scanme in scope; `axiomforgeco.org` ruled out for active testing. See [SCOPE.md](SCOPE.md).
- ✅ **DNS/WHOIS** (`dig`, `whois`) — passive target intel.
- ✅ **Nmap** — ports/services; learned `-Pn` (filtered paths) + "know your host" (wrong-distro scan).
- ✅ **WhatWeb / curl** — stack = Node/Express confirmed.
- ✅ **Gobuster** — content discovery; found `.env`, `/backup/`, auth-gated `/admin`,`/dashboard`,`/profile`.
- ✅ **Nikto** — `/.env`, missing headers, interesting endpoints.
- ✅ **Nuclei** — 35 matches: Redis no-auth (high), Windows SMB leak, missing headers, tech-detect.
- ✅ Tooling installed: subfinder, nuclei, httpx-toolkit, Burp Suite, Wireshark.
- ⏭ Next: re-run Nmap in correct distro; **exploitation session** (read `/.env`, `/backup/`, SQLmap) — intrusive, step-by-step.

**Tools touched:** dig, whois, nmap, whatweb, gobuster, nikto, nuclei
**Findings:** 4 (2 High, 2 Low)

---

## Tool coverage tracker

| Tool | Day | Status | First finding |
|------|-----|:------:|---------------|
| dig / whois | 1 | 🟢 covered | passive intel |
| Nmap | 1 | 🟢 covered | -Pn / host-awareness lessons |
| WhatWeb | 1 | 🟢 covered | Express stack |
| Gobuster | 1 | 🟢 covered | `.env` exposed |
| Nikto | 1 | 🟢 covered | `/.env`, missing headers |
| Nuclei | 1 | 🟢 covered | Redis no-auth (high) |
| Burp Suite | 1 | ⬜ installed | — |
| Wireshark | 1 | ⬜ installed | — |
| SQLmap | 1 | 🟡 deferred | (exploitation session) |

## Findings ledger

| # | Session | Target | Finding | Severity | CVSS |
|--:|---------|--------|---------|:--------:|:----:|
| F-1 | 1 | NULL//VOID :8080 | Exposed `/.env` → `JWT_SECRET=secret` leaked (🚩 Flag #10 `NEON{d0tenv_3xp0s3d}`) | High | 7.5 |
| F-2 | 1 | host :6379 | Redis no/default auth | High | 7.8 |
| F-3 | 1 | NULL//VOID :8080 | Missing HTTP security headers | Low | 5.4 |
| F-4 | 1 | NULL//VOID :8080 | `robots.txt` discloses hidden paths | Low | 5.3 |
