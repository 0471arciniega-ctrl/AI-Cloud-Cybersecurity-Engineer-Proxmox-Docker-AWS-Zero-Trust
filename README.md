# AI · Cloud · Cybersecurity Engineer — Proxmox, Docker, AWS, Zero Trust

My personal home lab. I build and run real services on my own hardware to practise
infrastructure, security and automation: virtualization, containers, Zero Trust
publishing, and AI agents that help me operate it all.

## Architecture

```
                         Internet
                            │
                ┌───────────▼────────────┐
                │ Cloudflare (DNS, TLS,  │   no open ports on my router:
                │ Zero Trust Tunnels)    │   every service leaves through
                └───────────┬────────────┘   an outbound-only tunnel
                            │
  ┌─────────────────────────▼──────────────────────────┐
  │ KERVER — Debian server                              │
  │  cloudflared ─► nginx (reverse proxy)               │
  │                   ├─► website container A           │
  │                   ├─► website container B           │
  │                   └─► spare container (next site)   │
  │  n8n (workflow automation, bound to 127.0.0.1)      │
  └─────────────────────────────────────────────────────┘

  ┌──────────────────────────────┐   ┌──────────────────────────────┐
  │ million — workstation        │   │ Proxmox VE node (laptop)     │
  │  KVM / virt-manager          │   │  hypervisor for lab VMs      │
  │   └─ Kali Linux VM           │   │                              │
  │  AI agents (Claude, Gemini,  │   └──────────────────────────────┘
  │  Hermes) · Blender (EEVEE)   │
  └──────────────────────────────┘
```

## What is in this repo

| Path | What it is |
|---|---|
| [`docs/01-zero-trust-edge.md`](docs/01-zero-trust-edge.md) | Publishing services with Cloudflare Tunnels instead of port forwarding |
| [`docs/02-virtualization.md`](docs/02-virtualization.md) | Proxmox node and KVM/virt-manager on the workstation (Kali VM) |
| [`docs/03-ai-operations.md`](docs/03-ai-operations.md) | How AI agents build, review and deploy in this lab |
| [`docker/n8n/`](docker/n8n) | n8n + cloudflared compose stack (secrets only in `.env`) |
| [`docker/websites/`](docker/websites) | One container per website behind an nginx reverse proxy |
| [`docs/04-attack-lab.md`](docs/04-attack-lab.md) | Attack lab: million → KERVER → SHEEP (Proxmox), Kali vs. target VMs |
| [`ROADMAP.md`](ROADMAP.md) | What I am building next, phase by phase |

## Skills practised

- **Linux administration:** Debian servers, systemd, nginx, SSH deploy keys.
- **Containers:** Docker Engine, Compose, one service per container, localhost-only binds.
- **Zero Trust networking:** Cloudflare Tunnels, DNS on Cloudflare, no inbound ports.
- **Virtualization:** Proxmox VE, KVM/QEMU with virt-manager, VT-x setup in BIOS.
- **Security:** Kali Linux lab VM, secrets kept out of Git, read-only deploy keys.
- **Automation & AI:** n8n workflows, AI coding agents, Git-based deployments.

## Roadmap

The full plan, built around my **AI Room** (4 computers working as a team of AI agents), is in **[ROADMAP.md](ROADMAP.md)**. Highlights:

- [x] Debian server with Docker and Cloudflare Tunnel
- [x] n8n self-hosted behind the tunnel
- [x] Two production websites in separate containers, deployed from GitHub
- [x] KVM on the workstation with a Kali Linux VM
- [x] Proxmox web UI behind Cloudflare Access (Zero Trust login)
- [ ] Proxmox node on a wired link (needs a switch near the modem)
- [ ] Windows 11 VM in virt-manager
- [ ] Cloudflare Access in front of n8n and every admin tool
- [ ] **AI Room:** Hermes Agent managing my 4 computers as a team of AI agents
- [ ] Automated videos with Blender driven by AI
- [ ] Multi-AI projects where Claude, Gemini, ChatGPT and Muse work together (8 ideas in the roadmap)
- [ ] Central logs and alerts (e.g. Wazuh or Grafana + Loki)
- [ ] AWS: one service on EC2 / S3 with Terraform, plus CI/CD
