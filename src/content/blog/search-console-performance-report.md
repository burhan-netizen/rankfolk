---
title: "Google Search Console Performance Report Explained for Small Business Owners"
seoTitle: "Google Search Console Performance Report Explained"
description: "What every number, tab and filter in the Search Console Performance report means, plus a 15-minute monthly routine for small business owners."
coverTitle: "Performance report explained"
pubDate: 2026-12-07
category: tools
tags: ["google search console", "performance report", "seo basics", "seo tools"]
---

The **Performance report** in Google Search Console shows how your website does in Google Search: how often you appeared (**impressions**), how often people clicked through (**clicks**), the percentage who clicked (**CTR**) and roughly where you ranked (**average position**). Below the chart, tabs break those numbers down by **search query, page, country, device, search appearance and date**, so you can see exactly which searches and pages bring you visitors.

For a small business, the report answers three practical questions: *What are people typing into Google to find me? Which of my pages are working? Is my search traffic going up or down?* This guide explains every part of the report in plain English, then gives you a simple 15-minute routine to run once a month.

If you haven't set up Search Console yet, follow our [Search Console setup guide](/blog/how-to-set-up-google-search-console/) first. Data usually starts showing within a few days.

## Where to find the Performance report

Open [Google Search Console](https://search.google.com/search-console), choose your website, and select **Performance** in the left menu, then **Search results**. (You may also see separate reports for **Discover** and **Google News**. Most local service businesses can ignore those.)

By default, the report shows the **last three months** of click and impression data for web searches ([Google's overview](https://support.google.com/webmasters/answer/7576553)).

## The four numbers at the top

The colored boxes above the chart are the four metrics. Click a box to show or hide it on the chart. Turn on all four when you're getting started.

| Metric | What it means | What to look for |
| --- | --- | --- |
| Total clicks | Times someone clicked from Google Search to your site | The trend over months, not single days |
| Total impressions | Times your site appeared in search results | Growing impressions mean Google is showing you for more searches |
| Average CTR | Clicks divided by impressions | Low CTR on good positions usually means a weak title or description |
| Average position | The average position of your topmost result, where 1 is the top | Moving closer to 1 over time |

A few details that trip people up:

- **The chart counts your whole site once per search.** If two of your pages show up for the same search, the chart counts that as one impression and reports your higher position. The table can count each page separately, which is why totals sometimes don't match ([how Google counts the data](https://support.google.com/webmasters/answer/17011364)).
- **Average position is an average.** Your rank changes with the searcher's location, device and history. Google itself recommends focusing more on trends in impressions and clicks than on position alone ([Google's common tasks guide](https://support.google.com/webmasters/answer/17010961)).
- **Clicks only count visits to your website.** Calls and direction requests from your Google Business Profile don't show up here.

For a deeper look at the gap between impressions and clicks, read [why you might have impressions but no clicks](/blog/impressions-but-no-clicks/).

## The filters: search type, date and more

The row of filters above the chart controls what the whole report shows.

### Search type

Choose which kind of Google search to look at ([Google's overview](https://support.google.com/webmasters/answer/7576553)):

- **Web: text-based:** normal searches typed into the Google search bar. This is the one most businesses care about.
- **Web: multimodal:** searches made with images, such as Google Lens or Circle to Search. Query data isn't available for this type.
- **Image, Video and News:** traffic from those tabs in Google Search.

### Date range

Choose a preset like the last 28 days or 3 months, or set your own dates. The menu goes back up to 16 months. There's also a **24-hour view** that shows hourly data, which is handy after you launch a new page.

Two things to know about dates:

- **Daily data uses Pacific Time**, except in the 24-hour view, which uses your local time. If you're in London or Sydney, your "days" won't match your other tools exactly ([dimensions and dates](https://support.google.com/webmasters/answer/17011259)).
- **The newest data is preliminary.** It's shown as a dotted line and can change. Google says collected data is usually available in 2 to 3 days ([data discrepancies](https://support.google.com/webmasters/answer/17010575)).

You can also switch the chart between **daily, weekly and monthly** views. Weekly or monthly smooths out weekend dips, which makes the real trend easier to see.

### Add filter

Select **+ Add filter** to narrow the report to a specific query, page, country, device or search appearance. You can also click any row in the table to filter by it instantly. For example, filter by **Country: United States** and **Device: Mobile** to see how you do with phone searchers in your market.

### Branded vs non-branded queries

Larger sites may see a **Branded / Non-branded** option in the query filter. Google uses an AI-assisted system to separate searches for your business name (including typos) from everything else ([Google's announcement](https://developers.google.com/search/blog/2025/11/search-console-branded-filter)). Non-branded searches show how *new* customers find you.

It isn't available for every site. Google says it needs enough impressions, and it doesn't work for sub-properties like a single folder. Many small sites won't see it yet. If you don't, a "Queries not containing" filter with your business name does a similar job.

## The tabs below the chart

The table below the chart breaks your data down by one **dimension** at a time.

| Tab | What it shows | Best use for a small business |
| --- | --- | --- |
| Queries | The searches that showed your site | Learn the words customers actually use |
| Pages | Which of your pages appeared and got clicks | See which service pages work and which don't |
| Countries | Where searchers were | Spot traffic from countries you don't serve |
| Devices | Desktop, mobile or tablet | Check how much of your search traffic is mobile |
| Search appearance | Special result types, like review snippets or videos | Usually only relevant if you use structured data |
| Dates | The numbers day by day, week by week or month by month | Pinpoint when a drop or jump started |

### Queries

This is the most useful tab. Sort by **Impressions** to see what you appear for most, or by **Clicks** to see what actually brings visitors.

Don't worry if the rows don't add up to the total at the top. Google hides rare searches to protect privacy (called **anonymized queries**), and the table shows a maximum of 1,000 rows ([Google's explanation](https://support.google.com/webmasters/answer/17010575)).

### Pages

Sort by **Clicks** to find your best pages. Click a page, then switch back to the **Queries** tab, to see exactly which searches that page appears for. This is the quickest way to check whether your "emergency plumber" page is really showing up for emergency searches.

Data is credited to each page's **canonical** URL, the version Google treats as the main one. You can check a page's canonical with the URL Inspection tool.

## How to compare two time periods

Comparing is how you find out whether your changes worked.

1. Click the **date** filter.
2. Choose the **Compare** tab.
3. Pick two periods, such as "Last 3 months" vs "Previous period", or the same months last year.
4. Click **Apply**.

The table now shows a **Difference** column. Sort by it to find the queries or pages that gained or lost the most. You can also compare two countries, two devices or two search types, but only one comparison at a time ([filtering and comparison](https://support.google.com/webmasters/answer/17011165)).

For seasonal businesses, compare the same months **year over year**. A roofer's spring and a furnace company's winter will always look better than the months before them. If you're in HVAC, our guide to [getting more furnace repair calls in winter](/blog/more-furnace-repair-calls/) shows how seasonal patterns play out in search.

## A 15-minute monthly routine

You don't need to live in this report. Once a month is plenty for most small businesses.

| Step | Where | What you're checking |
| --- | --- | --- |
| 1 | Chart, last 3 months vs previous period | Are clicks and impressions trending up, flat or down? |
| 2 | Queries tab, sorted by impressions | Are these the searches you want to be found for? |
| 3 | Queries with position 8 to 20 | Searches you're close to ranking well for. Improve the page that shows for them |
| 4 | Pages tab, sorted by clicks | Which service pages earn visits, and which get none? |
| 5 | Pages with lots of impressions but low CTR | Rewrite those titles and descriptions |
| 6 | Countries tab | Is most traffic from the places you serve? |

**A tip from client work:** before changing anything, we export the Queries and Pages tables with the **Export** button and save them with the date. Search Console only keeps 16 months of data, and a dated export makes before-and-after comparisons much easier when you look back six months later.

When you rewrite a title, preview it first in our free [meta title checker](/tools/google-search-preview/) to see where Google is likely to cut it off. To double-check positions for your most important searches in a specific country, try the free [Google rank checker](/tools/google-rank-checker/).

## Common questions about the numbers

### Why doesn't Search Console match Google Analytics?

They measure different things. Search Console counts clicks from Google Search results. Analytics counts sessions on your site, only for visitors whose browsers run its tracking code. Time zones, privacy filtering and processing also differ, so the numbers will never line up exactly ([Google's explanation](https://support.google.com/webmasters/answer/17010575)).

### Why do I see a search in the report but can't find myself on Google?

Search results depend on location, device, time and search history. You might have appeared for someone in another town or on another device. Treat the query list as "searches where Google showed me", not "searches where I always rank".

### Does the report include AI Overviews and AI Mode?

Yes. Links in AI Overviews and AI Mode are counted in the normal Performance data, using the same rules for impressions and clicks ([Google's help page](https://support.google.com/webmasters/answer/7042828)). See our guide to [Google AI Overviews and AI Mode](/blog/google-ai-overviews-small-business/) for what that means for your business.

### What is a good average position?

Positions 1 to 10 are roughly page one, but treat it as a trend, not a score. A falling number (moving toward 1) on your key service searches is what matters.

### How often should I check the Performance report?

Monthly is enough for most small businesses. Check sooner after a website redesign, a domain change or a sudden drop in calls. Our [guide to how long SEO takes](/blog/how-long-does-seo-take/) explains how long changes usually need before they show.

## Summary checklist

- [ ] Opened Performance, then Search results, with all four metrics turned on
- [ ] Search type set to Web, date range set to the last 3 months
- [ ] Checked the trend with weekly or monthly granularity
- [ ] Reviewed top queries: are they searches real customers use?
- [ ] Found queries in positions 8 to 20 and noted the pages to improve
- [ ] Found pages with high impressions and low CTR, and rewrote their titles
- [ ] Compared with the previous period (or the same months last year)
- [ ] Exported and saved the data with today's date

The Performance report looks busy at first, but you only need a handful of views to get real value from it. Check it once a month, focus on trends rather than single days, and use what you learn to improve the pages your customers are already finding.
