# MCP-Blocal: Multi-Service MCP Integration

A pre-configured Claude Code project with Model Context Protocol (MCP) servers for GitHub, Gmail, Slack, and Ollama.

## 🚀 Quick Start

This project comes pre-configured with 4 MCP servers. To use them:

1. **Clone this repository**
2. **Configure your credentials** (see Installation section)
3. **Open in Claude Code**: `cd mcp-blocal && claude`

## 📦 Configured MCP Servers

| Service | Package | Capabilities |
|---------|---------|-------------|
| **GitHub** | `@modelcontextprotocol/server-github` | Repo management, code search, issues, PRs |
| **Gmail** | `@gongrzhe/server-gmail-autoauth-mcp` | Email operations, search, drafts, labels |
| **Slack** | `@modelcontextprotocol/server-slack` | Messaging, channels, reactions |
| **Ollama** | `ollama-mcp` | Local AI models, completions, embeddings |

## 🛠️ Installation

### Prerequisites

- Node.js 18+ installed
- Claude Code CLI installed ([install guide](https://code.anthropic.com/))
- Git configured with GitHub authentication

### Step 1: Clone and Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd mcp-blocal

# Copy the example environment file
cp .env.example .env
```

### Step 2: Configure Credentials

Edit `.env` with your actual credentials:

```bash
# Open in your editor
nano .env
# or
code .env
```

**Required credentials:**

#### GitHub
- Create a Personal Access Token: [GitHub Settings → Developer Settings → Personal Access Tokens](https://github.com/settings/tokens)
- Scopes needed: `repo`, `read:user`, `read:org`

#### Gmail
- Set up Google Cloud OAuth credentials: [Google Cloud Console](https://console.cloud.google.com/)
- Create OAuth 2.0 Client ID (Desktop application)
- Download credentials and extract client_id, client_secret

#### Slack
- Create a Slack App: [Slack API Dashboard](https://api.slack.com/apps)
- Install app to workspace
- Copy Bot Token (xoxb-...) and App Token (xapp-...)

#### Ollama (Optional)
- Install Ollama: [ollama.com](https://ollama.com/)
- Run: `ollama serve` to start the service
- Pull a model: `ollama pull llama2`

### Step 3: Configure Claude Code

The MCP servers are configured in `~/.claude.json`. Run this command to add them:

```bash
# This updates your Claude configuration
jq '.projects["/path/to/mcp-blocal"].mcpServers = {
  "github": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"],
    "env": {
      "GITHUB_PERSONAL_ACCESS_TOKEN": "'$GITHUB_PERSONAL_ACCESS_TOKEN'"
    }
  },
  "gmail": {
    "command": "npx",
    "args": ["-y", "@gongrzhe/server-gmail-autoauth-mcp"]
  },
  "slack": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-slack"],
    "env": {
      "SLACK_BOT_TOKEN": "'$SLACK_BOT_TOKEN'",
      "SLACK_APP_TOKEN": "'$SLACK_APP_TOKEN'"
    }
  },
  "ollama": {
    "command": "npx",
    "args": ["-y", "ollama-mcp"],
    "env": {
      "OLLAMA_HOST": "'$OLLAMA_HOST'"
    }
  }
}' ~/.claude.json > ~/.claude.json.tmp && mv ~/.claude.json.tmp ~/.claude.json
```

> **Note**: Replace `/path/to/mcp-blocal` with your actual project path

### Step 4: Gmail OAuth Setup

Gmail requires a one-time OAuth setup:

```bash
# 1. Create OAuth keys directory
mkdir -p ~/.gmail-mcp

# 2. Create OAuth keys file
cat > ~/.gmail-mcp/gcp-oauth.keys.json << EOF
{
  "installed": {
    "client_id": "YOUR_GMAIL_CLIENT_ID",
    "client_secret": "YOUR_GMAIL_CLIENT_SECRET",
    "redirect_uris": ["http://localhost:3000/oauth2callback"],
    "auth_uri": "https://accounts.google.com/o/oauth2/auth",
    "token_uri": "https://oauth2.googleapis.com/token"
  }
}
EOF

