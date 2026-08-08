# SEO and multilingual architecture for a Next.js marketing site — no i18n library, no SEO plugin

PopOut Market is a Melbourne second-hand marketplace. The marketing site at `popoutmarket.com.au` is a Next.js 16 App Router project on Netlify, and I am the only developer on it. It serves eight languages, and its job is to be found — by people typing Melbourne suburb names into Google in Chinese, Korean or Vietnamese, and increasingly by AI answer engines summarising "where do I buy second-hand furniture in Melbourne".

The constraint was that there was no ad budget and no appetite for dependencies. The runtime dependency list is nine packages — `@supabase/supabase-js`, `html2canvas-pro`, `jspdf`, `leaflet`, `next`, `nodemailer`, `react`, `react-dom`, `recharts`. There is no `next-intl`, no `next-seo`, no `next-sitemap`. Everything below is application code in the repo.

The outcome: the site ranks #1 on Google for Melbourne second-hand-marketplace queries in several languages with zero ad spend, and the product is now surfaced by AI answer engines. Source is public at [github.com/PopOut-Market/Website](https://github.com/PopOut-Market/Website), so every number here is checkable.

## The numbers

| Thing | Count |
| --- | --- |
| Locales | 8 — URL segments `en`, `zh-cn`, `zh-tw`, `ko`, `ja`, `vi`, `fr`, `es` |
| i18n / SEO dependencies | 0 |
| Statically pre-rendered routes | 295, of which 272 are locale pages — exactly 34 per locale |
| Files exporting `dynamic = "force-static"` | 27 |
| Sitemap URLs | 240 (30 indexable paths × 8 locales), code-generated |
| Dedicated SEO landing paths per locale | 26, i.e. 208 URLs |
| Melbourne suburbs modelled | 248, partitioned across 9 regions (21/17/22/40/42/12/35/29/30) |
| Files emitting JSON-LD | 15, covering 22 distinct schema.org types |
| Hand-authored FAQ Q&A pairs | ~210 across locales, 3–5 per landing page |
| UI string table | `lib/site-i18n.ts`, 2,754 lines, 257 keys × 8 locales, type-enforced |

## Rendering: the decision that mattered most

The first version of the locale system was clever and wrong. Middleware inspected the request, decided a locale, and rewrote the URL to an un-prefixed route while stashing the choice in an `x-popout-locale` request header. Pages then called `headers()` to read it.

That works, and it costs you the entire static site. Reading `headers()` opts a route into dynamic rendering. Because every localised page needed the locale, every page read the header, and the whole site server-rendered on every request. The comment recording this is still in `lib/server-locale.ts`:

```ts
/**
 * Reading headers() opts these routes into dynamic rendering, which is required
 * because one underlying route serves many locales via middleware rewrite.
 */
export async function getServerLocale(): Promise<Locale> {
```

The fix was to make the locale a real route segment — `app/(site)/[locale]/...` — so it arrives as a route param instead of a request header. Roughly 38 routes moved from dynamic to pre-rendered. `getServerLocale` is now dead code kept as a marker; nothing imports it.

There is deliberately no single `app/layout.tsx`. Each route group owns its own root layout so `<html lang>` is correct in the server-rendered HTML rather than corrected after hydration:

```tsx
export const dynamicParams = false;

export function generateStaticParams() {
  return Object.keys(LOCALE_SEGMENT_TO_CODE).map((locale) => ({ locale }));
}

export default async function SiteLocaleLayout({ children, params }) {
  const locale = await localeFromParams(params);
  return (
    <html lang={htmlLang(locale)}>
      <body><SiteChrome initialLocale={locale}>{children}</SiteChrome></body>
    </html>
  );
}
```

`dynamicParams = false` means an unknown locale segment 404s instead of quietly rendering English at a URL that then gets indexed.

## The locale system

Two vocabularies, mapped in one file. URL segments are lowercase and hyphenated (`zh-cn`); internal codes carry script information (`zh-Hans`). `lib/site-locale-routing.ts` owns the mapping in both directions, plus a third table for the BCP-47 `<html lang>` value. Keeping these separate is what lets `/zh-cn` render `lang="zh-CN"` and advertise `hreflang="zh-CN"` while the codebase reasons in terms of script, not region.

