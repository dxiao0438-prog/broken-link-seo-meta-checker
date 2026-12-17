# Broken Link Checker & SEO Meta Checker

Find broken links (404s) and missing SEO meta tags for a list of page URLs — one result row per URL.

**Run it on Apify Store:** https://apify.com/dxiao0438/broken-link-seo-meta-checker

## Pricing

Pay per result: **$2.00 per 1,000 results** ($0.002 per result; one result = one URL checked). Checking 100 URLs costs $0.20.

Store discounts are enabled with Apify's default tiers:

| Plan | Price per 1,000 results |
| --- | --- |
| Free | $2.00 |
| Starter (Bronze) | $1.80 |
| Scale (Silver) | $1.60 |
| Business (Gold) | $1.40 |

## What it checks

For each URL you submit, the Actor reports:

- HTTP status and the final URL after redirects
- Page title, meta description, H1, and canonical URL
- Open Graph title and image
- Links found on the page, checked for broken links (HTTP 400+ or unreachable)
- SEO issues such as missing title, missing meta description, missing H1, or missing canonical
- Page load time

Use it for SEO audits, site migrations, pre-launch checks, and cleaning up 404s before they hurt rankings.

## Example input

```json
{
  "urls": ["https://example.com", "https://example.com/pricing"],
  "checkLinks": true,
  "maxLinksPerPage": 50
}
```

- `urls` (required): list of page URLs to check
- `checkLinks` (default `true`): check every link found on each page
- `maxLinksPerPage` (default `50`): maximum links checked per page

## Example output

One dataset item per URL, including `url`, `finalUrl`, `status`, `title`, `metaDescription`, `h1`, `canonical`, `ogTitle`, `ogImage`, `totalLinks`, `linksChecked`, `brokenLinks` (each with `url`, `status`, and `anchorText`), `issues`, and `loadTimeMs`. Export as JSON, CSV, or Excel, or read it via the Apify API.

```json
{
  "url": "https://example.com/pricing",
  "status": 200,
  "title": "Pricing",
  "metaDescription": null,
  "brokenLinks": [
    { "url": "https://example.com/old-page", "status": 404, "anchorText": "Old page" }
  ],
  "issues": ["missing_meta_description", "missing_og_image", "has_broken_links"]
}
```

## Notes

- Only publicly accessible pages are fetched; pages behind a login cannot be checked.
- A link is reported as broken when it returns HTTP 400+ or cannot be reached.
- The Actor checks the pages you list; it does not crawl your whole site automatically. Paste your sitemap URLs for a full-site check.

## Get started

Try it in the Apify Store: https://apify.com/dxiao0438/broken-link-seo-meta-checker