# 3. Run authentication
npx @gongrzhe/server-gmail-autoauth-mcp auth
```

This opens a browser for Google sign-in and generates `~/.gmail-mcp/credentials.json`.

## 🧪 Testing

Start Claude Code in this directory:

```bash
cd mcp-blocal
claude
```

### Test Each MCP

#### GitHub
```
Prompt: "List my GitHub repositories"
Prompt: "Search GitHub for 'model context protocol'"
```

#### Gmail
```
Prompt: "Show my recent emails"
Prompt: "Search for emails about 'invoice'"
```

#### Slack
```
Prompt: "List Slack channels"
Prompt: "Post 'Hello from Claude!' to #general"
```

#### Ollama
```
Prompt: "List available Ollama models"
Prompt: "Generate text: 'Once upon a time'"
```

### Integration Test

```
Prompt: "Check my GitHub notifications, summarize recent emails, and post a status to Slack"
```

## 🔧 Troubleshooting

### Gmail MCP Not Working

**Check credentials exist:**
```bash
ls -la ~/.gmail-mcp/credentials.json
```

**Re-authenticate:**
```bash
npx @gongrzhe/server-gmail-autoauth-mcp auth
```

### GitHub MCP Not Working

**Test token validity:**
```bash
curl -H "Authorization: token $GITHUB_PERSONAL_ACCESS_TOKEN" \
  https://api.github.com/user
```

If expired, generate a new token in GitHub Settings.

### Slack MCP Not Working

**Test bot token:**
```bash
curl -X POST https://slack.com/api/auth.test \
  -H "Authorization: Bearer $SLACK_BOT_TOKEN"
```

**Common issues:**
- Bot not invited to channels (invite with `/invite @YourBot`)
- Missing bot scopes (check app settings)

### Ollama MCP Not Working

**Check if Ollama is running:**
```bash
curl http://localhost:11434/api/tags
```

**Start Ollama:**
```bash
ollama serve
```

**Install models:**
```bash
ollama pull llama2
ollama list
```

## 📂 Project Structure

```
mcp-blocal/
├── README.md                    # This file
├── .env.example                 # Example environment variables
├── .env                         # Your credentials (gitignored)
└── .gitignore                   # Git ignore patterns
```

## 🔐 Security

- **Never commit `.env`** - It contains sensitive credentials
- `.env` is in `.gitignore` by default
- MCP configurations are in `~/.claude.json` (user-specific)
- Gmail uses OAuth refresh tokens (auto-renewing)
- All tokens should be treated as passwords

## 🔄 Updating MCPs

MCP servers are fetched via `npx`, so they auto-update to the latest version when Claude Code starts. To force an update:

```bash
# Clear npx cache
npm cache clean --force

# Restart Claude Code
```

## 📚 MCP Documentation

- [Claude Code MCP Guide](https://code.anthropic.com/docs/mcp)
- [MCP Specification](https://modelcontextprotocol.io/)
- [GitHub MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/github)
- [Gmail MCP Server](https://github.com/GongRzhe/Gmail-MCP-Server)
- [Slack MCP Documentation](https://api.slack.com/automation/mcp)
- [Ollama MCP Server](https://github.com/rawveg/ollama-mcp)

## 🤝 Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Test your changes
4. Submit a pull request

## 📝 License

MIT License - See LICENSE file for details

## 🆘 Support

- **Claude Code Issues**: [GitHub Issues](https://github.com/anthropics/claude-code/issues)
- **MCP Specification**: [MCP GitHub](https://github.com/modelcontextprotocol)
- **Documentation**: Check README files in each MCP package

## ✨ Example Use Cases

### Code Review Assistant
```
"Review the open PRs in my repository, summarize the changes, and draft Slack messages to notify the team"
```

### Email Automation
```
"Find all unread emails from GitHub, summarize the notifications, and create issues for any bug reports"
```

### AI-Powered Research
```
"Use Ollama to summarize this article, then search my emails for related discussions, and post findings to Slack"
```

### Project Management
```
"Check GitHub issues labeled 'urgent', cross-reference with my email discussions, and create a priority list"
```

---

**Built with [Claude Code](https://code.anthropic.com/) and [Model Context Protocol](https://modelcontextprotocol.io/)**
