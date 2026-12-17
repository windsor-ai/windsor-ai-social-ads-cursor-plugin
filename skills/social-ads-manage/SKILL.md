---
name: social-ads-manage
description: Make confirmed changes on Meta Ads, LinkedIn Ads, TikTok Ads, Pinterest Ads and Snapchat Ads through Windsor.ai: pause or enable campaigns, ad sets, ad groups, ad squads and ads; set budgets and bids; create Meta Ads campaigns, ad sets, ads, lead forms and website or lookalike audiences, duplicate ad sets and edit targeting and creative; create TikTok Ads campaigns, ad groups and ads and edit targeting, bids and creative; change LinkedIn Ads budgets, targeting and schedules and create ads from posts; set Pinterest Ads campaign and ad group budgets and Snapchat Ads campaign and ad squad budgets. Use when the user wants to pause, enable, stop, resume, set, raise, lower, create, duplicate, or update something on a social ad account. Always read first, confirm the exact change, then execute. Do not use for reporting only.
---

# Manage ad accounts

Make confirmed changes on connected ad accounts through Windsor.ai. Write actions exist on Meta Ads (`facebook`), LinkedIn Ads (`linkedin`), TikTok Ads (`tiktok`), Pinterest Ads (`pinterest`) and Snapchat Ads (`snapchat`). The exact set is whatever list_actions returns for the connector; it changes over time, so never assume an action exists. The per-platform skills (facebook-ads, linkedin-ads, tiktok-ads, pinterest-ads, snapchat-ads) describe each platform's actions and units.

## Non-negotiable contract
- Interpret pause, enable, stop, resume, set, raise, lower, create, duplicate, update, and change as a write request for this skill.
- Every write follows read, propose, confirm, execute. Never call execute_action without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If list_actions has no matching action, say so and offer the dashboard link from get_windsor_login_url.
- One change per confirmation. For a batch, list every item and get one explicit approval for the exact list.

## Workflow
1. Call get_connectors to find the connector slug and account; ask if several accounts match.
2. Resolve the target with a get_data read (name plus id fields) so the change points at an id, not a name.
3. Call list_actions for the connector and build the params from the returned JSON schema.
4. Show the concrete change, for example "Pause campaign 'Summer Sale' (id ...) on account ...?" or "Set daily budget for campaign X to 50.00 (50000000 micros)?", and ask for confirmation.
5. After an explicit yes, call execute_action once and report the result, including anything the platform returned.

## Rules that prevent wrong writes
- Budgets, bids, and targets are absolute values, not deltas. To raise a budget by 20 percent, read the current value, compute the new absolute amount, and set that.
- Units differ per platform: Meta Ads uses the currency's minor unit (5000 = 50.00 for USD), except currencies without cents such as JPY, KRW and HUF, which use whole units; LinkedIn, TikTok, Pinterest and Snapchat Ads take the major unit (50.00 means fifty), and TikTok budget changes take whole numbers only. Show the user's amount and the sent value in the confirmation.
- New campaigns, ad sets, ad groups and ads on Meta Ads and TikTok Ads (and duplicated Meta ad sets) are created paused by default, and LinkedIn creatives as drafts. Say so, and enable them only when the user asks. Pinterest Ads and Snapchat Ads have no create actions: only pause, enable and budgets.
- Changes to budgets, bids, targets, targeting and ad schedules, and changes that turn spend on, can come back from execute_action as a preview with a `confirmation_token` instead of running. Show the preview, and only after the user approves it call execute_action again with that token.
- Archiving on Meta Ads cannot be undone; prefer pause unless the user asks to archive.
- Deletes cannot be undone; name the item and its id in the confirmation.
- Meta limits how often a budget can change; space out repeated budget edits on the same campaign or ad set.
- If the user says "pause the worst one", first run the read and ranking (or hand it to /social-ads-insights), then name the specific item and confirm before writing.
- If execute_action reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account to turn them on, then retry after they confirm.
- If it reports a missing permission, hand off to /social-ads-get-started to reconnect the account.

## Hand-offs
- Reporting, rankings, comparisons, trends -> /social-ads-insights
- Finding what to cut before changing anything -> /social-ads-optimize
- Connecting, reconnecting, or adding an ad account -> /social-ads-get-started

## Answer with evidence
State what changed, on which account and item, and the value before and after. Never claim a change succeeded without the execute_action result.
