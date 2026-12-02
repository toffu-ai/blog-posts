---
title: "Google Ads Negative Keywords with AI: A Real 80-Keyword Run, and the Mistakes to Catch"
seoTitle: "Google Ads Negative Keywords with AI: A Real List (2026)"
description: "How to build Google Ads negative keywords with AI: a real Keyword Planner run on 80 CRM keywords, the AI's mistakes, match types, levels and limits. Dec 2026."
date: "2026-12-02"
image: "https://raw.githubusercontent.com/toffu-ai/blog-posts/main/images/ai-automation-negative-keywords-google-ads-hero.avif"
slug: "ai-automation-negative-keywords-google-ads"
author: "Toffu Research"
---

*Google Ads rules and limits checked on 2 December 2026 in the Google Ads Help Center (links in each section). The keyword data is a real Google Keyword Planner pull from the same day, United States, English.*

## The short answer

AI is good at one part of negative keywords: reading a long list of searches and sorting them into "buyer", "not a buyer" and "not sure". It is bad at the part that costs money: choosing the match type and the level, and knowing which words your buyers also use. So the working setup is:

1. **Before launch**, give the AI your Keyword Planner ideas and a one-line description of what you sell. It drafts the first negative list.
2. **After launch**, give it the search terms report every week. It flags terms that spent and did not convert, and the words that repeat across them.
3. **You approve** every negative, and you check each one against the match-type rules below. In our test, the AI's own list contained a negative that blocked buyers it had told us to protect.

The rest of this post shows that run, line by line.

## The real run: 80 CRM keywords, classified

