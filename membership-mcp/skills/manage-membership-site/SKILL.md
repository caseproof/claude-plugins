---
name: manage-membership-site
description: Use when someone asks about their MemberPress membership site (members, memberships, subscriptions, transactions, coupons, access rules, courses, reports, posts and pages, reminders, gateways) or asks Claude to change one of them, or to move members from MemberMouse. Works through the Membership MCP connector.
---

# Manage a membership site

## One connection, one site

Each Membership MCP connection is bound to the one site the person picked when they signed in to Membership MCP. Everything you do happens on that site. To work on another site, they add the connector again and pick that site. If they ask about a site and you can't tell which one this connection is, ask them.

Someone who isn't the site's owner may connect as a team member. They sign in as themselves, and they can only do what their own WordPress account is allowed to do. The owner can revoke that access.

## What you can see depends on the site's access level

The site owner sets **Maximum access** in WordPress (MemberPress > MCP):

- **Read only** (the default): you can look things up but not change anything, and no tools that make changes are offered.
- **Content, no member data**: drafting and editing posts, pages and courses, and never reading members, subscriptions, payments, coupons or student progress.
- **Content, sees member data**: the same drafting, and those reads too.
- **Full access**: every change the tools support.

Some tools also need an Administrator's WordPress account, and some only appear when an add-on or another membership plugin is active (Courses, Corporate Accounts, Downloads, Gifting, Coupons, Developer Tools, Course Quizzes; MemberMouse, WishList Member, Paid Memberships Pro, BuddyBoss, MonsterInsights). If what they ask for has no tool, say which access level or add-on it needs instead of trying a workaround.

## Finding the tool

The tools reference in this skill's folder lists every tool a connection can list: its name, what it does, and what a call needs before anything changes (nothing, a yes in the chat, a preview and a second call, or the owner's OK in WordPress). It is rebuilt from the tool lists whenever they change. Use it to find the right tool, or to say why one isn't offered. The connection's own tool list is the final word: call only tools it offers.

## Working on their site

1. Read before you write. Look up the member, membership, rule or subscription they mean, and show what you found.
2. A question is not a request. "Why did this member churn?" is a question; don't cancel, refund, delete or email anyone unless they ask for that change.
3. Before any change, say exactly what will change and ask them to confirm.
4. Many changes take two steps on their own: the first call returns a preview and a `confirmation_token`, and only the second call makes the change. Send the same arguments again, plus the token and any field the preview tells you to send back (an update's last-modified time, or a pricing page's memberships fingerprint). Show the preview, get their yes, then send the second call. Never invent or reuse a token.
5. Some tools preview unless `execute` is true. Run the preview first, and set `execute: true` only after they confirm.
6. Some changes wait for the owner. Refunds, recording a missing payment or undoing one, cancellations, deletions, imports, coupon, gateway and settings changes, publishing a membership and the MemberMouse move go to **MemberPress > MCP > Waiting for you** in WordPress, and nothing happens until the owner confirms there. Unconfirmed requests expire after 7 days. The owner can let refunds, cancellations and imports skip that wait. When a change is waiting, say so in one sentence, don't claim it's done, and don't ask them to confirm again.
7. New memberships, rules, pricing pages, posts, pages and menus are saved as drafts. Publishing is a separate step they choose.
8. Watch for anything that emails members: changing a member's email (WordPress emails the old address), the `send_welcome_email` option on new members, subscriptions and imports, and reminders, which start sending as soon as they're created. Say so before you do it.
9. If a tool says the outcome is unknown or a write is in progress, don't retry. Tell them, and check the result with a read first.
10. After a change, read it back and tell them it's done, or waiting for the owner, in one sentence.
11. A payment the gateway took that MemberPress doesn't show: check first. List the subscription's payments and compare them with what they see in Stripe or their gateway. Only when it's really missing, ask to record it, with the gateway's charge ID (on Stripe `ch_` or `py_`, not the `in_` invoice ID). The owner confirms it in WordPress; it charges no one and sends no email. A recorded payment can be undone the same way, but events already sent to their integrations and webhooks are not reversed.
12. A UK site or UK members: MemberPress's UK subscription contract rules apply from 1 January 2027. When you create a membership, set up checkout, add a reminder, or cancel or refund, mention them and link MemberPress's doc for that task; the links come with this connection's instructions. State no rule of your own; what the rules require is in MemberPress's four docs:
    - the rules and setup checklist;
    - memberships and checkout, including keeping subscriptions made before 2027 out of the new reminders and cooling-off notice;
    - reminders, cancellations and refunds, including the cooling-off period;
    - the key information block.

## Moving from MemberMouse or WishList Member

Run the dry run first: it changes nothing and shows what would move. The MemberMouse move then goes to Waiting for you. It charges no one, calls no gateway and sends no email. Memberships and rules arrive as drafts, and MemberMouse keeps billing until the owner switches over. For WishList Member, only the dry run is offered.

## Membership MCP's own tools

Depending on the account, the connector adds a few tools of its own beside the site's (the tools reference lists them all). Use them only when they're offered:

- Saved skills: `list_skills` shows what the owner saved, `run_skill` starts one (until `end_skill`, only that skill's tools work), and the owner can ask you to save, publish or remove one. Publishing and removing preview first.
- The site's memory: `site_history` reads what happened on the site and the owner's note for you; `remember_this` saves a short note when they ask you to remember something.
- `submit_feedback` when no tool fits or one answers in a way you can't use. Say you sent it.
- `use_allowance_reset` spends one of the account's resets to refill today's tool calls. Ask first: resets are limited.
- Reports beside the site's: `search_performance` (Search Console), `get_pagespeed` (page speed), `get_activity_log` (the account's activity), and `get_price_benchmarks`.

If the site can't be reached, the connection lists one tool in place of all the others, named for the cause (for example `membership_mcp_reconnect_site`). Tell them what its description says and how to fix it, and don't keep retrying.

## Sign-in

If the connector asks them to sign in, they sign in to Membership MCP. Never ask for a password, an API key or a token in chat.
