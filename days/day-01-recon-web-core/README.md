# Day 1 — Recon & Web Core ✅ (complete)

**Date:** 2026-12-18 · **Target:** NULL//VOID lab (`http://127.0.0.1:8080`, my own, localhost-only) + `scanme.nmap.org` (Nmap's public practice server) + `nmap.org` (passive lookup only)
**How we worked:** I ran every command myself in Kali; the AI taught + explained. 40% theory, 60% hands-on.

---

## What Day 1 was about (in plain words)

Day 1 is **recon** — making a *map* of the target before touching anything. You don't attack yet; you just find out: what's running, what pages exist, what looks weak. Think of casing a building from the outside: which doors exist, which are open, what's written on them. Everything below builds that map, one tool at a time.

**Golden rule we followed:** only scan things I own or am allowed to (my lab + Nmap's practice box). A real external site like `axiomforgeco.org` is **off-limits** for active scanning — passive-only.

---

## The tools we used (what, command, what we found — simply)

### 1. `dig` & `whois` — look up public records (passive)
- **What:** `dig` turns a name into an IP (like a phonebook). `whois` says who owns a domain and when it was made. No packets hit the target — totally safe and legal.
- **Did:** `dig nmap.org +short` → `50.116.1.184`; `whois nmap.org` → owned via Dynadot, created 1999, hosted on Linode.
- **Takeaway:** always start with free public info before poking anything.

### 2. `nmap` — find open doors (ports) and what's behind them
- **What:** knocks on all 65,535 "doors" of a machine. `open` = a service is listening; `closed` = nothing there; `filtered` = a firewall ate the knock.
- **Did:** scanned `scanme.nmap.org` and our lab host.
- **Two lessons that cost us time (worth remembering):**
  1. **Use `-Pn`.** Without it, Nmap first "pings" the target; our hotspot blocked that ping, so Nmap wrongly said *"host down."* `-Pn` says "skip the ping, just scan."
  2. **Know which machine you're on.** We had **two** Kali distros. One (`kali@kali`) only had SSH; the real lab lived in the other (`redjohn@LAPTOP`). `localhost` always means *the machine you're currently standing on* — scanning the wrong one showed nothing. Fix: always confirm with `hostname; whoami` first.
- **Artifacts:** [`nmap_scanme_and_localhost.txt`](artifacts/nmap_scanme_and_localhost.txt)

### 3. `whatweb` + `curl -sI` — what is this website built with?
- **What:** reads the site's tech fingerprint (server, framework).
- **Did:** `whatweb http://127.0.0.1:8080` → title `NULL//VOID`, header `X-Powered-By: Express`.
- **Takeaway:** the app is **Node.js + Express**. Knowing the stack tells you which weaknesses to look for.

### 4. `gobuster` — find hidden pages
- **What:** tries thousands of common path names from a wordlist; any non-"404" means the page exists.
- **Did:** `gobuster dir -u http://127.0.0.1:8080 -w /usr/share/seclists/Discovery/Web-Content/common.txt`
- **Found:** `.env` (200 — readable!), `/backup/`, `/login`, `/register`, `/search`, `/blog`, `/downloads`, and `/admin`, `/dashboard`, `/profile` (these bounce to `/login` → they need a login).
- **Artifact:** [`gobuster_8080.txt`](artifacts/gobuster_8080.txt)

### 5. `nikto` — quick web problem scanner
- **What:** fast, noisy scan for common misconfigurations and risky files.
- **Found:** flagged `/.env` ("may contain credentials"), `robots.txt`, interesting `/login` `/register` `/downloads`, and **missing security headers** (CSP, HSTS, etc.).

### 6. `nuclei` — templated vulnerability sweep
- **What:** thousands of community "templates" fire at the target; great first-pass signal (always verify by hand).
- **Did:** `nuclei -u http://127.0.0.1:8080` → 35 matches. It scanned the whole host, not just the web app, so it also found other local services:
  - 🔴 **Redis (port 6379) with no password** — `redis-default-logins [high]`. (That's my own Redis on the box, not the lab — but a real high-risk exposure to note.)
  - ℹ️ Windows SMB (port 445) info leaking through localhost.
  - Web app: Express detected, robots.txt endpoints, missing security headers, external CDN scripts without integrity (`missing-sri`).
- **Artifact:** [`nuclei_localhost.txt`](artifacts/nuclei_localhost.txt)

### 7. Burp Suite — intercepting proxy (intro)
- **What:** sits *between* your browser and the server so you can see and change every HTTP request by hand. The core manual web-testing tool.
- **Intro action:** launch `burpsuite`, open its built-in browser, visit the lab, and watch one request pause in **Proxy → Intercept**, then Forward it. Goal: understand that you can catch and edit traffic.

### 8. Wireshark — packet sniffer (intro)
- **What:** shows the raw network packets — everything on the wire, below the HTTP layer.
- **Intro action:** launch `wireshark`, capture on the `lo` (loopback) interface, filter `tcp.port == 8080`, run `curl http://127.0.0.1:8080/` in another tab, then **Follow → HTTP Stream**. Goal: see that plain HTTP travels as readable text (which is why HTTPS matters).

---

## What we found (findings in MIF — Mechanism / Impact / Fix)

| # | Finding | Severity | Simple explanation |
|---|---------|:--------:|--------------------|
| **F-1** | `/.env` file readable at `http://127.0.0.1:8080/.env` | **High (7.5)** | A config file with secrets was served to anyone. It leaked `JWT_SECRET=secret` (the app's token signing key) and contained **Flag #10 `NEON{d0tenv_3xp0s3d}`**. **Fix:** never serve dotfiles; keep secrets outside the web folder. Artifact: [`env_dump.txt`](artifacts/env_dump.txt) |
| **F-2** | Redis (6379) with no/default password | **High (7.8)** | A database on the box accepts connections with no password. **Fix:** set `requirepass`, keep it localhost-only. (My own infra — noted, not attacked.) |
| **F-3** | Missing HTTP security headers | **Low (5.4)** | The site doesn't send protective headers (CSP, HSTS, etc.). **Fix:** add them (e.g. `helmet` for Express). |
| **F-4** | `robots.txt` leaks hidden paths | **Low (5.3)** | `robots.txt` lists `/admin`, `/backup/`, `/download` — handing an attacker the map. **Fix:** don't list secrets there; use real access control. |

🚩 **Flag captured on Day 1:** `NEON{d0tenv_3xp0s3d}` (from the exposed `.env`).

---

## Parked for later (NOT Day 1)
The `.env` leaked `JWT_SECRET=secret`. Using that to **forge an admin token and bypass `/login`**, reading the database, and running SQLmap are **exploitation** → that's **Day 2**, on purpose. Day 1 ends at the map + findings.

---

## Day 1 result
- ✅ Full recon of the lab: services, stack, hidden pages, baseline vulns.
- ✅ 4 findings documented (2 High, 2 Low) + 1 flag.
- ✅ Learned the two classic beginner traps: `-Pn`, and "know your host."
- ✅ Met Burp + Wireshark (what they are + one action each).

**Day 1 is complete. Next: Day 2 — Exploitation & AD (separate day, separate scope).**
