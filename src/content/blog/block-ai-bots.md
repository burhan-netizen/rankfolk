---
title: "AI Bots on Your Website: Block Them or Let Them In?"
description: "GPTBot, ClaudeBot, Google-Extended: which AI bots to block, which to allow, and the simple robots.txt setup that fits most small business websites."
coverTitle: "Block AI bots or not?"
pubDate: 2026-11-30
category: ai
tags: ["ai bots", "robots.txt", "gptbot", "ai search", "technical seo"]
---

For most small business websites, the best setup is simple: **let the AI search bots in, and decide separately whether you want to block the AI training bots.** Search bots like OAI-SearchBot (ChatGPT), Claude-SearchBot and PerplexityBot are how AI tools find your business and link to you when a customer asks for a recommendation. Block them and you can disappear from those answers. Training bots like GPTBot, ClaudeBot and Google-Extended collect pages to help build future AI models. Blocking them is a personal choice, and it doesn't remove you from AI search results.

The one thing you should never do is block everything with a blanket rule or a "block all AI" switch without knowing what it touches. If you run a local service business, being found is worth far more than the small privacy gain of keeping your service pages out of a training set. This guide explains the main bots in plain English, shows you a ready-to-use `robots.txt`, and covers the AI agents that now visit websites on behalf of customers.

## What AI bots actually do on your website

A bot (also called a crawler or user agent) is software that visits web pages automatically. Google has used one, Googlebot, for decades. AI companies now run several of their own, and they don't all do the same job. They fall into three groups.

| Type | What it does | Examples | If you block it |
| --- | --- | --- | --- |
| Search bots | Read your pages so AI tools can show and link to them in answers | OAI-SearchBot, Claude-SearchBot, PerplexityBot, Googlebot | You can drop out of that tool's search answers |
| Training bots | Collect pages that may be used to train future AI models | GPTBot, ClaudeBot, Google-Extended | Your future content is excluded from that company's training. Search visibility is unaffected |
| User and agent fetchers | Open a page because a real person asked the AI to | ChatGPT-User, Claude-User, Perplexity-User, Google-Agent | Customers using AI to check your site may get nothing back. Many ignore robots.txt anyway |

The key point: **each AI company separates search from training.** OpenAI says each of its settings "is independent of the others", so you can allow OAI-SearchBot to appear in ChatGPT search while disallowing GPTBot for training ([OpenAI's crawler documentation](https://platform.openai.com/docs/bots)). Anthropic and Perplexity work the same way.

## The main AI bots, company by company

You don't need to memorize these. Use this section as a reference when you read your own `robots.txt` file.

### OpenAI (ChatGPT)

- **OAI-SearchBot**: used to show websites in ChatGPT's search features. OpenAI says sites that block it won't be shown in ChatGPT search answers, and it recommends allowing it if you want to appear.
- **GPTBot**: collects content that may be used to train OpenAI's models. Blocking it tells OpenAI not to use your content for training.
- **ChatGPT-User**: visits a page when someone asks ChatGPT a question. OpenAI says it isn't used for automatic crawling and that robots.txt rules "may not apply" because a user started the request.

### Google (Search, AI Overviews, Gemini)

- **Googlebot**: the normal Google Search crawler. It also feeds AI Overviews and AI Mode. Never block it unless you want to leave Google Search entirely.
- **Google-Extended**: not a separate bot, but a setting in `robots.txt`. It controls whether your content is used to train Google's Gemini models and for grounding in Gemini apps outside Search. Google says it "doesn't impact a site's inclusion in Google Search nor is it used as a ranking signal" ([Google-Extended documentation](https://developers.google.com/crawling/docs/google-extended)).
- **Google-Agent**: used by AI agents running on Google's systems to browse and take actions when a user asks. Google says user-triggered fetchers like this "generally ignore robots.txt rules" ([Google's user-triggered fetchers list](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers)).

If you want to stay out of AI Overviews specifically, Google-Extended won't do it. That's handled by other controls, which we cover in our guide to [Google AI Overviews and AI Mode](/blog/google-ai-overviews-small-business/).

### Anthropic (Claude)

