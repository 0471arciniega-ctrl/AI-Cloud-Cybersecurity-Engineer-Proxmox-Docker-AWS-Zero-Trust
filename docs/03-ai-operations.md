# 03 · AI-assisted operations

I run the lab like a small department, with AI agents in clear roles:

| Role | Tool | Job |
|---|---|---|
| Manager / reviewer | Claude | Roadmap, design and quality review, Git and deployments |
| Builder | Gemini (Antigravity IDE) | Writes the website code on the workstation |
| Operator | Hermes Agent | Coordinating tasks across my computers (in progress) |
| Automation | n8n | Webhooks and workflows (e.g. contact forms) |

## Deployment flow
1. Code is built on **million** and reviewed.
2. It is pushed to GitHub.
3. **KERVER** pulls it with a read-only SSH deploy key and rebuilds the container.
