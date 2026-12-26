# Every tool a connection can list

Built from the tool lists the connection serves, so it changes when they do. Read it to find the tool for
a request, or to tell someone which access level or add-on a missing tool needs.

A connection lists only some of these: the ones its site's access level allows (Read only lists the
reading tools alone), the ones the person's WordPress account may use, and the ones whose plugin or add-on
is active (Courses, Corporate Accounts, Downloads, Gifting, Coupons, Developer Tools, Course Quizzes).
Other plugins on the site can add tools of their own beside these, under their own names. If a tool here
isn't offered, never work around it: say what it needs.

What each column means:

- **Reads**: looks things up and changes nothing.
- **Saves in one call: ask first**: there is no preview step, so say what will change and get a yes
  before the call.
- **Previews, then changes on a second call**: the first call returns a preview and a confirmation token,
  and only a second call with the same arguments and that token makes the change. Show the preview and get
  a yes in between.
- **Waits for the owner in WordPress**: files a request under MemberPress > MCP > Waiting for you, and
  nothing happens until the owner confirms it there.
- **Saves in the Membership MCP account, not on the site**: Membership MCP's own tools only, at once.
- **Changes only this chat**: starts or ends a saved skill for this conversation.

"Also" names what some calls of a tool take instead, for example an argument that adds the preview step,
or an access level below Full that sends the change to the owner.

## The site's tools

