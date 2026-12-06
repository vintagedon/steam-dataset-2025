---
title: "Steam Dataset 2025 — Release 1.0.1 PR review corrections"
description: "Per-finding record of the verified corrections applied to PR #6 (DS-2) — the seven November 13 review corrections, the November 22 sample-outcome correction and the November 28 review-sampling and release-fact corrections — their public verification, and the open review questions for the maintainer"
author: "VintageDon (https://github.com/vintagedon/)"
date: "2026-11-13"
version: "1.0.1-docs"
status: "active"
tags:
  - type: reference
  - domain: [release, data-engineering]
  - tech: [python, json]
related_documents:
  - "README.md"
  - "collection-outcomes.json"
  - "known-limitations.md"
  - "schema-provenance.json"
---

# PR review corrections — Steam Dataset 2025 (DS-2)

This document maps each verified review finding on
[PR #6](https://github.com/vintagedon/steam-dataset-2025/pull/6) to the change
that repaired it and the verification a reviewer can repeat from the repository
alone. The corrections were applied on top of reviewed head
`49c2a95a4ddb4ded9af75261698cbe314a18a2c7` by gate commits
`3961d686a9f5b6557420c33278abf271048a925f` (A1.1, claim and navigation set)
and the A1.2 walkthrough-proof commit; the PR head carries the final state.

## Findings and repairs

### T25-01 — music/other subtotal arithmetic

**Finding.** The published music/other subtotal (11,084) did not equal the sum
of the measured non-game/DLC/demo types.

**Change.** `docs/analytics/README.md` now publishes **12,084** records
combined, itemized as music 8,684, episode 2,274, video 699, advertising 212,
mod 126, series 82, hardware 7, with a pointer to the measured distribution.

**Verification.** Summing those seven categories in
`raw_corpus.success_record_type_distribution` of
[collection-outcomes.json](collection-outcomes.json) yields 12,084 (not
derived by subtracting game/DLC/demo from a total). Separately summing every
type in that distribution yields 239,341, equal to
`raw_corpus.metrics.success_records.value`.

### T25-02 — nonexistent repository embedding link

**Finding.** The notebook-data navigation linked
`02-semantic-game-discovery/02_embeddings_vectors.npy` as if it were a tracked
repository file; the file is not in the repository (the same page says it is
package-only).

**Change.** `steam-dataset-2025-v1/notebook-data/README.md` now labels the
`.npy` as release-package-only in the structure diagram, navigation guide and
file-specification section, pointing to `docs/data-access.md` and the
[artifact reference](artifact-reference.json) with the explicit prerequisite to
download and extract a release package first. The beginner example in
`steam-dataset-2025-v1/README.md` carries the same label. No `.npy` file was
added or manufactured.

**Verification.** Every relative link in the touched documents resolves on
disk; the `.npy` is referenced only as a package asset, never as a repository
path.

### T25-03 — walkthrough input path contract

**Finding.** The published walkthrough decompressed
`data/01_raw/steam_2025_5k-dataset-reviews_20250901.json.gz` but then opened
`steam_2025_5k-dataset-reviews_20250901.json` at the working directory, so
executing the snippet verbatim from the repository root raised
`FileNotFoundError`.

**Change.** `docs/release-1.0.1/README.md` states the start directory (the
repository root containing `data/`) and the Python step opens
`data/01_raw/steam_2025_5k-dataset-reviews_20250901.json`. See A1.2 proof
below.

### T25-04 — packaging phase navigation

**Finding.** The milestones table labeled Phase 10 "Dataset Packaging" while
linking `work-logs/10-pc-requirements-materialization/` (PC requirements
work); packaging is phase 11.

**Change.** Root `README.md` Phase 10 is relabeled PC Requirements
Materialization; "Dataset Packaging" now identifies Phase 11
(`work-logs/11-packaging-the-release/`) and Phase 12 (notebook generation) is
listed. No historical phase was renumbered.

**Verification.** Each milestone row's label matches the directory it links.

### T25-05 — schema DDL availability

**Finding.** A "Full PostgreSQL DDL" row linked the filename
`steam-dataset-2025-full-schema.sql` at
[schema-provenance.json](schema-provenance.json), which is a deferral record,
not SQL.

**Change.** `steam-dataset-2025-v1/README.md` now describes the link as the
schema-provenance deferral record — verified `schema.sql` extraction is
deferred, no full DDL is published yet — and names the unblock conditions
recorded there.

**Verification.** No link text or prose in the touched documents promises an
extracted schema; deferred dump-dependent fields remain null with reasons in
schema-provenance.json.

### T25-06 — sample row count, grain and filename

**Finding.** `data/01_raw/README.md` described the reviews sample as
"~36,000+" (a loose lower bound) with `.json` link text pointing at `.json.gz`
targets.

**Change.** The rows now publish measured values at stated grain: the reviews
sample holds **37,778 review records across 3,993 of 8,711 sampled
applications** (2025-09-01 merge, review-record grain; 11,202,479 B
compressed, 53,584,150 B decompressed); the games run covers 8,711 sampled
applications with 7,967 successful appdetails records of which 5,000 are type
`game` (2025-08-31 run; 14,089,513 B compressed, 106,144,477 B decompressed).
Link text names the exact `.json.gz` basenames.

**Verification (cross-gate).** The row's 37,778 equals the review-record count
measured independently by the A1.2 walkthrough execution below, and both link
texts equal their targets' basenames exactly.

### T25-07 — unsupported English-only qualification

**Finding.** `collection-outcomes.json` and
`steam-dataset-2025-v1/README.md` described the 1,048,148 packaged reviews as
"English-language". The retained collector requested `language=all`; that
request does not measure the package's language distribution, and the sample's
measured mix (51.6% English) is a sample-grain fact.

**Change.** The JSON now records the collection request (`language=all`) and
states the packaged corpus's language composition is unverified pending
dump/CSV verification; the v1 README statistic row drops the English-only
qualification; `known-limitations.md` carries the `language=all` fact; the
same claim family found by a targeted search of the release-reference, root,
v1 and data-access documents (five occurrences in
`steam-dataset-2025-v1/DATASET_CARD.md`) is qualified the same way. The
independently measured sample-language counts and historical source records
were preserved, not blanket-replaced.

**Verification.** The targeted search over
`docs/release-1.0.1/*`, root `README.md`,
`steam-dataset-2025-v1/{README.md,DATASET_CARD.md,DATA_DICTIONARY.md}` and
`docs/data-access.md` finds no remaining occurrence of the unsupported claim;
the only surviving "English-language" text is the statement that such claims
have been qualified.

## A1.2 walkthrough proof (T25-03)

The walkthrough block was extracted verbatim from the immutable reviewed
commit with
`git show 49c2a95a4ddb4ded9af75261698cbe314a18a2c7:docs/release-1.0.1/README.md`
into a scratch fixture containing a clean repository root with the
hash-verified sample at `data/01_raw/`
(SHA-256 `2be129e154505381c77800ca96ea11f09b8db96ddbd2db935c8421cbb4c35a8c`,
matching the tracked Git LFS pointer and the value pinned in the walkthrough):

- **Historical snippet, clean scratch root:** `gunzip` succeeds, the Python
  step raises
  `FileNotFoundError: 'steam_2025_5k-dataset-reviews_20250901.json'`,
  exit status 1.
- **Amended snippet, same documented layout (fresh root):** exit status 0 with

```text
sampled applications: 8711
applications with >=1 review: 3993
review records: 37778 | non-empty text: 37755
top languages: [('english', 19487), ('schinese', 5209), ('russian', 3756)]
```

Every stated count reconciles: 8,711 sampled applications; 3,993 with reviews;
37,778 review records; 37,755 non-empty; English 19,487; Simplified Chinese
5,209; Russian 3,756. The interpreter was Python 3.14.4. No hand-edited
working-directory workaround was used, and the frozen source and sample bytes
hash-identical before and after the runs (tracked LFS pointers and retained
sample unchanged).

## Sample outcome consistency — F25-01 (2026-11-22, amendment Spec 01b)

**Finding.** The `data/README.md` summary published the sample's collection
outcome at the wrong grain: the sample table described the games file as an
"8,711-record run (5,000 successes)" and the quality table listed
"5,000/8,711" as the record-grain collection outcome. 5,000 is the game-only
subset, not the count of successful fetches, so both cells divided game-only
successes by all sampled applications. The prior repair had fixed
`data/01_raw/README.md` but missed this summary.

**Change.** Both cells in `data/README.md` now publish the measured outcome at
record grain and name the game-only subset as a subset, matching the
`data/01_raw/README.md` phrasing already in place: the sample table reads
"8,711-record run (7,967 successful appdetails records, of which 5,000 are
type `game`)" and the quality table reads "7,967/8,711 (91.4591%) successful
appdetails records in the 5K run; 5,000 of those successes are type `game`".
Gate commit `043f5735eb4f7f01d2b651a45f46e9107ac7ac2b` on the DS-2 branch;
no historical log or original evidence file changed.

