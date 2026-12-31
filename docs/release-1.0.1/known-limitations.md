---
title: "Steam Dataset 2025 v1.0.0 — Known Limitations"
description: "Measured collection outcomes, sampling boundaries, temporal and language limitations, and deferred schema verification for the published v1.0.0 release"
author: "VintageDon (https://github.com/vintagedon/)"
date: "2026-11-13"
version: "1.0.1-docs"
status: "active"
tags:
  - type: reference
  - domain: [data-quality, release]
  - tech: [postgresql, jsonb, pgvector]
---

# Known Limitations — Steam Dataset 2025 v1.0.0

This page states, at the grain each number was measured, what the published
v1.0.0 release does and does not support. Machine-readable values live in
[collection-outcomes.json](collection-outcomes.json); package facts live in
[artifact-reference.json](artifact-reference.json). The per-finding record of
the corrections applied to these claims sits in
[pr-review-corrections.md](pr-review-corrections.md). Database-grain figures are
dated measurements from a read-only session on 2026-08-03 unless marked
otherwise; re-verification against the released dump is deferred (see
[schema-provenance.json](schema-provenance.json)).

## Collection outcomes (measured 2026-11-13, raw corpus)

The retained raw application corpus is 526 batch files holding 262,791 result
records. Of those, 239,341 records are successes (91.0766% at record grain)
and 23,450 are failures. 239,183 unique AppIDs were successfully collected;
158 success records repeat an already-collected AppID.

These are **record-level** facts:

- The 91.0766% fraction is neither HTTP request success nor unique-app
  catalog coverage. Its denominator is retained result records, not attempts
  reconstructable as HTTP requests.
- All 23,450 failure records omit the requested AppID. No per-application
  failure manifest exists, and HTTP-attempt completeness cannot be measured
  from the retained corpus. Failure-cause breakdowns (delisted, region-locked,
  invalid ID, API error) previously published in repository documentation had
  no retained source and have been removed.
- The earlier published "56% success rate / 134,212 successful retrievals /
  105,452 failures" family described an intermediate collection stage, not
  the retained corpus, and has been removed in favor of the measured values
  above.
- The raw corpus itself is not published.

## Population of the packaged database

The packaging-time schema analysis (tracked at
`work-logs/11-packaging-the-release/schema_analysis_report.md`) records
239,664 application rows, 1,048,148 review rows, 101,226 developers and
85,699 publishers. Raw unique successful AppIDs (239,183) and packaged
application rows (239,664) differ by exactly 481; because verified-dump
decoding was deferred, this difference is **unresolved**. No join between the
raw corpus and the released artifact has been established, and no cause is
asserted for the 481-row difference.

## Review corpus is a bounded sample, not a complete history

Reviews were collected as a bounded per-application sample covering 117,311
applications (dated 2026-08-03 measurement). Each covered application holds
the first page, up to 100 reviews, of Steam's default helpfulness ranking
within a recent window, in all languages. It is not a recency sample of the
newest reviews, and it is not a complete historical review archive; "complete
historical coverage" claims and the earlier recency-sample description have
been removed. Three kinds of evidence support this, and they are kept apart:

- **What the retained request proves.** The collector
  (`work-logs/06-full-data-set-import/collect_full_reviews.py`, line 134; the
  5K-era scripts in `work-logs/04-postgresql-schema-analysis/` use the same
  URL) sends one request per application to
  `https://store.steampowered.com/appreviews/{appid}?json=1&num_per_page=100&language=all`.
  It sets no `filter`, `day_range`, `purchase_type`, `review_type` or
  `cursor`, so it never pages past the first response.
