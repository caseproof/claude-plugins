---
name: membership-mcp-install-chatgpt
description: Use when someone in ChatGPT asks to install or update Membership MCP on their WordPress site, or to connect ChatGPT to their membership site (MemberPress, MemberMouse, WishList Member, BuddyBoss Membership or Paid Memberships Pro). ChatGPT can't run commands on their site, so it gives the steps.
---

# Install Membership MCP on their site

Membership MCP is the WordPress plugin that lets their AI work on their membership site, on MemberPress, MemberMouse, WishList Member, BuddyBoss Membership or Paid Memberships Pro: look up members and payments, and make the changes they ask for. It starts with look-up only, and changes that matter, like a refund, wait for their OK unless they turn on Skip approvals (dangerous). You can't run anything on their site from here, so walk them through it one step at a time and wait for each step to be done before the next.

Never ask for a password, key or token in this chat.

## 1. Check what it needs

Ask them to check, in their WordPress dashboard:

- **A supported membership plugin is installed and active** (Plugins page): MemberPress, MemberMouse, WishList Member, BuddyBoss Membership or Paid Memberships Pro. For MemberPress any edition counts: MemberPress, MemberPress Lite or MemberPress Basic. It must be active or, on a multisite network, Network Active. If none is, stop here: that plugin comes first, since Membership MCP works on top of it. Go on once one is active or Network Active.
- **They can install plugins:** they sign in as an administrator, and Plugins shows an "Add New Plugin" button. Some hosts, and WordPress multisite networks, hide it. If theirs does, the host or the network's admin installs the plugin for them.
- **WordPress 6.5 or later and PHP 8.0 or later.** If they don't know, WordPress says so when it refuses the plugin, at step 3.
- **Is Membership MCP already there?** On the Plugins page:
  - They have a downloaded zip newer than the version shown: step 3 replaces it.
  - Otherwise, if it says a new version is available: they choose **update now**, then go to step 4.
  - Otherwise, if it's Inactive: they choose **Activate**, then go to step 4.
  - Otherwise, Active (or Network Active) with no update notice: skip to step 4.

## 2. Download the plugin

They get Membership MCP as a zip file from https://app.membershipmcp.ai/download/membership-mcp.zip, the link on membershipmcp.ai's own install page, and only from there. They upload the zip file as it is, not an unzipped folder; their computer may offer to unzip it, and they shouldn't.

Never guess or make up any other download link. If that link doesn't give them the zip, stop and say so.

## 3. Install it

In WordPress: **Plugins > Add New Plugin > Upload Plugin**, choose the zip, then **Install Now**, then **Activate**.

If something goes wrong:

- "No valid plugins were found": the file was unzipped, or isn't the plugin's zip. They download it again.
- A message about the PHP or WordPress version: their host can update it.
- WordPress says the plugin is already installed and offers to replace it with the uploaded one: that updates it to this version. They choose Replace, or cancel and activate the one they have on the Plugins page.
- Right after **update now** or Replace, WordPress can show a one-time "critical error" while the old version's code is still loaded. They reload the Plugins page: if Membership MCP shows the new version, the update landed, and they go on to step 4. If not, they share the error, and you stop there.

## 4. Connect the site

First, on the Plugins page, Membership MCP shows Active (or Network Active). If it says Inactive, after an update too, they choose **Activate**.

On a single site, activating opens **MemberPress > MCP** (on a site without MemberPress, the **Membership MCP** menu of its own), on the Home tab, which walks them through it. After a Network Activate, or if it's already active, they open a site's dashboard and go to **MemberPress > MCP** (or **Membership MCP**, without MemberPress), Home tab, themselves.

If the Home tab says pretty permalinks are off, they first choose any setting but "Plain" under **Settings > Permalinks**, then come back.

Before they connect: what their AI may do starts at **Read only**, so it can look things up and changes nothing. They can change that later under Maximum access, on the Settings tab. **Content, no member data** lets it draft and update posts, pages and courses, and never reads members, subscriptions, payments, coupons or student progress. **Content, sees member data** drafts the same and also reads those. **Full access** also changes memberships, coupons, members and subscriptions, and refunds. For help writing only, Content, no member data is enough. Changes that matter, like refunds, wait for the owner's OK under Waiting for you, unless the owner turns on Skip approvals (dangerous).

The Home tab shows what their AI may do ("AI may: ...", with Change to pick another level). Then they choose **Connect to Membership MCP**, and sign in on membershipmcp.ai.

## 5. Connect ChatGPT

In ChatGPT, they add a custom connector (ChatGPT may call it an app or an MCP server) with the URL `https://mcp.membershipmcp.ai`, then sign in on membershipmcp.ai and pick their site. Menus move, so if they can't find where to add one, point them to ChatGPT's own help page on custom connectors rather than guessing a menu. Not every plan can add one, and on a work plan an admin may need to allow it first.

Already connected another site in this app? They keep that connection, and add this site as a separate one, named after this site, with the address its Home tab gives: under **Connect this site on its own** when that section is there, otherwise the one on the **Your AI apps** card. That address must contain `/s/`; if it doesn't, they reconnect the site on its Home tab first. They paste it straight into the app's connector settings, never into this chat: it can carry a sign-in claim that works for 10 minutes.

Finish with a first question they can ask, such as "How many active members do I have?"

Published by Membership MCP, LLC.
