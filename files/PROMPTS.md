# Bostad.ai — Build Sequence (14 Prompts)

> Run these IN ORDER in Cursor. Each assumes the previous completed.
> Each includes: what to build, validation criteria, tests, and subagent opportunities.
> Reference INSTRUCTIONS.md for architecture, schema, and conventions.

---

## PROMPT 1: Project Scaffolding + Cursor Config

```
Set up the complete Bostad.ai project structure. Read INSTRUCTIONS.md first.

BUILD:
1. Next.js 15 (App Router) + TypeScript + Tailwind + shadcn/ui
2. Drizzle ORM with better-sqlite3. Create ALL tables from INSTRUCTIONS.md §4. Run migration.
3. tRPC with health check router returning { status: "ok", db: true }
4. Python workspace:
   - Directories: agent/, sites/, ml/, scripts/, tests/, tests/fixtures/
   - requirements.txt: playwright, anthropic, pydantic>=2.0, structlog, pandas,
     lightgbm, scikit-learn, optuna, joblib, rapidfuzz, shap, pytest, pytest-asyncio
   - config.py: DATABASE_PATH, ANTHROPIC_API_KEY, MODEL_PATH from env
   - __init__.py files in all Python packages
   - Stub files: agent/models.py (empty Pydantic models), agent/scrape.py (argparse skeleton)
5. .cursor/rules/ with ALL .mdc files from INSTRUCTIONS.md §5
6. SKILL.md from INSTRUCTIONS.md §5
7. Makefile from INSTRUCTIONS.md §5
8. .env.example + .gitignore

VALIDATION:
- `pnpm dev` starts in <5s
- data/data.db created with all tables (verify: sqlite3 data/data.db ".tables")
- `pnpm typecheck` passes
- `cd python && python -c "import agent.models; import ml; import scripts; print('OK')"`

TESTS:
- tests/db.test.ts: verify tables exist, insert+read listing roundtrip
- python/tests/test_config.py: config loads from env, defaults work

SUBAGENTS: A=Python workspace, B=.cursor/rules+SKILL.md
```

---

## PROMPT 2: AI Scraping Agent — Core Engine

