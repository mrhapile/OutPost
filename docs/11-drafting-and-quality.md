# Drafting and quality gate

Phase 1 creates drafts only. Templates T1–T3 and T7 are in `21-outreach-content.md`; every outbound follow-up/reply has its own review. Inputs are verified profile facts (up to three relevant projects), sourced company facts, opportunity evidence, selected named contact and exact proposed ask. Unknown bracket value blocks the draft rather than appearing in output.

## Requirements

- Subject maximum eight words; body maximum 120 words including signature, counted by deterministic whitespace/token policy. LinkedIn note maximum 300 characters and manual paste only.
- At least two distinct, substantive company facts with source URLs **stored internally** and at least one verified profile fact. Every claim and number maps to stable fact/evidence IDs; the source PDF's illustrative project names and figures cannot be used.
- Honest first-year positioning; short, specific ask; no flattery, generic opening, mass template or first-email attachment unless asked.
- Evidence supports internal accuracy checking. It need not be attached or cited in the email; a relevant public project link is optional. An email address must pass contact provenance policy. Drafting for a missing address may produce a review-only note, never send-ready status.

The draft worker is a bounded proposal generator under `15-api-and-job-contracts.md`; it has no send or approval capability. Code checks deterministic constraints including lengths, required IDs, allowed numbers, exact URLs, contact state, unresolved placeholders and content digest. An optional semantic critic assesses specificity and unsupported inference but cannot overrule deterministic failure, mark a draft approved, or alter policy. At most two revisions are attempted; then flag `needs_human`. Owner edits invalidate prior QA and approval; re-run checks on the edited version. Store rejection reason and test fixture for escaped error. A `qa_passed` flag alone is insufficient if referenced facts became stale. Source: Templates pp.1–3; Feature Book #7–8; Goals §§3–4.
