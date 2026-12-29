---
title: "How to Track Calls From Your Website (Free and Paid Ways)"
description: "Five ways to see which phone calls come from your website: asking callers, tap tracking in GA4, Google Ads, call tracking numbers and your Business Profile."
coverTitle: "Track calls from your website"
pubDate: 2026-12-29
category: websites
tags: ["call tracking", "google analytics", "google ads", "small business website", "contractors"]
---

To track calls from your website, you have five options, from free to paid: **ask every caller how they found you, count taps on your phone number in Google Analytics, use Google Ads call tracking for calls from ads, add call tracking numbers that swap on your site, and check the calls figure in your Google Business Profile.** Most small businesses should start with the first two, which cost nothing, and add a call tracking service only when they spend real money on advertising and need to know which ads bring in jobs.

The key thing to understand is the difference between a tap and a call. Free website tools can count when someone taps your number, but they can't tell whether the call connected, how long it lasted or whether it turned into a job. Only a tracking phone number, from Google Ads or a call tracking service, sees the actual call. This guide explains each method in plain English, what it can and can't tell you, and which mix suits a small business or contractor in the USA, UK, Canada, Australia or New Zealand.

## The five ways to track calls, compared

| Method | Cost | Counts | Best for |
| --- | --- | --- | --- |
| Ask every caller | Free | Real calls, by memory | Everyone, starting today |
| Phone taps in Google Analytics | Free | Taps on your number, not calls | Seeing which pages and sources lead to calls |
| Google Business Profile calls | Free | Taps on the call button on your profile | Seeing calls from Google Maps and Search |
| Google Ads website call tracking | Free with Ads | Real calls from people who clicked an ad | Businesses running Google Ads |
| Call tracking service | Paid monthly | Real calls, source, length, often recordings | Spending on several ad channels |

You don't have to choose one. A common setup is to ask callers, track taps in Analytics and check your Business Profile, then add paid tracking later if you need it.

## 1. Ask every caller how they found you

It sounds too simple, but it works and costs nothing. Ask "How did you hear about us?" on every new call and write the answer down: a notebook by the phone, a column in your job sheet or a field in your booking software.

Keep the answer options short so they're easy to tally:

- Google search (website)
- Google Maps
- Referral from a past customer
- Facebook, Nextdoor or another platform
- Van, yard sign or flyer
- Repeat customer

The weakness is memory. Plenty of people say "Google" when they found you on Maps, or don't remember at all. Treat the answers as a rough guide, not exact data. It's still far better than guessing, and it catches word of mouth, which no software can track.

## 2. Make your number tappable and count taps in Google Analytics

Most local service searches happen on phones, so your number should be a link that dials when tapped. On website builders, this is usually a "phone" link option. In code, it's a link that starts with `tel:`. If your number is plain text or an image, people can't tap it, and nothing can be tracked. Our free [website audit](/tools/website-audit/) checks whether your homepage number is tappable.

Once it's a link, you can record each tap as an event in Google Analytics 4. The usual way is with Google Tag Manager:

1. In Google Tag Manager, create a trigger of type **Click: Just Links**, set to fire on **Some Link Clicks** where **Click URL starts with tel:**.
2. Create a **Google Analytics: GA4 Event** tag with an event name such as `phone_click`, attached to that trigger.
3. Use **Preview** to tap your number on the site and check the tag fires, then **Submit** to publish.
4. In Google Analytics, go to **Admin**, then **Data display**, then **Events**, and click the star next to your event to mark it as a key event. Google's [help page on key events](https://support.google.com/analytics/answer/13128484?hl=en) says it can take "up to 24 hours" to show in standard reports, and marking an event "doesn't change historic data", so set it up now rather than later.

Some website builders and call button plugins can send this event for you without Tag Manager. Check your builder's settings before setting it up by hand.

### What tap tracking can and can't tell you

Tap tracking shows you which pages, towns and traffic sources lead to people reaching for the phone. That's useful for deciding which service pages to improve. But it has limits:

- **It counts taps, not calls.** Someone can tap by accident, or tap and hang up before you answer.
- **It misses people who dial by hand.** Anyone on a desktop computer who reads your number and dials it on their phone won't show up.
- **It can't tell you about job quality.** A tap for a big job and a tap from a sales caller look the same.

Google's own Ads help is clear on this point: tracking taps on a mobile site "only tracks clicks on your phone number, not actual phone calls" ([Google Ads Help](https://support.google.com/adwords/answer/6095878?hl=en-GB)).

## 3. Check the calls figure in your Google Business Profile