```
Build the core AI scraping agent in python/agent/. No site-specific logic yet (that's Prompt 3).

BUILD:

1. python/agent/models.py — Pydantic models:
   - ListingData: all fields matching listings table. Optional fields for partial extraction.
   - SoldData: all fields matching sold_prices table.
   - ExtractionResult: { data: ListingData|SoldData, layer: "jsonld"|"css"|"llm",
     confidence: float, extraction_time_ms: int }
   - ScrapeSessionData: matches scrape_sessions table fields.
   - SelectorSet: { site: str, page_type: str, selectors: dict[str, str], success_rate: float }

2. python/agent/browser.py — Playwright browser manager:
   - class BrowserManager (async context manager):
     - Launches Chromium with stealth config:
       viewport 1920x1080, locale sv-SE, timezone Europe/Stockholm,
       5 rotating Chrome user-agents, webdriver flag disabled
     - async goto_with_retry(url, retries=3, backoff=2.0) → Page
     - async wait_for_content(page, selector_or_timeout=5000)
     - async get_clean_html(page) → str: strips <script>, <style>, <nav>, <footer>, <header>
     - async take_screenshot(page) → bytes
   - Respects PLAYWRIGHT_HEADLESS and HEMNET_REQUEST_DELAY_MS env vars.

3. python/agent/extractor.py — Three-layer extraction:
   - class Extractor:
     - async extract(page, site, page_type, model_class) → ExtractionResult
     - async _try_jsonld(page) → dict | None
       Parse all <script type="application/ld+json"> tags, merge results.
     - async _try_selectors(page, selector_set) → dict | None
       Apply each CSS selector, build dict. Return None if >30% of key fields missing.
     - async _try_llm(html, model_class) → dict | None
       Call llm.extract_with_llm(). Return None on failure.
     - _validate(data, model_class) → BaseModel | None
       Validate with Pydantic. Return None on ValidationError.
   - Track stats: { jsonld: 0, css: 0, llm: 0, failed: 0 }

4. python/agent/llm.py — Claude API:
   - async extract_with_llm(html: str, schema: type[BaseModel]) → dict
     - Truncate HTML to 30K chars (keep main content area)
     - System prompt: "Extract structured data from this Swedish real estate page.
       Return ONLY valid JSON matching this schema: {schema.model_json_schema()}"
     - Model: claude-sonnet-4-5-20250929, max_tokens=2000, temperature=0
     - Parse JSON from response, handle markdown code blocks
   - async generate_selectors(html: str, data: dict) → dict[str, str]
     - "Given this HTML and extracted data, generate CSS selectors for each field.
       Return JSON: { field_name: css_selector }"
   - Log: token usage, cost estimate ($3/MTok input, $15/MTok output for Sonnet)
   - Retry on rate limit (429) with exponential backoff, max 3 retries

5. python/agent/selectors.py — Selector cache:
   - load_selectors(db_path, site, page_type) → SelectorSet | None
   - save_selectors(db_path, site, page_type, selectors, success_rate)
   - invalidate_selectors(db_path, site, page_type)
   - All read/write to selector_cache SQLite table

6. python/agent/navigator.py — Page navigation:
   - class Navigator:
     - async paginate(browser, base_url, max_pages, delay_ms) → AsyncIterator[Page]
     - Constructs page URLs: base_url + "?page=N" or "&page=N"
     - Random delay between pages: delay_ms ± 30% jitter
     - Detects end of results: empty page, redirect, "inga resultat" text
     - Detects anti-bot: CAPTCHA keywords, 403 pages → log warning, wait 60s, retry once
     - Auto-dismisses cookie banners (click "Acceptera" / "Godkänn")

CRITICAL:
- All async. structlog JSON logging everywhere. No print().
- Every DB write via sqlite3 UPSERT (INSERT OR REPLACE ON CONFLICT(source_id)).
- Memory-efficient: process per-page, don't accumulate all listings in memory.
- The agent must track sessions: create scrape_sessions row on start, update on each page.

VALIDATION:
- All classes import: `from agent.browser import BrowserManager` etc.
- `python -c "from agent.extractor import Extractor; print('OK')"`
- Browser can launch headless and load a test page (e.g. example.com)

TESTS:
- python/tests/test_models.py: ListingData validates good data, rejects missing required fields
- python/tests/test_extractor.py:
  - test_jsonld_extraction: HTML with JSON-LD → correct dict
  - test_selector_extraction: HTML + selectors → correct dict
  - test_validation_rejects_garbage: bad data → None
  - test_falls_through_layers: no JSON-LD, no selectors → attempts LLM
- python/tests/test_selectors.py: save/load roundtrip, success_rate updates
- python/tests/test_browser.py: clean_html strips scripts/styles (test with HTML string, no browser needed)
- python/tests/test_navigator.py: detects end of results, handles pagination URLs

Use saved HTML strings/files in tests — NEVER hit live sites.

SUBAGENTS: A=Pydantic models+tests, B=browser stealth config, C=navigator
```

---

## PROMPT 3: Hemnet Site Integration + CLI

