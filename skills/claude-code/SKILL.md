---
name: membership-mcp-install-claude-code
description: Use when someone asks Claude Code to install or update Membership MCP on their WordPress site, or to connect Claude to their membership site (MemberPress, MemberMouse, WishList Member, BuddyBoss Membership or Paid Memberships Pro), and the site can be reached with WP-CLI on this machine or over SSH.
---

# Install Membership MCP on their site

Membership MCP is the WordPress plugin that lets their AI work on their membership site, on MemberPress, MemberMouse, WishList Member, BuddyBoss Membership or Paid Memberships Pro: look up members and payments, and make the changes they ask for. It starts with look-up only, and changes that matter, like a refund, wait for their OK unless they turn on Skip approvals (dangerous). Here you install it from the command line, then connect their site and Claude through the plugin's own connect step.

Show each command before you run it, and ask before anything that changes the site. Never ask for, print or keep a password, key, token or sign-in code in this chat.

## 1. Find the site

Ask in plain words: "Is your site on this computer, or on a server you reach from here?" Then:

- **On this computer:** the WordPress folder. Each command below is `wp --path='<folder>' ...`.
- **On a server, over SSH:** the user, host and WordPress folder on the server. Send each command as one quoted string, so the server sees it exactly as written: `ssh '<user>@<host>' "wp --path='<folder>' ..."`. The user and host may hold only letters, digits, dots, hyphens and underscores, and neither may start with a hyphen (`ssh` and `scp` would read it as an option); if either breaks that, stop and ask them to check it. If SSH asks for a password, stop: ask them to set up key sign-in, or to run the commands themselves.

Put every value they give you (a folder, a path, a link) in single quotes, as one argument. If a value contains a single or double quote, a backtick, a `$`, a `!`, a backslash or a line break, stop and ask them to check it: inside the SSH command's double quotes, those would be read by their own computer's shell before the server sees them.

Then read the site: `wp option get siteurl` and `wp core version`. Say which site you found and ask them to confirm it's the right one.

## 2. Check what it needs

- **A supported membership plugin must be active first:** MemberPress, MemberMouse, WishList Member, BuddyBoss Membership or Paid Memberships Pro. Ask WordPress which ones are loaded, with the same checks the plugin itself makes: `wp eval 'echo (int) (class_exists(MeprUtils::class) && class_exists(MeprProduct::class)), (int) class_exists(MM_User::class), (int) class_exists(WishListMember::class), (int) (class_exists(BbmsUser::class) && class_exists(BbmsProduct::class)), (int) defined(PMPRO_VERSION::class), PHP_EOL;'`. It prints five digits, one each for MemberPress, MemberMouse, WishList Member, BuddyBoss Membership and Paid Memberships Pro, in that order: `1` means active. If the last line it prints isn't five digits with at least one `1`, stop and say Membership MCP needs one of those five active. Don't install or activate any of them unless they ask you to.
- **WordPress 6.5 or later and PHP 8.0 or later:** `wp core version` and `wp eval 'echo PHP_VERSION;'`. If WordPress is below 6.5 or PHP below 8.0, stop and say so: the plugin won't activate, and their host can update them.
- **Pretty permalinks:** `wp option get permalink_structure` must not be empty. If it is, they choose any setting but "Plain" under Settings > Permalinks.

## 3. Install or update the plugin

First see whether it's already there: `wp plugin list --name=membership-mcp --fields=name,status,version,update_version`.

They get the plugin as a zip from https://app.membershipmcp.ai/download/membership-mcp.zip, the link on membershipmcp.ai's own install page, which works for every supported plugin. Only ask for it when you need it below: ask for the path to the zip they downloaded, or use that link. Use no other link. Never guess or build a download link.

- **Not installed:** ask for the zip, then `wp plugin install '<path or link>' --activate`.
- **Installed:** tell them the version it shows. If it's `inactive`, ask, then `wp plugin activate membership-mcp`. `active-network`, on a multisite network, is fine as it is. Then:
  - If they have a zip newer than both the installed version and any `update_version`, tell them the versions, ask, then `wp plugin install '<path or link>' --force`. This replaces the files and keeps their settings and connection, but doesn't activate the plugin: if it then shows `inactive`, `wp plugin activate membership-mcp` (`active-network` stays as it is).
  - Otherwise, if `update_version` shows a newer version, tell them both versions, ask, then `wp plugin update membership-mcp`.
  - Otherwise, it's already the newest: say so and go on.

  Do only one of these. Right before a `--force` replacement, read the installed version again, and never replace it with an older zip.
