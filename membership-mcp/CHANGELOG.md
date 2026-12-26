# Membership MCP for Claude: changelog

## 0.4.3

* The tool reference lists the new Paid Memberships Pro requests: assign or cancel a membership, set an expiration, refund an order, and create or update a discount code. Each waits for the site's owner to confirm in WordPress.
* The tool reference lists BuddyBoss's two forum tools: start a topic and reply to one. Each waits for the owner too.

## 0.4.2

* The tool reference lists Paid Memberships Pro's four new reads: access checks, membership stats, a single order and subscriptions.
* Creating a gift or a subscription, changing a member, changing a rule and managing a sub-account now wait for the site's owner to confirm in WordPress.
* Uploading media previews first, then makes the change on a second call.
* The tool reference lists the new BuddyBoss tools (groups, profile fields, profile types and activity posts, each waiting for the owner) and the member events read.
* When a UK site or UK members are involved, the skill points to MemberPress's docs on the UK subscription rules that apply from 1 January 2027.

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