**Verification (reproduction from the repository alone).** Download the
tracked games sample, verify it against the pinned digest, and count each
grain separately:

```bash
wget -O steam_2025_5k-dataset-games_20250831.json.gz \
  https://media.githubusercontent.com/media/vintagedon/steam-dataset-2025/main/data/01_raw/steam_2025_5k-dataset-games_20250831.json.gz
sha256sum steam_2025_5k-dataset-games_20250831.json.gz
# 3b46222510ad64b87e8a0c63c92dba8f5788e0b8abdd4a1f3471ca0d7a70f2af
python3 - <<'EOF'
import gzip, json
doc = json.load(gzip.open('steam_2025_5k-dataset-games_20250831.json.gz', 'rt'))
recs = doc['games']
ok = [r for r in recs if r.get('app_details', {}).get('success') is True]
games = [r for r in ok if r['app_details'].get('data', {}).get('type') == 'game']
print(len(recs), len(ok), len(games), f'{len(ok)/len(recs)*100:.4f}%')
EOF
# 8711 7967 5000 91.4591%
```

Any published rate must use the successful-fetch grain (7,967/8,711), never
game-only successes over all applications (5,000/8,711). Checked the other
public sample summaries for the same confusion: the 57.4% in
`docs/analytics/steam-5k-dataset-analysis.md` is the games share of all
8,711 records (5,000 + 1,792 DLC + 1,919 other = 8,711, where "other"
reconciles as 1,175 successful non-game/DLC types plus 744 failed fetches) —
a composition share, not a retrieval rate — and stays; the 5K game-subset
naming elsewhere is legitimate and unchanged. An adversarial validator that
re-derives these counts from the hash-verified sample and checks both cells
fails against reviewed head `ab90945ea2811e85dd727e19f85d23c117e88da4`
(exit 1, citing the old "5,000/8,711" cell) and passes against this repair
(exit 0).

