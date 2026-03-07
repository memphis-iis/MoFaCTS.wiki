# SEO and AI Discoverability

**Last Updated:** 2026-03-07 | **For:** Contributors planning public discoverability work

This page is the wiki home for SEO/AI-discoverability work that was drafted in `mofacts` and moved here for documentation/integration planning.

## Current Status (As of 2026-03-07)

- The discoverability implementation is **not currently present** in `mofacts/svelte-app/mofacts`.
- The related code edits were quarantined in a local stash in the `mofacts` repo to keep EC2/runtime code clean.
- Treat this page as plan + integration guidance until code is intentionally merged.

## Scope of Planned Work

### Metadata

Per-route metadata for:

- `<title>`
- `<meta name="description">`
- canonical URL (`<link rel="canonical">`)
- Open Graph tags
- Twitter card tags

### Structured Data

JSON-LD using Schema.org types:

- `Organization`
- `Person`
- `WebPage`
- `BreadcrumbList`
- `SoftwareSourceCode` (`/mofacts`)
- `ScholarlyArticle` (`/publications`)
- `Dataset` (`/datasets`)

### Crawlability and AI Retrieval Endpoints

Planned endpoints:

- `/sitemap.xml`
- `/robots.txt`
- `/llms.txt`
- `/ai.txt`

`robots.txt` policy target includes allowing major crawlers such as Googlebot, GPTBot, ChatGPT-User, PerplexityBot, and ClaudeBot.

## Planned Public Research Routes

- `/research`
- `/spaced-practice`
- `/memory-models`
- `/educational-data-mining`
- `/adaptive-learning`
- `/cognitive-modeling`
- `/mofacts`
- `/publications`
- `/datasets`

## Integration Map (When Implementing in Code)

Planned file locations in `mofacts` repo:

- `svelte-app/mofacts/client/lib/seo.ts`
- `svelte-app/mofacts/common/constants/publicSite.ts`
- `svelte-app/mofacts/client/views/public/researchPages.html`
- `svelte-app/mofacts/client/views/public/researchPages.ts`
- `svelte-app/mofacts/server/http/discoverability.ts`

Planned touchpoints to existing files:

- `svelte-app/mofacts/client/index.html`
- `svelte-app/mofacts/client/index.ts`
- `svelte-app/mofacts/client/lib/router.ts`
- `svelte-app/mofacts/server/main.ts`

## Integration Checklist

1. Confirm route inventory and page copy for all public research URLs.
2. Add route rendering and metadata wiring.
3. Add server handlers for sitemap/robots/AI manifests.
4. Validate that structured data matches visible content.
5. Verify canonical URLs against production host settings.
6. Run link and crawl checks before deploy.
7. Document final behavior here only after code is merged.

## Source Notes

- Imported plan copy: [SEO-AI-Discoverability-Implementation-Plan-2026-03-07](SEO-AI-Discoverability-Implementation-Plan-2026-03-07).
- Original source path in `mofacts` working changes: `svelte-app/docs/SEO_AI_DISCOVERABILITY_IMPLEMENTATION_PLAN_2026-03-07.md`.
- This page is the canonical integration/status summary for that work.