- **A zip on their computer, site over SSH:** SSH is only how the zip reaches the server, for the branch already chosen above: a new install, or a zip newer than both the installed version and any `update_version`. When `update_version` is newer than their zip, take the update above instead, and copy nothing. Make a private folder for it on the server, copy it there, install it from there, then remove the folder:
  1. `ssh '<user>@<host>' 'mktemp -d /tmp/membership-mcp.XXXXXXXXXX'` makes a new private folder and prints it. Use what it prints as `<that folder>` only if it's exactly one line: `/tmp/membership-mcp.` followed by ten letters or digits, and nothing else. Otherwise stop, and install and remove nothing.
  2. `scp '<zip>' '<user>@<host>:<that folder>/membership-mcp.zip'`
  3. For a new install: `ssh '<user>@<host>' "wp --path='<folder>' plugin install '<that folder>/membership-mcp.zip' --activate"`. For the newer-zip branch, first read the installed version again over SSH, and only if the zip is still newer than it and any `update_version`, the same with `--force` instead of `--activate`. Never `--force` for any other reason.
  4. After a `--force` replacement: `ssh '<user>@<host>' "wp --path='<folder>' plugin list --name=membership-mcp --fields=name,status"`. If it shows `inactive`, `ssh '<user>@<host>' "wp --path='<folder>' plugin activate membership-mcp"`. `active-network` stays as it is.
  5. Whether steps 2 to 4 worked or not, remove exactly that folder, the one step 1 made: `ssh '<user>@<host>' "rm -r '<that folder>'"`
- **After an update:** WordPress can print a one-time "critical error" while the old version's code is still loaded. Check `wp plugin list --name=membership-mcp --fields=name,status,version`: if it shows the new version `active` (or `active-network`), the update landed. If not, show them the error and stop.

Check it: `wp plugin get membership-mcp --field=status` says `active` (or `active-network`), and tell them the version with `wp plugin get membership-mcp --field=version`.

## 4. Connect the site

Before they connect: what their AI may do is set in WordPress under MemberPress > MCP (on a site without MemberPress, the Membership MCP menu of its own), on the Settings tab, as Maximum access. It starts at **Read only**, so their AI can look things up and changes nothing. **Content, no member data** lets it draft and update posts, pages and courses, and never reads members, subscriptions, payments, coupons or student progress. **Content, sees member data** drafts the same and also reads those. **Full access** also changes memberships, coupons, members and subscriptions, and refunds. For help writing only, Content, no member data is enough. Changes that matter, like refunds, wait for the owner's OK under Waiting for you, unless the owner turns on Skip approvals (dangerous).

`wp membership-mcp status` says whether the site is connected. "Status: Not connected", with exit code 1, is the expected answer before the first connect: go on to connect it. Any other failure, show them the output and stop.

They connect it in one of two ways:

- **In WordPress (easiest):** MemberPress > MCP (or the Membership MCP menu, without MemberPress), Home tab. It shows what their AI may do ("AI may: ...", with Change to pick another level). They choose **Connect to Membership MCP**, and sign in on membershipmcp.ai.
- **With a key, from the command line:** on that Home tab they open "Have a key? Paste it instead" and choose **Get a key**. Then they run the connect command themselves, in their own terminal and not in this chat, so the key never passes through here:
  - On this computer: `MMCP_CONNECT_KEY='<key>' wp --path='<folder>' membership-mcp connect --user='<admin login>'`
  - Over SSH: they sign in to the server first with `ssh '<user>@<host>'`, then run the same line there. SSH doesn't pass the key along from their own computer.

  The key works once, for 15 minutes.

Run `wp membership-mcp status` again: it should show the site connected.

## 5. Connect Claude Code

First check `claude mcp list`. Any connector there whose address starts with `https://mcp.membershipmcp.ai`, whatever its name, is a Membership MCP connection. If there is one, ask them which site it's for: after an update or a reconnect it may be this one. If it's this site, keep it, and sign in again only if it asks. If it's another site, leave it as it is and add this site separately, with its own address: `<MCP URL>` is only the URL after `MCP URL: ` in what `wp membership-mcp status` prints once the site is connected. It must be one `https://` address made only of letters, digits, dots, slashes, colons, underscores and hyphens, with `/s/` in it. If it has no `/s/`, stop, and ask them to reconnect the site on its Home tab in WordPress first; if it holds anything else, stop and show them the line. Run `claude mcp add --transport http 'membership-mcp-<site>' '<MCP URL>'`, then `claude mcp login 'membership-mcp-<site>'`, where `<site>` is a short name for this site in letters, digits and hyphens that no connector in the list uses yet.

Otherwise:

The simplest way is the Membership MCP plugin for Claude Code (an add-on for Claude Code, separate from the WordPress plugin). It brings the connector and a skill for working on membership sites:

```
/plugin marketplace add caseproof/claude-plugins
/plugin install membership-mcp@caseproof
```

Or add just the connector:

```
claude mcp add --transport http membership-mcp https://mcp.membershipmcp.ai
```

Then `/mcp` (or `claude mcp login` with the connector's name) to sign in on membershipmcp.ai and pick this site. With no browser here, it prints a link: they open it, sign in, and paste the address they land on into the sign-in prompt in their terminal, not into this chat. That address carries a one-time sign-in code.

Finish with a first question they can ask, such as "How many active members do I have?"

Published by Membership MCP, LLC.
