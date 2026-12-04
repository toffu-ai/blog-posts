---
title: "LinkedIn Post Automation in 2026: What LinkedIn Allows, How Scheduling Works, and a Real AI Run"
seoTitle: "Automate LinkedIn Posts in 2026: Rules, Scheduling, Tools"
description: "How to automate LinkedIn posts without risking the account: what LinkedIn's User Agreement bans, the native scheduler's limits, what the API can post, and a real AI drafting run."
date: "2026-12-04"
image: "https://raw.githubusercontent.com/toffu-ai/blog-posts/main/images/linkedin-content-automation-hero.avif"
slug: "linkedin-content-automation-ai"
author: "Toffu Research"
---

*LinkedIn's rules checked on 4 December 2026 in the [User Agreement](https://www.linkedin.com/legal/user-agreement) (effective 3 November 2025), the [API Terms of Use](https://www.linkedin.com/legal/l/api-terms-of-use) and LinkedIn Help. Tool prices checked the same day on each vendor's pricing page.*

## The short answer

You can automate the publishing of LinkedIn posts. You cannot automate the engagement around them.

Scheduling is built into LinkedIn: a post on your profile can be set from 10 minutes to 3 months ahead, a Page post from 1 hour to 3 months ahead. Schedulers such as Buffer publish through LinkedIn's official API. What LinkedIn bans is software that drives its website for you (browser extensions, bots) and any automated likes, comments, shares, connection requests or messages.

For an agency the safe setup is: AI drafts, a person approves every post, a tool that uses the API publishes it at the chosen time, and a person handles the comments.

## What LinkedIn allows and what it bans

