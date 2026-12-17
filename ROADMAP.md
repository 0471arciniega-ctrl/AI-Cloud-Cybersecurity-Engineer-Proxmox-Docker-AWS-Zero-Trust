# Roadmap — what I am building next

This is the plan for my home lab and the projects that run on it.
Each item says **what** I will build, **why**, and **how I will know it is done**.
Status: ✅ done · 🔨 in progress · ⏳ planned.

_Last updated: 2026-12-17_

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

## Phase 5 — AI operations ("the department")

| Status | Item | Why |
|---|---|---|
| ✅ | Claude as manager/reviewer, Gemini (Antigravity IDE) as builder | Clear roles, every change reviewed |
| 🔨 | **Hermes Agent** coordinating my 4 computers as one team | One manager agent hands out jobs to each machine |
| ⏳ | n8n workflows that trigger agents (webhook → task → report) | Repeatable automation instead of manual steps |
| ⏳ | Automated videos: Blender (EEVEE on the RX 580 GPU) driven through Blender MCP | Scripted scenes and renders without opening Blender by hand |

## Phase 6 — Cloud (AWS)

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