## Review sampling and release facts — F25-02 to F25-06 (2026-11-28, amendment Spec 01c)

Applied on top of reviewed head `e6dc9614eb2e96765d172c95f373ea65f99cda66`
by gate commits `43d712b19fedf051818d0f6dbe0bdd922f81853a` (A3.1, review
sampling and purchase type) and `cb819ffaf4c03a9f1fe86baaa61fa86da4dced8b`
(A3.2, release version facts and restore block). Three kinds of evidence are
kept apart below: what the retained request code proves, what the saved 5K-run
sample shows at its own grain, and what Valve's current documentation says.
The documentation interprets omitted request filters; it does not prove that
every 2025 response came from today's server implementation.

### Review sampling — F25-02

**Finding.** About ten public places described the review corpus as "up to
100 most recent reviews per covered application" (root `README.md` twice,
`docs/citation.md`, `docs/data-access.md`, `docs/limitations.md` twice,
`collection-outcomes.json`, `known-limitations.md`,
`steam-dataset-2025-v1/README.md`), and `data/README.md` said "10 recent
reviews per application". Nothing in the collector asks for recency.

**Evidence.** The collector
(`work-logs/06-full-data-set-import/collect_full_reviews.py:134`; the same
URL in `work-logs/04-postgresql-schema-analysis/04-06-reviews-enrichment-script.py:128`
and `04-07-db-reviews-enrichment-script.py:116`) makes one request per
application to
`https://store.steampowered.com/appreviews/{appid}?json=1&num_per_page=100&language=all`,
with no `filter`, `day_range`, `purchase_type` or `cursor`. Valve's
[getreviews page](https://partner.steamgames.com/doc/store/getreviews)
(retrieved 2026-11-28) marks this endpoint deprecated in favor of
[IUserReviewsService/GetAppReviews](https://partner.steamgames.com/doc/webapi/IUserReviewsService),
which takes the same filters. There, an omitted `filter` means the Helpful
sort, which widens `day_range` (default 30 days) until it finds reviews.

In the retained sample (`data/01_raw/steam_2025_5k-dataset-reviews_20250901.json.gz`,
SHA-256 `2be129e154505381c77800ca96ea11f09b8db96ddbd2db935c8421cbb4c35a8c`;
8,711 application records, 37,778 reviews, newest created 2025-09-01): of
the 453 applications with at least 300 query-total reviews, 229 (50.6%)
returned 9 or fewer and 65 (14.3%) returned 100. Of the 401 that returned two
or more, 39 (9.7%) were ordered newest-first by `timestamp_created`, and none
of the 65 full pages was. (Counting pages of 0 or 1 review as trivially
ordered gives 91 of 453, about one in five.) For the ten largest titles, the
oldest returned review falls 28.5 to 35.2 days before the sample's newest
review. These are sample-grain figures, not measurements of the
1,048,148-review release.

**Change.** Every site now describes the first page, up to 100 reviews, of
Steam's default helpfulness ranking within a recent window, all languages:
not a recency sample and not complete. `known-limitations.md` separates the
three evidence classes; `collection-outcomes.json` records the request
template, omitted parameters, documented defaults with retrieval date, and
the sample-grain evidence under an explicit grain label.

**Remaining uses of the phrase, each unrelated to review sampling.**
`steam-dataset-2025-v1/DATASET_CARD.md` line 197 compares the age of other
public datasets; `work-logs/07-vector-embeddings/README.md` line 31 is a
historical app-record deduplication rule. The only other occurrence is the
quoted finding above.

### Steam-purchase reviews only — F25-03

**Finding.** No public document said that non-Steam-purchase reviews are
excluded.

**Evidence.** The collector omits `purchase_type`; Valve documents its
default as Steam purchases only. All 37,778 reviews in the retained sample
have `steam_purchase` true (439 of them also have `received_for_free`
true). This is the documented default, corroborated by the sample. It is not
a census of the full published corpus.

**Change.** New "Steam-purchase reviews only" limitation in
[known-limitations.md](known-limitations.md#steam-purchase-reviews-only),
`purchase_type_limitation` in the `review_corpus` entry of
[collection-outcomes.json](collection-outcomes.json), and purchase-type and
language rows in `docs/limitations.md`.

**Reproduce F25-02/F25-03 from the repository alone** (Python 3.9+, stdlib):

```bash
wget -O steam_2025_5k-dataset-reviews_20250901.json.gz \
  https://media.githubusercontent.com/media/vintagedon/steam-dataset-2025/main/data/01_raw/steam_2025_5k-dataset-reviews_20250901.json.gz
sha256sum steam_2025_5k-dataset-reviews_20250901.json.gz
# 2be129e154505381c77800ca96ea11f09b8db96ddbd2db935c8421cbb4c35a8c
python3 - <<'EOF'
import gzip, json
recs = json.load(gzip.open('steam_2025_5k-dataset-reviews_20250901.json.gz'))['reviews']
big = [r['review_data'] for r in recs if r['review_data']['query_summary'].get('total_reviews', 0) >= 300]
n = [len(d.get('reviews') or []) for d in big]
two = [d['reviews'] for d in big if len(d.get('reviews') or []) >= 2]
nf = sum(all(a['timestamp_created'] >= b['timestamp_created'] for a, b in zip(p, p[1:])) for p in two)
allr = [x for r in recs for x in (r['review_data'].get('reviews') or [])]
print(len(big), sum(k <= 9 for k in n), sum(k == 100 for k in n), nf, len(two), len(allr), sum(x['steam_purchase'] for x in allr))
EOF
# 453 229 65 39 401 37778 37778
```

### Release PostgreSQL version — F25-04

**Finding.** An earlier revision of `known-limitations.md` said statements of
16.10 were wrong, and the root README, `docs/citation.md`,
`docs/infrastructure.md`, `docs/methodologies/README.md` and
`steam-dataset-2025-v1/DATASET_CARD.md` presented 16.14 (the later 2026-08-03
measurement) as the collection database version, while `steam-dataset-2025-v1/DATA_DICTIONARY.md` still said
16.10.

**Evidence.** A bounded range read of the official record's
`steam_dataset_2025_power_users_dump_v1.zip` (2026-11-28; 7 requests, each
HTTP 206 with the requested `Content-Range`, 72,236 bytes in total, no full
download) read the ZIP64 end records, the three-entry central directory, the
`dump.toc` and `pg_dump.log` members and the first 4 KiB of the `.dump`
member. Both small members decompress to the CRC-32 and size in the central
directory (`dump.toc` `105bfc82`, 9,110 bytes; `pg_dump.log` `ac01050b`,
2,797 bytes). `dump.toc` records "Dumped from database version: 16.10" and
"Dumped by pg_dump version: 16.10", archive created 2025-09-29 19:22:22 EDT,
format CUSTOM, database `steamfull`. The `.dump` header (`PGDMP`, archive
format 1.15) carries the same two version strings. 16.14 is the same server,
upgraded, as measured on 2026-08-03.

The archive has a `vector` extension entry with no version, so the
release-time pgvector version is unverified from the artifact. 0.8.0 is a
2026-08-03 server observation. The packaging-time report
`work-logs/11-packaging-the-release/schema_analysis_report.md` (generated
2025-09-29 09:03 UTC on `steamfull`) also lists v0.8.0, which corroborates
but does not verify the dumped extension.

**Change.** Release-time statements now say 16.10 with the archive as the
source; later-server statements say 16.14 with the 2026-08-03 date; pgvector
is labeled accordingly. Every remaining 16.10 or 16.14 in current public
documents fits one of those two roles; the 16.10 values in historical
`work-logs/` phase records describe the release-era server and are
unchanged.

**Register verdicts reversed or narrowed.** In the maintainer's internal
claim register (not published), the November 13 truth-patch verdicts
**C-010, C-031, C-050, C-071, C-080, C-090 and C-101** treated 16.14, the
2026-08-03 measurement, as the release's database version and marked 16.10 statements contradicted or partly
contradicted. For the release, this
artifact evidence reverses them: 16.10 is the release-time version and 16.14
is a later, dated server fact. Where those verdicts also covered pgvector
0.8.0 (C-031, C-071), they are narrowed to a 2026-08-03 server observation
with the release-time version unverified.

**Reproduce from the official record** (the record is immutable, so the byte
offsets are stable):

```bash
URL='https://zenodo.org/records/17266923/files/steam_dataset_2025_power_users_dump_v1.zip?download=1'
curl -sS -r 7204000413-7204002258 -o toc.deflate -w '%{http_code}\n' "$URL"   # 206
sha256sum toc.deflate
# 28ed4d803dc401f4fff695ccef2720b06496719d9e4bd8075daf403b2d748edd
python3 -c "import zlib;d=zlib.decompress(open('toc.deflate','rb').read(),-15);print(len(d),format(zlib.crc32(d),'08x'));print(d.decode().splitlines()[9])"
# 9110 105bfc82
# ;     Dumped from database version: 16.10 (Ubuntu 16.10-1.pgdg24.04+1)
```

### Restore instructions — F25-05

**Finding.** `steam-dataset-2025-v1/README.md` ran
`pg_restore -d steam_dataset_2025 steam_dataset_2025_full.dump`. No such file
exists in the package.

**Evidence.** The central directory lists
`steam_dataset_2025_power_users/steam_dataset_20250929.dump`, `dump.toc` and
`pg_dump.log`. The TOC's objects are owned by `steam_user` (114 entries),
`postgres` (5) and `clusteradmin_pg01` (2), so a plain restore errors on
missing roles, and the archive includes the `vector` extension.

**Change.** The v1 README block now unzips the package, names the real member
path, creates the `vector` extension, restores with
`--no-owner --no-privileges`, requires PostgreSQL 16 or newer, and is
labeled not test-restored. `docs/data-access.md` carries the same commands.
No restore was attempted.

### Leftover sample count — F25-06

**Finding.** `docs/release-1.0.1/README.md` said "the games run reports
5,000 successful detail fetches".

**Change.** It now uses the Spec 01b grain: of 8,711 sampled applications,
7,967 have successful appdetails records and 5,000 of those are type `game`
(reproduction in the F25-01 section above).

### Validation

An adversarial validator checks each claim family on the public
documentation surface: no recency-sampling claim; the corrected
description at every named site; the Steam-purchase limitation; a release or
dump role for every 16.10 and a 2026-08-03 later-server date for every 16.14; the
release-time pgvector version unverified; the restore block's member path,
flags, extension, version requirement and label; and the F25-06 grain. At
reviewed head `e6dc961` it fails gate A3.1 with 23 failures and gate A3.2
with 25 (exit 1). It passes both gates against the repair (exit 0).

## Final items from the review of 3bc514d (2026-12-06)

The automated review of closeout head `3bc514d` raised two items. Both are
fixed in the commit that adds this section, under Don's approval of
2026-12-06, which also approved merging this pull request.

- **Dataset card sampling lines.** `steam-dataset-2025-v1/DATASET_CARD.md`
  still said "10 reviews per application for initial release" (Collection
  Methodology, item 4) and "Only 10 reviews per app in initial collection"
  (Technical Limitations, item 2), so the F25-02 statement that every site
  was corrected did not hold for that file. Both lines now carry the same
  description as the other sites. The collector asked for up to 100 per
  application; about 9 per covered application (1,048,148 across 117,311) is
  an observed average, not a sampling parameter.
- **`review_type` omitted.** The collector sets no `review_type` either. It
  is now listed in `collection-outcomes.json` (`omitted_parameters`) and in
  `known-limitations.md`. Valve's IUserReviewsService documentation gives
  its default as all review types, so no published sampling claim changes.

Approving the merge accepts these corrections, which answers D25-01 to
D25-04 below.

## Deferred lane (unchanged by these corrections)

The dump/schema deferrals recorded by the parent change remain: verified dump
acquisition/decoding was unavailable, so released-population fields in
[collection-outcomes.json](collection-outcomes.json) stay null with reasons,
[schema-provenance.json](schema-provenance.json) records the `schema.sql`
extraction deferral and its unblock conditions, and the 481-row difference
between raw unique successful AppIDs (239,183) and packaged application rows
(239,664) remains unresolved with no asserted cause. Nothing in this repair
reopens Q-03 or claims the difference resolved. The bounded F25-04/F25-05
range read (end records, central directory, two small members and a 4 KiB
prefix) is not a dump acquisition or decode and does not lift these
deferrals.

## Review questions

These remain maintainer decisions; no answer is inferred from the
verifications above.

- **D25-01:** Accept these corrections on PR #6?
- **D25-02:** Accept retaining the existing dump/schema deferrals?
- **D25-03:** Accept the sample-outcome correction (F25-01), aligning
  `data/README.md` with the measured 7,967/8,711 record-grain outcome?
- **D25-04:** Accept the review-sampling and release-fact corrections
  (F25-02 to F25-06)? Yes / No.
