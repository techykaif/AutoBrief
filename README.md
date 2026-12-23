# AutoBrief - Automated News Platform

AutoBrief is a production Next.js news platform with an automated content pipeline. News is collected from RSS sources, written up by Groq-hosted models in a Google Apps Script step, exported into versioned static JSON data, and served by the website from that generated dataset.

This repository contains both the web application and the automation scripts that keep its news dataset current.

**Live site:** https://autobrief.blog

## Features

- Home page with featured stories and infinite scroll
- Category pages, search and share buttons
- Light and dark theme
- Status page, plus privacy, terms, disclaimer and DMCA pages
- SEO: sitemaps, robots rules, social preview images, structured data and IndexNow

## Google Sheets tabs

| Tab | Purpose |
|---|---|
| `SOURCES` | Feed list: id, name, URL, category, enabled, last fetched |
| `RAW_NEWS` | Stories collected by the scraper |
| `FINAL_BLOGS` | Finished articles |
| `ANALYTICS` | Visit count (cell `B2`) |

To fill `SOURCES` with the starter feeds, paste `scripts/setup/seedRssSources.js` into the Apps Script editor and run `seedRssSources` once. It replaces the existing feed rows.

## Automated checks

Two GitHub Actions workflows (`apps-script-quality-tests.yml` and `rss-content-tests.yml`) run the pipeline tests on pull requests and pushes to `main` that touch that code.

## Production Architecture

```text
RSS sources (listed in the SOURCES sheet)
    ↓
GitHub Actions RSS scraper
    ↓
Google Sheets: RAW_NEWS
    ↓
Google Apps Script + Groq models
    ↓
Google Sheets: FINAL_BLOGS
    ↓
GitHub Actions export
    ↓
Static JSON dataset and sitemaps committed to Git
    ↓
Next.js Website
    ↓
Users / JSON APIs
```

### Runtime data model

The deployed website uses the **static data provider by default** (`DATA_PROVIDER=static`). This means the production site does not need to query Google Sheets to serve articles. The visit counter is the exception: it reads and writes the `ANALYTICS` sheet.

Generated data is stored under `data/`:

- `data/posts.json` - the latest 500 posts used for the primary news experience.
- `data/archive-index.json` - maps archived article slugs to their monthly shard.
- `data/archive/YYYY-MM.json` - monthly archive shards for older articles.
- `data/meta.json` - generated dataset metadata and counts.

When an archived article is requested, AutoBrief uses the archive index to load only the relevant monthly shard instead of scanning the entire archive.

Google Sheets remains the upstream content and AI-processing layer used by the automation pipeline. The application also contains a Sheets provider for environments that explicitly set `DATA_PROVIDER=sheets`.

---

## Automation

AutoBrief publishes without manual steps. GitHub Actions handles ingestion and export, and Google Apps Script handles the AI step.

### 1. RSS ingestion

`.github/workflows/rss-scraper.yml` runs on a schedule every 30 minutes and can also be started manually. It:

1. Installs the locked Node.js dependencies.
2. Runs `scripts/rss/rssScraper.ts`.
3. Reads the configured Google Sheets credentials from GitHub Actions secrets.
4. Adds new items to `RAW_NEWS`, skipping duplicates and stale, undated or future-dated stories.

### 2. AI processing

`apps-script/Code.gs` runs in the Google Apps Script project attached to the sheet. It is not deployed automatically, so changes must be copied into the Apps Script editor. Its entry point, `masterAutomation()`:

1. Sends up to 20 `NEW` items from `RAW_NEWS` to the models per run.
2. Holds back duplicates, stale or undated items, and sources with fewer than 25 words.
3. Generates the headline, summary and article with Groq models, trying `openai/gpt-oss-120b`, `openai/gpt-oss-20b` and `qwen/qwen3.8-27b` in order, with retries.
4. Adds source-only accuracy rules to every prompt.
5. Validates each article (length, repeated sentences, unfinished endings, quotes missing from the source, paragraph structure) and tries the next model when a check fails.
6. Appends accepted articles to `FINAL_BLOGS` as `LIVE`, then starts the export workflow if anything was published.

### 3. Export and deployment

`.github/workflows/export-posts.yml` is started by the Apps Script step through `workflow_dispatch`, and can also be run manually.

The export workflow:

1. Checks out `main`.
2. Runs `scripts/export/export-posts.ts`.
3. Publishes only rows with `is_published` set to `TRUE` and `processing_status` set to `LIVE`. It re-checks the AI headline, article and summary, and falls back to source text when a check fails.
4. Regenerates the static JSON dataset under `data/` and the sitemaps under `public/`.
5. Commits changed data and sitemap files to `main` using the GitHub Actions bot.
6. Pushes the commit.
7. Triggers the configured Vercel deploy hook when one is available.
8. Submits only newly published article URLs to IndexNow when the exported dataset contains new posts.