First-visit routing is a four-tier negotiation in `middleware.ts`: cookie, then referer, then `Accept-Language`, then `DEFAULT_LOCALE`. The `Accept-Language` parser is hand-written — q-value ranking with a stable tie-break on original order, and explicit handling for the Chinese case that generic parsers get wrong:

```ts
if (tag.startsWith("zh-")) {
  if (tag.includes("hant") || tag.endsWith("-tw") || tag.endsWith("-hk")) return "zh-Hant";
  if (tag.includes("hans") || tag.endsWith("-cn") || tag.endsWith("-sg")) return "zh-Hans";
  // Generic Chinese defaults to Simplified Chinese for first-visit routing.
  return "zh-Hans";
}
```

Un-prefixed URLs get a 308 permanent redirect to the resolved locale, along with a one-year `popout_locale` cookie. The middleware matcher is `/:path*`, which means it is on the request path for literally everything, so the whole handler is wrapped in a try/catch that falls through to `NextResponse.next()`. That is not paranoia — an unguarded `new URL(referer)` on a malformed, bot-supplied `Referer` header once crashed the Netlify edge function and served visitors a 500 instead of the site.

One host rule is deliberately absent. Apex-to-www canonicalisation is not done in middleware, because Netlify already redirects based on the primary-domain setting, and adding the opposite rule creates an infinite loop. The canonical host is enforced in exactly one place, and there is a comment in `middleware.ts` saying so, because this is the kind of thing a future contributor "fixes".

## The SEO layer

**hreflang** comes from one helper, `localizedAlternates(path)` in `lib/seo.ts`, returning all eight languages plus `x-default`. It is called in 19 page files, which is the point — there is no per-page hand-maintained alternates block to drift.

**Canonicals** are always self-referential and locale-prefixed via `toLocalePath(path, locale)`.

**The sitemap** is a `MetadataRoute.Sitemap` function over a 30-entry `INDEXABLE_PATHS` array — 240 URLs in the build artifact. What is worth explaining is what it deliberately omits, because it came from diagnosing a real indexing failure. Search Console was filing pages under "Page with redirect" and never indexing them. The cause was that the sitemap listed clean, un-prefixed URLs like `/about` — which are exactly the URLs middleware 308s to `/en/about`. Google will not index a URL that redirects; it follows the redirect and files the sitemap entry as a redirect. The rule the fix encodes is that a sitemap must only ever contain URLs that return 200 directly:

```ts
// Only emit locale-prefixed URLs. The un-prefixed form (e.g. `/about`) 308-
// redirects to `/en/about` in middleware, so listing it here would fill the
// sitemap with redirecting URLs — Google files those under "Page with
// redirect" and never indexes them. Every URL below returns 200 directly.
```

## Content architecture: why 248 suburbs are not 248 pages

The addressable long tail is "{suburb} second hand". There are 248 active service-area suburbs in `lib/melbourne-regions.ts`. Generating a page per suburb per locale would have produced 1,984 URLs from a template, which is the textbook definition of a doorway-page network and a good way to get an entire site demoted.

Instead the suburbs are partitioned across 9 named Melbourne regions — 21, 17, 22, 40, 42, 12, 35, 29, 30 — and each region gets one hub page that names every suburb it covers. Nine regions × eight locales is 72 pages from a single data file, and each page carries a genuinely distinct payload: the curated suburb list, rendered both as visible links and as a `schema.org` `ItemList` in JSON-LD. The eight highest-intent inner suburbs (CBD, Carlton, Parkville, Southbank, Docklands, Fitzroy, North Melbourne, South Wharf) keep their own hand-written pages and are linked in from their region's list. The partition is asserted to be exact against the production suburb table, so a suburb cannot silently belong to two regions or none.

The other axis is language, and this is where "translate the site" would have been the wrong instinct. The pages target per-market keyword sets, not translations of the English ones. The Simplified Chinese homepage targets 同城二手交易, 留学生二手, 墨尔本闲置物品 — search behaviour that has no English equivalent. The Traditional Chinese comparison copy names 旋轉拍賣 (Carousell) as the competitor to beat, because in that market it is; the English copy names Gumtree and Facebook Marketplace and never mentions Carousell. Same product, different competitive frame.

