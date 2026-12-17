# Windsor.ai for Social Ads plugin for Cursor

Create, change and report on social ad campaigns in Meta Ads (Facebook and Instagram), LinkedIn Ads, TikTok Ads, Pinterest Ads and Snapchat Ads from Cursor through [Windsor.ai](https://windsor.ai). The plugin connects only your social ad accounts. Its skills, commands and agents cover paid social work: reporting, channel comparisons, pacing, wasted spend, ad fatigue and campaign changes.

For search ads, organic social, analytics, CRM, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/windsor-ai-cursor-plugin). The main plugin's server also reads and changes Meta Ads, LinkedIn Ads and TikTok Ads. Install one or the other: with both, the agent sees two copies of the same tools.

## What This Plugin Does

- **Report across social ad platforms:** spend, impressions, reach, frequency, clicks, CTR, conversions, CPA and ROAS by account, campaign, ad set, ad group or ad squad, and ad
- **Compare channels:** this period against the previous one, per platform and account, with each currency kept separate
- **Check pacing:** month-to-date spend against budget for every account, client or brand
- **Find wasted spend:** spend with no conversions, cost per conversion more than twice the account average, and ads whose frequency rises while CTR falls
- **Make changes:**
  - Meta Ads: create campaigns, ad sets, image and video ads, lead forms, and website or lookalike audiences; duplicate ad sets; edit targeting, bids, ad copy and creative; set budgets and spend caps; boost posts; archive or delete
  - TikTok Ads: create campaigns, ad groups and ads from existing videos or TikTok posts; edit ad group targeting and bids and ad text, call to action, landing page and creative; set budgets
  - LinkedIn Ads: set campaign and campaign group budgets, schedules and targeting; create ads from existing posts
  - Pinterest Ads: set campaign and ad group budgets
  - Snapchat Ads: set campaign and ad squad budgets
  - Every platform: pause or enable campaigns, ad sets, ad groups or ad squads, and ads

New campaigns, ad sets, ad groups and ads on Meta Ads and TikTok Ads are created paused, and new LinkedIn Ads creatives as drafts. Changes to budgets, bids and targeting, and changes that turn on spend, can come back from Windsor.ai as a preview that you approve before anything runs. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

Install **Windsor.ai for Social Ads** from the Cursor Marketplace, or add this repository as a plugin source in Cursor.

## Setup

1. Open Cursor Settings > Tools & MCP, find `windsor-social-ads` and click Connect.
2. Sign in with your Windsor.ai account in the browser window that opens (a free account works; sign-up happens in the same flow).
3. In chat, ask the agent to "get started".

Never paste API keys or passwords into chat: accounts are connected through the link the plugin gives you.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/campaign-report` | Campaign performance for the last 30 days across every connected social ad account |
| `/compare-channels` | Spend, conversions, cost per conversion and ROAS by platform, this period against the previous one |
| `/pacing` | Month-to-date spend against budget for every account, client or brand |
| `/wasted-spend` | Non-converting spend across all social ad platforms, fixed after you approve |
| `/optimization-review` | Review of every connected social ad account ending in numbered proposals; it never applies changes and can run unattended |

## Skills

Cursor loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/social-ads-get-started` | Sign in, connect or reconnect ad accounts, first report |
| `/social-ads-insights` | Reports, rankings, comparisons and trends across social ad platforms |
| `/social-ads-optimize` | Find and fix wasted social ad spend, with approval |
| `/social-ads-manage` | Confirmed changes on any connected social ad account |
| `/facebook-ads`, `/linkedin-ads`, `/tiktok-ads`, `/pinterest-ads`, `/snapchat-ads` | Platform-specific fields, write actions and units |

## Agents

- **Social Ads Analyst** handles multi-step work for one business or client: diagnosing a drop in conversions or a rise in CPA, finding which campaigns and creatives drive results, and weekly reviews with recommended changes. It proposes changes; you confirm them in the main conversation.
- **Portfolio Analyst** runs the same review across many accounts at once (every client of an agency, or every brand or market of one business) and returns one row per entity with flags and proposed changes. Read-only: it never calls write tools.

## Supported Platforms

Meta Ads (Facebook and Instagram) · LinkedIn Ads · TikTok Ads · Pinterest Ads · Snapchat Ads

## Examples

```
> Compare CPA and ROAS across Meta Ads, TikTok Ads and Pinterest Ads for last month

> Which Meta ad sets spent money in the last 14 days without a conversion? Pause them

> Which ads have rising frequency and falling CTR this month?

> Which of my clients will overspend on social this month?

> Move 20% of the budget from my worst LinkedIn campaign to my best one

> Raise the daily budget of my best Snapchat ad squad to 80
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** open Cursor Settings > Tools & MCP, find `windsor-social-ads`, and reconnect.
- **A platform shows no accounts:** connect the account in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask the agent to "connect my Pinterest Ads account" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by platform. Ask the agent to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Cursor sends requests to Windsor.ai's social ads MCP server at `mcp.windsor.ai/social_ads/`, which reads data from, and makes approved changes on, the ad accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