| Tool | What it does | What it needs |
| --- | --- | --- |
| `core_get_site_info` | Get site information | Reads |
| `memberpress_activate_plugin` | Activate plugin | Waits for the owner in WordPress |
| `memberpress_audit_rules` | Audit access rules | Reads |
| `memberpress_change_user_role` | Change user role | Waits for the owner in WordPress |
| `memberpress_check_access` | Check member access | Reads |
| `memberpress_churn_analysis` | Analyze churn | Reads |
| `memberpress_cohort_analysis` | Analyze cohorts | Reads |
| `memberpress_complete_lesson` | Mark lesson complete | Saves in one call: ask first |
| `memberpress_content_performance` | Analyze content performance | Reads |
| `memberpress_create_coupon` | Create coupon | Waits for the owner in WordPress |
| `memberpress_create_course` | Create course | Saves in one call: ask first |
| `memberpress_create_gift` | Create gift | Waits for the owner in WordPress |
| `memberpress_create_group` | Create group | Saves in one call: ask first; also: previews, then changes on a second call |
| `memberpress_create_lesson` | Create course lesson | Saves in one call: ask first |
| `memberpress_create_member` | Create member | Saves in one call: ask first |
| `memberpress_create_membership` | Create membership | Saves in one call: ask first |
| `memberpress_create_menu` | Create menu | Saves in one call: ask first |
| `memberpress_create_page` | Create page | Saves in one call: ask first |
| `memberpress_create_post` | Create post | Saves in one call: ask first |
| `memberpress_create_quiz` | Create course quiz | Saves in one call: ask first |
| `memberpress_create_reminder` | Create email reminder | Waits for the owner in WordPress |
| `memberpress_create_rule` | Create access rule | Saves in one call: ask first |
| `memberpress_create_section` | Create course section | Saves in one call: ask first |
| `memberpress_create_subscription` | Create subscription | Waits for the owner in WordPress |
| `memberpress_create_webhook` | Create webhook | Waits for the owner in WordPress |
| `memberpress_deactivate_plugin` | Turn off plugin | Waits for the owner in WordPress |
| `memberpress_delete_member` | Delete member | Waits for the owner in WordPress |
| `memberpress_delete_webhook` | Delete webhook | Waits for the owner in WordPress |
| `memberpress_describe_metric` | Describe a metric | Reads |
| `memberpress_enroll_in_course` | Enroll in course | Waits for the owner in WordPress |
| `memberpress_export_members` | Export members | Reads |
| `memberpress_failed_payment_analysis` | Analyze failed payments | Reads |
| `memberpress_find_content` | Find content | Reads |
| `memberpress_get_checkout_link` | Get checkout link | Reads |
| `memberpress_get_churn_report` | Get churn report | Reads |
| `memberpress_get_classroom_style` | Get classroom style | Reads |
| `memberpress_get_corporate_account` | Get corporate account | Reads |
| `memberpress_get_course` | Get course | Reads |
| `memberpress_get_download_stats` | Get download stats | Reads |
| `memberpress_get_failed_payment_email` | Get failed-payment email | Reads |
| `memberpress_get_group` | Get group | Reads |
| `memberpress_get_lesson` | Get lesson | Reads |
| `memberpress_get_media` | Get media | Reads |
| `memberpress_get_member` | Get member | Reads |
| `memberpress_get_membership` | Get membership | Reads |
| `memberpress_get_membership_stats` | Get membership stats | Reads |
| `memberpress_get_menu` | Get menu | Reads |
| `memberpress_get_page_seo` | Get page SEO | Reads |
| `memberpress_get_post` | Get post | Reads |
| `memberpress_get_protected_content` | Member access to protected content | Reads |
| `memberpress_get_quiz_attempts` | Get quiz attempts | Reads |
| `memberpress_get_request_status` | Get the status of a request | Reads |
| `memberpress_get_revenue_report` | Get revenue report | Reads |
| `memberpress_get_seo_overview` | Get SEO overview | Reads |
| `memberpress_get_site_settings` | Get site settings | Reads |
| `memberpress_get_student_progress` | Get student progress | Reads |
| `memberpress_get_subscription` | Get subscription | Reads |
| `memberpress_get_system_info` | Get system info | Reads |
| `memberpress_get_transaction` | Get transaction | Reads |
| `memberpress_get_user` | Get user | Reads |
| `memberpress_install_plugin` | Install plugin | Waits for the owner in WordPress |
| `memberpress_list_coupons` | List coupons | Reads |
| `memberpress_list_course_milestones` | List course milestones | Reads |
| `memberpress_list_course_students` | List course students | Reads |
| `memberpress_list_courses` | List courses | Reads |
| `memberpress_list_downloads` | List downloads | Reads |
| `memberpress_list_findings` | List membership check findings | Reads |
| `memberpress_list_gifts` | List gifts | Reads |
| `memberpress_list_groups` | List groups | Reads |
| `memberpress_list_lessons` | List lessons | Reads |
| `memberpress_list_media` | List media | Reads |
| `memberpress_list_member_events` | List member events | Reads |
| `memberpress_list_members` | List members | Reads |
| `memberpress_list_memberships` | List memberships | Reads |
| `memberpress_list_menus` | List menus | Reads |
| `memberpress_list_plugins` | List plugins | Reads |
| `memberpress_list_posts` | List posts | Reads |
| `memberpress_list_protected_urls` | List protected URLs | Reads |
| `memberpress_list_reminders` | List email reminders | Reads |
| `memberpress_list_rules` | List access rules | Reads |
| `memberpress_list_sub_accounts` | List sub-accounts | Reads |
| `memberpress_list_subscriptions` | List subscriptions | Reads |
| `memberpress_list_terms` | List categories and tags | Reads |
| `memberpress_list_transactions` | List transactions | Reads |
| `memberpress_list_users` | List users | Reads |
| `memberpress_list_webhooks` | List webhooks | Reads |
| `memberpress_ltv_analysis` | Analyze lifetime value | Reads |
| `memberpress_manage_sub_account` | Manage sub-account | Waits for the owner in WordPress |
| `memberpress_manage_subscription` | Manage subscription | Waits for the owner in WordPress |
| `memberpress_member_engagement` | Analyze member engagement | Reads |
| `memberpress_publish_course` | Publish course | Waits for the owner in WordPress |
| `memberpress_publish_post` | Publish or update live post or page | Previews, then changes on a second call; also: waits for the owner in wordpress |
| `memberpress_record_missing_payment` | Record a missing payment | Waits for the owner in WordPress |
| `memberpress_renewal_forecast` | Forecast renewals | Reads |
| `memberpress_reorder_gateways` | Reorder payment gateways | Waits for the owner in WordPress |
| `memberpress_request_member_import` | Request a member import | Waits for the owner in WordPress |
| `memberpress_request_refund` | Request a refund | Waits for the owner in WordPress |
| `memberpress_reset_course_progress` | Reset course progress | Waits for the owner in WordPress |
| `memberpress_revenue_analysis` | Analyze revenue | Reads |
| `memberpress_send_completion_message` | Send completion message | Waits for the owner in WordPress |
| `memberpress_send_member_email` | Send member email | Waits for the owner in WordPress |
| `memberpress_set_membership_payment_methods` | Set membership payment methods | Waits for the owner in WordPress |
| `memberpress_set_page_seo` | Set page SEO | Previews, then changes on a second call; also: waits for the owner in wordpress |
| `memberpress_set_post_terms` | Set post categories and tags | Saves in one call: ask first |
| `memberpress_set_site_logo` | Set site logo | Previews, then changes on a second call |
| `memberpress_smart_query` | Ask a question of the data | Reads |
| `memberpress_stage_design_change` | Stage design change | Saves in one call: ask first |
| `memberpress_undo_course_publish` | Undo course publish | Waits for the owner in WordPress |
| `memberpress_undo_page_seo` | Undo page SEO change | Previews, then changes on a second call; also: waits for the owner in wordpress |
| `memberpress_undo_recorded_payment` | Undo a recorded payment | Waits for the owner in WordPress |
| `memberpress_update_classroom_style` | Update classroom style | Waits for the owner in WordPress |
| `memberpress_update_coupon` | Update coupon | Waits for the owner in WordPress |
| `memberpress_update_failed_payment_email` | Update failed-payment email | Waits for the owner in WordPress |
| `memberpress_update_gateway` | Update payment gateway display | Waits for the owner in WordPress |
| `memberpress_update_group` | Update group | Previews, then changes on a second call |
| `memberpress_update_member` | Update member | Saves in one call: ask first; also: waits for the owner in wordpress |
| `memberpress_update_membership` | Update membership | Previews, then changes on a second call; also: waits for the owner in wordpress |
| `memberpress_update_plugin` | Update plugin | Waits for the owner in WordPress |
| `memberpress_update_post` | Update post or page | Previews, then changes on a second call; also: waits for the owner in wordpress |
| `memberpress_update_reminder` | Update email reminder | Waits for the owner in WordPress |
| `memberpress_update_rule` | Update rule | Previews, then changes on a second call; also: waits for the owner in wordpress |
| `memberpress_update_settings` | Update settings | Waits for the owner in WordPress |
| `memberpress_upload_media` | Upload media | Previews, then changes on a second call |
| `memberpress_withdraw_request` | Withdraw a request | Saves in one call: ask first |