IndexNow uses a domain-owned key file at `public/d772724038266eacc802a5965280c40b.txt` and notifies participating search engines through the global IndexNow endpoint. It is used only for newly added article URLs; existing unchanged URLs are not resubmitted.

---

## Quick Start

### Prerequisites

- Node.js 20.9+
- npm

### Install

```bash
git clone https://github.com/techykaif/AutoBrief.git
cd AutoBrief
npm ci
```

### Run locally

```bash
npm run dev
```

The development server runs at `http://localhost:3000` by default.

### Build and run production locally

```bash
npm run build
npm run start
```

### Run tests

```bash
npm test
node --test apps-script/quality.test.cjs
```

---

## Environment Variables

### Website

The default static provider reads generated files from the repository, so articles are served without Google Sheets credentials. The visit counter (`POST /api/track`) and the visit total in `GET /api/status` do need the three `GOOGLE_*` variables below, with edit access to the `ANALYTICS` sheet.

If you explicitly use the Google Sheets provider, set:

```env
DATA_PROVIDER=sheets
GOOGLE_SERVICE_ACCOUNT_EMAIL=service-account@example.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
GOOGLE_SHEET_ID=your_google_sheet_id
```

The private key is normalized by the application so escaped newlines can be used in environment-variable based deployments.

### Automation secrets

The GitHub Actions RSS and export workflows require these repository secrets:

- `GOOGLE_SHEET_ID`
- `GOOGLE_SERVICE_ACCOUNT_EMAIL`
- `GOOGLE_PRIVATE_KEY`

The export workflow can additionally use:

- `VERCEL_DEPLOY_HOOK`

The Apps Script project needs these script properties:

- `GROQ_API_KEY`
- `GITHUB_TOKEN` (allowed to run workflows)
- `GITHUB_REPO` (as `owner/name`)

Never commit service-account credentials, private keys or tokens to the repository.

---

## API Reference

All API routes are available under `/api/*`. With the static provider, the list and search endpoints cover the latest 500 posts. `GET /api/post` can also load archived articles.

### `GET /api/news`

Returns published news and supports category filtering and a result limit (up to 50).

```bash
curl "http://localhost:3000/api/news?limit=10"
curl "http://localhost:3000/api/news?category=technology&limit=10"
```

### `GET /api/posts`

Returns one page of published news. `page` defaults to 1. `limit` defaults to 18, up to 50.

```bash
curl "http://localhost:3000/api/posts?page=2&limit=18"
```

### `GET /api/post`

Returns a single article by slug.

```bash
curl "http://localhost:3000/api/post?slug=example-slug"
```

### `GET /api/categories`

Returns available categories and their counts.

```bash
curl http://localhost:3000/api/categories
```

### `GET /api/search`

Searches titles, content, categories and authors. `q` can be up to 200 characters and `limit` up to 50.

```bash
curl "http://localhost:3000/api/search?q=electric%20vehicle&limit=10"
```

### `GET /api/health`

Returns a lightweight health response with status, timestamp, and application version.

```bash
curl http://localhost:3000/api/health
```

### `GET /api/status`

Returns article counts, the visit total, a category breakdown and the last update time.

### `POST /api/track`

Counts a visit, at most once every five minutes per browser.

---

## Data Model

The canonical application type definitions are in `lib/types.ts`.

A news post contains fields such as:

```json
{
  "id": "123",
  "title": "Final Title",
  "slug": "final-title",
  "content": "Article content",
  "summary": "Short summary",
  "category": "Technology",
  "categorySlug": "technology",
  "publishedAt": "2026-01-01T12:00:00.000Z",
  "author": "Author Name",
  "isFeatured": true,
  "sourceUrl": "https://example.com/original-story"
}
```

### Google Sheets source schema

The Sheets integration expects the `FINAL_BLOGS` sheet with the following zero-based column mapping:

| Index | Field |
|---:|---|
| 0 | `id` |
| 1 | `source_id` |
| 2 | `title` |
| 3 | `slug` |
| 4 | `content_base` |
| 5 | `summary_base` |
| 6 | `category` |
| 7 | `author` |
| 8 | `published_at` |
| 9 | `is_published` |
| 10 | `is_featured` |
| 11 | `seo_title_base` |
| 12 | `seo_description_base` |
| 13 | `processing_status` |
| 14 | `ai_summary` |
| 15 | `ai_content` |
| 16 | `ai_seo_title` |
| 17 | timestamp written by Apps Script (not read by the app) |
| 18 | `source_url` |

The static export is the stricter path: it publishes `LIVE` rows only and validates AI output before using it. The Sheets provider also includes `READY` rows and only filters out obvious formula or prompt text.

---

## Project Structure