```
Build Hemnet-specific scraping and the main CLI entry point.

BUILD:

1. python/sites/hemnet.py:
   - HEMNET_CONFIG dict:
     base_urls: { active: "https://www.hemnet.se/bostader", sold: "https://www.hemnet.se/salda/bostader" }
     location_ids: { stockholm: 17744, goteborg: 17920, malmo: 18013 }
     items_per_page: 50
   - build_search_url(city, page, listing_type, filters={}) → str
   - parse_jsonld(script_content) → dict | None (Hemnet's RealEstateListing schema)
   - async parse_listing_detail(page: Page, extractor: Extractor) → ListingData
   - async parse_search_page(page: Page) → list[dict] (extract listing URLs + preview data)
   - async parse_sold_detail(page: Page, extractor: Extractor) → SoldData
   - Default CSS selectors (best guess) saved as HEMNET_DEFAULT_SELECTORS dict

2. python/agent/scrape.py — CLI entry point:
   CLI: python -m agent.scrape <source> --city <city> --type <active|sold> --pages <N>
                                [--resume] [--dry-run] [--headless/--no-headless]

   Active listings flow:
   1. Create scrape_session (status='running')
   2. Open browser
   3. For each search results page:
      a. Extract listing URLs from search page
      b. Visit each listing detail page
      c. Extract via three layers
      d. Validate with Pydantic
      e. UPSERT to listings table
      f. Update session progress (pages_scraped, items_extracted)
      g. Random delay between listings (0.5-1.5s)
   4. Handle Ctrl+C: save progress → status='interrupted'
   5. On success: status='completed', print summary

   Sold listings: same but targets sold URLs, writes to sold_prices table.

   --dry-run: first page only, print data, don't write to DB.
   --resume: find last session, continue from last_page.

   Summary output:
   "Scraped 47 pages, extracted 235 listings (JSON-LD: 210, CSS: 20, LLM: 5, failed: 3).
    Session: abc123. Duration: 4m 32s."

3. Save test fixtures:
   - python/tests/fixtures/hemnet_listing.html (a real listing page — save during dry-run)
   - python/tests/fixtures/hemnet_search.html (search results page)
   - python/tests/fixtures/hemnet_sold.html (sold listing page)

VALIDATION:
- `python -m agent.scrape hemnet --city stockholm --type active --pages 1 --dry-run`
  prints listing data, no DB writes
- `python -m agent.scrape hemnet --city stockholm --type active --pages 3`
  writes 50-150 listings. Verify: sqlite3 data/data.db "SELECT COUNT(*) FROM listings"
- scrape_sessions has completed record with layer stats
- No crashes on any page

TESTS:
- python/tests/test_hemnet.py:
  - test_build_url: correct URLs for different cities/types
  - test_parse_jsonld: fixture HTML → correct ListingData fields
  - test_parse_search_results: fixture → list of listing URLs
  - test_handles_missing_fields: sparse data → partial valid extraction
- python/tests/test_scrape_session.py:
  - test_session_lifecycle: created → updated → completed
  - test_resume: interrupted session resumes from correct page

SUBAGENTS: A=hemnet.py config+parsing, B=fixtures+tests, C=CLI argparse
```

---

## PROMPT 4: Booli Integration + Deduplication

```
Build Booli support (OPTIONAL — must not block progress) and cross-source dedup.

BUILD:

1. python/sites/booli.py:
   - Same structure as hemnet.py for booli.se
   - Try GraphQL first (POST to api.booli.se/graphql), fall back to HTML scraping
   - If both fail: log warning, return gracefully. NEVER crash.
   - All wrapped in try/except

2. python/agent/dedup.py:
   - find_duplicate(listing, db_path) → canonical_id | None
   - Strategy: exact match (address+postal+sqm) → fuzzy match (Levenshtein<3 + same sqm±1 + rooms) → geo match (within 50m + same sqm±2 + rooms)
   - Uses rapidfuzz for fuzzy matching
   - run_dedup(db_path) → int (number of pairs linked)

3. Update scrape.py: add 'booli' source. After Booli scrape, auto-run dedup.
   If Booli fails: "Booli unavailable — continuing with Hemnet only."

VALIDATION:
- If Booli works: dry-run prints data, full run adds listings, dedup links records
- If Booli fails: clean exit, informative message, project unaffected
- Dedup: insert known duplicates, verify linking

TESTS:
- python/tests/test_dedup.py:
  - test_exact_match, test_fuzzy_match, test_no_false_positive, test_geo_match
- python/tests/test_booli.py:
  - test_graceful_failure: Booli unavailable → no crash

SUBAGENTS: A=dedup engine, B=Booli site config, C=tests
```

---

## PROMPT 5: Seed Data + Quality Pipeline

```
BUILD:

1. python/scripts/seed_data.py:
   - ~100 Stockholm metro stations (hardcode CSV or fetch from Trafiklab)
   - ~50 Göteborg tram stops, ~30 Malmö transit stops
   - City centers: Stockholm 59.3326/18.0649, Göteborg 57.7072/11.9668, Malmö 55.6050/13.0038
   - Inserts to transit_stations table. Run: `python -m scripts.seed_data`

2. python/scripts/check_quality.py:
   - Reports: counts by source, completeness (% missing per field), outliers
     (price <100K/>50M, sqm <10/>500), duplicates, freshness (not seen 7d+),
     extraction layer stats, geo bounds (listings outside 55-69°N, 11-24°E)
   - Pass/warn/fail for each check. Run: `python -m scripts.check_quality`

3. python/scripts/backfill_sold.py:
   - Scrape historical sold prices back to 2020 using agent infrastructure
   - Checkpointing every 10 pages (saves to scrape_sessions)
   - Resume with --resume flag. Slower rate: 3-5s between pages.
   - Run: `python -m scripts.backfill_sold --city stockholm --from 2020-01-01`

VALIDATION:
- `make seed` → 100+ transit stations
- `make quality` → report with no crashes
- backfill test: 10 pages → ~500 sold records

TESTS:
- python/tests/test_seed_data.py: stations loaded, valid coordinates
- python/tests/test_quality.py: detects outliers, missing coords, clean data passes

SUBAGENTS: A=seed data CSV, B=quality checks, C=backfill script
```

