# OpenClaw Agent Workspaces

This directory contains all agent workspaces for modular, portable deployment.

## Structure

```
all_workspaces/
├── .gitignore                    # Files to exclude from git
├── README.md                     # This file
├── marvin/                      # Main agent (Marvin)
├── compliance/                  # Compliance officer (Roger)
└── executive/                  # Executive assistant (Jenna)
```

---

## Quick Start

### 1. Clone Repository to New Machine

```bash
git clone https://github.com/YOUR_USERNAME/openclaw-workspaces.git ~/.openclaw/all_workspaces
```

### 2. Configure OpenClaw

Edit `~/.openclaw/openclaw.json` and add the workspace paths:

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.openclaw/all_workspaces/marvin"
    },
    "list": [
      {
        "id": "main",
        "workspace": "~/.openclaw/all_workspaces/marvin"
      },
      {
        "id": "executive_assistant",
        "workspace": "~/.openclaw/all_workspaces/executive"
      },
      {
        "id": "compliance",
        "workspace": "~/.openclaw/all_workspaces/compliance"
      }
    ]
  }
}
```

### 3. Restart Gateway

```bash
systemctl --user restart openclaw-gateway
# or
openclaw gateway restart
```

---

## OpenClaw Commands

### Agent Management

```bash
# List all agents
openclaw agents list

# Add a new agent
openclaw agents add <agent-id>

# Remove an agent
openclaw agents remove <agent-id>

# View agent details
openclaw agents info <agent-id>
```

### Gateway Management

```bash
# Check gateway status
openclaw gateway status

# Restart gateway
openclaw gateway restart

# Start gateway
openclaw gateway start

# Stop gateway
openclaw gateway stop
```

### Skill Management

```bash
# Install a skill from clawhub
clawhub install <skill-name>

# Update a skill
clawhub update <skill-name>

# List installed skills
clawhub list
```

### Configuration

```bash
# View current config
openclaw config show

# Set a config value
openclaw config set <key> <value>

# Get a config value
openclaw config get <key>
```

---

## Workspace Contents

### marvin/ (Main Agent)

**Purpose:** Primary AI agent for general tasks, planning, and coordination.

**Contains:**
- `AGENTS.md` - Workspace rules and agent protocols
- `SOUL.md` - Core personality and behavior
- `USER.md` - User preferences and context
- `COMPANY_POLICY.md` - Company policies and guidelines
- `memory/` - Daily memory logs
- `workflows/` - Task workflows

### compliance/ (Roger)

**Purpose:** Security and compliance monitoring.

**Contains:**
- `AGENTS.md` - Compliance protocols
- `SOUL.md` - Security-focused mindset
- `workflows/` - Audit and compliance workflows
- `skills/security_audit/` - Security audit skill
- `audit_logs/` - Compliance check reports

**Key Responsibilities:**
- Monitor for prompt injection attacks
- Scan for exposed secrets
- Verify policy compliance
- Report security findings

### executive/ (Jenna)

**Purpose:** Email and calendar management.

**Contains:**
- `AGENTS.md` - Email/calendar protocols
- `SOUL.md` - Professional assistant persona
- `TOOLS.md` - Gmail/Calendar command reference
- `workflows/` - Email and calendar workflows
- `USER.md` - Boss preferences

**Key Responsibilities:**
- Check emails (read-only)
- Summarize email findings
- Flag suspicious emails
- Calendar management
- Report to Roger for compliance review

---

## Information Flow

```
External World
      │
      ▼
   Jenna (filter & act)
      │
      ▼
   Roger (validate)
      │
      ▼
   Leadership (Keith)
```

---

## Security Setup

### Set Up Gmail Access (Jenna)

1. Install gog CLI:
```bash
npm install -g gog-cli
```

2. Authenticate:
```bash
gog auth credentials /path/to/client_secret.json
gog auth add your-email@gmail.com --services gmail,calendar
```

3. Set keyring password:
```bash
export GOG_KEYRING_PASSWORD="your-password"
```

### Credential Storage

Store sensitive credentials securely:
- API keys → Environment variables
- OAuth tokens → gog keyring
- Passwords → System keyring

**DO NOT commit credentials to git!**

---

## Git Workflow

### Initialize Repository (First Time)

```bash
cd ~/.openclaw/all_workspaces
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/openclaw-workspaces.git
git push -u origin main
```

### Regular Updates

```bash
cd ~/.openclaw/all_workspaces

# Check status
git status

# Add changes
git add .

# Commit
git commit -m "Update workspace"

# Push
git push
```

### Pull Updates on Another Machine

```bash
cd ~/.openclaw/all_workspaces
git pull origin main
```

---

## Troubleshooting

### Gateway Won't Start

```bash
# Check logs
tail -f /tmp/openclaw/openclaw-$(date +%Y-%m-%d).log

# Restart gateway
openclaw gateway restart
```

### Agent Not Responding

1. Check agent config in `~/.openclaw/openclaw.json`
2. Verify workspace path exists
3. Restart gateway

### Permission Issues

```bash
# Fix permissions on credentials
chmod 600 ~/.openclaw/credentials/*.json
chmod 600 ~/.openclaw/identity/*.json
chmod 600 ~/.openclaw/agents/*/agent/auth-profiles.json
```

---

## Adding New Agents

1. Create workspace folder:
```bash
mkdir -p ~/.openclaw/all_workspaces/<agent-name>
```

2. Add agent to config:
```bash
openclaw agents add <agent-id>
```

3. Update `~/.openclaw/openclaw.json` with workspace path

4. Create workspace files:
- `AGENTS.md`
- `SOUL.md`
- `USER.md`
- `IDENTITY.md`

5. Restart gateway

---

## Support

For OpenClaw documentation: https://docs.openclaw.ai

For clawhub skills: https://clawhub.com
