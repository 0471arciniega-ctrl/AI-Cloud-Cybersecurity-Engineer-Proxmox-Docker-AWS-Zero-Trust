# Roadmap — building my AI Room

This is the plan for my home lab and the projects that run on it.
Each item says **what** I will build, **why**, and **how I will know it is done**.
Status: ✅ done · 🔨 in progress · ⏳ planned.

_Last updated: 2026-12-17_

---

## The big idea: an AI Room

My 4 computers work like one small department of AI agents. Each machine has a job,
one manager agent hands out the work, and every result is checked before it goes live.

```
                      ┌──────────────────────────┐
     me ─────────────►│  Hermes Agent (manager)  │◄──── n8n (triggers, schedules, alerts)
                      └────┬────────┬────────┬───┘
                           │        │        │
            ┌──────────────▼┐ ┌─────▼──────┐ ┌▼────────────────────┐
            │ million       │ │ KERVER     │ │ Proxmox node        │
            │ builder:      │ │ operator:  │ │ lab:                │
            │ code, Blender │ │ deploy,    │ │ Kali, Windows 11,   │
            │ videos (GPU)  │ │ websites   │ │ attack/defense VMs  │
            └───────────────┘ └────────────┘ └─────────────────────┘
                 Claude reviews every change · all admin access behind Zero Trust
```

| Status | AI Room item | Done when |
|---|---|---|
| ✅ | Claude as manager/reviewer, Gemini (Antigravity IDE) as builder | Every website change is built by one agent and reviewed by another |
| 🔨 | **Hermes Agent** installed as the room's manager | Hermes can list the 4 computers and their status |
| ⏳ | One worker agent per computer, each with a clear role | Hermes sends a job to a machine and gets a report back |
| ⏳ | Shared task board (n8n + a simple queue) | Every job has an owner, a status and a log |
| ⏳ | n8n workflows that start agents (webhook → task → report) | A form, a schedule or a message can start a job |
| ⏳ | Automated videos: Blender (EEVEE on the RX 580) driven through Blender MCP | A text prompt becomes a rendered MP4 with no manual steps |
| ⏳ | Security agent: watches logs and opens a ticket on anything odd | An attack from Kali shows up as an alert |
| ⏳ | Guard rails: agents get least-privilege keys, no agent can deploy without review | A test agent is refused when it tries to skip review |

## Projects where the AIs work together

Several AI assistants, each with the job it does best. Hermes Agent hands out the work,
n8n moves files and messages between them, and nothing ships until a second AI has reviewed it.

| AI | Role in the room |
|---|---|
| **Claude** | Manager and reviewer: plans, writes specs, reviews code and security, runs Git and deploys |
| **Gemini** (Antigravity IDE) | Builder: writes the code and the pages on the workstation |
| **ChatGPT** | Second opinion and writer: copy, translations (ES/EN), brainstorming, test questions |
| **Muse** (Meta AI) | Creative and research partner: ideas, image prompts, quick fact checks |
| **Hermes Agent** | Orchestrator: splits a job into tasks, sends each to the right AI and machine, collects reports |
| **n8n** | The wiring: webhooks, schedules, queues, alerts to my phone |

### Build ideas (from easiest to hardest)

| # | Project | How the AIs collaborate | What I learn |
|---|---|---|---|
| 1 | **Two-AI code review bot** | Gemini opens a pull request → n8n sends the diff to Claude and ChatGPT → both reviews are posted as comments → I merge | GitHub API, webhooks, prompt design |
| 2 | **Bilingual content pipeline** | Claude writes the page in Spanish → ChatGPT translates to English → Claude checks the meaning → the site rebuilds | n8n flows, CI/CD |
| 3 | **AI debate / second opinion** | One question goes to Claude, ChatGPT, Gemini and Muse at once → a summary shows where they agree and disagree | Comparing models, API costs, evaluation |
| 4 | **Automated video studio** | Muse/ChatGPT write the idea and script → Claude turns it into a Blender scene plan → Blender MCP builds and renders on the RX 580 → n8n uploads the MP4 | Blender Python, MCP, GPU rendering |
| 5 | **Security analyst team** | Kali attacks a lab VM → logs go to the SIEM → Claude explains the alert → ChatGPT writes the incident report → Hermes opens a ticket | Detection engineering, SIEM, incident response |
| 6 | **Website factory** | A client form in n8n → Claude writes the spec → Gemini builds → Claude reviews → KERVER deploys to the spare container | Full DevOps loop, Docker, Zero Trust |
| 7 | **Daily lab report** | Every morning Hermes asks each computer for its status → Claude summarises → n8n sends it to my phone | Monitoring, agents, scheduling |
| 8 | **Model benchmark lab** | The same coding and math tasks go to every AI → scores are saved in a database → a dashboard compares them over time | Statistics, evaluation, dashboards |

