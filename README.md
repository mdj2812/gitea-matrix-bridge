# Gitea → Matrix Bridge (n8n Workflow)

A self-hosted n8n workflow that bridges Gitea repository events to Matrix rooms in real time.

## Features

- 🏗️ **Auto-create rooms** — every new repo gets its own Matrix room
- 👥 **Auto-invite** — repo creator + admin are invited automatically
- 🔐 **Admin promotion** — admin gets power level 100 in each room
- 📢 **Real-time forwarding** — issues, PRs, reviews, comments, CI failures
- 🗑️ **Cleanup** — room gets deletion notice when repo is removed
- 📦 **Space integration** — rooms auto-added to a Matrix Space
- 💾 **Persistent mapping** — repo→room mapping survives workflow restarts (Data Tables)

## Prerequisites

- **n8n** (self-hosted, with Data Tables feature)
- **Gitea** (with system-level webhook configured)
- **Matrix server** (Synapse or compatible)
- A dedicated Matrix bot account for room management

## Setup

### 1. Create n8n Data Table

Create a Data Table called `gitea_rooms` with two columns:
- `repo_full_name` (string)
- `room_id` (string)

### 2. Configure Matrix Bot

Create a Matrix bot account and get its access token (`mct_...` for Synapse).

### 3. Import Workflow

Import `workflow.json` into n8n, then configure these nodes:

| Node | What to change |
|------|---------------|
| **Matrix nodes** | Set the credential to your bot account |
| **Store & Map Users** | Replace `YOUR_GITEA_USERNAME` and `@YOUR_MATRIX_ID` mappings |
| **Is Author Admin?** | Replace `YOUR_GITEA_USERNAME` with your Gitea username |
| **Invite Admin** | Replace `@YOUR_MATRIX_ID:matrix.example.com` with your Matrix ID |
| **Build Admin Payload** | Replace the Matrix ID and homeserver URL |
| **Set Admin** | Replace `YOUR_BOT_MATRIX_TOKEN` with your bot's token |
| **Add to Space** | Replace Space room ID, homeserver URL, and admin token |
| **Data Table nodes** | Select the `gitea_rooms` Data Table you created |

### 4. Configure Gitea Webhook

In Gitea Admin (`/-/admin/hooks`), create a system-level webhook:

- **Type:** Gitea
- **URL:** `http://your-n8n:5678/webhook/gitea-events`
- **HTTP Method:** POST
- **Content Type:** JSON
- **Events:** All (repository, issues, pull_request, pull_request_review, issue_comment, pull_request_comment, workflow_job, etc.)

### 5. Activate

Activate the workflow in n8n. Done!

## How It Works

```
Gitea webhook → n8n → Matrix room
                      ├─ repository.created  → Create room + invite + welcome
                      ├─ repository.deleted  → Notify + cleanup
                      ├─ issues / PRs        → Formatted message to room
                      ├─ comments / reviews  → Formatted message to room
                      └─ workflow_job        → CI failure alert to room
```

## Limitations

- **Transfer events**: Gitea 1.26.1 does not fire webhook events for repository transfers (even at system level). Transferred repos need manual room creation.
- **PR reviews**: Gitea 1.26.1 may not fire `pull_request_review` webhook events reliably.

## License

MIT
