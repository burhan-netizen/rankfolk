---
title: "LocalBusiness Schema Explained for Small Businesses"
description: "What LocalBusiness schema is, what it does and doesn't do, which details to include, and how to add and test it on your website. With a copy-ready example."
coverTitle: "LocalBusiness schema explained"
pubDate: 2026-12-12
category: seo
tags: ["localbusiness schema", "schema markup", "structured data", "local seo", "json-ld"]
---

**LocalBusiness schema** is a small block of code on your website that tells search engines your business details in a format they can read without guessing: your business name, address or service area, phone number, opening hours, website and type of business. It's invisible to visitors. Google calls this kind of code [structured data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) and says it gives "explicit clues about the meaning of a page."

Is it worth adding? Yes, because it's free, takes under an hour and removes guesswork about who you are and where you work. But it's **not a ranking shortcut**. It won't push you up Google Maps on its own, and Google doesn't promise to show anything special because of it. Think of it as tidy paperwork: it backs up the details on your page and your Google Business Profile. This guide explains what to include, shows a copy-ready example, and walks you through adding and testing it.

## What LocalBusiness schema actually does

Schema is a shared vocabulary, run by [schema.org](https://schema.org/LocalBusiness), that Google, Bing and other search engines all understand. "LocalBusiness" is one of its types, and it has more specific types underneath, like Plumber or Dentist.

According to Google's [local business structured data guide](https://developers.google.com/search/docs/appearance/structured-data/local-business), the markup lets you "tell Google about business hours, different departments within a business, reviews" and more. Google says search results "may display a prominent Google knowledge panel" for businesses, though it also notes that "the actual appearance in search results might be different."

In plain terms, the markup helps with three things:

- **Clarity.** Search engines don't have to work out which number on your page is your main phone number or which text is your hours.
- **Consistency.** It's one more place where your name, phone and address match your Google Business Profile and your [local citations](/blog/local-citations/).
- **Machine reading.** AI tools and search features that pull business details from websites get a clean, structured version.

## What it won't do

It helps to be clear here, because a lot of agencies oversell schema.

- **It won't guarantee anything shows up.** Google's [structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) say: "Google does not guarantee that your structured data will show up in search results," even if the code is perfect.
- **It won't replace your Google Business Profile.** Your map pack ranking comes mostly from your profile, your reviews, distance and how well-known you are. Schema on your website doesn't change those.
- **It won't get you review stars for your own reviews.** Google's [review snippet guide](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) limits review markup for local businesses to sites "that capture reviews about other local businesses." Adding star ratings about yourself to your own site won't earn stars in Google.
- **It isn't required for AI features.** Google says you don't need special files or markup to appear in AI Overviews. Our guide to [getting your business recommended by ChatGPT](/blog/how-to-get-your-business-recommended-by-chatgpt/) covers what matters more there.

## The details to include

Google lists `name` and `address` as required for its local business feature, and recommends extras like phone, website, hours, map coordinates and price range. Here's what's worth adding for a typical small business or contractor:

| Property | What it means | Include it? |
| --- | --- | --- |
| `@type` | The type of business, as specific as possible (for example `Plumber`) | Always |
| `name` | Your real business name, exactly as on Google | Always |
| `address` | Street, town, state or county, postcode, country | If your address is shown on the page |
| `areaServed` | The towns, cities or regions you cover | Yes, especially for service-area businesses |
| `telephone` | Your main phone number, with country code | Always |
| `url` | Your website's homepage address | Always |
| `openingHoursSpecification` | The days and times you're open | Yes |
| `geo` | Latitude and longitude | If you have a fixed location |
| `image` and `logo` | Links to a photo and your logo | Recommended |
| `priceRange` | A rough guide like "$$" | Optional |
| `sameAs` | Links to your Facebook, Yelp and other official profiles | Recommended |

Two rules matter more than the list:

1. **Only mark up what's visible on the page.** Google's guidelines say: "Don't mark up content that is not visible to readers of the page." If your hours or phone number aren't on the page, add them to the page first.
2. **Match your Google Business Profile.** Same name, same phone, same hours. Different details in different places cause confusion, which is the opposite of what you want.

## Pick the most specific business type

Google's guide says to "use the most specific LocalBusiness sub-type possible." For trades, schema.org groups most of them under `HomeAndConstructionBusiness`, which includes types such as:

- `Plumber`
- `Electrician`
- `HVACBusiness`
- `RoofingContractor`
- `GeneralContractor`
- `HousePainter`
- `Locksmith`
- `MovingCompany`

Other common types include `Dentist`, `LegalService`, `RealEstateAgent`, `AutomotiveBusiness` and `ProfessionalService`. If nothing fits, plain `LocalBusiness` is fine. A landscaper or cleaning company, for example, can use `LocalBusiness` or `HomeAndConstructionBusiness`. If two types genuinely fit, Google allows more than one in a list, such as `["Plumber", "HVACBusiness"]`.

## A copy-ready example

Here's a LocalBusiness schema example for a made-up plumbing company that works from home and covers several towns. Replace every detail with your own. JSON-LD (the format below) is the one Google recommends.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Plumber",
  "name": "Example Plumbing",
  "url": "https://www.example.com/",
  "telephone": "+1-555-010-0199",
  "image": "https://www.example.com/images/van.jpg",
  "logo": "https://www.example.com/images/logo.png",
  "priceRange": "$$",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Plano",
    "addressRegion": "TX",
    "postalCode": "75074",
    "addressCountry": "US"
  },
  "areaServed": [
    { "@type": "City", "name": "Plano" },
    { "@type": "City", "name": "Richardson" },
    { "@type": "City", "name": "Allen" }
  ],
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "07:00",
      "closes": "18:00"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Saturday",
      "opens": "08:00",
      "closes": "12:00"
    }
  ],
  "sameAs": [
    "https://www.facebook.com/exampleplumbing",
    "https://www.yelp.com/biz/example-plumbing-plano"
  ]
}
</script>
```

A few notes on the example:

- **Country details.** In the UK, use `"addressCountry": "GB"`, your county or region in `addressRegion`, and your postcode in `postalCode`. Canada is `CA`, Australia is `AU` and New Zealand is `NZ`. Write your phone number with the country code, for example `+44`, `+1`, `+61` or `+64`.
- **Open 24 hours.** Google says to set `opens` to `"00:00"` and `closes` to `"23:59"`.
- **Closed all day.** Set both `opens` and `closes` to `"00:00"`, or simply leave that day out.
- **Late finishes.** If you close after midnight, Google says to use one entry with a closing time like `"03:00"`.

## Service-area businesses: what to do about your address

Many contractors work from home and hide their address on Google Business Profile. Don't undo that in your schema. Because markup should match what's visible, **don't put a street address in your schema if it isn't shown on your website.**

What works well instead:

- Include only the town, state or county, and postcode in `address`, as in the example above, if those appear on your page (in your footer, for example).
- List the places you cover in `areaServed`. Keep it to the towns you actually serve, the same ones on your Google Business Profile.
- Don't stuff 50 suburbs into `areaServed` to try to rank in each one. It won't work, and it doesn't match how Google treats long lists of town names. If you want to rank in specific towns, build a few genuine [service area pages](/blog/service-area-pages/) instead.

If you have a real shop, office or yard that customers visit, include the full street address and the `geo` coordinates.

## Where to put it on your website

For most single-location businesses, put the LocalBusiness schema on your **homepage**, since that's where your name, phone, hours and areas usually appear. Some sites put it in the site-wide template so it loads on every page. Either is fine as long as the details are correct and visible.

If you have several branches, give each location its own page with its own address, phone and hours, and its own LocalBusiness markup on that page.

## How to add it, depending on your website

- **WordPress.** SEO plugins such as Yoast SEO, Rank Math and All in One SEO can add business schema from a settings screen. Some local features need a paid add-on. If you'd rather not add another plugin, paste the code block into your theme's header with a header and footer code plugin.
- **Wix.** Wix lets you add custom structured data markup in a page's SEO settings, under advanced SEO. Check [Wix's help center](https://support.wix.com/) for the current steps, as menus change.
- **Squarespace.** Paste the script into code injection (site-wide header) or a code block on your homepage. Code injection depends on your plan.
- **Custom or developer-built sites.** Ask your developer to add the JSON-LD block to the homepage template. It's a 10 minute job.

A tip from client work: the most common problem we find isn't missing schema, it's **old schema**. A theme or plugin adds business markup during setup, then the business changes its phone number or hours a year later and nobody updates the code. The page says one thing and the hidden markup says another. When you change any business detail, update the schema in the same sitting as your Google Business Profile.

## How to test it

Once it's live, check it with two free tools:

1. **[Rich Results Test](https://search.google.com/test/rich-results).** Paste your homepage address. It shows whether Google can read your markup and flags errors and warnings. Fix errors first. Warnings for optional fields you don't use are usually fine.
2. **[Schema Markup Validator](https://validator.schema.org/).** This checks the code against the full schema.org vocabulary, including properties Google doesn't use for its own features, such as `areaServed`.

Then use the URL Inspection tool in [Google Search Console](/blog/how-to-set-up-google-search-console/) to ask Google to recrawl the page. You can also run our free [website audit tool](/tools/website-audit/), which checks whether your site has business schema alongside speed, mobile and other basics.

## Common mistakes

- **Wrong business type,** such as `Organization` for a local plumber or `LocalBusiness` when `Electrician` fits.
- **Details that don't match** your page or Google Business Profile, especially old phone numbers and hours.
- **Hidden content.** Marking up hours, prices or areas that visitors can't see.
- **Fake or self-written reviews** in `aggregateRating`. Google can treat spammy markup as a reason for a manual action, which removes your eligibility for rich results.
- **Two conflicting blocks.** A theme and a plugin both adding LocalBusiness schema with different details. Test the page and remove one.
- **Keyword-stuffed names,** like "Example Plumbing Best Emergency Plumber Plano". Use your real name only.

## Frequently asked questions

### Does LocalBusiness schema help my Google ranking?

Not directly. Google uses structured data to understand your page, and it can support how your business details appear, but it isn't a ranking boost on its own. Your Google Business Profile, reviews and website content matter far more for local rankings.

### Do I need schema if I have a Google Business Profile?

You don't strictly need it, but it's worth adding. Your profile and your website are separate sources, and schema makes your website's details clear and consistent with your profile. It takes less than an hour.

### What's the difference between LocalBusiness and Organization schema?

`Organization` describes any organization, such as an online company or a charity. `LocalBusiness` is a more specific type for businesses that serve customers in a physical place or area. A local business should use `LocalBusiness` or one of its subtypes.

### Can I add schema without a developer?

Yes. Most website builders and WordPress SEO plugins let you add it from settings or by pasting the code block. Use the example above, change the details, and test it with the Rich Results Test.

### Should I add review stars to my schema?

Not for reviews about your own business shown on your own site. Google doesn't show stars for those. Focus on [getting more Google reviews](/blog/how-to-get-more-google-reviews/) on your profile instead.

### Do I need schema on every page?

No. For a single location, the homepage is enough. Branches with their own pages should each have their own markup.

## Summary: LocalBusiness schema checklist

- [ ] Most specific business type chosen (Plumber, Electrician, RoofingContractor and so on)
- [ ] Name, phone and website exactly match your Google Business Profile
- [ ] Address included only if it's visible on your page (town and postcode only for service-area businesses)
- [ ] Real towns you serve listed in `areaServed`
- [ ] Opening hours added and matching your profile
- [ ] Logo, image and `sameAs` links to your official profiles added
- [ ] No self-written review stars
- [ ] Code added as JSON-LD on your homepage (or each location page)
- [ ] Tested in the Rich Results Test and Schema Markup Validator with no errors
- [ ] Schema updated the same day as any change to your phone, hours or address

Schema is one small piece of the local picture. For the bigger jobs, read our guide to [local SEO for small businesses](/blog/local-seo-for-small-business/) and check your site against our list of [contractor website must-haves](/blog/contractor-website-must-haves/).
