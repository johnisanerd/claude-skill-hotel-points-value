# claude-skill-hotel-points-value

A [Claude and agent skill](https://agentskills.io/specification) that works out what your hotel points are worth for a specific stay and whether to pay cash or redeem. It pulls the live cash rate with the [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify, divides by the award points cost to get cents per point, ranks where your points go furthest, and returns a cash-or-points verdict.

## What it does

Give it a destination, dates, party size, and a loyalty program (Marriott Bonvoy, Hilton Honors, World of Hyatt, IHG, and more). It prices the hotels, computes cents per point against the award cost (World of Hyatt uses its fixed chart automatically; dynamic programs take the points from your app), and tells you where redeeming beats cash.

## Install

```bash
npx skills add johnisanerd/claude-skill-hotel-points-value
```

The skill lives in the `apify-hotel-points-value/` folder.

## Powered by

- Actor: [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-hotel-points-deal-tracker](https://github.com/johnisanerd/claude-skill-hotel-points-deal-tracker)