---

## PROMPT 6: ML Feature Engineering + Training

```
BUILD:

1. python/ml/features.py:
   build_features(df: DataFrame) → DataFrame
   - Raw: living_area_sqm, rooms, floor, total_floors, construction_year, monthly_fee,
     has_elevator, has_balcony, property_type (one-hot)
   - Engineered: fee_per_sqm, building_age, floor_ratio, is_top_floor, is_ground_floor
   - Location: municipality (target encoded), area (target encoded), lat, lng,
     distance_to_city_center, nearest_metro_distance,
     num_sold_nearby_6m, median_sqm_price_area_6m
   - Time: month_sin, month_cos, year
   - ~30 features total. Deterministic. Handle missing: median/mode fill.

2. python/ml/train.py:
   - Read sold_prices WHERE sold_date >= '2020-01-01'
   - Target: sold_price. Weight: exponential decay (12mo half-life).
   - Split: 70/15/15 stratified by municipality
   - LightGBM regressor. Optuna 20 trials (~3min). n_jobs=1.
   - Evaluate: MAE, MAPE, R², MedAPE. Target: MAPE <8%.
   - SHAP → data/models/shap_summary.png
   - Save: model.joblib + model_metadata.json. Max memory 2GB, max time 5min.

3. python/ml/evaluate.py:
   - Detailed report: metrics by municipality, property_type, price_range
   - Feature importance top 15
   - Save to data/models/evaluation_report.json

VALIDATION:
- `make train` completes <5min, MAPE <10%, artifact <50MB, SHAP plot saved

TESTS:
- test_features.py: deterministic, handles NaN, correct count, cyclical encoding
- test_train.py: trains on 1K rows, positive predictions, metadata saved

SUBAGENTS: A=features.py, B=train.py, C=evaluate.py+tests
```

---

## PROMPT 7: ML Inference + Deal Scoring

```
BUILD:

1. python/ml/predict.py:
   - Load model, read active listings (not valued in 24h, or --force)
   - Predict estimated_value, compute deal_score = ((asking-estimated)/estimated)*100
   - Confidence 0-1: based on nearby comparables count + feature typicality
   - Batch UPDATE. 10K listings in <30s. Run: `make predict`

2. python/ml/comparables.py:
   - For each listing: top 5 sold within 1.5km, same type, ±20% sqm, last 18 months
   - Score: 40% distance + 30% size + 20% recency + 10% floor
   - Store as JSON in listings.comparables column

3. python/ml/area_stats.py:
   - Per (area, municipality): median/avg price_sqm, bid premium, counts,
     price changes 1/3/6/12m, bounding box
   - UPSERT to area_stats. Run: `make stats`

VALIDATION:
- deal_scores roughly normal around 0
- Comparables make intuitive sense
- Area stats populated for all areas

TESTS:
- test_predict.py: positive predictions, correct deal_score math, batch performance
- test_comparables.py: finds nearby, excludes distant/old, correct ranking
- test_area_stats.py: correct median, correct price changes

SUBAGENTS: A=comparables.py, B=area_stats.py, C=all tests
```

---

## PROMPT 8: UI Shell + Design System

