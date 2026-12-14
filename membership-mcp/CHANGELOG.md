# Membership MCP for Claude: changelog

## 0.4.1

* The tool reference lists MonsterInsights Pro's four report reads: ecommerce, forms, publisher and Search Console.

## 0.4.0

* The skill now carries a reference of every tool a Membership MCP connection can list: each tool's name, what it does, and what a call needs before anything changes. It is rebuilt from the tool lists whenever a tool is added, renamed or removed.
* The skill names Membership MCP's own tools (saved skills, the site's memory, feedback, the allowance reset and its reports), what to do when the site can't be reached, and the four access levels as WordPress shows them.
* The README says what Claude can do on your site, and which changes wait for you.
* **Content flywheel** no longer needs a tool a site connection never lists, so it runs instead of saying it isn't available.

## 0.3.0

* The plugin's files hold no commands, file names or web addresses outside its README and changelog, which the Claude directory's check refuses. The Claude Code install guide is no longer part of the plugin; it stays at https://membershipmcp.ai/.well-known/agent-skills/membership-mcp-install-claude-code/SKILL.md.
* Two starter skills: **Build a course** turns an outline or notes into a full draft course, and **Content flywheel** drafts this week's posts from what members and visitors already show interest in. Each checks first that the connection has the tools it uses.