- **What Steam's current documentation says** (retrieved 2026-11-28).
  [User Reviews - Get List](https://partner.steamgames.com/doc/store/getreviews)
  marks the `appreviews` endpoint deprecated and points to
  [IUserReviewsService/GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService),
  which "takes the same filters". There, an omitted `filter` defaults to the
  Helpful sort, which "widens day_range until it finds results"; `day_range`
  defaults to 30 days; `purchase_type` defaults to Steam purchases. This is
  today's documentation. It explains the omitted filters but does not prove
  that every 2025 response came from today's implementation.
- **What the saved sample shows.** In the retained 5K-run sample
  (`data/01_raw/steam_2025_5k-dataset-reviews_20250901.json.gz`, 8,711
  application records, 37,778 returned reviews, newest review created
  2025-09-01), 453 applications had at least 300 query-total reviews. Of
  those, 229 (50.6%) returned 9 or fewer reviews and 65 (14.3%) returned a
  full page of 100. Among the 401 with two or more returned reviews, 39
  (9.7%) came back newest-first by `timestamp_created`; none of the 65 full
  pages did. For the ten largest titles, returned reviews span roughly the 30
  days before the sample's newest review. These are sample-grain
  measurements; they are not measurements of the published 1,048,148-review
  corpus.

The collector requested `language=all`; that request does not measure the
packaged corpus's language composition, which remains unverified pending
dump/CSV verification. Review records include author account identifiers
(`author_steamid`); the reuse decision for unchanged packages is tracked
separately and is not settled here.

### Steam-purchase reviews only

Because the collector omitted `purchase_type`, Steam's documented default
applies: only reviews by users who bought the application on Steam. Reviews
written by users who activated a key bought elsewhere, or who otherwise did
not purchase on Steam, are excluded. Every one of the 37,778 reviews in the
retained 5K-run sample has `steam_purchase` true (439 also have
`received_for_free` true). That corroborates the documented default for the
sample; it is not a census of the full published corpus. Analyses of review
sentiment or volume should not be read as covering all reviewers.

### `recommendations_total` tracks Steam-purchase reviews, and a blank is unknown

`recommendations_total` is a count that Steam's store sends with each game. In
our 2025 data it closely tracks the number of reviews from people who bought
the game on Steam. We found no Valve documentation that defines it, so treat
that as an observation.

For a free game, purchase reviews can be a small share of all reviews. Doki
Doki Literature Club! shows 420 here, from 2025. In December 2026 Steam's
store counted 237,020 reviews for it across all purchase types. Once Human is
blank here, against 198,879. The dates differ, so these are examples and don't
measure the 2025 gap.

**Using it safely**

- **Leave blanks blank.** Don't fill them with 0. Where we could check, a
  blank nearly always went with 100 or fewer Steam-purchase reviews, but three
  games had more, one of them 299.
- **Don't rank free games by it, or compare free games with the rest.** Games
  can move between free and paid, so free games may not be comparable with
  each other either.
- **For games not marked free, it is a close guide** to Steam-purchase
  reviews. It isn't an exact count or a total.
- **The released tables have no reliable all-purchase review total per game.**
  Counting rows in `reviews` won't give one, because that table holds at most
  100 per application, all marked as Steam purchases.

**How this was checked (2026-12-30, repeated independently 2026-12-31).** The
column was compared with the purchase-only totals Steam returned for 85,897
games in the same 2025 collection.

| Games | Over 100 purchase reviews | Column filled | 100 or fewer | Column filled |
|---|---:|---:|---:|---:|
| Marked free | 425 | 425 | 3,266 | 0 |
| Not marked free | 19,420 | 19,417 | 62,786 | 6 |

Nine games break the pattern: three are blank above 100, and six are filled at
100 or fewer. The smallest value any game has in the column is 101. Where both
numbers exist, 19,798 of 19,848 agree within 5%. They come from separate
requests, so different collection times may explain some of the gaps. The
other 64,382 games have no saved total and were not tested. The public 5K
sample files hold both numbers and show a similar pattern, so anyone can
repeat the check on that sample.

## Temporal range

Release dates are stored as recorded by Steam. Unfiltered values span
1969-12-31 through 9998-12-31, including sentinel and outlier values (204
rows dated after 2025 per the dated measurement). Unqualified "1997-2025"
range claims have been qualified: longitudinal work requires an explicit
date filter and should state it.

## Language and text limitations

- For the packaged release, language composition of the review corpus is
  **unverified** pending dump/CSV verification; "English-language reviews"
  claims have been qualified accordingly.
- The publicly tracked 5K-era sample
  (`data/01_raw/steam_2025_5k-dataset-reviews_20250901.json.gz`) measured
  51.6% English, 13.8% Simplified Chinese and 9.9% Russian review text at its
  grain — see the [walkthrough](README.md#small-text-analysis-walkthrough).
  Sample composition must not be extrapolated to the release.

## Schema documentation and `schema.sql`

No verified `schema.sql` extraction exists at the repository root. The two
historical schema documents (`docs/postgresql-database-schema.md` and
`steam-dataset-2025-v1/DATA_DICTIONARY.md`) describe a database that does not
match the packaged release (they predate it) and are marked superseded in
place. Verified schema extraction is deferred; see
[schema-provenance.json](schema-provenance.json) for the deferral record and
unblock conditions. No restore or bootstrap guarantee is advertised.

## Architecture and index facts

The packaged database's index inventory (packaging-time record) is B-tree
plus two HNSW vector indexes (applications 1,872 MB, reviews 7,930 MB).
There is no RUM and no GIN index on any public table. Lexical or hybrid
search is **not implemented** in v1.0.0; any GIN/RUM DDL seen in older
methodology documents is an illustrative proposal, not the shipped database.

## Versions

The release was dumped from **PostgreSQL 16.10**. The published archive's
own `dump.toc` records "Dumped from database version: 16.10" and "Dumped by
pg_dump version: 16.10", archive created 2025-09-29, format CUSTOM, and the
`.dump` member's header carries the same two version strings (bounded range
read of the official Zenodo ZIP, 2026-11-28; see
[pr-review-corrections.md](pr-review-corrections.md#release-postgresql-version--f25-04)).
The **16.14** value is a later observation: the same server, upgraded, as
measured in a read-only session on 2026-08-03. It is not the release's
version, and an earlier revision of this page that called the 16.10
statements wrong has been reversed.

The release-time **pgvector** version is **unverified** from the artifact:
the archive records a `vector` extension entry but no version. pgvector 0.8.0
is a 2026-08-03 server observation; the packaging-time schema report
(`work-logs/11-packaging-the-release/schema_analysis_report.md`, generated
2025-09-29 on the source database) also lists v0.8.0, which corroborates but
does not verify the dumped extension version. Older documents stating
pgvector 0.5.0 describe an earlier development environment.

Restoring the power-user dump requires PostgreSQL 16 or newer with the
pgvector extension available. The documented restore commands have not been
test-restored.

## Citation classes

Version DOI `10.5281/zenodo.17266923` for version-specific citations;
concept DOI `10.5281/zenodo.17266922` for version-agnostic references and
badges. `10.5281/zenodo.17286923` is an invalid typo that appeared in 22
places and has been corrected. See
[artifact-reference.json](artifact-reference.json).

## Successor dataset

A 2026 successor collection is in progress and not yet published. No public
link is provided until it is accepted and publicly reachable; this
maintenance work does not depend on it.
