---
title: "n8n vs Zapier: Prices Checked, a Real Cost Example, and the License Catch for Agencies"
seoTitle: "n8n vs Zapier: Real Costs Compared (Nov 2026)"
author: "Toffu Research"
date: "2026-11-30"
image: "/images/blog/zapier-vs-n8n.jpg"
description: "n8n vs Zapier with prices checked 30 Nov 2026: what one workflow costs on each, when Zapier is cheaper, and the n8n license rule that agencies miss."
---

*Prices and limits checked on 30 November 2026 on [zapier.com/pricing](https://zapier.com/pricing) and [n8n.io/pricing](https://n8n.io/pricing/). Both vendors change plans often. Open the pricing page before you buy.*

## The short answer

Pick **Zapier** if non-technical people build the automations, the flows are short, and you want nothing to host. Pick **n8n** if your flows have many steps, run often, or need code, because n8n bills per workflow run and Zapier bills per action. At low volume the two cost about the same. At high volume with long flows, n8n is several times cheaper.

One catch decides it for many agencies: self-hosted n8n is free only for your own internal use. If your clients would log in to your n8n and connect their own accounts, n8n's license needs a paid commercial agreement. Details below.

## n8n vs Zapier at a glance

| | Zapier | n8n |
|---|---|---|
| What you pay for | Tasks: each successful action step. Triggers, filters, formatters and paths are free | Executions: one full run of a workflow, however many steps it has |
| Entry paid plan | Professional, from $19.99/month billed yearly ($29.99 monthly) for 750 tasks | Starter, $20/month billed yearly ($24 monthly) for 2,500 executions |
| Next step up | Professional 10K tasks: $129/month yearly ($193.50 monthly) | Pro: $50/month yearly ($60 monthly) for 10,000 executions |
| Free option | Free plan: 100 tasks a month, two-step Zaps only | Community Edition: self-hosted, no license fee, under the Sustainable Use License |
| Users | Free and Professional: 1 user. Team: up to 25 users, from $69/month billed yearly | Projects, not seats, on the cloud plans: Starter 1 shared project, Pro 3 |
| Hosting | Zapier's cloud. The pricing page lists no self-hosted edition | n8n Cloud, or self-host it on your own server |
| Apps | "9,000+ apps" in the pricing FAQ ("10,000+" in the banner on the same page) | 2,893 integrations listed on [n8n.io/integrations](https://n8n.io/integrations/), plus an HTTP Request node for any API |
| Code | Code by Zapier: 1 second of runtime per step on Free, 30 seconds on Professional and Team | Code nodes in JavaScript or Python inside the workflow |
| Concurrency | Not a plan limit on the pricing page | Starter 5 concurrent executions, Pro up to 50 |
| MCP (AI agents) | Zapier MCP: AI clients call actions across its apps. Tool calls use tasks, free until 5 January 2027 | MCP Server Trigger node: exposes your workflows as tools to AI clients |

Two things in that table surprise people. First, Zapier's cheapest price is the yearly price. Monthly billing costs 50% more at every tier we checked. Second, n8n's Business plan ($800/month yearly, 40,000 executions) is marked "Self-hosted only" on the pricing page.

## What one real workflow costs on each

The pricing pages explain the units. They do not tell you what *your* workflow costs. So here is a common agency workflow, priced on both.

**The workflow:** a lead fills in a Meta lead form. The automation drops test leads, creates a HubSpot contact, posts the lead in the client's Slack channel and adds a row to a Google Sheet.

**How each tool counts it:**

- **Zapier:** the trigger is free and the filter is free. HubSpot, Slack and Sheets are 3 actions, so each lead uses **3 tasks**.
- **n8n:** the whole run is **1 execution**, however many nodes it has.

**Priced at three volumes (yearly billing, monthly billing in brackets):**

| Leads a month | Zapier tasks | Zapier plan | n8n executions | n8n Cloud plan |
|---|---|---|---|---|
| 200 | 600 | Professional 750: $19.99 ($29.99) | 200 | Starter: $20 ($24) |
| 1,500 | 4,500 | Professional 5K: $89 ($133.50) | 1,500 | Starter: $20 ($24) |
| 3,000 | 9,000 | Professional 10K: $129 ($193.50) | 3,000 | Pro: $50 ($60) |

At 200 leads the two cost the same. At 1,500 leads Zapier costs about 4.5 times more. The gap grows with every action you add, because Zapier multiplies runs by actions and n8n does not.

Two limits change the math:

- **Zapier Professional is one user.** An agency team that shares Zaps and app connections needs Team, which starts at $69/month billed yearly, before the task tier.
- **Some Zapier actions use more than one task.** Zapier's [rate card](https://zapier.com/pricing/rates) says the AI model tier, code runtime and connector type change the rate. Count AI steps with care.

Self-hosted n8n removes the execution limit but not the cost. You pay for the server, the updates, the backups and the person who fixes it at 2 a.m.

## The license catch: can an agency self-host n8n for clients?

Usually not for free. n8n's code is under the [Sustainable Use License](https://docs.n8n.io/sustainable-use-license/). n8n itself says it does not call n8n open source, because the license limits how you use it. The two rules that matter for agencies, quoted from n8n's license page:

- "You may use or modify the software only for your own internal business purposes or for non-commercial or personal use."
- "Provided you are using n8n for internal business purposes, and not making n8n available to your customers for them to connect their accounts and build workflows, you should be able to use n8n."

So an agency can run n8n for its own operations. An agency that gives clients a login to its n8n, where they connect their own accounts, needs a commercial agreement with n8n. If that is your plan, ask n8n before you build on it.

Zapier has no such rule because you cannot self-host it. Agencies on Zapier usually run one Team account and keep each client's connections in it. Team includes shared app connections and up to 25 users.

## Which one for which job

**Choose Zapier when:**

- the people building automations do not write code;
- most flows are a trigger and one or two actions;
- the app you need is a niche SaaS tool. Zapier's catalogue is larger;
- nobody on the team wants to own a server.

**Choose n8n when:**

- flows have five or more steps, loops or branches;
- volume is high, and the per-task bill already hurts;
- you need code inside the flow or long-running jobs;
- data must stay on your own infrastructure.

**Use both** when it fits. Many teams keep quick, business-owned Zaps in Zapier and run the heavy data flows in n8n. That is not a hedge: it is a cost split.

## When neither is the right tool

Both tools move data between apps when something happens. A lot of marketing work is not that. "Every Monday, compare each campaign's cost per conversion with the week before and flag the ones that got worse" is analysis, not plumbing. In n8n it is about six nodes (a schedule trigger, a fetch for each week, a merge, a calculation, a filter and a notification), and you maintain each one.

We asked Toffu for exactly that, in one sentence, on a Google Ads test account. Toffu wrote and saved a script that reads two full weeks in **one Google Ads query** and does the rest in code. This is the rule it wrote, taken from the saved script:

```python
q = f"""SELECT campaign.name, segments.date, metrics.cost_micros, metrics.clicks, metrics.conversions
FROM campaign WHERE segments.date BETWEEN '{pw_start}' AND '{lw_end}' AND metrics.impressions > 0"""
...
return 'FLAG +%d%%' % round((r.cpa_last/r.cpa_prior-1)*100) if r.cpa_last > 1.3*r.cpa_prior else ''
```

The dry run returned no rows, and Toffu said so instead of inventing a table: "Both runs returned zero campaigns with impressions for 23–29 Nov 2026 or for 16–22 Nov. The account is 'Test customer', a sandbox with no recent delivery." It did not schedule the script or change the account, as asked. We deleted the script after the test.

That is where an AI marketing agent such as [Toffu](https://toffu.ai) fits next to Zapier or n8n, not instead of them:

- Toffu connects to the ad platforms and analytics directly and answers or acts on them. See the [Google Ads](https://toffu.ai/tools/google_ads) and [Google Analytics](https://toffu.ai/tools/google_analytics) pages.
- Toffu can call your existing automations. Zapier MCP is a one-click card in Toffu's integrations. An n8n workflow behind an MCP Server Trigger node can be added as a custom MCP server, with its URL and a bearer token.
- If the job is "when a form is filled, copy it to three apps", keep using Zapier or n8n. It is cheaper and more predictable for that.

## Questions people ask about n8n vs Zapier

### Is n8n cheaper than Zapier?

Almost always at volume, because n8n counts a whole run as one execution and Zapier counts every action. For a 3-action flow at 3,000 runs a month, Zapier Professional costs $129/month and n8n Cloud Pro costs $50/month (yearly billing, 30 November 2026). For a short flow at low volume, the two cost about the same.

### Is Zapier's per-task pricing cost-effective for high-volume workflows?

Not when each run has several actions. The cost grows with runs times actions. Zapier makes filters, formatters, paths and triggers free, so move logic into those steps first. If the bill still grows, move the long, frequent flows to n8n and keep the short ones in Zapier.

### Is n8n open source?

No, not by the OSI definition. n8n calls itself "fair-code": the source is public under the Sustainable Use License, which allows internal business use and limits commercial resale and hosting for customers.

### Can I self-host Zapier?

No. Zapier runs in Zapier's cloud, and its pricing page lists no self-hosted edition. If data must stay on your servers, n8n is the option of the two.

### Is n8n as compliant as Zapier?

n8n has a SOC 2 Type 2 report, available to enterprise customers through its [trust center](https://trust.n8n.io/), and a public SOC 3 report ([n8n security page](https://n8n.io/legal/security/)). If you self-host n8n, that report does not cover your server: compliance is your job. For Zapier, ask for its current reports before you sign. Compare the reports, not the badges.

### n8n vs Zapier for a small business?

Start with Zapier if nobody on the team codes and your flows are short. Start with n8n Cloud Starter ($20/month yearly) if one person is comfortable with a node editor and your flows have many steps.

### Can AI agents like Claude or ChatGPT use Zapier or n8n?

Yes, both work as MCP servers now. [Zapier MCP](https://zapier.com/mcp) lets an AI client call Zapier actions, and each tool call uses tasks from your plan (free until 5 January 2027). n8n's [MCP Server Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcptrigger/) node exposes a workflow as tools over SSE or streamable HTTP, with bearer or header auth.

Related: [n8n vs Clay](https://toffu.ai/blog/n8n-vs-clay), [Toffu vs n8n](https://toffu.ai/blog/toffu-vs-n8n-prompt-based-automation-vs-complex-workflows), and [marketing workflow automation tools](https://toffu.ai/blog/top-10-marketing-workflow-automation-tools).