## With BuddyBoss active

| Tool | What it does | What it needs |
| --- | --- | --- |
| `buddyboss_create_group` | Create a group | Waits for the owner in WordPress |
| `buddyboss_create_topic` | Start a forum topic | Waits for the owner in WordPress |
| `buddyboss_get_member` | Get member | Reads |
| `buddyboss_grant_membership` | Grant membership | Waits for the owner in WordPress |
| `buddyboss_list_members` | List members | Reads |
| `buddyboss_list_memberships` | List memberships | Reads |
| `buddyboss_manage_group_member` | Add or remove a group member | Waits for the owner in WordPress |
| `buddyboss_post_activity` | Post an update to the site feed or a group | Waits for the owner in WordPress |
| `buddyboss_reply_to_topic` | Reply to a forum topic | Waits for the owner in WordPress |
| `buddyboss_revoke_membership` | Revoke membership | Waits for the owner in WordPress |
| `buddyboss_save_profile_field` | Create or edit a profile field | Waits for the owner in WordPress |
| `buddyboss_set_member_fields` | Set a member's profile fields | Waits for the owner in WordPress |
| `buddyboss_set_member_type` | Set or remove a member's profile type | Waits for the owner in WordPress |
| `buddyboss_update_group` | Update a group | Waits for the owner in WordPress |

## With MemberMouse active

| Tool | What it does | What it needs |
| --- | --- | --- |
| `membermouse_get_member` | Get MemberMouse member | Reads |
| `membermouse_list_levels` | List MemberMouse levels | Reads |
| `membermouse_list_members` | List MemberMouse members | Reads |
| `membermouse_list_transactions` | List MemberMouse transactions | Reads |

## With MonsterInsights active