The sharpest case is a Simplified-Chinese-only seasonal guide for the 2026 graduation move-out season. It pre-renders at all eight locale URLs, so its metadata pins the canonical to the `zh-cn` URL and cuts its hreflang set to three entries:

```ts
alternates: {
  canonical: "/zh-cn/melbourne-graduation-move-out-guide-2026",
  languages: {
    "zh-CN": "/zh-cn/melbourne-graduation-move-out-guide-2026",
    "zh-TW": "/zh-tw/melbourne-graduation-move-out-guide-2026",
    "x-default": "/zh-cn/melbourne-graduation-move-out-guide-2026",
  },
},
```

hreflang declares the language you actually serve, not the set of URLs that happen to exist.

## Structured data and entity grounding

Fifteen files emit `application/ld+json`, covering 22 schema.org types. The volume is less interesting than two decisions.

The first is that the entity graph carries verifiable external identifiers, not just descriptive text: the registered legal name, the ACN, the Southbank postal address, and `sameAs` links to the App Store, Google Play, LinkedIn and RedNote. The reasoning is in the code comment above it — real, cross-checkable identifiers are the strongest signal an AI assistant has for deciding that this entity is a real company worth naming in an answer. Anyone can write "Melbourne's best marketplace" in a `description`; an ACN resolves against a public register.

The second is that structured data cannot drift from the visible page, because both are generated from the same object. Each landing page holds a per-locale content object, and the FAQ JSON-LD maps over the identical array the DOM renders:

```ts
{
  "@type": "FAQPage",
  mainEntity: c.faq.map((item) => ({
    "@type": "Question",
    name: item.q,
    acceptedAnswer: { "@type": "Answer", text: item.a },
  })),
}
```

There is no shared JSON-LD builder abstraction — each page composes its own `@graph`. That is a real duplication cost I accepted, because the graphs differ enough per page type that a builder would have become a configuration language.

The admin tree gets the inverse treatment: `noindex` at three independent layers — metadata robots directives on the `(admin)` root layout, a `robots.txt` disallow, and a middleware skip so it is never locale-prefixed.

## SEO as a CI gate

Rankings are slow feedback. Regressions are fast. So the checks that protect them run on pull requests to `main`.

Lighthouse CI builds the production site and asserts against three representative URLs. SEO ≥ 0.90 and accessibility ≥ 0.90 are `error` — they block the merge. Best-practices ≥ 0.90 and performance ≥ 0.50 are `warn`, because CI performance numbers on a shared runner are noisy and a flaky gate is a gate people learn to ignore.

The CI workflow separately builds the site, starts the production server and runs a recursive `linkinator` crawl scoped to localhost, so a broken internal link fails the build rather than quietly bleeding crawl budget. `linkinator` is pinned to an exact version after a floating major started crashing the runner for reasons unrelated to any real broken link.

## What I'd change

Four things I would fix before adding anything new.

**The four head-term keyword pages are orphans.** `melbourne-second-hand-app`, `-market`, `-marketplace` and `melbourne-cbd-second-hand-marketplace` appear in the sitemap and nowhere else — no header, footer or homepage link points at them. They are indexed, but they receive no internal link equity and no human ever navigates to them. That is a content-architecture gap, not a rendering one.

**Five locales get a localised title over English body copy.** The eight dedicated suburb pages have fully written body copy in three languages (English, Simplified and Traditional Chinese) while hreflang advertises all eight. The metadata is genuinely localised for Korean, Japanese, Vietnamese, French and Spanish; the page body is not. The honest fix is either to write the copy or to narrow those pages' hreflang sets the way the seasonal guide does.

**The nine region hubs are templated.** Same sentence structure with the region name and suburb count substituted. The differentiating payload — the curated suburb partition — is real and is what those pages rank on, but the prose around it is thin, and I would not defend it as editorial content.

**There is no analytics in the repo, by design.** The privacy policy commits to no trackers, so the codebase contains no measurement of any kind. That is the right call for the product and an inconvenient one for this write-up: the ranking evidence lives in Search Console, not in anything you can read in the source.
