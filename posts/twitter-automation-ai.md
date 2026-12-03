---
title: "Twitter (X) Automation in 2026: What X Allows, What the API Costs, and a Real AI Run"
seoTitle: "Twitter Automation in 2026: X Rules, API Costs, Tools"
description: "Twitter automation in 2026: what X's rules allow and ban, what posting via the pay-per-use X API costs, which tools still post to X, and a real AI run."
date: "2026-12-03"
image: "https://cdn-uw2.toffu.ai/68594b73894454f695c17c39/images/b68aa005-d705-473b-be53-486cef2190e4.png"
slug: "twitter-automation-ai"
author: "Toffu Research"
---

*X's rules and prices checked on 3 December 2026 in the X Help Center and the X developer docs (links in each section). Tool prices checked the same day on each vendor's pricing page.*

## The short answer

Twitter automation is allowed on X when it runs through the official X API and does not spam. You can schedule posts, auto-post from an RSS feed, and auto-reply to people who opted in. You cannot auto-like, auto-follow in bulk, auto-reply to posts found by keyword search, or script the X website. AI reply bots need written approval from X first.

Posting through the API is no longer free. Since 6 February 2026 the X API is pay-per-use: $0.015 per post, and $0.20 per post that contains a link. Scheduler tools pay this for you, so you see it in their price, not on an X bill.

For an agency, the practical setup is: write and schedule posts with a tool that uses the API, keep one human on replies, and do not buy anything that promises followers or "engagement automation".

## What X allows and what it bans

This is X's own [automation rules page](https://help.x.com/en/rules-and-policies/x-automation) (updated April 2026), boiled down to the actions a marketer cares about.

| Automated action | Allowed? | X's condition |
|---|---|---|
| Scheduled posts | Yes | Through the API, not duplicative or spammy |
| Posts from an RSS feed or other outside data | Yes | You must be authorized to publish that information |
| The same or a very similar post on one account or several | No | "Duplicative or substantially similar posts" are banned |
| Posts about trending topics | No | Automation may not post about or try to influence trends |
| Replies and mentions | Only with opt-in | The person contacted you first, one reply per interaction, easy opt-out |
| Replies to posts found by keyword search | No | Named as an example of what is not permitted |
| AI-generated replies | Only with X's approval | "Requires prior written and explicit approval from X" |
| Direct messages | Only with opt-in | The person messaged you first, easy opt-out |
| Likes, hiding replies | No | "You may not like posts or hide replies in an automated manner" |
| Reposts and quote posts | Yes, with care | Bulk or aggressive reposting breaks the X Rules |
| Follow and unfollow | Not in bulk | Aggressive following is a violation; "get more followers" apps are banned |
| Scripting the X website (browser bots, extensions) | No | "May result in the permanent suspension of your account" |

Three rules from that page change how most "Twitter automation" guides read:

1. **Keyword auto-replies are out.** Many growth tools search for posts that mention a keyword and reply automatically. X calls this out by name: "sending automated replies to posts based on keyword searches alone is not permitted."
2. **AI reply bots need a yes from X.** You may use AI to write context-aware replies, but only after X gives written approval through your point of contact or the developer portal. A tool that auto-replies with AI on your account without that approval puts the account at risk, not the tool.
3. **Browser automation is the riskiest kind.** Tools that drive the X website instead of the API (Selenium scripts, Chrome extensions that "auto-engage") break the rule against non-API automation. X names permanent suspension as the possible result.

X also says that connecting an app through OAuth is not consent by itself. An app that posts through your account must say what it will do, get your express consent, and stop when you ask. This matters for agencies: get the client's written OK for what the tool will post on their account.

## What is an automated Twitter account?

An automated account is an account that "performs programmed actions through the X API", in X's words. X lets these accounts show an "Automated" label under the profile name, connected to the human account that runs them ([X Help Center](https://help.x.com/en/using-x/automated-account-labels)).

A brand account that schedules its posts is not a bot in this sense. A person still writes or approves the posts. The label is for accounts that post with no human in the loop, such as alert or data bots.

Automated tweets are simply posts that software publishes for you: a scheduled post, an RSS item, a weather or price alert. They look like any other post. The "Automated" label is something the person who runs an account turns on for the whole account, not a mark on single posts.

## What posting through the X API costs in 2026

