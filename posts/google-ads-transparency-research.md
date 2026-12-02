---
title: "Google Ads Transparency Center: How to See Any Competitor's Google Ads, and What It Hides"
seoTitle: "Google Ads Transparency Center: Find Competitor Ads (2026)"
description: "How to use the Google Ads Transparency Center to see a competitor's Google ads, the 4 traps that skew what you see, and how to export the data. Checked 1 Dec 2026."
date: "2026-12-01"
image: "https://raw.githubusercontent.com/toffu-ai/blog-posts/main/images/google-ads-transparency-research-hero.avif"
slug: "google-ads-transparency-research"
author: "Toffu Research"
---

*Checked on 1 December 2026 on [adstransparency.google.com](https://adstransparency.google.com/) and Google's [Ads transparency help page](https://support.google.com/adspolicy/answer/13733850). Every screenshot below is from that day.*

## The short answer

The **Google Ads Transparency Center** ([adstransparency.google.com](https://adstransparency.google.com/)) is Google's free, public library of the ads that advertisers ran on Google. Type a brand or a website, pick a country, and you see their Search, YouTube and Display ads. No login, no Google Ads account.

It shows **what** a competitor runs. It does not show spend, clicks, impressions or the keywords they bid on, except for extra fields on ads served in the EU and a few nearby countries. Use it to read messaging, formats and how long an ad has run. Use [Auction insights](https://support.google.com/google-ads/answer/2579754) in your own Google Ads account for who you actually compete with in auctions.

## What the Transparency Center shows

Google [launched it on 29 March 2023](https://blog.google/innovation-and-ai/technology/ads/announcing-the-launch-of-the-new-ads-transparency-center/). Google's [help page](https://support.google.com/adspolicy/answer/13733850) calls it "a searchable repository of advertisers and the ads they've served on Google platforms like Search, Display, Gmail, and YouTube".

| What you see | Where | Notes |
|---|---|---|
| Advertiser name and location | Every advertiser | Verified advertisers show their legal or trademark name. Unverified ones show their payments profile name |
| Verified or unverified badge | Every advertiser | Both kinds appear. Unverified advertisers are not hidden |
| The ad creative | Every ad | Text ads render as the search ad. Video and image ads show the creative |
| Last shown date and format | Every ad | The US ad page shows only these two fields |
| Targeting, number of recipients, subject label | Ads served in the EEA and Türkiye | 31 countries listed on Google's help page |
| Political ad spend and targeting | Election ads | Separate [political ads report](https://adstransparency.google.com/political) |
| Spend, clicks, impressions, keywords | Nowhere for commercial ads | Not on any page |

One correction to a common claim: older guides, including an earlier version of this post, said unverified advertisers do not appear. Google's help page says the Center includes "advertisers who have not yet undergone or completed the advertiser verification program". They appear with an "Unverified" badge.

## How to find a competitor's Google ads, step by step

1. Open [adstransparency.google.com](https://adstransparency.google.com/).
2. Set the country in the top right (for example "Ads In United States"). The default can be "anywhere".
3. **Search the website, not the brand name.** Type `asana.com`, not "Asana". The reason is trap 2 below.
4. Use the three filters above the results: date ("Any time" by default), platform and format.
5. Click an ad to open its page. Note the "Last shown" date. Change the country on that page to see if the ad ran elsewhere.
6. Click "See more ads by this advertiser" to leave the domain view and see one account only.

![Google Ads Transparency Center domain search for asana.com in the United States: about 2K ads, with date, platform and format filters and a note that the domain includes results for multiple advertiser accounts](https://raw.githubusercontent.com/toffu-ai/blog-posts/main/images/google-ads-transparency-asana-domain.png)

*A domain search for asana.com, United States, 1 Dec 2026: "~2K ads". The same search showed ~7K ads for monday.com and ~5K for clickup.com.*

## Four traps that skew what you see

We pulled the Google ads of three project-management brands on 1 December 2026: monday.com, Asana and ClickUp. These four things changed the numbers more than anything else.

### 1. A domain search mixes several advertisers

The domain page says it plainly: "This domain includes results for multiple advertiser accounts with ads pointing to this domain." Resellers, affiliates and look-alike accounts that link to the brand's site land in the same count. In our pull, the ads pointing to monday.com came from **19 different advertiser names**. Asana and ClickUp had 2 each. Before you count a competitor's ads, filter to their own account.

### 2. The account name is often the legal name

ClickUp's ads run under **"Mango Technologies, Inc."**, the company's legal name. A search for "ClickUp" in the advertiser box can miss it. The website search finds it at once. This is why step 3 says to search the domain.

### 3. The US ad page hides the start date

On a US ad page you get "Last shown" and "Format". There is no "first shown" date, so you cannot see how long an ad has run. The underlying data does have it: third-party APIs that read the Transparency Center return a first-shown and a last-shown date for each ad. That is how we found the ad below.

![monday.com LTD text ad in the Google Ads Transparency Center: Project Management Templates, Plan, Track, Manage and Collaborate Using the Top Templates Teams Love. Try for Free. Last shown Nov 30, 2026, format Text](https://raw.githubusercontent.com/toffu-ai/blog-posts/main/images/google-ads-transparency-monday-ad.png)

*This monday.com search ad was first shown on or before 25 October 2021 (the earliest date in the data) and was still running on 30 November 2026. An ad that a brand keeps for five years is an ad that works for them. Start your research with those, not with the newest ads.*

### 4. "~2K ads" is a rounded count of everything, ever

With the date filter on "Any time", the count includes ads that stopped years ago. Set the date filter to the last 30 days before you compare competitors. Even then, Google rounds the number.

## What it cannot tell you, and where to get it instead

| You want | The Transparency Center | Where to get it |
|---|---|---|
| Who you compete with in your auctions | No | [Auction insights](https://support.google.com/google-ads/answer/2579754) in your Google Ads account |
| Their keywords | No | Search the terms yourself, or a paid keyword tool |
| Their spend or results | No (commercial ads) | Nowhere public. Treat any tool's "estimated spend" as a guess |
| Which ad variant is the winner | No | Ad longevity is the best public signal (trap 3) |
| Their Meta ads | No | The [Meta Ad Library](https://toffu.ai/blog/meta-ad-library-competitor-research) |

## Is there a Google Ads Transparency Center API?

Partly. Google's help page says it "provides API access to data about ads served in the EEA". For ads outside the EEA, Google gives API access only to regulators and self-regulatory organizations.

There is also a public BigQuery table, `bigquery-public-data.google_ads_transparency_center.creative_stats`. Check it before you rely on it: one user [reported on Stack Overflow](https://stackoverflow.com/questions/79328152/querying-public-google-ads-transparency-center-bq-table-doesnt-show-all-the-nee) that it held 3 creatives for an advertiser that shows about 200 in the web interface.

So most people who need the data in a spreadsheet use a scraper API:

- **SearchAPI** and **SerpApi** each have a Transparency Center endpoint ([SearchAPI docs](https://www.searchapi.io/docs/google-ads-transparency-center-api), [SerpApi docs](https://serpapi.com/google-ads-transparency-center-api)). You search by domain or advertiser ID, filter by region, platform, format and date, and get JSON with first- and last-shown dates.
- **Apify** lists many community scrapers for it ([search Apify for "Google Ads Transparency"](https://apify.com/store?search=google%20ads%20transparency)). Quality and upkeep vary by author.
- Browser extensions that export the page to CSV exist on the Chrome Web Store.

Read the [Transparency Center terms of service](https://adstransparency.google.com/terms) before you build anything on scraped data.

## How Toffu does it

[Toffu](https://toffu.ai/) reads the Transparency Center through SearchAPI. You ask in plain English. It pulls the ads for each domain or advertiser ID and runs a script over the rows. Here is the real run behind the numbers in this post:

![Toffu run comparing the Google ads of monday.com, asana.com and clickup.com: ads returned, text video and image split, new creatives in the last 30 days, oldest running ad and advertiser accounts per domain, plus five takeaways for an agency](https://raw.githubusercontent.com/toffu-ai/blog-posts/main/images/google-ads-transparency-toffu-run.png)

What the run found that the web interface does not show you at a glance:

- **Asana is a search-text advertiser.** 963 of its 1,000 ads were text. monday.com (487 video) and ClickUp (401 video) put a large share into video, so a search-only plan against them meets only part of their activity.
- **monday.com tests the most.** 94 ads first shown in the last 30 days, against 45 for Asana and 2 for ClickUp.
- **The oldest ads are the ones to study.** Several text ads from each brand have run for 3.5 to 5 years.

Know the limits before you use it:

- Toffu's Transparency Center tool takes a domain or an advertiser ID. It has no region filter, so it returns ads shown in any country. Toffu said so at the top of its answer.
- It reads the ads shown in the last 30 days, up to 1,000 per domain. All three brands hit that cap, so the counts are a sample, not a total.

The useful part for an agency is the repeat. Ask Toffu to run the same comparison every Monday as a [scheduled task](https://toffu.ai/academy/scheduled-tasks) and to list only the ads that are new since last week. For the wider picture, see [competitor analysis with Toffu](https://toffu.ai/use-cases/competitor-analysis).

## FAQ

### Is the Google Ads Transparency Center free?

Yes. Anyone can use it at [adstransparency.google.com](https://adstransparency.google.com/) without a Google account.

### Can I see how much a competitor spends on Google Ads?

No, not for commercial ads. The Transparency Center shows spend only in the political ads report. Third-party "spend estimates" are models, not Google data.

### Can I see which keywords a competitor bids on?

No. The Transparency Center shows the ad, not the keywords or search terms that triggered it.

### Why can't I find a competitor by name?

Advertisers appear under their verified legal or trademark name, or their payments profile name, which can differ from the brand. Search their website instead: ClickUp's ads, for example, run under "Mango Technologies, Inc."

### How far back does the Transparency Center go?

Far enough to be useful. The oldest still-running ads in our pull had first-shown dates in October 2021, before the Center launched in March 2023. The date filter's default is "Any time".

### Is there a Google Ads library like the Meta Ad Library?

Yes, this is it. The Transparency Center is Google's equivalent of the [Meta Ad Library](https://toffu.ai/blog/meta-ad-library-competitor-research). Meta's library shows Facebook and Instagram ads. Google's shows Search, YouTube, Display and other Google surfaces.