| Tool | What it does | What it needs |
| --- | --- | --- |
| `monsterinsights_get_ecommerce_report` | Get MonsterInsights ecommerce report | Reads |
| `monsterinsights_get_forms_report` | Get MonsterInsights forms report | Reads |
| `monsterinsights_get_overview` | Get MonsterInsights overview report | Reads |
| `monsterinsights_get_publisher_report` | Get MonsterInsights publisher report | Reads |
| `monsterinsights_get_search_console_report` | Get MonsterInsights Search Console report | Reads |
| `monsterinsights_get_settings` | Get MonsterInsights settings | Reads |
| `monsterinsights_get_site_summary` | Get MonsterInsights site summary | Reads |

## With Paid Memberships Pro active

| Tool | What it does | What it needs |
| --- | --- | --- |
| `pmpro_assign_membership` | Assign Paid Memberships Pro membership | Waits for the owner in WordPress |
| `pmpro_cancel_membership` | Cancel Paid Memberships Pro membership | Waits for the owner in WordPress |
| `pmpro_check_access` | Check Paid Memberships Pro access | Reads |
| `pmpro_create_discount_code` | Create Paid Memberships Pro discount code | Waits for the owner in WordPress |
| `pmpro_get_member` | Get Paid Memberships Pro member | Reads |
| `pmpro_get_membership_stats` | Get Paid Memberships Pro membership stats | Reads |
| `pmpro_get_order` | Get Paid Memberships Pro order | Reads |
| `pmpro_list_discount_codes` | List Paid Memberships Pro discount codes | Reads |
| `pmpro_list_levels` | List Paid Memberships Pro levels | Reads |
| `pmpro_list_members` | List Paid Memberships Pro members | Reads |
| `pmpro_list_orders` | List Paid Memberships Pro orders | Reads |
| `pmpro_list_subscriptions` | List Paid Memberships Pro subscriptions | Reads |
| `pmpro_refund_order` | Refund Paid Memberships Pro order | Waits for the owner in WordPress |
| `pmpro_set_membership_expiration` | Set Paid Memberships Pro expiration | Waits for the owner in WordPress |
| `pmpro_update_discount_code` | Update Paid Memberships Pro discount code | Waits for the owner in WordPress |

## With WishList Member active

| Tool | What it does | What it needs |
| --- | --- | --- |
| `wishlistmember_get_member` | Get member | Reads |
| `wishlistmember_list_levels` | List levels | Reads |
| `wishlistmember_list_members` | List members | Reads |
| `wishlistmember_list_payments` | List payments | Reads |
| `wishlistmember_list_subscriptions` | List subscriptions | Reads |

## Membership MCP's own tools

Offered beside the site's, depending on the account, its plan and who is signed in.

| Tool | What it does | What it needs |
| --- | --- | --- |
| `end_skill` | End the running skill | Changes only this chat |
| `get_activity_log` | Read the account activity log | Reads |
| `get_pagespeed` | Page speed | Reads |
| `get_price_benchmarks` | Read membership price benchmarks | Reads |
| `list_skills` | List the account's skills | Reads |
| `publish_skill` | Publish a skill on a site | Previews, then changes on a second call |
| `remember_this` | Remember a note about the site | Saves in the Membership MCP account, not on the site |
| `remove_skill` | Remove a skill | Previews, then changes on a second call |
| `run_skill` | Run a saved skill | Changes only this chat |
| `save_skill` | Save a skill | Saves in the Membership MCP account, not on the site |
| `search_performance` | Search performance | Reads |
| `site_history` | Read the site's history | Reads |
| `submit_feedback` | Send feedback about these tools | Saves in the Membership MCP account, not on the site |
| `undo_skill_remove` | Undo the last skill removal | Saves in the Membership MCP account, not on the site |
| `undo_skill_save` | Undo the last skill save | Saves in the Membership MCP account, not on the site |
| `use_allowance_reset` | Use an allowance reset | Saves in the Membership MCP account, not on the site |

## When the site can't be reached

In place of every tool above, the connection lists one of these, and its description says why.
Tell the person what it says and how to fix it; don't retry other tools.

| Tool | What it does | What it needs |
| --- | --- | --- |
| `membership_mcp_reconnect_site` | Reconnect your site | Reads |
| `membership_mcp_site_rest_restricted` | Your site restricts its REST API | Reads |
| `membership_mcp_site_security_blocked` | Your site's security is blocking Membership MCP | Reads |
| `membership_mcp_site_unavailable` | Site didn't answer | Reads |
| `membership_mcp_update_plugin` | Update Membership MCP | Reads |
