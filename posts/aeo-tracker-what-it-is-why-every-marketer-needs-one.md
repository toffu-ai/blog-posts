---
title: "AEO Tracker: What It Measures, 6 Tools Compared, and What Weekly Tracking Taught Us"
seoTitle: "AEO Tracker: 6 Tools Compared, Prices Checked (Nov 2026)"
description: "What an AEO tracker measures, six trackers compared on price, prompts and engines (checked 29 Nov 2026), and seven lessons from tracking AI answers every week."
date: "2026-11-29"
image: "https://raw.githubusercontent.com/toffu-ai/blog-posts/main/images/aeo-tracker-what-it-is-why-every-marketer-needs-one-hero.png"
slug: "aeo-tracker-what-it-is-why-every-marketer-needs-one"
author: "Toffu Research"
---

*Prices and plan limits checked 29 November 2026 on each vendor's own pricing page, linked in the table. Plans in this market change every few months. Open the pricing page before you buy.*

An AEO tracker sends a fixed set of buyer questions ("prompts") to AI answer engines such as ChatGPT, Gemini, Perplexity and Google AI Overviews, on a schedule. It records whether each answer names your brand, where in the answer, which competitors it names instead, and which web pages it cites. You get a mention rate per engine and a list of the sources the engines trust.

That is all it is. The hard part is not the tool. The hard part is choosing prompts that buyers really ask, and reading the results without fooling yourself. We track Toffu's own visibility every week (79 prompts in 8 topics, several answers per prompt, 5 engines), and most of this post is what that taught us.

## Quick answer: which AEO tracker to pick

