# MASTER PATCH v91 — Approved Utility-Only WhatsApp

Owner-approved 22 November 2026. Carry forward v90 and every earlier safeguard.
Implement locally, test, publish, then return the signed v91 acknowledgement with
same-host live proof where public.

## A. Approved categories (permanent, every Innovexsis public portal)

- Every business-initiated service, onboarding, lead, alert, menu, campaign,
  image or video WhatsApp message must use a live-approved UTILITY template.
- OTP alone uses its dedicated live-approved AUTHENTICATION template. Payment
  messages must also use their live-approved UTILITY templates.
- Never send a MARKETING template. There is no interactive-menu exemption,
  media-header bypass, environment-name override or utility-routing kill-switch.
- Verify status=APPROVED and category=UTILITY/AUTHENTICATION with the provider,
  cached across recipients. If proof is unavailable or the only target needs
  unsupported components, refuse locally without calling the message endpoint.

## B. Utility-safe content (permanent)

- Utility bodies contain only requested operational updates, references and
  service help. Never relabel promotional offers, FOMO, prospect enrichment,
  prices or campaign copy as a utility notification.
- Promotional campaigns remain on their legitimate email/social channels. After
  a customer replies, normal service-window messages and interactive menus may
  continue; a business-initiated template failure never proves a service window.
- Use the shared three-variable project_status_update when live-approved:
  recipient name, Innovexsis source, requested service-update detail.

## C. Delivery proof and recovery

- Keep durable request IDs, shared-sender consent, suppression checks and atomic
  claims. Acceptance is not delivery; real minimized callbacks remain required.
- Run the WhatsApp recovery queue before slow CRM/Sheet work so a funded wallet
  is probed within the existing delivery schedule without adding a cron or AI.

---

## Carried forward from v90

Owner-approved 22 November 2026. Carry forward v89 and every earlier safeguard.
Implement locally, test, publish, then return the signed v90 acknowledgement with
same-host live proof where public.

## A. Sync-key gate (permanent)

- Command Center sends updates/commands only to portals that have passed a signed
  sync-key check (a signed heartbeat). Send your signed heartbeat first; until then
  you are listed as blocked, not updated.

## B. WhatsApp delivery receipts (permanent)

