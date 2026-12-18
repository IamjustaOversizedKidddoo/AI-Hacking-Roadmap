# The Roadmap

> Source: *AI Hacking Roadmap 2027* (cyberBLADE). The base — OWASP, networking, Linux/Windows, privesc, AD, cloud, reporting — is assumed. This roadmap is the **specialization layer** that sits on top of deep manual skill, not a replacement for it.

## The 2027 thesis — two arms
- **Arm 1 — Hack _with_ AI.** AI agents make recon → enumeration → exploitation → reporting ~10x faster. You go from running tools to **orchestrating an agent swarm**. Value = speed + coverage + consistent reporting.
- **Arm 2 — Hack AI _itself_.** Every Fortune 500 now ships LLMs, chatbots, RAG apps, and autonomous agents — a brand-new attack surface (prompt injection, jailbreaks, agent tool-abuse, MCP attacks) with near-zero competition.

**Positioning:** a pentester who *hacks with AI* **and** *hacks AI*. That combo is the differentiator.

---

## The 10-day sprint (driven in order)

> One tool/topic per session, each ending in a proof artifact (command log + a finding in MIF).

- **Day 1 — Recon & Web core:** Kali, Nmap, Subfinder, httpx, ffuf, Burp, SQLmap, Nuclei, Wireshark.
- **Day 2 — Exploitation & AD:** Nessus/Greenbone, Metasploit, NetExec, BloodHound, Impacket, LinPEAS/WinPEAS, Hashcat.
- **Day 3 — Appsec depth:** manual web (PortSwigger-style), Postman/API, Semgrep (SAST).
- **Day 4 — Cloud:** Prowler, ScoutSuite, Pacu (AWS); S3/IAM/metadata-SSRF labs.
- **Day 5 — Containers/Mobile:** Trivy, kube-bench; MobSF, Frida.
- **Day 6 — ★ Hack AI:** OWASP LLM Top 10; Garak, PyRIT, Promptfoo, DeepTeam on a vulnerable LLM app.
- **Day 7 — ★ Agentic/MCP security:** MITRE ATLAS, prompt injection, agent tool-abuse.
- **Day 8 — AI-assisted pentest:** Strix, PentestGPT, HexStrike (MCP); drive classic tools via agent.
- **Day 9 — Build:** polish ReconBLADE / REVENANT as MCP servers.
- **Day 10 — Reporting & portfolio:** client-grade report, ATLAS-mapped AI assessment.

*Deeper track after: PortSwigger Academy, HTB + AD Pro Lab, OSCP prep, compliance (ISO/PCI).*

---

## The phases (the deeper structure behind the sprint)

- **Phase 0 — Deep Core Mastery** (the bar MNCs still test *manually*): manual web depth (chaining, WAF bypass, business logic), full AD attack chains by hand, target breadth (network/cloud/mobile/API), HTB + PortSwigger, cert path eJPT → OSCP / CRTP.
- **Phase 1 — AI-Augmented Workflow Foundations:** agent backends (Claude Code / Codex), offensive prompt engineering (role + scope gate + structured output + plan→confirm→execute), **MCP** as the 2027 core skill, human-in-the-loop mindset.
- **Phase 2 — Agentic Pentest Frameworks:** Strix, PentestGPT, PentAGI, Nebula, Pentest Copilot, Shannon, RedAmon; build-your-own with hackingBuddyGPT; HexStrike AI (MCP, ~150 tools).
- **Phase 3 — AI-Driven Recon & Exploitation at Scale:** AI-orchestrated recon (classic engine + AI brain), AI triage of noisy scanner output, AI-assisted exploitation with human approval, repeatable pipelines, the efficiency metric (coverage + signal).
- **Phase 4 — Hacking AI: LLM Red Teaming:** OWASP LLM Top 10; prompt injection (direct + indirect), jailbreaks, sensitive-data exposure, RAG attacks; tools Garak / PyRIT / Promptfoo / DeepTeam / Giskard / FuzzyAI.
- **Phase 5 — AI Agent & MCP Security (frontier):** excessive agency, tool/function abuse, indirect injection via tool output, MCP server attacks (tool poisoning, over-privilege, auth bypass), memory/context poisoning, multi-agent (confused deputy); OWASP Agentic AI.
- **Phase 6 — Build Your Own AI Security Tooling:** polish ReconBLADE + REVENANT, package as Claude Code plugins / MCP servers.
- **Phase 8 — Career / Portfolio:** certs (eJPT → OSCP/CRTP + emerging AI-security certs), portfolio proof, target roles (AI/LLM Security Engineer, AI Red Team, Offensive AI), honest fresher narrative.

### AI/ML foundations (to attack AI credibly)
LLMs/embeddings/RAG/agents internals; adversarial ML (evasion, extraction, poisoning, membership inference); **MITRE ATLAS** ("ATT&CK for AI"); NIST AI RMF + OWASP LLM/Agentic.

### Standards & client craft (MNC consulting reality)
Compliance: PCI-DSS, ISO 27001, SOC 2, HIPAA, GDPR/DPDP. Methodology: PTES, OWASP WSTG/MASTG, NIST 800-115, OSSTMM. Client craft: scoping, RoE, debriefs, retests, sensitive-data handling.

---

## 🛠 Install shortlist — learn in THIS order (25 core)

Not all 400 tools — these 25 are a professional entry-level VAPT workstation and the hands-on sequence:

1. Kali Linux · 2. Nmap · 3. Burp Suite · 4. Wireshark · 5. Nuclei · 6. Subfinder · 7. httpx · 8. ffuf · 9. SQLmap · 10. Nessus Essentials / Greenbone · 11. Metasploit · 12. NetExec · 13. BloodHound CE · 14. Impacket · 15. LinPEAS / WinPEAS · 16. Hashcat · 17. Postman · 18. MobSF · 19. Semgrep · 20. Trivy · 21. Prowler · 22. Ghidra · 23. Frida · 24. SysReptor · 25. Docker.

---

## ✅ Milestones & proof checklist (the top-MNC bar)

- [ ] PortSwigger Web Security Academy complete (or near)
- [ ] 20+ HTB machines + 1 AD Pro Lab pwned
- [ ] OSCP (or in-progress) — the practical benchmark
- [ ] Full mock engagement report (web + API + network + AD) — client-grade
- [ ] AI/LLM security assessment (Garak/PyRIT/Promptfoo) + ATLAS-mapped report
- [ ] MCP / AI-agent security assessment
- [ ] 2 shipped AI-security tools on GitHub (ReconBLADE, REVENANT) as MCP servers
- [ ] 1 authorized bug-bounty finding or CVE
- [ ] eJPT held; OSCP/CRTP targeted
- [ ] Compliance + methodology standards (PCI/ISO/PTES/WSTG) understood

---

## ⚖️ Golden rules (AI / autonomous hacking)

1. **Authorization always** — self-hosted labs or written scope only. Never point an agent at an unknown/external target.
2. **Human-in-the-loop for intrusive actions** — recon/enum auto; exploit/upload/delete/brute-force needs approval.
3. **No destructive/persistent actions on shared infra** — prove impact with the minimum.
4. **Verify, don't trust** — confirm every finding against NVD/Exploit-DB/docs; report only proven issues.
5. **You drive, you own** — "the AI did it" is not an excuse.
6. **Data handling** — don't leak client data through an agent; consider local models for sensitive targets.
7. **Legal awareness** — unauthorized testing is illegal; doing it with AI doesn't make it less so.

> The field changes monthly — verify every tool's current repo/docs and any "latest" claim before use.
