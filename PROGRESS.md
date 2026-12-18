# Progress Log

Running record of sessions. Newest first. Each entry links to the full journal.

---

## Session 1 — 2026-12-18 · Day 1: Recon & Web core 🟡

**Target:** NULL//VOID lab (`127.0.0.1:8080`, own, localhost-only, mode=easy)
**Journal:** [days/day-01-recon-web-core](days/day-01-recon-web-core/README.md)

Covered so far:
- ✅ Scope & authorization set — confirmed NULL//VOID in scope; `axiomforgeco.org` ruled out for active testing (passive-OSINT only). See [SCOPE.md](SCOPE.md).
- ✅ Lab brought up inside Kali (`node server.js`, localhost:8080, HTTP 200).
- ✅ **Nmap** — concept, every flag, real scan (`-sT -Pn -sV -sC -p 8080`), interpreted output.
- ✅ **Finding #1** (MIF): `robots.txt` information disclosure → leaks `/admin`, `/backup/`, `/download` (Low).
- ⏭ Next: enumerate the leaked endpoints (`whatweb`/`httpx` fingerprint → `/backup/` + `/admin`).

Still to cover on Day 1: Subfinder, httpx, ffuf, Burp, SQLmap, Nuclei, Wireshark.

**Tools touched:** `nmap`
**Findings:** 1 (Low)

---

## Tool coverage tracker

| Tool | Day | Status | First finding |
|------|-----|:------:|---------------|
| Nmap | 1 | 🟢 covered | robots.txt disclosure |
| Subfinder | 1 | ⬜ | — |
| httpx | 1 | ⬜ | — |
| ffuf | 1 | ⬜ | — |
| Burp Suite | 1 | ⬜ | — |
| SQLmap | 1 | ⬜ | — |
| Nuclei | 1 | ⬜ | — |
| Wireshark | 1 | ⬜ | — |

## Findings ledger

| # | Session | Target | Finding | Severity | CVSS |
|--:|---------|--------|---------|:--------:|:----:|
| 1 | 1 | NULL//VOID | `robots.txt` discloses hidden paths (`/admin`, `/backup/`, `/download`) | Low | 5.3 |