We asked [Toffu](https://toffu.ai/) to act as a PPC specialist for a made-up advertiser that sells a paid CRM subscription to small sales teams. This is the prompt, word for word:

```
Use Google Keyword Planner (generate keyword ideas, United States, English)
for the seed keywords 'crm software' and 'crm for small business'. Ask for up
to 80 ideas with a minimum volume of 50. Then act as a PPC specialist building
a pre-launch negative keyword list for an advertiser that sells a paid CRM
subscription to small sales teams. Classify every idea as KEEP, NEGATIVE or
CHECK. For each NEGATIVE give the negative keyword to add, its match type and
where it belongs (account-level list, shared list, or campaign). [...]
Do not change any Google Ads account. Read only.
```

Toffu called Keyword Planner once and classified 80 keywords: **29 KEEP, 42 NEGATIVE, 9 CHECK**. The run took under a minute. Here is an excerpt of its table, with the real monthly US volumes:

| Keyword | Monthly searches | Toffu's call | Negative it proposed |
|---|---|---|---|
| crm software | 201,000 | KEEP | |
| crm system | 33,100 | KEEP | |
| best crm for small business | 3,600 | KEEP | |
| sales crm software | 1,900 | KEEP | |
| crm database | 2,400 | CHECK | |
| cheap crm | 480 | CHECK | |
| affinity crm | 1,600 | CHECK | |
| free crm | 4,400 | NEGATIVE | `free`, phrase, account-level list |
| hubspot free crm | 2,400 | NEGATIVE | `free`, phrase, account-level list |
| open source crm | 1,900 | NEGATIVE | `open source`, phrase, account-level list |
| real estate crm | 4,400 | NEGATIVE | `real estate`, phrase, shared list |
| recruitment crm | 2,400 | NEGATIVE | `recruitment`, phrase, shared list |
| mortgage crm | 590 | NEGATIVE | `mortgage`, phrase, shared list |
| jobber software | 1,300 | NEGATIVE | `jobber`, exact, shared list |
| hubspot crm | 27,100 | NEGATIVE | `hubspot`, broad, shared list |
| monday crm | 6,600 | NEGATIVE | `monday`, broad, shared list |
| zoho crm pricing | 1,900 | NEGATIVE | `zoho`, broad, shared list |
| ms dynamics | 12,100 | NEGATIVE | `dynamics`, phrase, shared list |

The CHECK calls were sensible. "cheap crm" stayed open "because small teams shop on price". "affinity crm" stayed open because Affinity is a competitor but serves a different buyer. It also listed the naive negatives that would block buyers: `software` ("it would block almost all of the KEEP list"), `simple` ("simple crm" is a buyer) and broad `monday` (it would also block "crm demo monday").

## Five things we corrected before using the list

This is the part no generator does for you. Each point is a real issue in the run above.

### 1. A one-word phrase negative is the same as broad

Toffu proposed `free` as a **phrase** negative, and in the same answer it warned that broad `free` would block "crm free trial". Both are true, and they contradict each other. A phrase negative blocks any search that contains its words in that order. With one word, that is every search containing "free", so "crm free trial" is blocked too. If free-trial searches are buyers for you, add `free crm` and `best free crm` as phrase negatives instead, or keep the trial searches as CHECK until you see the search terms.

### 2. Keyword Planner volumes are grouped, not additive

Three different keywords show exactly 201,000 searches: "crm software", "customer relationship management software" and "crm programs". Keyword Planner reports close variants as one group, so the three numbers are the same searches counted three times. Never add volumes from an ideas list to estimate the size of what you block.

### 3. Keyword Planner returns almost no junk intent

Toffu said it plainly: Keyword Planner "returned no ideas" for jobs, logins or definitions, so it had no volumes for them. It then suggested standard terms (`jobs`, `salary`, `login`, `what is`, `tutorial`) and labelled them "not from this data". That is the right behaviour, and it shows the limit of a pre-launch list. The searches that waste money after launch, such as job seekers and existing users of another tool, come from the search terms report, not from Keyword Planner.

### 4. Competitor negatives are a strategy decision

Toffu put 16 competitor brands on one shared list. That is correct only if you will not bid on competitors. If a conquesting campaign is on the plan, attach the list to the non-brand campaigns only, which Toffu also said. Decide this before launch, not after the list is live.

### 5. A vertical negative removes a market

`real estate`, `recruitment` and `mortgage` are good negatives for a generic sales CRM. They are wrong if a real-estate sales team is a buyer you want. Toffu noted that "crm for real estate sales team" would be blocked. Keep vertical negatives on a shared list you can detach in one click, not in the campaign.

Smaller notes: the summary line said "78 ideas" while the table had 80 rows. Count the rows yourself before you report a number to a client.

## How negative match types really work

Most mistakes come from treating negative match types like positive ones. Google's [negative keywords help page](https://support.google.com/google-ads/answer/2453972?hl=en) is clear on two points:

- **Negatives do not match close variants.** "Negative keywords won't match to close variants or other expansions." If you exclude broad `flowers`, a search for "red flower" can still show your ad. Add singular, plural and synonyms yourself.
- **Casing and misspellings are covered.** Google says negatives "automatically account for casing and misspellings".

Google's own example, negative keyword `running shoes`:

| Search | Negative broad | Negative phrase | Negative exact |
|---|---|---|---|
| running shoes | blocked | blocked | blocked |
| blue running shoes | blocked | blocked | shows |
| shoes running | blocked | shows | shows |
| running shoe | shows | shows | shows |
| blue tennis shoes | shows | shows | shows |

Read the last two rows twice. "running shoe" shows in all three columns, because the singular is a different word for a negative.

## Where each negative belongs

| Level | Use it for | Limit (Google) |
|---|---|---|
| Ad group | Routing: stop one ad group from taking another's searches | Not listed separately |
| Campaign | Terms wrong for this campaign only | 10,000 negatives per campaign |
| Shared negative list | Themes you reuse: competitors, wrong verticals | 5,000 keywords per list; 20 lists per account |
| Account-level list | Terms never right for any campaign: jobs, adult, "free" if you have no free plan | 1,000 per account |

Limits are from Google's [account limits page](https://support.google.com/google-ads/answer/6372658?hl=en) and [account-level negative keywords page](https://support.google.com/google-ads/answer/11396330?hl=en). The account-level list applies to the search and shopping inventory of Search, Performance Max, App, Shopping, Smart and Local campaigns. Display and Video campaigns consider at most 1,000 negatives.

One audit trap: negatives live on three separate levels (ad group, campaign and shared lists, plus the account list). A script or an AI that reads one level and says "this campaign has almost no negatives" is wrong. Toffu's Google Ads negative-keyword tool reads ad group, campaign and shared lists by default, and it tells the model so when a hand-written query reads only one level.

## After launch: the weekly search terms review

The search terms report is the real source of negatives. Three facts change how you read it:

- **It hides some searches.** Google: "Some search terms that don't have enough query activity are omitted from the search terms report in order to keep with our standards on data privacy" ([search terms report](https://support.google.com/google-ads/answer/2472708?hl=en)). The cost of those searches is still in your totals. You cannot exclude what you cannot see, so look for the repeated words across the terms you can see.
- **Repeated words beat single terms.** One search for "crm software jobs remote" costs little. The word "jobs" across 40 searches is a pattern. Ask the AI for the words that repeat across terms with spend and no conversions (an n-gram list), not only for the terms themselves.
- **Check against converting terms before you add.** A negative that matches a converting search is the expensive mistake. Ask for a "too close to a converter" group, and read it yourself.

## Performance Max and AI Max

- **Performance Max** accepts campaign-level negative keywords. Google [raised the limit](https://support.google.com/google-ads/answer/16127398?hl=en) from 100 to 10,000 per campaign. Google's [Performance Max guidance](https://support.google.com/google-ads/answer/16668865?hl=en) says to use them "only for essential brand safety needs or to block completely irrelevant terms", and to use **brand exclusions**, not negatives, to keep your own brand out.
- **AI Max for Search** respects negatives. Google's [AI Max page](https://support.google.com/google-ads/answer/15910187?hl=en) says: "To block unwanted queries, use negative keywords (at the account, campaign, or ad group level), apply campaign level brand exclusions, or turn off Search term matching for specific ad groups." With looser matching, the weekly review matters more, not less.

## Negative keyword generators vs. an AI that reads your account

Free generators, such as [WordStream's Free Negative Keyword Tool](https://www.wordstream.com/negative-keywords), take a broad term and an industry and return a starting list. That is a fine first hour: `free`, `jobs`, `diy`, `course`. They cannot know your product, your converting searches or your plan for competitors, so every point in the "five things we corrected" section above is still yours to check.

An AI connected to the account starts from the searches you paid for. The value is speed on the sorting, not judgment on the edge cases. In our run, the sorting of 80 keywords was right on almost every line, and the single-word `free` mistake is what a person still has to catch.

## How Toffu does it

[Toffu](https://toffu.ai/) connects to Google Ads and reads Keyword Planner ideas, the search terms report and the negatives on every level. You ask in plain English, as in the prompt above. For the weekly review, set it up once as a [scheduled task](https://toffu.ai/academy/scheduled-tasks): "Every Monday, read last week's search terms for all search campaigns, list terms with cost and no conversions, the words that repeat across them, and the terms too close to a converting search. Propose negatives with match type and level."

Toffu proposes the negatives. By default, a change to the account comes to you as an approval card, so nothing goes live until you approve it. For the wider account check, see [Google Ads automation tools compared](https://toffu.ai/blog/google-ads-automation-platforms).

## FAQ

### How do I automate negative keywords in Google Ads?

Use a weekly review that reads the search terms report, flags terms with spend and no conversions, and proposes negatives for you to approve. You can do it with a Google Ads script, a third-party tool, or an AI agent connected to the account. Keep the final add manual or behind an approval step: an automatic negative that matches a converting search blocks sales.

### Can AI add negative keywords automatically?

It can, but it should not add them without review. In our real run, the AI proposed a one-word phrase negative (`free`) that would also block "crm free trial" searches, a case it had warned about itself. Let AI sort and draft. Approve each negative.

### How many negative keywords can I add in Google Ads?

10,000 per campaign, 5,000 per shared negative list, 20 shared lists per account, and 1,000 on the account-level list. Display and Video campaigns consider up to 1,000. Source: Google's [account limits page](https://support.google.com/google-ads/answer/6372658?hl=en).

### Do negative keywords block plurals and misspellings?

Misspellings and casing: yes, Google handles them. Plurals, singulars and synonyms: no. Negatives do not match close variants, so add "shoe" and "shoes" separately.

### Should I add competitor names as negative keywords?

Only if you will not bid on competitors. Put them on one shared list, and attach it to the campaigns that should never show for those names. If you run a conquesting campaign, leave the list off that campaign.

### Do negative keywords work in Performance Max?

Yes. Performance Max takes up to 10,000 campaign-level negative keywords, and the account-level list applies to it too. Google recommends brand exclusions, not negatives, for blocking brand searches.