- **One free check, no account:** [HubSpot AI Search Grader](https://www.hubspot.com/ai-search-grader). It scores what ChatGPT, Perplexity and Gemini say about your brand. It is a one-time report, not tracking.
- **Cheapest real tracking:** [Otterly.ai](https://otterly.ai/pricing) Lite at $29/month for 20 prompts.
- **Most engines per dollar, unlimited users:** [Peec AI](https://peec.ai/pricing) from $95/month for 50 prompts, with Google AI Mode included.
- **You already pay for Semrush or Ahrefs:** add their AI module ([Semrush AI Visibility Toolkit](https://www.semrush.com/kb/1493-ai-visibility-toolkit), [Ahrefs Brand Radar](https://ahrefs.com/brand-radar)) before you buy a separate tool.
- **Enterprise budget, daily tracking on up to 10 engines:** [Profound](https://www.tryprofound.com/pricing). It now sells custom Enterprise plans only.

## Six AEO trackers compared

| Tool | Entry price | Prompts at entry | Engines | Note |
|---|---|---|---|---|
| [HubSpot AI Search Grader](https://www.hubspot.com/ai-search-grader) | Free | One-time check | ChatGPT (GPT-5.4 mini), Perplexity, Gemini | Paid tracking is HubSpot AEO at $50/month, no HubSpot subscription required |
| [Otterly.ai](https://otterly.ai/pricing) | $29/month (Lite) | 20 | 3 of its 7 engines on Lite, Standard and Premium | Standard $189 for 160 prompts, Premium $489 for 535. The page's own meta description still says 15, 100 and 400 prompts |
| [Peec AI](https://peec.ai/pricing) | $95/month (Starter) | 50 | ChatGPT, Perplexity, AI Overview, AI Mode, Gemini, Naver, ERNIE, Bing AI Mode | Claude, Grok and other model APIs are listed on Enterprise only. Unlimited users on every plan |
| [Semrush AI Visibility Toolkit](https://www.semrush.com/kb/1493-ai-visibility-toolkit) | $99/month | 25 tracked prompts | ChatGPT and Google AI Mode named on the page | Also 300 daily AI Analysis queries and 1,000 Prompt Research queries |
| [Ahrefs Brand Radar](https://ahrefs.com/brand-radar) | $50/month (custom prompts, one model) | Your own | AI Overviews, AI Mode, ChatGPT, Gemini, Perplexity; Claude on custom prompts | All models cost $699/month. The AI Visibility Index ($199/month) reads a pre-built set of 595M prompts with no setup |
| [Profound](https://www.tryprofound.com/pricing) | Custom (Enterprise) | Custom | Up to 10, including ChatGPT, AI Mode, AI Overviews, Gemini, Claude, Perplexity, DeepSeek | Starter and Growth ($399 and $499) were retired for new brands in September 2026, per its pricing FAQ. Many "best AEO tools" lists still quote them |

Two things the table shows that a feature list hides:

1. **"Engines" is where plans differ most.** Otterly's paid plans cover 3 of its 7 engines. Peec puts Claude on Enterprise. Ahrefs charges $50 for one model and $699 for all. Before you compare prices, write down the two or three engines your buyers use, and price only plans that include them.
2. **Prompt counts are small.** 20 to 50 prompts on an entry plan is one product line in one market. An agency that tracks five clients needs five times that, or one tool per client.

## What an AEO tracker measures

| Metric | What it answers | How to read it |
|---|---|---|
| Mention rate | In how many answers does the engine name you? | Answers that name you divided by all answers. Per engine, not in total |
| Position in the answer | When you are named, are you first or seventh? | Average it only over the answers that name you |
| Competitors named | Who gets the recommendation when you do not? | The list of names is more useful than any score |
| Cited sources | Which URLs does the engine use to build the answer? | This tells you where to work: your page, or someone else's |
| Accuracy | Does the answer describe your product correctly? | Read the text. A mention with a wrong price is a problem, not a win |
| AI referral traffic | Do people click through? | In GA4, the referral sources chatgpt.com, perplexity.ai and gemini.google.com |

SEO rank tracking tells you where your page sits in a list of ten links. An AEO tracker tells you whether an engine names you at all, and why it chose someone else.

## Seven lessons from tracking AI answers every week

We started with a home-built panel that called each engine's API, then moved to a commercial tracker. These are the lessons we would give to anyone who sets one up.

### 1. Read the engine list from each run, not from the settings

The saved schedule in our tracker listed two engines. The runs answered on five. If you compare this week to last week from the settings page, you can compare different things without noticing. Each run's data says which engines answered. Use that.

### 2. Compare per engine, never in total

A total mention rate moves when an engine is added or removed, even if nothing changed in the answers. Keep one line per engine, week over week. In our runs the engines also behave very differently: one engine named us on a prompt where the other four did not.

### 3. One answer per prompt is noise

The same prompt to the same engine gives a different answer on a different day. A tracker that stores one answer per prompt per week will show movement that is only chance. Prefer several answers per prompt, and look at trends over three or four weeks before you act.

### 4. The sources matter more than the score

For our agency prompts ("which AI tools help agencies manage many client ad accounts"), the engines cited vendor-written "best tools" listicles far more than any product page. A score of zero did not mean "write more content". It meant "the engines trust third-party lists for this question". We answered those prompts with our own [comparison of AI tools for agencies that manage client ad accounts](https://toffu.ai/blog/best-ai-tools-agencies-client-ad-accounts), and we still need to be on the lists the engines cite.

So we classify every miss into one of three types, because each needs a different fix:

- **No page answers it.** Write the page that answers the question directly.
- **A page exists but is weak or hard to find.** Rewrite it: answer first, specific facts, a date, a comparison table.
- **The engines cite only third-party pages.** No page on your own site fixes this. You need to be on the lists, review sites and threads the engines cite.

### 5. Check which engines your plan really includes

In the tracker we use, Google AI Mode, Copilot and Claude needed a higher plan than ours. The public prices above show the same pattern at Peec and Ahrefs. "Tracks 10 engines" on a home page often means "on the top plan".

### 6. A home-built panel is cheap but brittle

Calling the APIs yourself costs a few dollars a week. But an API answer is a stand-in for what a signed-in user sees in the app, not the same answer. Google AI Overviews did not appear for some prompts and needed retries. Partial runs had to be accepted or re-run by hand. It is a good way to learn, and a poor way to report to a client.

### 7. Write prompts the way buyers ask, and freeze them

Use questions from sales calls, from Search Console queries that start with "how", "what" or "which", and from the "People also ask" box. Then freeze the set. Every prompt you change resets that prompt's history. Add new prompts as new rows; do not edit old ones.

## How to track AEO without buying a tool

If you want to start this week with no budget:

1. Write 20 prompts in three groups: category ("best X for Y"), comparison ("X vs Y", "alternatives to X") and problem ("how do I fix Z").
2. Once a week, ask each prompt in ChatGPT, Gemini, Perplexity and Google (look at the AI Overview). Use a clean, signed-out browser where you can.
3. Record four fields per answer in a sheet: named (yes/no), position, competitors named, cited URLs.
4. In GA4, create an exploration on session source for chatgpt.com, perplexity.ai and gemini.google.com to see AI referral traffic.
5. After four weeks, sort the misses into the three types above and fix one prompt group at a time.

This takes about an hour a week for 20 prompts and 4 engines. When it takes longer than that, buy a tool.

## Where Toffu fits

Toffu is an AI marketing agent, not an AEO tracker. It does not run prompts against AI engines by itself. It connects to [Ceyo](https://ceyo.ai), an AI visibility tracker: you add your Ceyo API key in Settings → Integrations.

With Ceyo connected, you ask Toffu in plain language and it reads the tracker for you:

- "Which prompts mention our competitors but not us?"
- "Which domains do the answers cite on the prompts where we are missing?"
- "Show our visibility trend for the last 30 days, per engine."

Toffu can also add prompts, topics and competitors to the Ceyo project, and read Ceyo's suggested actions. The useful part for an agency is the same chat holds the client's Search Console, GA4 and ad accounts. You can ask "which pages that AI engines cite for this client lost Google clicks this month" without exporting three reports. A [scheduled task](https://toffu.ai/academy/scheduled-tasks) can send that summary to Slack every Monday.

See the [AI visibility guide in the Toffu academy](https://toffu.ai/academy/geo-aeo) for the setup steps.

## Questions people ask about AEO trackers

### How do I track AEO?

Pick 20 to 50 prompts that buyers ask, run them on the engines your buyers use every week, and record whether each answer names you, which competitors it names, and which URLs it cites. Do it by hand in a sheet, or buy a tracker such as Otterly.ai, Peec AI or a Semrush or Ahrefs add-on to run it for you.

### What is the difference between AEO tracking and rank tracking?

Rank tracking records your position in Google's list of links for a keyword. AEO tracking records whether an AI answer names your brand at all, and which sources it used. You can rank first on Google for a keyword and still be absent from the AI answer to the same question.

### Is there a free AEO tracker?

HubSpot's AI Search Grader is free and needs no account, but it is a one-time check of three engines, not weekly tracking. For free ongoing tracking, use the manual sheet method above.

### How much does an AEO tracker cost?

Entry plans we checked on 29 November 2026 run from $29/month (Otterly.ai Lite, 20 prompts) to $99/month (Semrush AI Visibility Toolkit, 25 prompts). Plans that cover all major engines cost more: Ahrefs Brand Radar for all models is $699/month, and Profound now sells custom Enterprise plans only.

### Which engines should an AEO tracker cover?

The ones your buyers use. For most B2B categories that is ChatGPT, Google AI Overviews and Gemini first, then Perplexity. Google AI Mode and Claude are often only on higher plans, so check before you buy.
