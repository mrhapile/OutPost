# Owner profile facts and preferences

Status: **not populated**. This is a schema and collection sheet, not a biography. The source PDFs contain illustrative “Akash Anand”, “Acme”, project, credit and email-address examples. None is a verified fact for the owner. Do not copy examples into production data.

## Fact record

Each usable claim needs `fact_id`, exact claim, category, evidence URL or owner-supplied document/reference, evidence date, owner confirmation date, status (`verified`, `expired`, `disputed`, `removed`), permitted usage and last reviewed time. Numeric facts also store value, unit, period and context. A URL alone is not enough if it does not substantiate the claim. Owner attestation can substantiate private facts, but label its provenance. Store minimum necessary data; never expose private evidence in outbound messages.

| Field to collect | Current value | Required for |
| --- | --- | --- |
| Preferred public name and pronouns | Unknown | Signatures |
| Current degree, institute, year, program dates | Unknown | Truthful intro |
| Sender address and display name | Unknown | Phase 2 OAuth/send |
| GitHub, LinkedIn, portfolio, CV links | Unknown | Signature/proof |
| Projects, exact contribution, technology, demo/repo, proof numbers | Unknown | Match and draft |
| Skills and current proficiency | Unknown | Role fit |
| Weekly available hours, start date, exam blackout dates | Unknown | Eligibility |
| Main target and role types | Unknown | Feed and score |
| Allowed locations, remote/on-site preference | Unknown | Fit |
| Minimum stipend/unpaid preference | Unknown | Fit |
| Comfortable weekly message limit | Unknown | Queue cap |
| Blocked companies, domains, persons | Unknown (do not assume empty) | Discovery and send guard |

## Change control

The owner submits a claim and evidence. Check consistency, enter a stable fact ID, mark verified only after review, and use it in drafts. When a project metric changes, create a new version and revoke the old one; queued drafts using the old version must be rechecked and reapproved. Never reinterpret “building” as “built” or future availability as current. An absent value does not pass the checker. The profile is access-controlled and never sent whole to an AI provider. Source: Goals §§2–4; Data/Templates pp.1–3; Playbook §3.