```text
app/                    Next.js App Router pages and API routes
apps-script/            AI processing step (Google Apps Script) and its tests
components/             Reusable UI components
hooks/                  Client-side hooks
lib/                    Data providers, Google Sheets integration, types and utilities
scripts/
  rss/                  RSS ingestion automation
  export/               Static dataset generation
  apps-script/          More tests for the Apps Script logic
  setup/                One-time RSS source seeding
  googleSheets.ts       Sheets write access for the scraper
  check-env.ts          Environment validation helper
data/
  posts.json            Latest generated posts
  archive-index.json    Archived slug lookup index
  archive/*.json        Monthly archive shards
  meta.json             Generated dataset metadata
public/                 Static assets and generated sitemaps
.github/workflows/      Automation workflows
```

### Important entry points

- `lib/data-source.ts` - selects the static or Sheets data provider.
- `lib/static-data.ts` - reads recent posts and archive shards.
- `lib/google-sheets.ts` - Google Sheets integration.
- `scripts/rss/rssScraper.ts` - RSS ingestion.
- `apps-script/Code.gs` - AI processing (`masterAutomation`).
- `scripts/export/export-posts.ts` - generated dataset export.
- `app/page.tsx` - homepage.
- `app/api/*` - JSON API surface.

---

## Development Notes

- Next.js 16 with the App Router
- React 19
- TypeScript
- Tailwind CSS 4
- Google authentication via `google-auth-library`
- RSS parsing via `rss-parser`
- Vercel-compatible deployment configuration

`next.config.mjs` currently enables unoptimized image delivery and compression. It does **not** disable TypeScript build checking.

The static data provider keeps the deployed application independent from live Sheets reads while preserving the Sheets provider for explicit use cases.

---

## Troubleshooting

### Google Sheets authentication errors

If the RSS scraper or Sheets provider returns authorization errors:

1. Confirm the service account email is correct.
2. Confirm the target Google Sheet is shared with the service account.
3. Confirm the Google Sheets API is enabled for the relevant Google Cloud project.
4. Confirm `GOOGLE_PRIVATE_KEY` is correctly configured, including newline handling.

### Missing Google Sheet ID

Set `GOOGLE_SHEET_ID` to the ID contained in the Google Sheets URL:

```text
https://docs.google.com/spreadsheets/d/<GOOGLE_SHEET_ID>/edit
```

### Empty website data

For the static provider, verify that the generated files exist and contain valid JSON:

- `data/posts.json`
- `data/meta.json`
- `data/archive-index.json`

If the automation pipeline is the source of the problem, inspect the relevant GitHub Actions workflow run and the latest generated data commit.

### Archived article not found

An archived article must have a matching entry in `data/archive-index.json` and the corresponding monthly archive shard under `data/archive/`.

---

## Deployment

The repository includes a Vercel configuration (`vercel.json`) for the Next.js application.

Production deployment uses the generated static dataset committed under `data/`. When the export automation updates that dataset, the deployment flow can trigger a new Vercel build through the configured deploy hook.

For a deployment environment:

1. Configure the required build/runtime settings for the application.
2. Configure Google credentials only where the Sheets provider or automation requires them.
3. Keep service-account credentials in secure environment variables or GitHub Actions secrets.
4. Verify the generated data files are present after export.
5. Verify the health endpoint after deployment.

---

## Automation Safety Notes

AutoBrief treats generated news data as a production artifact. Changes to application code and changes to generated content are separate concerns:

- Application changes should be reviewed through the normal Git workflow.
- Generated `data/` changes are produced by the automation pipeline.
- Do not hand-edit generated JSON unless intentionally repairing the generated dataset.
- Keep credentials out of source control.

---

## Future Improvements

The following ideas are intentionally deferred until they can be added without destabilizing the current publishing pipeline:

- **Newsletter:** add a subscriber system with signup, confirmation, unsubscribe, scheduled digests, and dedicated addresses such as `newsletter@autobrief.blog`, `support@autobrief.blog`, and `replies@autobrief.blog`.
- **Article images:** carry suitable publisher-provided RSS image URLs through the pipeline and use the existing branded image as a fallback, with image-rights/usage rules verified before republication.

These are future work items, not part of the current production workflow.

---

## Contributing

Before changing application behavior:

1. Create an issue describing the change or problem.
2. Create a focused branch from `main`.
3. Keep the change scoped to the issue.
4. Run the relevant checks locally.
5. Open a pull request against `main`.
6. Review the diff and validation results before merging.

Documentation-only changes should remain documentation-only and must not modify production code or automation behavior.

---

## Current Production Philosophy

AutoBrief is intentionally automated and data-driven. The goal is not to introduce infrastructure changes simply because alternative architectures exist; changes should be made when they provide a concrete production benefit, solve a demonstrated problem, or reduce a meaningful operational risk.

For maintainers, start by checking the automation runs, generated data commits, and application health before treating an observed behavior as a production issue.

---

## License

This repository does not currently include a license file.
