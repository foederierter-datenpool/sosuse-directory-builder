# sosuse-directory-builder
A federated directory of social support services (SoSuSe) in Germany. It combines
the directories of Caritas, Sozialplattform, the Deutsche Hauptstelle für
Suchtfragen (DHS) and Arbeiterwohlfahrt (AWO) with the Federal Statistical
Office's list of debt counselling centres, matches duplicates across the sources
and publishes one directory of Träger (providers), Einrichtungen (facilities),
Angebote (services) and addresses.

| | |
| --- | --- |
| Webapp | <https://foederierter-datenpool.github.io/sosuse-directory-builder/> |
| APIs | <https://sosuse.correlaid.org> (SPARQL, REST, GraphQL, Turtle download) |
| Engine | [`@directory-builder/core`](https://github.com/foederierter-datenpool/directory-builder-core) |
| API server | [`directory-api`](https://github.com/foederierter-datenpool/directory-api) |
| Project page | <https://civic-data.de/foederierter-datenpool/> |
| Contact | <mail@civic-data.de> |

**Status: prototype.** Built in 2026 at the [Civic Data Lab](https://civic-data.de)
in the project Föderierter Datenpool. The published data is a snapshot from a
manually started pipeline run and is not updated continuously.
The snapshot of 22 October 2026 holds about 37,300 Einrichtungen, 4,000
Angebote, 25,900 addresses and 4 Träger.

**Licence.** The code is MIT licensed, see [LICENSE](LICENSE). The licence and
attribution text declared for the published data are in
[`config/publication.ttl`](config/publication.ttl) and appear in the catalog on
the webapp's Download page.

## Use the data
No setup is needed to use the published directory:

- Browse and search in the [webapp](https://foederierter-datenpool.github.io/sosuse-directory-builder/).
  Switch on "Show federation process" to see how each source was mapped,
  matched and merged.
- Download the directory and the files behind it on the webapp's Download
  and Pipeline pages.
- Query it over SPARQL, REST or GraphQL. The webapp's
  [APIs page](https://foederierter-datenpool.github.io/sosuse-directory-builder/#/apis)
  ([source](webapp/content/apis.md)) has the endpoints, runnable examples and
  the limits of each interface.

Before building on it, note:

- Entity IRIs are not stable across snapshots. The identity registry is
  switched off (`:harvestingModeActive false` in `config/federation.ttl`), so a
  new run can give the same facility a different IRI. Keep the source record
  links and note which snapshot you used.
- Coverage is uneven. Four sources are national; AWO covers Berlin-Mitte
  and adjacent postcodes only. No result does not mean no support exists in an
  area. See [Sources](#sources).
- Errors in the data should be corrected at the source; the next run picks
  the correction up. Matches and values the sources cannot fix in time are
  curated in
  [`config/curation.ttl`](config/curation.ttl).

## How it works
This repo is a **use case** of [`@directory-builder/core`](https://github.com/foederierter-datenpool/directory-builder-core)
and holds no engine or webapp code, only what is specific to this federation:

- **Decisions** live in `config/federation.ttl`: the sources and their facts
  (URL, format, lift params), the target schemas and field mappings, the
  match/merge/resolve rules, run parameters, exporters, repository URL and
  title. `config/curation.ttl` adds curated `owl:sameAs` /
  `owl:differentFrom` pairs and `:ValueCorrection` entries.
- **Per-source code** lives in `sources/<name>/`: a `fetch.js` (how to get the
  data), an `extract.sparql` (how to extract entities from its lifted RDF),
  optional `extract.js` postprocessing, `transform-*.sparql`, and committed `static/` files for sources
  without an API.
- **Webapp material** lives in `webapp/`: the About page prose, the Query
  page's starting query, and the exporters the Download page loads at runtime.

Everything else is convention: every file path follows from the source names,
so the config contains no paths at all. The engines journal each executed step
as p-plan RDF (`data/ingest/ingest-log.ttl`, `data/pipeline/federate-log.ttl`),
and the webapp renders those journals and the pipeline's artifacts directly:
the site is built only from `config/` + `data/`, which it fetches at runtime.

The pipeline: fetch → lift (to RDF) → extract → map (onto the target schemas) →
match (cluster duplicates across sources) → merge → resolve (one value per
field), each stage written to `data/`.

## Prerequisites
- Node.js 24 (also used by the pipeline runner)
- Java (for [SPARQL Anything](https://github.com/SPARQL-Anything/sparql.anything), auto-downloaded on first run)

## Setup
```sh
npm install
```

## Run the pipeline
Two ways, both running the same engines, rooted at the instance directory (config/, sources/, data/).

Via command (root = where you invoke):
```sh
npm run pipeline   # ingest + federate
npm run ingest     # fetch + lift only
npm run federate   # federate existing ingest data, including geocoding
npm run vocabulary:build  # federation.ttl → data/target-vocabulary.ttl (RDFS + SHACL)
```

For a fresh checkout or after deleting `data/`, start with `npm run pipeline`.
`npm run federate` requires the lifted source data from a completed ingest.

Or programmatically:
```js
import { Pipeline } from "@directory-builder/core"

const pipeline = new Pipeline() // root defaults to process.cwd()
await pipeline.run() // ingest + federate
```
Outputs &rarr; `data/`

`pipeline`, `ingest` and `federate` load the committed `.env` and, when present,
the ignored `.env.local` from this directory. The committed file contains
non-secret geocoder defaults; shell/container settings take precedence.
These commands write local output. Publishing to GitHub requires the separate
`npm run publish:pages` command.

### Geocoding

Run `npm run federate` to geocode existing ingest data, or `npm run pipeline`
to fetch and ingest again. The committed `.env` requires a ready local Germany
Nominatim service on port 8088; the pipeline stops if it is unavailable. Other
settings use core's defaults.

SoSuSe enables geocoding in `config/federation.ttl` and keeps results in
`registry/geocache.json`. Core checks the cache first, then the configured
Nominatim service. Without `GEOCODE_REQUIRE_LOCAL=true` it falls back to the
throttled public service if the configured one is unavailable. Empty results
stay cached misses and retry when the provider or dataset changes.

For an offline rerun, use `GEOCODE_CACHE_ONLY=true npm run federate`; an
uncached complete address fails that run. `GEOCODE_RETRY_MISSES=true` retries
cached misses explicitly. Successful coordinates remain cached.

See the [core setup](https://github.com/foederierter-datenpool/directory-builder-core/tree/main/tools/nominatim) for
importing the database, and the [runner settings](deploy/README.md#geocoding-settings)
for Docker Compose / Coolify. Geocoding is done by the pipeline; the published
webapp uses the resulting coordinates without contacting the service.

## Sources
Each source has a folder under `sources/` and a declaration in
`config/federation.ttl`. The webapp's Sources page shows the same facts next to
the fetched fields.

| Source | Folder | Access | Format | Coverage | Delivers |
| --- | --- | --- | --- | --- | --- |
| Caritas | `caritas` | CariNet API, needs `CARITAS_API_KEY` | JSON | Germany | Einrichtungen, addresses |
| Sozialplattform | `sozialplattform` | Public search API | JSON | Germany | Einrichtungen, Angebote, addresses |
| Deutsche Hauptstelle für Suchtfragen (DHS) | `dhs` | Pages of the public Suchthilfeverzeichnis | HTML | Germany | Einrichtungen, addresses |
| Arbeiterwohlfahrt (AWO) | `awo` | Supplied files, committed in `static/` | JSON | Berlin-Mitte and adjacent postcodes | Träger, Einrichtungen, Angebote, addresses |
| Schuldnerberatung (Destatis) | `destatis` | Workbook `beratungsstellen-20260713.xlsx`, committed in `static/` | XLSX | Germany | Einrichtungen, addresses |

The two file sources do not update on their own: a newer AWO delivery or
Destatis workbook has to be committed to replace the old one.

**When a source changes its format.** Every source field that a mapping in
`config/federation.ttl` uses must appear in the extracted data. If a source renames
or drops a field, federation stops with `extracted output drifted from config`
and lists the missing fields, instead of publishing a directory without them.
Fix the source's `fetch.js`, `extract.sparql` or field declarations, then run
again. Only a fresh `npm run ingest` shows upstream changes; `npm run federate`
reuses the data of the last ingest.

### Caritas
Caritas fetching requires `CARITAS_API_KEY`. Put it in the ignored `.env.local`
for local runs, or set it in the runner's environment. Do not put it in the
committed `.env`. The configured CariNet URL points to the production service.
Completed Caritas API pages are saved under the ignored
`data/ingest/checkpoints/caritas/` directory. If a fetch is interrupted,
rerun `npm run ingest`: it checks the first page and total before reusing saved
pages. Changed first-page IDs or a changed total start a fresh fetch. The
checkpoint is removed after the complete raw file is written.
For large result sets, the fetcher reads from both ends of CariNet's title
sort and requires the reported number of distinct IDs before writing output.

The Caritas fetch keeps the original HTML description and adds a plain-text
version for `schema:description`. Extraction derives each detail-page URL from
the API's `number` field. Supplied coordinates are mapped to addresses;
enrichment uses them before consulting the geocache or Nominatim. This API
response has no category field, so Caritas does not supply `schema:category`.

Caritas extraction converts HTML and encoded characters in names, opening hours,
and description text to plain text, preserving paragraphs in longer fields.

### DHS
The DHS fetcher traverses the national search pages, deduplicates entry IDs,
checks HTTP status and page content, and retries transient failures. It downloads
up to three detail pages concurrently and keeps the detail section needed for
extraction. A missing detail page fails the harvest.

DHS groups up to 50 compact HTML records per file to reduce Java process
launches during lift. Core splits the lifted RDF into one file per page for
extraction.

### Contact values
Contact extraction splits unambiguous email and website lists and normalizes
complete German telephone numbers to `+49` format. Explicit extensions are kept;
ambiguous shorthand and questionable values remain available for review. Email
addresses and homepages retain multiple values through resolution.

Run `npm run check:contacts` after federation to write
`data/pipeline/contact-issues.json`, listing questionable contact fields and
postcodes from the extracted data. The report does not alter values.

## Run the webapp
The webapp ships with `@directory-builder/core`; this repo holds no webapp
code, only the modules and prose under `webapp/` it injects at runtime.
```sh
npm run webapp         # dev server against this repo's config/ + data/
npm run webapp:build   # production build → webapp/dist/
```

## Deployment
Before publishing, set GitHub **Settings → Pages → Source** to **GitHub Actions**.
If the `github-pages` environment restricts branches, allow both `main` and `pipeline-data`.

From your source checkout on `main`:

```sh
npm run publish:pages                      # Run pipeline, validate, prepare commit
npm run publish:pages -- --reuse-data       # Prepare from existing output instead
npm run publish:pages -- --dry-run          # Optional: preview existing files only
```

Choose one command. Reusing output requires a complete `data/` matching the current
configuration. The dry run only copies selected files into a temporary folder;
it does not run the pipeline, commit or push.

**Pushing is automatic.** The script creates a single parentless commit and
replaces remote `pipeline-data` using force-with-lease. It refuses to overwrite a remote
update made since preparation started. Local runs use your existing Git access;
the Coolify runner uses `GITHUB_PUSH_TOKEN` through a Git credential helper.
To push manually instead, change `const PUSH_AUTOMATICALLY = true` to `false`
at the top of `scripts/publish-pages.js`. The script then prints the push command.

In manual mode or after a failed push, keep the temporary directory until you
have pushed. Stay on `main` for pipeline
work: switching to `pipeline-data` and back can remove generated data from your working
checkout.

The snapshot contains configuration, webapp content/exporters, the package
manifest, deployment workflow and generated data. Raw downloads and lifted RDF
stay local; hidden files and old data-directory HTML indexes are excluded.
A generated `.gitignore` hides untracked local leftovers on the publication branch.

Pushes to `main` or `pipeline-data` build and deploy the webapp. Actions takes the package
manifest and webapp content/exporters from `main`, and `config/` plus `data/` from
the published `pipeline-data` snapshot. It regenerates `data/target-vocabulary.ttl`
from `main`'s `config/federation.ttl` for each deployment, so the Vocabulary page
updates without a pipeline run. Other pages use the snapshot's matching configuration
and data; changes to the pipeline output still require publishing a fresh snapshot.

To rebuild manually, choose **Actions → Deploy webapp → Run workflow → main**.
Actions installs the published npm core package and never runs the pipeline.
The finished `assets/` and `index.html` go into the Pages artifact, not the branch.

Run the fetcher and publisher tests with `npm test`; they do not harvest live
data, commit or push.

## Operations
How the published prototype is run today:

| Part | Where | What it does |
| --- | --- | --- |
| Pipeline runner | Container on the server `cdl-federation`, managed with Coolify ([guide](deploy/README.md)) | Stays running and idle. An operator runs `npm run publish:pages` inside it, which pushes the snapshot to the `pipeline-data` branch |
| Geocoder | A Nominatim service with a Germany import that the runner can reach ([setup](https://github.com/foederierter-datenpool/directory-builder-core/tree/main/tools/nominatim)) | Turns addresses into coordinates during the run |
| Webapp | GitHub Actions and GitHub Pages | Builds the site from `main` plus the `pipeline-data` snapshot on every push to either branch |
| APIs | Second Coolify resource on the same server ([guide](api/README.md)) | Serves SPARQL, REST and GraphQL from a snapshot that is baked into the image at build time |

A full update has three steps: start the pipeline run, check that the
webapp deployment in the repository's Actions tab succeeded, then redeploy the
API **with a build** so it downloads the new snapshot. Until the last step the
webapp and the API serve different snapshots.

What has to be kept:

- **`config/` and `sources/`** in this repository hold every decision: field
  mappings, match rules and the hand-curated cases. A new snapshot can be built
  from them and the current source data. Reproducing an earlier snapshot
  requires keeping that snapshot or its raw inputs.
- **`registry/geocache.json`** saves the geocoder lookups of earlier runs. The
  committed copy is not updated by the runner; commit a newer one after
  a run that geocoded many new addresses.
- **The runner's `pipeline-workspace` volume** holds its checkout, raw downloads
  and its own geocache. If it is lost, the next run fetches and geocodes everything
  again; no configuration is lost.
- **Two secrets**, set in Coolify: `GH_PAGES_TOKEN` (a fine-grained GitHub token
  with an expiry date, needed to push the snapshot) and
  `PIPELINE_CARITAS_API_KEY`.

Known limits of this setup:

- Runs are started manually, and each run fetches every source again. No
  schedule is configured.
- The API's base image is built when `directory-api` changes or its image
  workflow is started. Rebuild it and redeploy the API regularly to pick up
  updates of the Java runtime.
- `data/provenance.ttl` is close to GitHub's limit of 100 MiB per file. More
  sources will require splitting it or publishing it another way.
