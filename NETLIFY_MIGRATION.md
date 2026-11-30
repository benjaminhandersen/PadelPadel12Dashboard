# Netlify migration

Status 2026-11-30: requested; not implemented or deployed. Netlify connector
returns USER_NOT_LOGGED_IN. Existing Streamlit application remains the live app.

## Required functional parity

| Area | Preserve |
| --- | --- |
| Access | Shared team password, logout, authorization on every server request, server-only Supabase secret |
| Seasons | Select/create seasons with team and pool links; shared persistent configuration |
| Holdoverblik | Standings, team identity matching, form, next fixture, results and individual match details |
| Statistics | Player statistics; all-season pairs with current/previous period, filters and full tables |
| Holdforslag | All configured seasons; exact current strength formula, court ordering, neutral priors, new-pair labels, alternatives and bench |
| Bødekassen | Existing Supabase ledger, stable RankedIn player IDs, imported quantities, historical rates, frequency-sorted fine buttons, filters, rankings, cancel/restore, CSV, future rates |
| Live updates | Fines overview refresh every 15 seconds; immediate refresh after writes |
| Kampplanlægning | Multi-date calendar, multiple times per day, 20:00 default, no required name, deadlines in Danish time, season scope |
| Planning answers | All possible times in one submission, explicit none, unanswered distinct from unavailable, editing other players accepted |
| Planning management | Edit, finalize, close, reopen and archive; unchanged slot IDs retain votes; optimistic concurrency and database deadline enforcement |

## Target architecture

Proposed implementation: responsive Danish HTML/CSS/JavaScript frontend on
Netlify with server Functions for shared-password authentication, RankedIn
fetches and privileged Supabase operations. Keep the existing Supabase database
and RPC contracts; do not reimport or reset the ledger. Port Python calculations
with fixture comparisons against existing implementation before switching over.
Use signed, expiring HttpOnly cookies, same-origin write validation, login rate
limiting and password-rotation invalidation. No service key in browser output.

Season edits currently write config.json; Netlify runtime files are not durable
shared configuration. Add controlled persistent season storage during migration.
Protect new storage with the same server-only access model as planning.

Use a single explicit cache policy, a real refresh bypass and visible last
successful update time. Surface partial RankedIn failures rather than presenting
incomplete statistics as complete. Verify all behavior against the table above
and test mobile layout before replacing the live app.

## RankedIn investigation

Live GET on 2026-11-30: autumn team 3280686 returns all six fixtures as played,
including Ligma Racket on 2026-11-06 (1–5), The Box Jellyfish X BOXEN on
2026-11-20 (5–1), and Glamsbjerg on 2026-11-27 (2–4). The checked-in cached
schedule still marks those three fixtures unplayed. Exact hosted runtime cache
state was not observed. Both configured team schedule and standings endpoints
returned HTTP 200.

Fixed locally: Streamlit cache misses and manual refresh now bypass the JSON
file cache for both season data and all-season pair/lineup history. Previously
the refresh button only cleared Streamlit's cache. This is a confirmed refresh
defect, not proof of the precise cause of the reported phone display.

Padelin support says results come directly from RankedIn, but does not document
the endpoints or its access agreement:
https://jensfors.github.io/padelin/support

RankedIn now documents an organization-key Public API. An organization admin can
generate the key; server calls only. Team League access is limited to leagues
owned by that organization. The documented Team League endpoint lists rosters
and fee status, not the full match-score history needed here. Do not assume
a team captain can obtain access to a federation-owned league, or that this is
the API used by Padelin. Confirm required coverage before changing providers.

- https://rankedin.ladesk.com/635787-151-Getting-started
- https://rankedin.ladesk.com/230505-154-Team-League

## Remaining work

Connect Netlify; implement frontend and Functions, durable season storage and
calculation parity tests; configure existing secrets securely; preview and
verify all workflows with existing data; deploy and verify on phone. Streamlit
must remain available until parity and the Netlify deployment are verified.