Section 8.2 of the [User Agreement](https://www.linkedin.com/legal/user-agreement) and the LinkedIn Help page on [prohibited software and extensions](https://www.linkedin.com/help/linkedin/answer/a1341387), boiled down to what a marketer does:

| Automated action | Allowed? | LinkedIn's words |
|---|---|---|
| Schedule a post in LinkedIn | Yes | Built in for profiles and Pages ([profile help](https://www.linkedin.com/help/linkedin/answer/a1347212), [Page help](https://www.linkedin.com/help/linkedin/answer/a1419179)) |
| Publish through an app that uses LinkedIn's API | Yes, within the API Terms | Apps post with the `w_member_social` or `w_organization_social` permission you grant ([Posts API docs](https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api)) |
| Browser extensions or bots that click through LinkedIn for you | No | No third-party software that will "scrape, modify the appearance of, or automate activity on LinkedIn's website" |
| Automated likes, comments, shares, reshares | No | "Use bots or other unauthorized automated methods to ... create, comment on, like, share, or re-share posts" |
| Automated connection requests and messages | No | Same clause: "add or download contacts, send or redirect messages" |
| Engagement pods, bought reactions | No | "Fake engagement", tools that "try to manipulate LinkedIn's content algorithms" |
| Sharing your login with a tool or a freelancer | No | No use of another's account "such as sharing log-in credentials or copying cookies" |
| Scraping profiles or posts | No | No software "to scrape or copy the Services, including profiles" |

The penalty is on the account, not the tool. LinkedIn says members who use these tools "risk having their accounts restricted or shut down", and its [automated activity page](https://www.linkedin.com/help/linkedin/answer/90586) tells a restricted member to disable the software first; the account is then re-enabled at the time given in the notice.

One line in the API Terms is worth knowing. Section 3.1 lists, among the things an app must not do, "use the Content or the APIs to automate posting on the LinkedIn Services". LinkedIn does not define it further. Our reading: a person writes or approves each post and picks its time; the software only delivers it. An app that writes and publishes posts with nobody in the loop is the pattern that line describes. Keep a human approval step and you stay on the right side of both documents.

## How scheduling works, natively and through the API

**In LinkedIn itself.** Click the clock icon in the post composer.

| | Personal profile | Company Page |
|---|---|---|
| Earliest | 10 minutes from now | 1 hour from now |
| Latest | 3 months ahead | 3 months ahead |
| Who can schedule | You | Super admins and content admins |
| Cannot be scheduled | Events, jobs | Events, multiple photos, reshares, polls, jobs, service posts |
| Bulk upload | No | No |

Sources: [Schedule posts](https://www.linkedin.com/help/linkedin/answer/a1347212), [Schedule a LinkedIn Page post](https://www.linkedin.com/help/linkedin/answer/a1419179), [Scheduled posts for Pages](https://www.linkedin.com/help/linkedin/answer/a548192). Page admins can edit, reschedule or delete posts other admins scheduled, and a scheduled Page post cannot be boosted with "Browse existing content" in Campaign Manager until it is live.

For one profile and one Page, the native scheduler is enough and free. It stops being enough when you run 10 client Pages: there is no shared calendar across Pages, no approval step for the client, and no bulk upload.

**Through the API.** LinkedIn's [Posts API](https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api) has no "publish at" field. A post can only be created as `PUBLISHED`. So every third-party scheduler stores your post and calls the API at the chosen minute. Two practical effects:

- If the tool is down or the LinkedIn connection expired at that minute, the post does not go out. Check the tool's failure alerts.
- The API can post more formats than the Page scheduler. Organic posts through the API support text, images, video, documents (the PDF "carousel"), articles, multi-image posts and polls. True carousel ads are sponsored-only.

## Which tools automate LinkedIn posts

| Tool | What it does on LinkedIn | Price (checked 4 Dec 2026) |
|---|---|---|
| LinkedIn's scheduler | Schedules one post at a time on a profile or Page, up to 3 months ahead | Free |
| [Buffer](https://buffer.com/pricing) | Schedules to LinkedIn profiles and Pages plus 10+ other networks; first-comment scheduling for LinkedIn on paid plans | Essentials $5 a month per channel, Team $10 a month per channel, billed yearly |
| [Typefully](https://typefully.com/linkedin) | Writes and schedules LinkedIn posts, cross-posts to X, Threads and Bluesky; has an API and an MCP server | See [pricing page](https://typefully.com/pricing) |
| n8n or Zapier | Publishes a LinkedIn post when something else happens (new blog post, new row in a sheet) | The tool's plan |
| Toffu | Drafts posts from your own content, shows them for approval, publishes to the connected profile or Page through LinkedIn's API | Toffu plan |

Avoid anything sold as "LinkedIn automation" that runs as a Chrome extension, asks for your LinkedIn password, or promises connection requests, auto-likes or auto-comments. That is the exact software LinkedIn's Help page names.

## A real run: one blog post into a week of LinkedIn posts

We gave Toffu one of our own public posts, [Google Ads negative keywords with AI](https://www.toffu.ai/blog/ai-automation-negative-keywords-google-ads), and this prompt on 4 December 2026:

```
Read our public blog post https://toffu.ai/blog/ai-automation-negative-keywords-google-ads .
Draft one week of LinkedIn company-page posts for Toffu (Mon, Wed, Fri) based only on facts in
that post. Rules: every number must appear in the post; no engagement bait ('comment YES'), no
tagging people; each post under 1,300 characters; first line under 150 characters so it shows
before 'see more'. For each draft give: the text, the source sentence for each number, character
count, and the best format (text, document/PDF carousel, or image) with one reason. Then check
each draft against LinkedIn's User Agreement section 8.2 and say what a human must still do.
DO NOT publish or schedule anything. Drafts only.
```

It loaded the brand voice saved in the workspace, read the page, counted characters with a script, and returned three drafts. Monday's, unedited:

```
We gave an AI 80 CRM keywords and asked it to build a negative keyword list.

It sorted them into 29 KEEP, 42 NEGATIVE and 9 CHECK in under a minute.

The sorting was right on almost every line. The trouble was elsewhere.

Its own list had a negative that blocked buyers it had told us to protect. It proposed "free"
as a phrase negative while warning that "free" would block "crm free trial". With one word,
phrase and broad act the same.

AI is good at reading a long list of searches and sorting them. It is bad at match types,
levels, and knowing which words your buyers also use.

So the setup is simple: AI drafts, you approve every negative.

Full run, line by line, on the Toffu blog.
```

The week, as Toffu laid it out:

| Day | First line | Chars | Format it chose | Its reason |
|---|---|---|---|---|
| Mon | We gave an AI 80 CRM keywords and asked it to build a negative keyword list. | 692 | Image | One stat card ("29 / 42 / 9") reads at a glance |
| Wed | Keyword Planner shows exactly 201,000 searches for three different keywords. | 590 | Text | A short, surprising fact needs no design |
| Fri | A negative keyword you add after launch should come from the search terms report, not a guess. | 712 | PDF carousel | A three-step list, one slide per step |

What we checked before using it:

1. **Every number traces to the source.** 80 keywords, 29/42/9, "under a minute", the three keywords at 201,000, the 16 competitor brands and the "78 ideas over 80 rows" slip in Wednesday's post, the 40 searches in Friday's: each is a sentence in the negative keywords post. Toffu listed the source sentence for each, which made this a two-minute check.
2. **It removed its own engagement bait.** Its first Wednesday draft ended on a question ("Which have you hit…"). It cut the question "so it can't read as engagement bait", in its words. The counts above are re-measured: 692, 590 and 712 characters, first lines of 76, 76 and 94.
3. **One reason was a habit, not a fact.** For Friday's carousel it added that carousels "keep them on the post longer". Nothing in the prompt or the source supports that. A model fills gaps with platform folklore; strike any claim about reach or the algorithm that has no source.
4. **It was honest about the rules check.** It checked the drafts against section 8.2 "as I know it" and said it did not re-read the live agreement. We did (quoted above). Its verdict holds: plain posts, no automated reactions, no pods.
5. **Its human to-do list was the useful part.** Approve and publish each post, answer comments yourself, recheck numbers against the live page, make the Monday image and the Friday slides. It did not generate the visuals, and said so.

Nothing was published or scheduled, and the session was deleted after the run.

## How to automate LinkedIn posts, step by step

1. **Decide what is automated.** Drafting and publishing at a set time: yes. Comments, reactions, connection requests and messages: a person.
2. **Pick a tool that uses LinkedIn's API.** If it asks for your LinkedIn password, installs a browser extension or promises engagement, it does not.
3. **Get the right Page role.** The person who connects a client's Page needs super admin or content admin on it. Ask the client to add you; never log in as them.
4. **Write a week at a time from real material.** A blog post, a webinar, a case study the client approved. One idea per post, the hook in the first line.
5. **Approve every post.** Read each draft against its source. Check every number, every name, every claim about reach.
6. **Schedule inside the window.** Up to 3 months ahead natively; check how your tool reports a failed publish.
7. **Keep a person on the comments.** Comments and reactions are where LinkedIn bans automation outright, and where your audience notices a bot.

## How Toffu does it

Toffu is an AI marketing agent for agencies. On LinkedIn it works on the profile or Page you connect:

- **Draft from your own material.** Give it a URL, a doc or a brief. It writes in the brand voice saved in the workspace and lists the source of each number, like the run above.
- **Approve, then publish through the API.** When you ask it to post, it shows the post for your approval first (the default for every write action). On approval it publishes to the connected Page through LinkedIn's Posts API, or to your profile with the member posting permission. It does not drive the LinkedIn website.
- **Schedule the drafting.** A [scheduled task](https://toffu.ai/academy/scheduled-tasks) such as "every Monday, draft this week's three LinkedIn posts from our latest blog post and send them to me" puts drafts in front of you on a fixed day.
- **Read what worked.** It reads impressions, reactions and comments per post on the connected account, so next week's topics follow last week's results.

See [Toffu's LinkedIn tool page](https://toffu.ai/tools/linkedin) and the [social media guide](https://toffu.ai/academy/social-media).

## FAQ

### Is LinkedIn automation allowed?

Scheduling and publishing posts through LinkedIn's own scheduler or an app that uses LinkedIn's API is allowed. Bots and browser extensions that automate activity on the LinkedIn website are not, and neither are automated likes, comments, shares, connection requests or messages (User Agreement, section 8.2).

### Can I automate LinkedIn posts for free?

Yes. LinkedIn's built-in scheduler is free and schedules profile posts from 10 minutes to 3 months ahead and Page posts from 1 hour to 3 months ahead. It schedules one post at a time and has no bulk upload.

### How do I automate posting on a LinkedIn company page?

Be a super admin or content admin of the Page. Then either schedule in the Page's own composer, or connect the Page to a scheduler that uses LinkedIn's API (the app needs the `w_organization_social` permission). Polls, multiple photos, reshares and events cannot be scheduled natively on a Page.

### Can AI write and post on LinkedIn for me?

AI can write the drafts. Keep a person approving each post before it goes out: LinkedIn's API Terms bar apps from using the API "to automate posting", and an unreviewed AI post with a wrong number is a client problem anyway.

### Will LinkedIn restrict my account for using a scheduler?

Not for a scheduler that publishes through LinkedIn's API. Restrictions hit accounts that use third-party software that scrapes or automates activity on the website. LinkedIn asks you to disable that software, then re-enables the account at the time given in the notice.

### Can I schedule a LinkedIn post more than 3 months ahead?

Not in LinkedIn's scheduler. A third-party tool can hold a post longer because it publishes through the API at the chosen time, but the LinkedIn connection must still be valid on that day.

### Can I automate LinkedIn comments or likes?

No. Section 8.2 bans automated methods to "comment on, like, share, or re-share posts". Engagement pods and bought reactions also count as fake engagement.