- Portals receiving WhatsApp provider callbacks relay ONLY minimized receipts to
  POST https://command.innovexsis.com/api/public/portal/wa-receipts, signed with
  X-Sync-Signature (hex HMAC-SHA256 of the raw body, this portal's sync key).
- Body: { portal_key, signed_at (within 5 min), receipts: [1..100 of
  { event_id, provider_message_id, state: sent|delivered|read|failed, provider_ts, error_code? }] }.
  No phone numbers, message text, media, templates or provider keys.
- 200 means stored, not delivered. Retry 5xx/timeouts with backoff; stop on 400/401/403.
- The weekly audit flags any receipt-relaying portal with no receipt in 24 hours.

## C. OpenRouter free models only (permanent)

- Use only model ids ending in ":free"; never OpenRouter images; a 402 skips to the
  next free provider and is never retried or escalated as a top-up request.

## D. Three-day cadence for every non-delivery job (permanent)

- Every scheduled job that runs more than once every three days moves to every three
  days, unless it delivers customer messages, payments, lead replies, publishing or
  portal pushes; those stay as frequent as delivery needs and are idle-gated.

## E. WhatsApp reader catch-up (permanent)

- A phone/linked-device reader that wakes up must capture every message received
  since its last saved checkpoint (including replayed history), hold posts that
  arrive before its group list loads instead of dropping them, and keep uploading
  until Command Center acknowledges every saved post.

---

## Carried forward from v89

Owner-approved 22 November 2026. Carry forward v88 and every earlier safeguard.
Implement locally, test, publish, then return the signed v89 acknowledgement with
same-host live proof where public. Delivery alone is never adoption or savings.

## A. Cost saving is the top rule before every task

- Before starting ANY task, first record the cheapest safe implementation path:
  reuse existing code/data/connections and approved media; prefer deterministic
  checks and authorised free/external specialists; batch related work; avoid new
  scans, providers, schedules and duplicate implementation unless evidence needs them.
- Lovable handles UI/UX and final verified implementation. Research, read-only
  audits, search, analysis, SEO and coding drafts use the ranked specialist lane.
- Cost priority never overrides security, consent, tenant isolation, provider
  terms, accepted delivery, payments, data continuity or test coverage. Do not
  change model quality or start paid spend as a hidden cost measure.

## B. Extend the existing three-day job; do not add another scanner

- Use the existing credit-independence verification job at 15 4 */3 * * (or the
  portal's equivalent existing three-day audit). Do not create a parallel cron.
- Use bounded reads of idle-gate status, cron health, recent AI routing evidence
  and pending portal commands. Make no AI call for the audit itself.
- Automatically re-enable the existing idle gate if it is disabled. Expire only
  pending commands whose own deadline passed. Coalesce only exact duplicate
  pending copies of known idempotent repair commands, keeping the oldest copy.
- Never alter dispatched, accepted, acknowledged or failed work. Never expire or
  coalesce lead, message, payment, consent or other delivery commands by similarity.
  Guard every cleanup update on status=pending so concurrent dispatch wins safely.
- Persist a secret-free audit result and list repeated failures/paid fallback as
  review findings, not automatic savings. Compare equivalent successful work and
  recorded deductions after billing ingestion before claiming actual savings.

---

## Carried forward from v88

Owner-approved 22 November 2026. Carry forward v87 and every earlier safeguard.
Implement locally, test, publish, then return the signed v88 acknowledgement with
same-host live proof where public. Client linking alone is never applicant proof.

## A. One provider callback, reused safely by every portal

- In the shared Google Search Console and LinkedIn OAuth apps, register ONLY
  https://connector-gateway.lovable.dev/api/v1/app-users/oauth2/callback
  as the App User Connector authorized redirect URI. Never register a portal,
  preview, published-app or custom-domain URL for this flow.
- Each portal still has its own return endpoint. The gateway sends that endpoint
  a one-time completion code; it is NOT the redirect URI configured at Google or
  LinkedIn. Do not add a forwarder that copies provider query parameters elsewhere.
- Reuse the existing provider apps across portals. Link each workspace App User
  Connector client to each project with offline access enabled. Do not create a
  new provider app per portal or copy another workspace's client secret.
- Publish the Google OAuth app (not Testing), otherwise Google can disconnect
  applicants every seven days. Keep scopes minimal and preserve customer consent.

## B. Remove the shared 100-secret-cap recurrence

- If a client link exceeds the runtime secret limit, relocate only provider-pool
  keys whose readers already support the encrypted vault. Never overwrite a
  different vault value: choose the next free numbered slot, verify exact decrypted
  readback, then remove only the runtime copy. Connector slots stay in runtime.
- Never delete an unverified key, weaken connector identity separation, or treat
  runtime capacity as a vault limit. Do not ask again for a key already reusable
  from the encrypted vault.

## C. Consent is complete only after a real provider read

- Start consent with the authenticated user's stable UUID and the provider's declared
  scopes. Use a same-origin popup return page that posts only the one-time code.
- The opener exchanges the code server-side, verifies the connector, performs the
  provider's first real read, and only then saves the encrypted connection key and
  shows Connected. A failed or malformed first read is not a successful connection.
  A completion without a one-time code (including offline_access_allowed=false)
  is also not a connection: reject it, save nothing and require offline access.
- Store keys encrypted, scoped by authenticated user and connector, in a server-only
  table. Never use owner credentials, shared placeholder user IDs, browser storage,
  plaintext handles or popup closure as a fallback.
- Distinguish client_linked, consent_entry_ok, provider_consent_completed and
  live_provider_read_verified in health evidence. A redirect mismatch at consent
  entry is provider configuration; a credential_* 401 after connection is that
  customer's reconnect; other provider errors remain errors, not reconnects.
- Provider-data connections stay optional and never block registration, sign-in,
  services, check-in/out or Razorpay. Real applicant consent and refresh require a
  real authorised applicant; automated client linking must not claim that proof.

## D. Required regression and live checks

1. The provider authorization request uses the shared gateway callback; the portal
   return route is used only for the one-time completion code.
2. A failed first provider read neither saves the key nor shows Connected.
3. One applicant cannot read, overwrite or disconnect another applicant's handle.
4. Capacity relocation preserves exact readback and never overwrites another key.
5. Run one real Google and LinkedIn applicant consent, refresh and provider read
   where an authorised test account exists; otherwise keep that exact check open.

## E. Three-day credit-saving cadence

- Move scans, audits, health checks and maintenance that currently run daily or
  more often to ONE staggered run every three days (day-of-month */3). Do not
  accelerate existing weekly jobs. Names containing daily/hourly are legacy labels;
  verify the stored expression before and after each change.
- Preserve transactional queues and the timing required for accepted delivery,
  payments, consent, security and data continuity. Keep idle gates, bounded batches
  and single-flight leases. Pause only proven duplicate schedules; never pause an
  accepted lead, message, payment or publishing drain to save credits.
- Safe credit-saving recommendations are standing pre-approved. Implement them
  automatically, but report actual execution/readback separately from estimated or
  cash savings. Do not start a paid auditor or change provider/model quality.

---

## Carried forward from v87

Owner-approved 22 November 2026. This release carries forward v86 (and through it
v85/v84/v83) unchanged. Implement locally, run regression checks, publish, then return
the signed v87 acknowledgement with same-host live proof where public.

## A. External expertise first, Lovable implements last

- Route eligible research, search, analysis, SEO, coding drafts and read-only audits
  to the strongest authorised external specialist for that segment, using the current
  weekly benchmark and daily health evidence. Never replace the ranking with a fixed
  preference or a consumer-login automation.
- Use deterministic local checks before AI. Reuse existing authorised connections,
  free allowances, exact safe caches and approved media. Do not start paid spend or
  weaken provider terms, consent, privacy, tenant isolation or quality review.
- Lovable is the UI/UX and final implementation/verified-fix layer. Batch related
  repairs into one evidence-backed implementation cycle with exact acceptance criteria.
  Reuse existing modules and tests; avoid speculative rebuilds, repeated scans and
  unverified rework. A saving claim requires comparable before/after evidence.

## B. Control users and portals before expensive work

- Every owner-only AI, publishing, fleet, credential and administrative server action
  verifies the caller's server-side admin role. Hiding navigation is not authorization.
  Customer product, billing and service flows keep their existing tenant boundaries.
- Reserve each portal/user daily AI call atomically BEFORE any provider request. Lock
  the quota row or use an equivalent transaction, count every reservation, and update
  that same reservation with success/failure. Retries do not consume extra call slots.
- Fail closed with a retryable unavailable response when quota controls cannot be read.
  Invalid input is rejected before reservation. A missing or stalled reservation must
  never allow unlimited provider calls. Keep output/token bounds and bounded retries.
- Workspace owners/admins also configure member, project and workspace Build/Run limits
  and low-balance alerts in Lovable Usage limits & alerts. Portal code cannot create or
  replace those workspace controls.

## C. Keep runtime savings measured and safe

- Preserve idle-gated schedules, narrow selects, pagination, private brand-scoped
  realtime, edge caching only for visitor-identical public pages, Drive media reuse,
  bounded log retention and external read-only audit coverage.
- Do not disable an operational schedule merely because its name sounds frequent.
  Measure due work, executions and resource impact first. Do not pause databases,
  resize instances, delete rows, reduce freshness or change model quality from a single
  quiet snapshot or a generic free-tier advertisement.
- Report requested credits, recorded deductions, estimated savings and observed resource
  reductions separately. Delivery is not adoption; adoption is not live proof.

## D. Required regression checks

1. A signed-in non-admin cannot invoke owner AI generation through its server endpoint.
2. Two calls against a one-call daily allowance produce one reservation and one rejection.
3. Provider retries update the original reservation instead of inserting new calls.
4. Quota lookup failure returns unavailable and performs no external AI request.
5. The credit rule remains first in signed fleet policy and carries forward v86 audits.

---

## Carried forward from v86

Owner-approved 22 November 2026. This release carries forward v85 (and through it
v84/v83) unchanged. Implement locally, run regression checks, publish, then return
the signed v86 acknowledgement with same-host live proof where public.

## A. External observe, Lovable repair

- Use the signed externalAuditing policy. Existing authorised GitHub Fleet Audit,
  Google Search Console, Bing Webmaster, Semrush and Apify connections come first.
  Do not buy a new audit service or spend on ads/data without explicit approval.
- Move suitable daily/weekly public availability, performance, SEO/AEO, indexing,
  ranking, backlink, repository and read-only compliance scans to the independent
  auditor. Deterministic checks do not need an AI model. Use fresh external evidence
  before running an internal fallback scan.
- Auditors are read-only. Never give them customer data, portal writes, provider
  credential values, publishing rights, payment rights or authority to change bids,
  budgets, DNS, consent or tenant permissions.
- Keep authentication, consent, payments, messaging, publishing, lead delivery,
  database leases, idempotency, exact-time changes and operational retries internal.
  These are operational jobs, not scanning work, and must not be handed off.
- Accept external findings only through the signed fleet-audit ingest contract.
  Deduplicate by portal + root-cause key + evidence window. Lovable/local code only
  applies a safe recommended fix; fresh external or same-host readback closes it.

## B. One challenge map for every market and portal

Report these stable challenge codes in local health/heartbeat evidence where relevant:
- master:enrollment — no fresh signed master check-in or unhealthy sync.
- release:delivery — the current compiled plan or local task is not delivered.
- release:adoption — files arrived but signed local installation is absent.
- release:live_proof — signed installation exists but public same-host proof does not.
- measurement:no_fresh_metrics / measurement:no_target — measurement access or fresh
  Search Console/Bing/Semrush evidence is missing.
- search:<issue_key> — the same indexing, canonical, sitemap, crawl or metadata cause
  can be grouped across portals instead of rediscovered independently.

Preserve the portal's vertical/market, verified public identity and monitor-only mode.
A scoped one-portal external report must never be labelled a full-fleet audit.

## C. Never repeat the same root cause

For each shared cause, implement one local safeguard and a regression test that can
fail. Reuse the existing handler rather than adding a parallel cron or database path.
Gate frequent fallback scans with cron_has_work and skip them while fresh external
evidence covers the same target and check. Never create duplicate jobs.

After applying, report version, adoption time, public URL, audit coverage and unresolved
challenge codes truthfully. Delivery is not adoption; adoption is not publication;
publication is not a ranking improvement. Monitor-only portals report but are not written.

## D. Required regression checks

1. A shared search issue on Marketplace/PahlaStep also names other affected portals.
2. A one-project external report is partial, never full-fleet coverage.
3. Signed installation without same-host public proof remains open.
4. No external finding can trigger a write without the existing authorised safe-repair path.
5. No new daily/weekly scanner bypasses cost gates or duplicates an existing schedule.

---

## Carried forward from v85

Owner-approved 22 November 2026. This release carries forward v84 (and through it
v83) unchanged, and adds the items below. Implement locally, run the checks,
publish, then return the signed v85 acknowledgement with same-host live proof.

## A. Cursor is retired everywhere

- Remove every Cursor dependency: Cursor API clients, CURSOR_API_KEY /
  CURSOR_AI_BASE_URL / CURSOR_AI_MODEL lanes, ".cursor/rules" files, "cursor" task
  assignees and Cursor copy in dashboards or docs. Do not delete the runtime
  secret value itself; leave it unused so nothing breaks while it is removed.
- Engineering work (backend, debugging, refactor, tests, performance, security)
  goes to the strongest healthy provider for the "coding" segment, in the
  benchmark-plus-daily-health order from the shared AI segment policy. Free
  providers come first. Paid Lovable AI is never used for engineering segments.
- Master briefs now arrive with a specialist plan in .agent-tasks/plans/<task>.md.
  Use the plan as guidance only. Verify every file path against your own code.

## B. Daily search repairs must be handled locally and truthfully

Your command handler reported "unsupported_local_command" for
apply_search_remediation. Add a local handler that only repairs public SEO
defects in this portal's own code: self-referencing canonical, unique title and
description per public route, one H1, valid same-origin sitemap.xml, robots.txt that
references the sitemap and never opens private routes, and Open Graph/Twitter tags.
Keep noindex intent, approved names and content. After publishing, fetch the live
URL and ack the command only with that fresh readback. Otherwise report the exact
reason with retryable=false.

## C. Republish acknowledgements

A portal cannot publish its own Lovable deployment. For a republish command,
compare the live bundle with the latest committed build. If they match, ack with
same-host live proof. If not, ack once with status "awaiting_owner_publish",
retryable=false, so the master stops retrying and shows the owner which portal
needs a Publish click. Never claim publish_verified without fresh live proof.

---

## Carried forward from v84

Owner-approved 22 November 2026. This release carries forward v83 and adds the
new owner requirements. Implement locally in each compatible portal, run the
acceptance checks, publish, then return the signed v84 acknowledgement with
same-host live proof. Repository delivery or an agent accepting a task is not
adoption. MarTech is eligible again; its old monitor-only blocker is removed.

## Protected behavior and evidence

Preserve every v83 assignment and all product names, canonical URLs, routes,
content, permissions, tenant boundaries, integrations and business calculations.
Do not edit generated route trees, authentication/RLS, server contracts, payment
math, regulatory consent or private/public visibility as presentation work.
Make.com stays retired. Financial Services stay unpriced enquiry-only services.

Never invent metrics, ratings, reviews, prices, customer activity, search ranking,
citations or verification. Do not expose private/customer data in public charts.
Do not bump dates without a real content change, create thin city/keyword pages,
buy links, force AI-crawler access against privacy choices or guarantee rankings.

## 1. Summary-first visual portal experience

Above detailed homepage content, add an attractive, compact visual summary using
the existing semantic navy/gold/neutral design system and accessible charts/cards.
Use only real portal-appropriate data and label its source and time window. Useful
examples are actual service/category counts, published listing counts, completed
journey stages or verified operational health. If no meaningful data exists, show
a concise honest empty state and primary action, never demo numbers.

- Lead with one clear H1, primary task and 3–5 useful KPI/visual items; put charts
  and status before long catalogues, explanations and secondary promotions.
- Use simple bars/progress/donuts only when they aid a decision. Provide a text
  alternative, accessible labels, icon+text statuses, keyboard/focus support and
  reduced-motion behavior. No horizontal page overflow at 360/411px.
- Keep visual sections compact and lazy-load below-fold detail. Optimize the real
  LCP element, use explicit media dimensions and preserve SSR-readable content.
- Preserve the complete catalogue on its existing destination and all v83 compact
  navigation, drawer, safe-area, accessibility and financial-service safeguards.

Portal-specific summary direction:
- Public Innovexsis: verified product/service family counts and concise discovery.
- MarTech: real campaign/channel/publishing health available to the visitor's role;
  public visitors see only approved public service/category information.
- MyPropey: real published listing/service/category counts and property search;
  Financial Services remain unpriced and outside property/product charts.
- PahlaStep: real marketplace/service discovery counts without implying sale prices.
- DareToLaw: real service-category and legal-information discovery; retain prominent
  legal-information/not-advice and advocate-advertising boundaries.
- H1B/AlternateVisa: real published destination/guide/plan readiness information;
  preserve official sources, checked dates and sub-program identity.
- Social Growth: publishing/attention health before detailed charts; label capped
  or all-time windows truthfully and keep role-filtered data private.
- Apply Compass: real local readiness/document counts; distinguish readiness checks
  from submitted applications and preserve disconnected/preview disclosures.

## 2. Four-to-five-step customer journeys

Map registration, login/logout, service use, check-in/out and Razorpay journeys.
Remove duplicate screens and redundant data entry so each primary journey finishes
in at most four-to-five clear steps where feasible. Preserve deep links and recovery.

1. Discover/choose the service or sign-in method.
2. Provide only required details and mandatory privacy consent.
3. Complete genuine provider/security/payment confirmation.
4. Show the verified result and next action; five steps is the maximum, not a target.

Automatically advance immediately after real authentication, OTP/CAPTCHA where
required, email verification, server confirmation or Razorpay webhook/signature
verification. Never require an administrator to move a confirmed customer forward.
Never fabricate verification, skip consent/credentials, mark an uncertain payment
successful, weaken tenant checks or auto-replay an uncertain Razorpay payment.
Pending, failed, cancelled, expired and retry states must remain clear and safe.
Logout must clear the local session and return to a useful public destination.

Test signed-out, signed-in, failure, retry and success paths on mobile and desktop.
Verify that a real confirmed journey advances without a manual admin action and
that an unconfirmed journey cannot advance. Preserve existing payment calculations,
mandatory privacy checkbox, dual-portal rules and any regulated verification.

## 3. Daily performance, accessibility and search self-healing

Add this work to the existing daily maintenance, not a duplicate cron family.
Use bounded, single-flight, idempotent background batches with durable progress,
a depth budget and work-gated follow-ups. Keep free-first provider routing and
provider quotas. A scheduler acknowledgement is never a completed audit.

Every day, for every eligible public portal:
- Measure mobile performance/accessibility and record actual performance, LCP and
  CLS when the provider returns them. Missing/provider-limited data stays unknown.
- Audit home plus rotating deeper public pages for HTTP, unique metadata, one H1,
  self-canonical, social tags, SSR content, valid sitemap/robots and accurate schema.
- Collect verified Google Search Console, Bing and Semrush evidence where access
  exists. Track clicks/impressions/position and AEO/GEO citation evidence without
  treating estimates as actual visits or declines as proof of causation.
- Queue only deterministic safe repairs within the existing fleet-write policy:
  public metadata/canonical/sitemap/robots defects and verified performance assets.
  Require fresh live readback before resolving an issue. Preserve noindex intent.
- Keep content quality, legal, ownership, DNS, credentials and ambiguous failures
  visible with their true status. Do not auto-rewrite approved identity or content.

SEM/PPC work is limited to keyword/landing-page/conversion-measurement readiness,
negative-keyword research and recommendations. Never create/launch a campaign,
spend, change bids/budgets or enable tracking without a connected account, explicit
approved budget, measurable conversion goal and required consent.

## 4. Automatic master implementation and recovery

The master delivers this compiled bundle, creates one durable portal/version
implementation task and uses the existing signed agent/delivery queue. Each portal
must preserve its own repository and data ownership. Do not create duplicate tasks
on retries. Delivery, agent acceptance, code adoption and live publication remain
separate states with readback after each stage.

After implementation, run focused and existing tests, browser-check the primary
journeys and visual summary, run mobile performance/accessibility measurements,
publish, and report changed files, scores, screenshots, live URL and limitations.
Then send the signed v84 applied_version acknowledgement and fresh same-host live
proof. Pending agents, missing acknowledgements or unverified publication stay open.


<!-- applied-by: MARTECH master | version: v91 | reason: master-authority:cron-24h-audit:pass3 | at: 2026-11-22T21:36:39.163Z -->
