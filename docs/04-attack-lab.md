# 04 · Attack lab — million → KERVER → SHEEP

A safe place to practise offensive and defensive security on machines I own.

## Command flow

```
  ┌──────────────────────┐   orders    ┌───────────────────────────┐   controls   ┌──────────────────────────────┐
  │ million              │ ──────────► │ KERVER                    │ ───────────► │ SHEEP — Proxmox VE server    │
  │ command station      │  (SSH /     │ Debian · Docker ·         │  (Proxmox    │  vmbr0  management only      │
  │ VS Code, AI agents,  │   Hermes)   │ cloudflared · n8n         │   API / UI)  │  vmbr1  ISOLATED attack net  │
  │ Hermes manager       │             │ lab logs + monitoring     │              │   ├─ Kali Linux (attacker)   │
  └──────────────────────┘             └─────────────┬─────────────┘              │   ├─ Linux target            │
                                                     │                            │   ├─ Web target (DVWA, Juice │
                              Cloudflare Zero Trust  │                            │   │   Shop)                  │
                              (Access login, no open │                            │   ├─ Windows target          │
                              ports) for remote use  ▼                            │   └─ Blue-team VM (Wazuh)    │
                                                  Internet                        └──────────────────────────────┘
```

1. **million** decides: I (and the AI agents) plan the exercise and send the order.
2. **KERVER** executes: it talks to SHEEP's Proxmox API to start, snapshot or roll back VMs,
   and collects the lab's logs.
3. **SHEEP** runs the lab: Kali attacks the target VMs on an isolated network.
4. Remote access to the Proxmox UI goes only through the KERVER tunnel with Cloudflare Access.

## Rules of engagement
- Only attack VMs I created, only on the isolated bridge `vmbr1`.
- `vmbr1` has no gateway: targets cannot reach the internet or my home network.
- Snapshot every target before an exercise; roll back after.
- KERVER uses a Proxmox API token limited to the lab VMs, never the root password.
- No real hostnames, IPs or passwords are written in this repository.

## Build steps
1. Wire SHEEP to a switch near the modem (fixes the `NO-CARRIER` link).
2. Create `vmbr1` on SHEEP with no physical port and no gateway.
3. Upload ISOs (Kali, targets), create the VMs, attach their NICs to `vmbr1`.
4. Create a limited Proxmox API token for KERVER; test start/stop/snapshot from KERVER.
5. Take a clean snapshot of each target.
6. Ship Proxmox and VM logs to KERVER / the blue-team VM.

## Exercises (red → blue)
| # | Attack from Kali | Detect it on the blue side |
|---|---|---|
| 1 | `nmap` scan of the lab subnet | Port-scan alert in the IDS |
| 2 | Exploit a vulnerable service on the Linux target | Process / network alert, attack timeline |
| 3 | SQL injection on DVWA | Web server logs show the payloads |
| 4 | Password spraying against the Windows target | Windows event 4625 bursts |
| 5 | Privilege escalation on the Linux target | Audit log of the new root shell |

Each exercise ends with a short write-up: what worked, how it was detected, how to fix it.