```
Build app shell and navigation. Mobile-first. Distinctive design — NOT generic AI aesthetics.

BUILD:

1. Design system:
   - Colors: Deep navy #0F1729, Electric blue #2563EB, Warm white #FAFAF9,
     Green #10B981 (deals), Red #EF4444 (overpriced)
   - Typography: distinctive Google Fonts pair (NOT Inter/Roboto/Arial).
     Try DM Sans body + Sora/Outfit headings.
   - Border radius: 12px cards, 8px inputs. Subtle shadows. Scandinavian minimal.
   - Dark mode from day 1. CSS variables for all tokens.

2. Layout:
   - Mobile: bottom tabs (Karta, Sök, Bevakningar, Profil)
   - Desktop: collapsible left sidebar
   - Persistent header: Bostad.ai logo + search bar

3. Components:
   - layout/AppShell, BottomNav, Sidebar
   - ui/PriceDisplay (3450000 → "3 450 000 kr"), DealBadge (score → color+label),
     SearchBar (autocomplete areas)
   - property/PropertyCard (image, price, stats, deal badge)

DEAL BADGE LOGIC: <-15% deep green "Fynd!", -15/-5% light green "Bra pris",
-5/+5% gray "Marknadspris", +5/+15% light red "Högt pris", >+15% deep red "Dyrt"

DESIGN: Premium Swedish product. Generous whitespace, strong typography, subtle motion,
data-dense on desktop, clean cards on mobile. Avoid purple gradients, excessive rounding.

VALIDATION:
- Renders on 393px and 1440px. Dark mode works. PriceDisplay and DealBadge correct.

TESTS:
- tests/utils/price-format.test.ts: SEK formatting edge cases
- tests/utils/deal-score.test.ts: score → correct label+color for all ranges
- tests/components/PropertyCard.test.tsx: renders with minimal props

SUBAGENTS: A=PriceDisplay+DealBadge+PropertyCard, B=tests+fonts+CSS vars
```

---

## PROMPT 9: Map View + Listings API

```
BUILD:

1. tRPC: server/routers/listings.ts:
   - getByBounds({ bounds, filters, limit:200 }) → ListingMarker[]
     SQL: WHERE lat BETWEEN sw.lat AND ne.lat AND lng BETWEEN sw.lng AND ne.lng + filters
   - getById(id) → full listing with valuation
   - search({ filters, sort, cursor }) → paginated results

2. MapView (components/map/MapView.tsx):
   - Mapbox GL JS, default Stockholm (59.33, 18.07)
   - Clustered markers (low zoom), individual (high zoom)
   - Marker color by deal_score (green→gray→red gradient)
   - Click marker → PropertyPreview bottom sheet (mobile) / popup (desktop)
   - Viewport loading: debounced 300ms on pan/zoom → tRPC refetch

3. FilterBar (components/map/FilterBar.tsx):
   - Toggle chips: Lägenhet/Villa/Radhus
   - Sliders: price (0-15M log), sqm (20-250), rooms chips, fee max
   - "Bara fynd" toggle (deal_score < -5)
   - All state in URL params (shareable)

4. PropertyPreview (components/map/PropertyPreview.tsx):
   - Bottom sheet on mobile, popup on desktop
   - Image, address, price, deal badge, stats. "Se detaljer" → /property/[id]

VALIDATION:
- Map renders markers. Filtering updates markers. 200 markers <100ms.
- URL state persists on reload.

TESTS:
- tests/routers/listings.test.ts: bounds query, filters, limit, deal filter
- e2e/map.spec.ts: markers load, filter works

SUBAGENTS: A=tRPC router+tests, B=FilterBar, C=PropertyPreview
```

---

## PROMPT 10: Property Detail Page

```
BUILD the property detail page at /property/[id].

1. Additional tRPC:
   - listings.getComparables(id) → ComparableSale[]
   - soldPrices.getByStreet(address, radius, months) → SoldPrice[]
   - areaStats.getByArea(area, municipality) → AreaStats

2. Page sections:
   - Hero: image carousel + price + deal badge + address
   - Valuation Card (KILLER FEATURE): "Vi värderar till 3 450 000 kr",
     comparison to asking, confidence meter, comparable count
   - Key Stats: 2-col grid (Rum, Boarea, Våning, Byggår, Avgift, Avgift/kvm)
   - Price Analysis (Recharts): street history, area trend (6m/1y/3y), bid premium
   - Comparable Sales: top 5 with mini-map
   - BRF Analysis: fee context vs area median
   - Location: static map + nearest transit
   - Sticky CTA: "Visa på Hemnet" + "Bevaka liknande"

VALIDATION: All sections render with real data. Charts work. Mobile smooth.

TESTS:
- tests/routers/listings-detail.test.ts, sold-prices.test.ts
- e2e/property-detail.spec.ts: page loads, charts render, CTA links work

SUBAGENTS: A=tRPC routers, B=Recharts components, C=comparables+mini-map
```

---

## PROMPT 11: Search + Alerts