If you build your own automation (n8n, Zapier with your own app, a script), you pay X directly. From [X's pricing docs](https://docs.x.com/x-api/getting-started/pricing) and the [X Developers announcement](https://x.com/XDevelopers/status/2044919377544261979) of the April 2026 change:

| API action | Price |
|---|---|
| Create a post | $0.015 |
| Create a post that contains a URL | $0.20 |
| Reply when someone summoned you (mentioned you) | $0.01 |
| Likes, follows, quote posts | Removed from all self-serve tiers |

You buy credits in advance. The old free tier closed to new developers when pay-per-use launched in February 2026. Developers on X's forum report that each media upload is billed as a post creation too, which X's pricing page did not document as of late October ([thread](https://devcommunity.x.com/t/undocumented-postcreate-usage-for-media-uploads-please-clarify-pay-per-use-billing/274646)).

The link price is the number to plan around. A worked example for an agency: 10 client accounts, 3 posts a day each, is about 900 posts a month.

| Mix | Posts without link | Posts with link | Monthly API cost |
|---|---|---|---|
| No links | 900 × $0.015 | 0 | $13.50 |
| Half with links | 450 × $0.015 | 450 × $0.20 | $96.75 |
| All with links | 0 | 900 × $0.20 | $180.00 |

A link in every post costs 13 times more than no link. If you pay the API yourself, keep links for the posts that need them.

## Which tools still post to X

The X API price change pushed some tools away from X. Check before you buy.

| Tool | What it does on X | Price (checked 3 Dec 2026) |
|---|---|---|
| [Buffer](https://buffer.com/pricing) | Schedules posts to X free and Premium profiles, plus 10+ other networks | Essentials $5 a month per channel, Team $10 a month per channel, billed yearly |
| [Typefully](https://typefully.com/pricing) | Writes and schedules X posts and threads, plus LinkedIn and Threads; has an API and an MCP server | See pricing page |
| [Hypefury](https://hypefury.com/features-pricing/) | Its pricing page now lists 6 publishing platforms (Instagram, Facebook, Threads, LinkedIn, TikTok, Bluesky) and no X. X appears only in its Sonar listening feature | Flexible $6 a month per platform, Creator $19, Pro $39 |
| n8n or Zapier with your own X app | Posts through the X API on your own developer account | The tool's plan, plus X API credits at the prices above |
| Toffu | Drafts posts from your own content and publishes to the X account you connect, through the X API | Toffu plan |

Hypefury is the surprise. It built its name as an X growth tool, and its own pricing page no longer counts X as a platform you can publish to.

## A real run: one blog post into a week of X posts

We gave Toffu one of our own public posts, [Zapier vs n8n](https://www.toffu.ai/blog/zapier-vs-n8n), and this prompt on 3 December 2026:

```
Draft only. Do not publish, schedule or save anything. Read https://www.toffu.ai/blog/zapier-vs-n8n .
Turn it into one week of X posts for an agency account: 5 single posts (max 280 characters each)
and 1 thread of 4 posts. Put them in one table: day, time slot, post text, character count,
has link (yes/no). Only one post in the week may carry a link. Then check the set against X's
automation rules: no two posts substantially similar, no trending hashtags, no @mentions of people
who did not opt in. Say which post you would change and why. Finally, give the X API cost of
publishing this week through the pay-per-use API.
```

It read the page, counted characters with a script, and returned this table (unedited, apart from removing bold formatting):

| Day | Slot | Post | Chars | Link |
|---|---|---|---|---|
| Mon | 9:00 | Zapier bills per action. n8n bills per workflow run. A 12-step flow is 12 tasks on one, 1 execution on the other. Know which meter you're on before you scale. | 158 | no |
| Tue | 10:00 | Thread 1/4: Zapier or n8n for an agency? We checked both pricing pages on 30 Nov 2026. The answer depends on flow length, volume and who builds. Thread: | 140 | no |
| Tue | 10:00 | Thread 2/4: Zapier: Professional is $19.99/mo billed yearly for 750 tasks. Triggers, filters and formatters are free. Monthly billing costs 50% more at every tier we checked. | 162 | no |
| Tue | 10:00 | Thread 3/4: n8n: Starter is $20/mo billed yearly for 2,500 executions. Pro is $50/mo for 10,000. Long flows at high volume get several times cheaper than per-task billing. | 159 | no |
| Tue | 10:00 | Thread 4/4: The catch for agencies: self-hosted n8n is free for internal use only. If clients log in and connect their own accounts, you need a paid commercial license. | 156 | no |
| Wed | 13:00 | Short flows, non-technical builders, nothing to host? Zapier is usually the easier call. Many steps, high volume, code needed? n8n wins on cost. | 144 | no |
| Thu | 9:00 | Agency tip: before you self-host n8n, ask one question. Will clients ever log in? If yes, the free license doesn't cover you. | 125 | no |
| Fri | 15:00 | Both Zapier and n8n now work as MCP servers, so Claude or ChatGPT can call your workflows. On Zapier, those tool calls use tasks. Free until 5 Jan 2027. | 152 | no |
| Sat | 11:00 | Full cost breakdown for one workflow on each tool, plus when Zapier is cheaper: https://www.toffu.ai/blog/zapier-vs-n8n | 119 (about 101 on X, which counts any URL as 23) | yes |

Its rules check, in its own words: no hashtags, no @mentions, "no two posts are copies", but two are close. "Thursday's tip repeats the point of thread post 4/4", which "is the pattern X flags as repetitive", so it proposed replacing Thursday with a question to the audience. Its cost line: 8 posts × $0.015 + 1 link post × $0.20 = **$0.32 for the week**.

What we checked before using it:

1. **Every number traces to the source post.** $19.99 for 750 tasks, $20 for 2,500 executions, $50 for 10,000, the 50% monthly premium, the n8n license line and the 5 January 2027 date are all in the Zapier vs n8n post.
2. **One post contradicts the thread.** Monday says "a 12-step flow is 12 tasks". Thread post 2/4 says triggers and filters are free, and they are, so a 12-step Zap with a trigger is at most 11 tasks. We would rewrite Monday to "every action step is a task". An AI that reads the facts correctly can still compress them into a wrong sentence, so read every post before it goes out.
3. **The time slots are guesses.** Toffu said so: "The post times are my suggestions, so move them to match the client's audience." Use the account's own analytics for times.
4. **It caught its own repetition.** The Thursday flag is the check most schedulers do not make, and the one X's duplicate rule cares about.

A first attempt failed, and the reason is useful. We asked Toffu to read the last 30 public posts of two brands on X. X shows logged-out visitors only the profile header, and Toffu's X connection is for the connected account itself. It returned no numbers and said why, instead of estimating. Competitor research on X needs paid X API reads or a third-party data provider.

## How to automate a Twitter account, step by step

1. **Decide what is automated and what is not.** Scheduled posts: yes. Replies: a person, unless people opted in and you follow X's reply rules. Likes and follows: never automated.
2. **Pick a tool that uses the X API.** Ask the vendor directly. If the tool asks for your X password or runs in your browser, it is not using the API.
3. **Get written consent for client accounts.** X requires the account owner's express consent for automated actions. One line in the client agreement covers it.
4. **Write a week at a time from your own content.** A blog post, a webinar, a case study (one you may publish). Vary the angle in each post so no two are "substantially similar".
5. **Ration links.** One link post in five keeps the account readable and, if you pay the API yourself, cuts the bill by most of the link cost.
6. **Keep a person on replies.** Read mentions daily. That is where X allows the least automation and where the real conversations are.
7. **Review monthly.** Which posts got replies, which got nothing. Change the topics, not the schedule.

## How Toffu does it

Toffu is an AI marketing agent for agencies. For X it works on the account you connect:

- **Draft from your own material.** Give it a URL, a doc or a brief, and it writes posts and threads in your voice, like the run above.
- **Publish through the X API.** When you ask it to post, it publishes to the connected account through X's official API (the `POST /2/tweets` endpoint), text and media. Posting does not go through the X website.
- **Schedule.** Set a [scheduled task](https://toffu.ai/academy/scheduled-tasks) ("every Monday, draft next week's X posts from our latest blog post and send them to me") so the drafts arrive for review on a fixed day.
- **Same chat for the rest of the work.** The same agent reads your analytics and ad accounts, so the X plan can follow what is working on other channels.

See [Toffu's X (Twitter) tool page](https://toffu.ai/tools/twitter_company) and the [social media guide](https://toffu.ai/academy/social-media).

## FAQ

### Is Twitter automation allowed?

Yes, within X's automation rules. Scheduled posts, RSS posts, and replies to people who opted in are allowed through the X API. Automated likes, bulk follows, keyword-based auto-replies, duplicate posts and scripting the X website are not. AI reply bots need X's written approval.

### What is an automated Twitter account?

An account that performs programmed actions through the X API, often called a bot. X lets these accounts show an "Automated" label linked to the person who runs them. A brand account that schedules posts written by people is not a bot in this sense.

### What are automated tweets?

Posts that software publishes for you: scheduled posts, RSS items, alerts. They look like any other post. X's "Automated" label is set on a whole account by the person who runs it.

### How do I automate my Twitter account?

Connect the account to a scheduler or agent that uses the official X API, write a week of varied posts, and schedule them. Keep replies with a person. Do not use tools that ask for your password or run in your browser.

### Can I auto-reply to tweets with AI?

Only with X's prior written approval for an AI reply bot, and only to people who opted in (they mentioned you or replied to your post first). Auto-replying to posts found by keyword search is not permitted.

### How much does it cost to post with the X API?

$0.015 per post and $0.20 per post with a link, on X's pay-per-use pricing (checked 3 December 2026). A reply to someone who mentioned you is $0.01. Likes, follows and quote posts are no longer available on self-serve API tiers.

### Can I automate likes or follows on X?

No. X bans automated likes outright and bans bulk or aggressive following. Since April 2026 the self-serve X API no longer offers likes or follows at all.
