# Day 1 — Recon & Web Core

**Date:** 2026-12-18 · **Operator:** the learner (every command run by hand in Kali WSL; AI = teacher + interpreter, not executor)
**Format:** 40% theory / 60% hands-on. One tool at a time → run → read output together.

**Targets**
- `scanme.nmap.org` — Nmap's own authorized practice host (external).
- `http://127.0.0.1:8080` — **NULL//VOID** lab (own, localhost-only, Node/Express). Full testing allowed.
- `nmap.org` — passive DNS/WHOIS demo only.

**Tools covered:** DNS/WHOIS · Nmap · WhatWeb · Gobuster · Nikto · Nuclei. *(Burp, Wireshark, Subfinder, httpx installed; not yet exercised. SQLmap deferred to the exploitation session.)*

---

## A · DNS & WHOIS (passive)
**Why:** read a target's public records before sending it a single packet. `dig` = name→IP phonebook; `whois` = who/when registered. Legal, trace-free, always first.

```bash
dig nmap.org +short      # 50.116.1.184
dig scanme.nmap.org +short   # 45.33.32.156   (different server!)
whois nmap.org
```
**Read:** registrar **Dynadot**, created **1999**, nameservers **Linode** (→ VPS hosting). Old domain = established infrastructure.

## B · Nmap — ports & services
**Why:** knock on all 65,535 ports; `open` → a service is alive → version → known-vuln lead. Abuses the TCP handshake (`SYN`→`SYN-ACK`=open, `RST`=closed, no-reply=`filtered`).

```bash
nmap scanme.nmap.org            # default top-1000
nmap -v scanme.nmap.org         # verbose: watch it work
nmap -Pn -sV -sC -p- 127.0.0.1 -oN ~/nmap_lab.txt   # all ports, versions, scripts
```
**Two lessons burned in:**
1. **`-Pn` is mandatory on a filtered path.** Scans without it failed → *"Host seems down… try -Pn"*, because the hotspot blocked Nmap's discovery ping. `scanme` showed `999 filtered (no-response)` + only `21/tcp ftp` — a firewall silently dropping probes.
2. **Know your host.** The `-p-` localhost scan was run in the wrong WSL distro (`kali@kali`) and showed only `22/tcp ssh`. The lab lives in the `redjohn@LAPTOP` distro. `localhost` = whichever machine you're on. → re-run there.

> Artifacts: [`nmap_scanme_and_localhost.txt`](artifacts/nmap_scanme_and_localhost.txt)

## C · WhatWeb — tech fingerprint
```bash
whatweb http://127.0.0.1:8080
curl -sI http://127.0.0.1:8080
```
**Read:** `X-Powered-By: Express`, `Title: NULL//VOID`, HTML5. Stack confirmed = **Node/Express**. No version leak beyond the framework.

## D · Gobuster — content discovery
**Why:** brute-force paths from a wordlist; a non-404 status = the path exists.
```bash
gobuster dir -u http://127.0.0.1:8080 -w /usr/share/seclists/Discovery/Web-Content/common.txt
```
**Read (key leads):**
- 🔴 `.env (200, 179 B)` — directly readable; `.env` usually holds secrets.
- `backup (301 → /backup/)` — directory exists.
- `admin / dashboard / profile (302 → /login)` — auth-gated; need creds.
- `login / register / search / blog / downloads (200)` — live app surface.

> Artifact: [`gobuster_8080.txt`](artifacts/gobuster_8080.txt)

## E · Nikto — web vuln scanner
```bash
nikto -h http://127.0.0.1:8080
```
**Read (13 items):** `/.env` flagged ("may contain credentials"); `/login/`, `/register/`, `/downloads/` interesting; `robots.txt` 3 entries; **missing security headers** (CSP, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy); X-Frame-Options deprecated.

## F · Nuclei — templated vuln sweep
**Why:** thousands of community templates fire fast; first-pass signal (verify by hand).
```bash
nuclei -u http://127.0.0.1:8080
```
**Read — 35 matches in 3 min.** Nuclei probed the whole host (not just the web app):
- 🔴 **`redis-default-logins [high]` 127.0.0.1:6379** — Redis reachable with **no/default auth** (empty password matched). Redis v7.4.11. *(This is the box's own Redis, not the lab — but a real high-severity exposure to be aware of.)*
- ℹ️ **`smb-enum` 127.0.0.1:445** — the Windows host's SMB (OS 10.0.26100, `LAPTOP-8IAE4RB0`, SMB 2.1) leaking through WSL localhost.
- Web app: `tech-detect: express`, `robots-txt-endpoint` (`/admin`,`/backup/`,`/download`), `missing-sri` (three.js/GSAP/lenis CDN scripts), 10× `http-missing-security-headers`, `old-copyright (© 2077)`.

> Artifact: [`nuclei_localhost.txt`](artifacts/nuclei_localhost.txt)

---

## 🧾 Findings (MIF)

### F-1 · Exposed `/.env` file — **High** (web app)
- **Mechanism:** `/.env` served as a static file (HTTP 200), so anyone can read it. **Confirmed contents:** `JWT_SECRET=secret`, `JWT_ALG=HS256`, `DB_FILE=./data/neon.db`, plus `FLAG=NEON{d0tenv_3xp0s3d}` (**Flag #10**). Artifact: [`env_dump.txt`](artifacts/env_dump.txt).
- **Impact:** credential/secret disclosure → **direct auth bypass**: with the HS256 signing key known, an attacker forges a valid admin JWT and reaches the `/login`-gated `/admin`, `/dashboard`, `/profile`. `DB_FILE` also marks the SQLite DB as a file-read target.
- **Fix:** never serve dotfiles; move secrets outside web root; block `.` files at the server; rotate any leaked secret.
- **CVSS 3.1:** `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` → **7.5**

### F-2 · Redis with no/default authentication — **High** (host service, 6379)
- **Mechanism:** Redis 7.4.11 on 127.0.0.1:6379 accepts connections with an empty/default password (`redis-default-logins`).
- **Impact:** full read/write to the datastore; Redis can often be leveraged to write files / achieve RCE. Localhost-bound, so risk is local-only today — but any SSRF/RCE on the box reaches it.
- **Fix:** set `requirepass` (strong), enable protected-mode, bind to localhost only (already), consider ACLs. *(This is the learner's own infra — noted, not exploited.)*
- **CVSS 3.1 (local-only context):** `AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` → **7.8**

### F-3 · Missing HTTP security headers — **Low** (web app)
- **Mechanism:** no CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy.
- **Impact:** weakens defense-in-depth (clickjacking, MIME-sniffing, mixed-content). Low alone.
- **Fix:** add the headers (e.g. `helmet` for Express).
- **CVSS 3.1:** `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:N` → **5.4**

### F-4 · `robots.txt` information disclosure — **Low** (web app)
- Leaks `/admin`, `/backup/`, `/download`. robots.txt is not a security control. **CVSS 5.3.**

---

## ⏭ Next
1. Re-run Nmap in the **correct distro** (`redjohn@LAPTOP`) so `:8080` shows.
2. **Exploitation session (deliberate, with go-ahead):** read `/.env`, enumerate `/backup/`, then SQLmap against a parameter. These are intrusive → done step-by-step.
