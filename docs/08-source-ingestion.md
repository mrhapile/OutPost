# Public source ingestion

Phase 1 sources proposed by the PDFs: public Greenhouse, Lever and Ashby boards, YC hiring list, Hacker News jobs and RSS. Phase 2 adds read-only labelled Gmail alerts. Phase 3 adds public Product Hunt launches, funding news and public hiring signals. Each adapter requires current access/terms verification before activation; the PDF's examples are not proof of API availability.

## Source registry and poll contract

For each source store name, homepage/API endpoint, public-access evidence, allowed paths, rate policy, adapter version, cadence, last success, last count, failure reason and enabled flag. Default proposal: poll every 6–12 hours with conditional requests/backoff and retain a seven-day active discovery window. Do not access authenticated/private pages or solve CAPTCHAs. A zero result is recorded; alert after three days, not immediately assumed broken.

Normalize post to `source_id`, source URL, canonical URL, **direct role application URL when evidenced** (or labelled careers page/no path), external ID if any, title, company name/domain, location/remote, description text, stated stipend amount/currency/period or `not disclosed`, posted/observed times, contract type, requirements and `status_certainty=confirmed_vacancy|inferred_signal`. Validate that the apply URL resolves to the same role and does not redirect to an unrelated job; recheck before an owner clicks. Preserve original evidence URL and fetched timestamp. Strip scripts/markup, cap field length, reject dangerous URL schemes and malformed records. No external text enters a system prompt.

## Identity and freshness

Canonicalize tracking parameters and redirects cautiously. Use source external ID when stable, otherwise normalized canonical URL, and record aliases so reposts do not multiply opportunities. Company domain is a separate identity; a title match alone does not prove duplication. Discovery window of seven days is a feed filtering policy, not automatic deletion of previously reviewed/sent history. Re-verify live status before a new outreach draft if stale. Inferred company signal may create a company lead, but never a posted job.

## Errors and tests

Transient 429/5xx: bounded backoff and next source; invalid schema: quarantine item; 0 items: source-health counter; robots/terms disallow: disable adapter. Tests cover duplicate URLs with tracking params, changed titles, malformed HTML, senior prefilter, missing dates, stale items, signal-vacancy distinction and forbidden/private paths. Source: Feature Book §§Find; System Design §§3,4,9; MVP §§1–2.