If you get a lot of calls from Google Maps, your Business Profile already counts some of them for free. Open your profile, choose **Performance**, and look at **Calls**. Google defines this as "the number of times a customer clicked on the call button on your Business Profile" ([Business Profile Help](https://support.google.com/business/answer/9918094)). You can set a date range and compare months.

Like Analytics, this counts taps on the button, not completed calls. And it only covers calls from your profile, not from your website. Compare the two side by side: if your profile calls are far higher than your website taps, your [Google Business Profile](/blog/how-to-rank-higher-on-google-maps/) is doing most of the work, and that's where to keep investing.

## 4. Use Google Ads call tracking if you run ads

If you pay for Google Ads, you can track real calls, not just taps. Google Ads offers several types of call tracking, including calls straight from your ads and calls to the number on your website.

For website calls, Google uses a **Google forwarding number**. When someone clicks your ad and lands on your site, a small piece of code swaps your number for a forwarding number. When they call it, Google Ads "automatically routes the call to your actual business phone number" ([Google Ads Help](https://support.google.com/google-ads/answer/2382961?hl=en)) and records the call. You choose a minimum call length, and a call only counts as a conversion when it lasts longer than that ([setup guide](https://support.google.com/google-ads/answer/6095883?hl=en)).

Things to know before you set it up:

- **It only tracks people who clicked an ad.** Visitors from normal search results or Maps still see your regular number.
- **Country support varies.** Google's list of countries with forwarding numbers includes the United States, the United Kingdom, Canada and Australia. New Zealand wasn't on the list when we checked, so New Zealand businesses may need a call tracking service instead.
- **Don't copy the forwarding number anywhere else.** Google says these numbers "shouldn't be copied and promoted outside of Google Ads", and they can change.

## 5. Use a call tracking service for the full picture

Call tracking services give you a pool of local phone numbers that all forward to your real line. They usually work in one of two ways:

- **Static numbers:** one number per channel. For example, one number on your van, another on your flyers, another on your Facebook page. Each number tells you where the call came from.
- **Dynamic number insertion:** code on your website shows a different number depending on how the visitor arrived (Google search, Google Ads, Facebook and so on), then logs the source when they call. Your real number stays in the page code, so Google still sees the right number.

Most services also show call length, missed calls and caller location, and many can record calls and send results to Google Analytics or Google Ads. These are paid monthly tools, so compare features and contract terms on each provider's own site before signing up.

### Protect your main number

A tracking number is a tool, not your business number. A few rules keep it from causing problems:

- **Keep your real number on your website code, your citations and your invoices.** Your name, address and phone number should match across the web. Our guide to [local citations](/blog/local-citations/) explains why.
- **On your Google Business Profile, keep your main number listed.** Google lets you add up to two extra numbers as well as your primary one ([Business Profile Help](https://support.google.com/business/answer/16750496?hl=en)). Some businesses put a tracking number as the primary and their main number as an additional one. If you do, make sure the main number is still there.
- **Find out what happens if you cancel.** Many services take tracking numbers back and reuse them. If customers have saved that number, their calls could go to someone else. Ask whether you can keep or transfer numbers before you print them on anything.

From hands-on client work: before setting up any tracking, I call the business from my own phone during working hours and again after hours. More than once the real problem wasn't tracking at all. Calls were going to a voicemail that was full, or to a number the owner no longer checked. Fix how calls are answered first, then measure.

## Which setup should you use?

- **Just starting, no ad spend:** ask every caller, make your number tappable and track taps in Google Analytics. Check Business Profile calls once a month.
- **Running Google Ads:** add Google Ads website call tracking so you can see which campaigns and keywords bring real calls.
- **Spending on several channels** (Google, Facebook, directories, print): a call tracking service is usually worth comparing, because it's the only way to see real calls from every source in one place.

Whatever you choose, give it a few months before drawing conclusions. Calls rise and fall with the seasons, especially for trades like heating, roofing and landscaping.

## Frequently asked questions

### Can Google Analytics track phone calls?

Not on its own. Google Analytics can record taps on a phone number link as an event, which shows interest, but it can't see whether a call happened or how long it lasted. To track actual calls, you need a tracking number from Google Ads or a call tracking service, which can then send call data into Analytics.

### Will a call tracking number hurt my local SEO?

Not if you use it carefully. Keep your main number in your website code, on your citations and on your Google Business Profile. Problems usually come from putting different tracking numbers on directory listings, which makes your details look inconsistent across the web.

### How do I track calls from Google Maps?

Use the **Calls** figure in your Google Business Profile performance report for a free count of taps on your call button. For real call data, some businesses use a call tracking number as the primary number on their profile and keep their main number as an additional one.

### Do I need call tracking if I don't run ads?

Usually not paid tracking. Asking callers, tracking taps on your website and checking your Business Profile is enough for most small businesses that rely on Google search, Maps and referrals. Paid tracking earns its keep when you need to compare spending across several channels.

### Why aren't my phone taps showing in Google Analytics?

Check that your number is a real `tel:` link, not plain text or an image. Then use Tag Manager's preview mode to tap it and see whether the tag fires, and remember new key events can take up to 24 hours to appear in standard reports.

## Call tracking checklist

- [ ] Ask every new caller how they found you and keep a tally
- [ ] Phone number is a tappable link in the header of every page
- [ ] Phone taps recorded as an event in Google Analytics
- [ ] That event marked as a key event
- [ ] Business Profile calls checked once a month
- [ ] Google Ads call tracking set up, if you run Ads
- [ ] Tracking numbers, if any, forward to your real line and stay off citations
- [ ] Main number still listed on your Google Business Profile
- [ ] You know what happens to tracking numbers if you cancel
- [ ] Calls are actually answered, in and out of hours

Start with the free steps this week. Once you can see where your calls come from, it's much easier to decide what to fix next, starting with a [homepage that gets calls](/blog/homepage-that-gets-calls/).