- **Claude-SearchBot**: indexes content to improve Claude's search answers. Anthropic says blocking it may reduce your visibility in user search results.
- **ClaudeBot**: collects content that may be used for training. Blocking it excludes your future content from Anthropic's training data.
- **Claude-User**: fetches a page when a Claude user asks a question. Blocking it stops Claude retrieving your page for those questions ([Anthropic's crawler help page](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)).

### Perplexity

- **PerplexityBot**: surfaces and links websites in Perplexity's search results. Perplexity says it isn't used to crawl content for training AI models.
- **Perplexity-User**: visits a page when a user asks a question. Perplexity says it "generally ignores robots.txt rules" because a user requested it ([Perplexity's crawler documentation](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)).

## Should a small business block AI bots?

Here's a simple way to decide, based on what your website is for.

**Local service businesses (plumbers, electricians, roofers, cleaners, dentists, lawyers):** allow the search bots. Your website exists to get calls. When someone asks ChatGPT "who's a good emergency plumber near me?", you want to be one of the sites it can read. Training bots are your call. Your service pages, prices and contact details aren't secret, so many owners leave them allowed. Blocking them is also fine and costs you nothing in search.

**Businesses whose content is the product (paid courses, original research, recipe sites, photographers, publishers):** allow search bots so you still get links and visits, and consider blocking training bots. This is where training does more to compete with you than help you.

**Anyone with private areas (client portals, staff pages, booking back ends):** don't rely on `robots.txt` at all. Put those areas behind a login. Google itself says robots.txt is not a way to keep a page private and that it relies on crawlers choosing to follow it ([Google's introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)).

## A robots.txt that works for most small businesses

Your `robots.txt` file lives at `yourdomain.com/robots.txt`. Open it in your browser now to see what's there. If it's blank or says `Disallow:` with nothing after it, every bot is allowed.

### Option 1: allow everything (simplest)

```
User-agent: *
Allow: /

Sitemap: https://www.yourdomain.com/sitemap.xml
```

This is a perfectly good choice for most local businesses.

### Option 2: allow AI search, block AI training

```
User-agent: *
Allow: /

User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

Sitemap: https://www.yourdomain.com/sitemap.xml
```

This keeps Googlebot, OAI-SearchBot, Claude-SearchBot and PerplexityBot allowed while asking the three main training bots to stay out. Replace `yourdomain.com` with your real address. OpenAI notes it can take about 24 hours for its systems to pick up a change.

**What not to copy:** lists you find online that block dozens of bots, including the search ones. And never use `User-agent: *` with `Disallow: /`, which blocks Google too. If you're not sure your site is still visible after a change, our guide on [why your website isn't showing up on Google](/blog/why-is-my-website-not-showing-up-on-google/) walks through the checks.

### How to edit robots.txt on common website builders

- **WordPress:** an SEO plugin such as Yoast or Rank Math usually has a robots.txt editor in its tools section.
- **Wix, Shopify, Squarespace and other builders:** most offer either a robots.txt editor or a simple on/off setting for AI crawlers in their SEO settings. Check your builder's help pages for the current menu and exactly which bots the setting covers.
- **Custom sites:** ask your web developer. It's a five-minute job.

## The hidden blocker: firewalls and security settings

`robots.txt` is a polite request. Firewalls and bot protection are hard blocks, and they can stop AI search bots even when your robots.txt says "welcome".

If your site uses Cloudflare, check **Security > Settings > AI Crawler and Agent access policies**. Cloudflare lets you choose Allow or Block separately for search, agent and training traffic ([Cloudflare's AI crawler policies](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/)). If anyone set the Search or Agent behavior to Block, AI search bots can't reach you, whatever your robots.txt says. Security plugins and some hosting companies have similar settings.

A tip from client work: when a business tells us it never shows up in ChatGPT or Perplexity answers, the `robots.txt` is usually fine. The block is somewhere else, most often a security plugin or bot protection setting someone turned on years ago after a spam attack. Check those before you rewrite anything.

## What about AI agents?

AI agents are the newest visitors. Instead of just reading a page, they can browse your site and try to do things a customer asked for: compare prices, read your service areas, fill in a quote form or check opening hours. Google-Agent, ChatGPT-User, Claude-User and Perplexity-User all act on a real person's request.

Because a person started the visit, these fetchers often don't follow `robots.txt`. For a small business, that's usually good news. An agent checking your site for a potential customer is the same as that customer visiting. Make sure your key information is easy for any visitor to read:

- Phone number, service areas and hours written as plain text, not only inside images
- Simple contact and quote forms that work without fancy scripts
- Clear service pages with prices or price ranges where you can share them

Our [free website audit](/tools/website-audit/) checks the basics that matter here, like whether your phone number is tap-to-call and your pages load fast on mobile.

## Frequently asked questions

### Does blocking GPTBot remove my business from ChatGPT?

No. GPTBot is for training. ChatGPT search uses OAI-SearchBot, which you control separately. Block GPTBot and allow OAI-SearchBot if you want to appear in ChatGPT search without your content being used for training.

### Will blocking Google-Extended hurt my Google rankings?

No. Google says Google-Extended doesn't affect inclusion in Google Search and isn't a ranking signal. It also doesn't take you out of AI Overviews.

### Do AI bots have to obey robots.txt?

No. It's a voluntary standard. OpenAI, Anthropic, Google and Perplexity publish their bots and say their automatic crawlers follow it, but user-triggered fetchers often don't. Other bots may ignore it completely. If something must stay private, put it behind a login.

### Are AI bots slowing down my website?

On most small business sites, no. If your hosting company warns you about heavy bot traffic, ask them which bots are responsible before blocking anything. Blocking a search bot to save a little server load can cost you visibility you can't easily see.

### If I block training bots, can AI still mention my business?

Yes. Google notes that models may still mention or link to sites that block Google-Extended if other websites talk about them. The same applies across AI tools: reviews, directories and local news about you still count.

## Summary checklist

- [ ] Open `yourdomain.com/robots.txt` and read what's there
- [ ] Googlebot and Bingbot allowed, never blocked
- [ ] AI search bots allowed: OAI-SearchBot, Claude-SearchBot, PerplexityBot
- [ ] Decide on training bots: GPTBot, ClaudeBot, Google-Extended (allow or block, both are fine)
- [ ] No blanket `Disallow: /` for all bots
- [ ] Cloudflare, firewall and security plugin AI settings checked
- [ ] Private pages protected by a login, not robots.txt
- [ ] Phone, hours and service areas readable as plain text for people and agents

AI search is becoming one more way customers find local businesses. The goal isn't to fight every bot. It's to let the useful ones in, make a clear choice about training, and make sure nothing is blocking you by accident. If you want the bigger picture on showing up in AI answers, read [how to get your business recommended by ChatGPT](/blog/how-to-get-your-business-recommended-by-chatgpt/).