### Ground rules for the AI Room
- Each AI gets its own API key with the smallest permissions it needs; keys live only in `.env` / a secrets manager.
- One AI builds, a different AI reviews, and I approve anything that goes live.
- Every job leaves a log: who did it, what changed, and the result.

---

## Phase 1 — Foundation (done)

| Status | Item | Proof it works |
|---|---|---|
| ✅ | Debian server (KERVER) with Docker Engine + Compose | `docker ps` shows every service healthy |
| ✅ | Cloudflare Tunnel: no inbound ports on the router | Port scan of my public IP shows nothing open |
| ✅ | n8n self-hosted behind the tunnel, bound to `127.0.0.1` | Workflows reachable only through Cloudflare |
| ✅ | Two production websites, one container each, deployed from GitHub with a read-only deploy key | `git pull` + rebuild redeploys a site |
| ✅ | KVM / virt-manager on the workstation (VT-x enabled) with a Kali Linux VM | Kali boots and reaches the lab network |
| ✅ | Proxmox web UI published through the tunnel behind **Cloudflare Access** (email one-time code, one allowed identity) | Any other identity is refused before reaching Proxmox |

## Phase 2 — Zero Trust everywhere (next)

| Status | Item | Why |
|---|---|---|
| ⏳ | Cloudflare Access policies in front of **n8n** and every other admin tool | One login wall for all admin panels, nothing exposed directly |
| ⏳ | Short session lengths + device posture / country rules in Access | Least privilege, not just "logged in or not" |
| ⏳ | Move secrets to a single place (`.env` files outside Git → a secrets manager) | Rotate keys without touching code |
| ⏳ | Automatic security updates + weekly reboot window on KERVER | Patched servers by default |

## Phase 3 — Virtualization & security lab

| Status | Item | Why |
|---|---|---|
| 🔨 | Proxmox node on a wired link (switch near the modem) | The node lost its link (`NO-CARRIER`) on the long cable run |
| ⏳ | Command flow million → KERVER → SHEEP: KERVER drives the Proxmox API with a limited token | One secure chain of command ([attack lab](docs/04-attack-lab.md)) |
| ⏳ | Isolated lab network (separate bridge / VLAN) for attack practice | Kali never touches the home or production network |
| ⏳ | Windows 11 VM in virt-manager | Practise Windows hardening, Active Directory basics and endpoint logs |
| ⏳ | Vulnerable targets on Proxmox (e.g. Metasploitable, DVWA) | Safe, legal targets for Kali exercises |
| ⏳ | Proxmox backups (scheduled vzdump to a second disk) | A broken VM is a restore, not a rebuild |

## Phase 4 — Monitoring & detection

| Status | Item | Why |
|---|---|---|
| ⏳ | Central logs: Grafana + Loki (or Wazuh as a SIEM) | See every service and VM in one place |
| ⏳ | Uptime checks and alerts to my phone (via n8n) | Know a site is down before a visitor does |
| ⏳ | Detection exercises: attack from Kali, find it in the logs | Practise both red and blue team |

## Phase 5 — Cloud (AWS)

| Status | Item | Why |
|---|---|---|
| ⏳ | Terraform for one service on AWS (EC2 + S3) | Infrastructure as code, reproducible in minutes |
| ⏳ | Off-site backups of the lab to S3 (encrypted, lifecycle rules) | The 3-2-1 backup rule |
| ⏳ | IAM with least privilege + MFA, CloudTrail on | Cloud security basics done right |
| ⏳ | CI/CD with GitHub Actions: build → test → deploy to KERVER and AWS | No manual deploys |

## Websites running on the lab

| Status | Site | Next step |
|---|---|---|
| ✅ | Law firm website (bilingual ES/EN) | Contact form through n8n, Search Console and Bing setup |
| ✅ | Zekuoia website | Apply review fixes, connect the contact form to an n8n webhook |
| ⏳ | Spare container for the next site | Ready for the next client |

---

### Rules I follow
- No secrets, passwords, private IPs or tokens in this repository.
- One service per container, admin panels only behind Cloudflare Access.
- Every change goes through Git and a review before it is deployed.
