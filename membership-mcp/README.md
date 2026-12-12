# Membership MCP for Claude

Run your MemberPress membership site from Claude. Ask about members, memberships, subscriptions, transactions, coupons and access rules, or ask Claude to make a change, and it works on your site through Membership MCP.

## Before you start

- Your WordPress site runs MemberPress and the Membership MCP plugin, connected to your membershipmcp.ai account (see https://membershipmcp.ai/docs/connect-your-site/).
- On a Claude Team or Enterprise plan, an Owner adds the Membership MCP connector for your organization first. Members then connect with their own membershipmcp.ai sign-in. If "Add custom connector" is greyed out with "Ask an organization owner", that is this step.
- Claude can change things on your site only as far as the site allows. In WordPress, under **MemberPress > MCP**, on the **Settings** tab, **Maximum access** starts at **Read only** (look things up only). **Content, no member data** lets it draft posts, pages and courses, and never reads members, subscriptions, payments, coupons or student progress. **Content, sees member data** drafts the same and also reads those. **Full access** allows every change the tools support. Changes that matter, like refunds and cancellations, still wait for you under **Waiting for you** before anything happens.

## Install in claude.ai or the Claude desktop app

1. Open **Customize > Plugins** (https://claude.ai/customize/plugins), choose **Add**, then add from GitHub: `caseproof/claude-plugins`. Install **Membership MCP**.
2. Open the plugin's **Connectors** tab and connect **membership-mcp**.
3. Sign in on membershipmcp.ai when it asks, and choose the site Claude may use. Each connection works on one site; to add another site, connect again and pick it.

The plugin brings the connector, a skill that teaches Claude how to work on a membership site safely, and two starter skills: **Build a course** (an outline or notes to a full draft course) and **Content flywheel** (this week's posts, drafted from what your members and visitors already show interest in). A starter skill only runs when your connection has the tools it uses; if one is missing, Claude says so instead of working around it. To add just the connector instead: **Customize > Connectors > Add custom connector**, with the URL `https://mcp.membershipmcp.ai/`.

Then ask, for example: "How many active members do I have?" or "Which members' payments failed this week?"

## Install in Claude Code

In Claude Code, add the Caseproof plugin marketplace (caseproof/claude-plugins on GitHub) and install **Membership MCP** from it. Then sign in on membershipmcp.ai when Claude Code asks, and choose your site.

## Other AI apps

This plugin is for Claude. For ChatGPT and other AI apps, see https://membershipmcp.ai/docs/connect-your-site/.

## Data

The plugin itself stores nothing. Claude sends your requests, and the site details they need, to https://mcp.membershipmcp.ai/, which reads from and writes to the site you connected, under your membershipmcp.ai sign-in. Privacy: https://membershipmcp.ai/privacy/. Terms: https://membershipmcp.ai/terms/. Help: https://membershipmcp.ai/support/.