```
BUILD:

1. Search page (/search):
   - PropertyCard list, sort: Nyaste/Pris/Bästa fynd/Pris per kvm
   - Filters + area autocomplete + "Sålda" toggle
   - Infinite scroll (cursor pagination, 20/page)
   - URL-based filters: /search?area=sodermalm&minRooms=2&maxPrice=5000000

2. Alerts page (/alerts):
   - List saved alerts: name, filter summary, last match, active toggle
   - Create: from search filters + deal threshold + name
   - View recent matches

3. python/scripts/check_alerts.py:
   - For each alert: find new matching listings since last_checked_at
   - Email via Resend (React Email template — top 3 matches)

4. tRPC: alerts CRUD, user profile, favorites

VALIDATION: Search works, URL persists, alerts flow end-to-end.

TESTS:
- tests/routers/alerts.test.ts, search.test.ts
- python/tests/test_check_alerts.py: matching logic
- e2e/search.spec.ts, e2e/alerts.spec.ts

SUBAGENTS: A=alerts tRPC+page, B=check_alerts.py, C=tests
```

---

## PROMPT 12: Landing Page + SEO

```
BUILD:

1. Landing (/):
   - Hero: "Hitta din nästa bostad — smartare" + search → map
   - 3 value props, live mini-map demo, how it works, CTA
   - Premium design with scroll animations (staggered reveals)

2. SEO area pages (/omrade/[municipality]/[area]/):
   - ISR (revalidate 6h). Stats, trends, active listings, JSON-LD.
   - Meta: "Bostäder till salu i Södermalm — Priser & Analys | Bostad.ai"
   - Generate for top 50 Stockholm + 20 Göteborg + 20 Malmö areas

3. sitemap.ts, robots.ts, dynamic OG images (@vercel/og)

VALIDATION: Lighthouse >90 all metrics. SEO pages generate. OG images render.

TESTS:
- e2e/landing.spec.ts, e2e/seo.spec.ts
- tests/seo/sitemap.test.ts

SUBAGENTS: A=SEO pages, B=sitemap+OG
```

---

## PROMPT 13: Comprehensive Test Suite

```
Use Plan Mode first: analyze codebase, identify untested paths.

BUILD:

1. Python coverage: `pytest --cov --cov-report=html` → fill gaps to 80%+
2. TypeScript coverage: `pnpm test -- --coverage` → fill gaps to 80%+
3. E2E suite:
   - e2e/smoke.spec.ts: app loads, no console errors
   - e2e/map-flow.spec.ts: map → filter → marker → detail
   - e2e/search-flow.spec.ts: search → filter → sort → load more
   - e2e/alert-flow.spec.ts: create → verify → delete
   - e2e/responsive.spec.ts: mobile + desktop layouts

4. Scraper resilience tests:
   - test_handles_404, test_handles_timeout, test_handles_rate_limit
   - test_handles_captcha, test_handles_changed_layout (selectors fail → LLM kicks in)
   - test_session_resume

5. ML robustness:
   - test_prediction_stability (deterministic), test_extreme_values
   - test_missing_features, test_model_versioning

6. Performance benchmarks (@pytest.mark.slow):
   - 10K feature engineering <10s, 10K predictions <30s, area stats <30s

VALIDATION: Python 80%+ on agent/+ml/. TS 80%+ on routers. All E2E pass. `make test-all` green.

SUBAGENTS: A=Python gaps, B=TS gaps, C=E2E suite. Background=run full suite.
```

---

## PROMPT 14: Production Hardening

```
Final polish.

BUILD:

1. Rate limiting: 100 req/min unauth, 500 auth (upstash/ratelimit or in-memory Map)
2. Error boundaries: every route, Swedish messages ("Något gick fel.")
3. Loading states: skeleton loaders everywhere, never empty screens
4. Images: Next.js Image, blur placeholder, lazy load, WebP
5. Caching: React Query staleTime 5min/30min, CDN 1h for area pages
6. Monitoring: Sentry (frontend+API+Python), PostHog analytics
7. Accessibility: keyboard nav, screen reader labels, AAA contrast, focus indicators
8. Security: rate limit auth, CSRF, Zod sanitization

VALIDATION: Lighthouse >90 all. Sentry captures errors. Rate limiting works. Keyboard nav throughout.

TESTS:
- tests/rate-limit.test.ts
- e2e/accessibility.spec.ts (axe-core audit)
- e2e/error-handling.spec.ts

SUBAGENTS: A=rate limiting+security, B=accessibility, C=monitoring. Background=Lighthouse audit.
```
