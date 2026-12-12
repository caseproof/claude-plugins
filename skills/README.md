# Install Membership MCP by asking your AI

One skill per AI tool. Each one walks a person through installing the Membership MCP plugin on their WordPress site, then hands off to the plugin's own connect step and to connecting their AI.

| Folder | Skill | What it does |
|---|---|---|
| `claude-code/` | `membership-mcp-install-claude-code` | Installs the plugin with WP-CLI, here or over SSH, after checking MemberPress is active |
| `codex/` | `membership-mcp-install-codex` | The same, from Codex |
| `claude-ai/` | `membership-mcp-install-claude-ai` | Gives the steps in Claude (claude.ai and the desktop app) |
| `chatgpt/` | `membership-mcp-install-chatgpt` | Gives the steps in ChatGPT |
| `other-chat/` | `membership-mcp-install-other-chat` | Gives the steps in any other AI chat app |

Each folder holds a `SKILL.md` with a `name` and a `description`, the format AI With Me's skills use too.

- **Claude Code:** the Membership MCP plugin for Claude includes this skill (`/plugin marketplace add caseproof/claude-plugins`, then `/plugin install membership-mcp@caseproof`). Or copy `claude-code/` to `~/.claude/skills/membership-mcp-install-claude-code/`.
- **Codex:** copy `codex/` to `~/.codex/skills/membership-mcp-install-codex/`.
- **Claude.ai:** zip the `claude-ai/` folder and upload it as a skill.
- **ChatGPT and others:** paste the `SKILL.md` into the chat, or into the app's custom instructions.

They are also listed at https://membershipmcp.ai/.well-known/agent-skills/index.json.

This folder is the one source; `bin/sync-claude-plugin.sh` copies it to caseproof/claude-plugins. Published by Membership MCP, LLC.
