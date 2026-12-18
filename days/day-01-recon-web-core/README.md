# Day 1 — Recon & Web Core

**Date:** 2026-12-18 · **Target:** NULL//VOID (`127.0.0.1:8080`, own lab, localhost-only) · **Operator:** Kali WSL via Claude Code (MCP)

**Day 1 tool set:** Nmap → Subfinder → httpx → ffuf → Burp → SQLmap → Nuclei → Wireshark.
**Status:** 🟡 In progress — Nmap done; enumeration next.

---

## 0 · Scope & authorization (done first, always)

Before touching anything, the target was checked against [SCOPE.md](../../SCOPE.md).

| Candidate | Verdict | Why |
|-----------|:-------:|-----|
| `axiomforgeco.org` | ❌ out of scope for **active** testing | A real external domain. Only **passive OSINT** was ever done on it (public data, no packets to target). Active Nmap/scan without written authorization = unauthorized testing = illegal. |
| **NULL//VOID** | ✅ in scope | Own lab, localhost-only, fake seed data, fully isolated. |

> **Lesson — passive vs active:** passive recon = reading public records (legal, no trace reaches the target). Active recon = *sending packets* to the target (shows in their logs; illegal without permission). Golden Rule #1: never point a scan/agent at an unknown or external target.

## 1 · Bring the target up

The lab wasn't running (nothing on `:8080`). `node` lives in the home dir on this box (not on `PATH`), so:

```bash
export PATH=/home/redjohn/.local/node/bin:$PATH
cd /mnt/d/KaliGPT/neon-breach
setsid nohup node server.js > /tmp/nullvoid.log 2>&1 &
```

Verify it's listening and answering:

```bash
ss -tlnp | grep :8080
curl -s -m 5 -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1:8080/
```

Output:
```
NULL//VOID running at http://127.0.0.1:8080  (mode=easy)
LISTEN 0  511  127.0.0.1:8080  0.0.0.0:*  users:(("MainThread",pid=651,fd=22))
HTTP 200
```

✅ Target live, localhost-only, mode=easy.

---

## 2 · Tool: Nmap (Network Mapper)

### Concept — what & why
A host has **65,535 TCP ports** — each a "door". Nmap knocks on each and listens: a reply means a service is alive behind that door. It works by abusing the TCP **3-way handshake** (`SYN → SYN-ACK → ACK`):
- Nmap sends `SYN`. Open port → service replies `SYN-ACK` (**= open**). Closed port → `RST`. No reply → `filtered` (firewall ate it).

**Causal chain:** port open → a service is alive → it has a software + version → that version has a known CVE history → that's your first lead.

### Company reality
Nmap lives in the **Recon → Enumerate** phase: host discovery (which machines are up) → port scan → service/version detection → save to evidence files for the report. It **maps**, it does not confirm vulns — version output is a *probable* guess to be verified, never a confirmed finding.

### Command run
```bash
nmap -sT -Pn -sV -sC -p 8080 -oN /tmp/nv_nmap_8080.txt 127.0.0.1
```

| Flag | Meaning | Note |
|------|---------|------|
| `-sT` | TCP **connect** scan (full handshake via the OS) | No root needed. `-sS` (SYN/"stealth") is faster but needs root → fails on a sudo prompt here. |
| `-Pn` | Skip host-discovery ping, treat host as up | Stops Nmap marking a firewalled/localhost host "down". |
| `-sV` | Service/**version** detection | Produced "Node.js (Express middleware)". |
| `-sC` | Default **NSE scripts** (safe recon bundle) | Source of `http-title`, `http-robots.txt`, etc. |
| `-p 8080` | Only scan port 8080 | Focused on the web port. Real engagement: `-p-` (all) or `--top-ports 1000`. |
| `-oN file` | Save **N**ormal output to a file | Evidence. `-oA` saves all 3 formats. |

Full-engagement form (for reference, not run here — localhost would also expose unrelated Kali services):
```bash
nmap -sT -Pn -p- --min-rate 2000 -T4 -sV -sC -oA recon/nmap_full <TARGET_IP>
```

### Raw output
> Saved: [`artifacts/nmap_8080.txt`](artifacts/nmap_8080.txt)

```
PORT     STATE SERVICE VERSION
8080/tcp open  http    Node.js (Express middleware)
|_http-open-proxy: Proxy might be redirecting requests
|_http-title: NULL//VOID
| http-robots.txt: 3 disallowed entries
|_/admin /backup/ /download

Nmap done: 1 IP address (1 host up) scanned in 6.84 seconds
```

### Interpretation (line by line)
- `8080/tcp open http` → port open, HTTP service. Attack surface confirmed.
- `Node.js (Express middleware)` → stack = **Express/Node**. Downstream: Express CVEs + Express-specific misconfig (error-stack leaks, prototype pollution) become candidates.
- `http-title: NULL//VOID` → the page `<title>`; confirms which app this is (in a real engagement the title often names the product → instant lead).
- `http-open-proxy: Proxy might be redirecting` → a **maybe**, not confirmed. Must be verified manually before it's ever reported. (Verify-don't-trust.)
- **`http-robots.txt: 3 disallowed entries → /admin /backup/ /download`** → the jackpot. The site's own `robots.txt` **handed us a map** of hidden directories. The developer tried to "hide" them from Google, but `robots.txt` is public — so it leaks the attack surface to an attacker instead.

### AI layer
The scan was run *by the AI operator* (Kali MCP) with the command visible and raw output shown — Arm 1 in practice. Real edge: feed `-oX` (XML) to the agent so it correlates ports/versions across many hosts and auto-picks the next step (e.g. "Express on 8080 → run Nuclei express templates, ffuf `/backup/`") — while **every finding is still human-verified**.

### MIF — Finding #1: `robots.txt` information disclosure
| | |
|---|---|
| **Mechanism** | `robots.txt` is publicly readable and its `Disallow` entries list sensitive paths (`/admin`, `/backup/`, `/download`), mapping hidden attack surface for free. |
| **Impact** | Information disclosure / recon shortcut. Low on its own, but chains — e.g. if `/backup/` exposes a DB dump, impact escalates to High. |
| **Fix** | Don't list sensitive paths in `robots.txt`. Enforce server-side access control (auth on `/admin`; don't serve `/backup/`). `robots.txt` is not a security control. |
| **Severity** | **Low** (standalone) |
| **CVSS 3.1** | `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` → **5.3** — note how the calculator says Medium while real-world context says Low; severity is a judgment call, not just a number. |

*(The `http-open-proxy` hint was **not** recorded as a finding — it's unverified and will be tested manually first.)*

---

## ⏭ Next step
Enumerate the leaked endpoints (non-intrusive): fingerprint with `whatweb`/`httpx`, then dig `/backup/` and `/admin` with `curl`/`ffuf`. Decide order by likely payoff — `/backup/` often leaks source/DB.

**Check-me question (open):** how exactly did Nmap *discover* those three paths — which file did it fetch on its own? And which of the three should be dug first, and why?
