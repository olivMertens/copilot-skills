# Research and fact-checking

## Where to look (in this order)
1. **Book of News** of the event (all announcements, official wording).
2. **Product blogs**: "What's new in <product> · <Event> <Year>" (Foundry devblogs, Azure blog, Fabric blog, Tech Community).
   They give the status of each feature (GA, public preview, limited preview) and usually the best GIFs/screenshots.
3. **Microsoft Learn**: "what's new", concept and how-to pages. Use them to settle any doubt on status, limits,
   regions, requirements and "not supported" lists.
4. **Session catalog and YouTube replays** (BRK/LTG/INV codes): find the minute where the demo happens, for replay cards.
5. **Independent recaps** only to spot what matters or caveats; never as the source of a status or a number.

Use Web IQ / web search for discovery, then open each page and read it (WebFetch). Record every claim:

| Claim | Status | Date | Source URL | Checked on |
|---|---|---|---|---|

## Rules
- **No invented facts**: if a status, price, region or date is not on an official page, leave it out or say "check".
- **Double-check what the customer will challenge**: compatibility with their platform (e.g. a Kubernetes flavour other
  than AKS), data residency, pricing, GA dates. Quote the exact Learn wording in the notes.
- **Vendor benchmarks** are presented as "Microsoft's number: a direction, not a promise".
- **Dates**: write absolute dates ("billing from 1 December 2026"), not "next month".
- **Privacy**: never include the customer name, internal project names or people in search queries, URLs or any
  external request. Search for the product and feature only.
- **Links**: every URL in `sources.json`, `links.js` and replay cards must open (HTTP 200) and say what the slide claims.
  For YouTube, confirm the title via `https://www.youtube.com/oembed?url=...`.
- When a source is removed with its slide, move it to the slide that still makes the claim.
