# Hotfixes applied to the compiled build (not yet in the source backup)

Re-apply these in the hub source before the next full build, or they will be lost.

## 2026-10-22 — Today screen: replies + job stage on quotes
Today screen (component with "Quotes this week"):
1. `quote_pipeline` select now also reads `customer_id, job_status` (DB view gained `job_status`).
2. New query `replies_to_answer` (DB view: one row per unread inbound thread, last 30 days, company-scoped),
   rendered as a "Replies to answer" section above "In the diary today". Text rows link to `/inbox/<number>`;
   email rows link to the job's History and call `mark_thread_read`.
3. Quote rows: once accepted, pill/sub follow the job stage (Booked / On site / Done / Invoiced / Paid / Cancelled).
   Viewed quotes whose customer has an unread reply show "Replied".

DB (applied live): `private.e164()`; customers/blocked_numbers phone normalised to +44 on write;
`link_message_customer` normalises SMS numbers, matches customer (email too) and attaches inbound replies to the job
(`private.reply_job`: last job messaged, else latest live job); `link_call_customer` normalises `from_number`;
existing rows backfilled.

## 2026-10-25 — Send for signature (customer e-signing)
Added as standalone pages + an injected helper, so nothing in the React bundle changed:
- `sign/index.html` — the customer's signing page (`/sign/?t=<public_token>`): company-branded, shows the PDF (pdf.js),
  "Sign here" marker, typed full name + drawn signature + consent tick, then a download of the signed copy.
- `sign/new/index.html` — director page (`/sign/new/?job=<job id>`): upload a PDF, tap where the signature goes,
  send by email/text (RPC `send_sign_request`), list/copy/resend/cancel existing requests for the job.
- `sign/lib/` — self-hosted pdf.js 4.10.38 and supabase-js 2.45.4 UMD (no third-party CDN at runtime).
- `sign-share.js` (loaded from index.html) — "Send for signature" button on a job page, directors only.
- `sw.js` — NavigationRoute now has `denylist: [/^\/sign\//]` so the PWA doesn't swallow /sign/ links; index.html
  revision bumped; sign-share.js precached. `.cpanel.yml` copies `sign/` and `sign-share.js`.
Backend (live): table `sign_requests` (+ RLS, trigger `private.sign_rules`), RPC `public.send_sign_request`,
edge function `sign-doc` (GET info / GET pdf=1 / POST sign → stamps signature onto the PDF with pdf-lib, appends a
branded "Signing record" page with name, time, IP, device and the original's SHA-256, saves to documents bucket,
inserts an inbound `sign_signed` message for the job and queues a `sign_confirm` email to the customer).
Port into the source: add a real route/screen for both pages, and a "Send for signature" action on the job page.

## 2026-10-31 — Quote builder (brief → Claude's multiple-choice questions → branded draft quote)
Standalone page + injected helper, nothing in the React bundle changed:
- `quote-builder/index.html` — directors only. List of briefs (Your turn / With Claude / Building / Quote ready / Closed),
  new brief (existing job or new customer, free-text brief, photos resized on the phone to ≤1400px JPEG and stored as
  base64 in `quote_brief_files`), and the brief thread: Claude's questions render as tappable single/multi-choice cards
  with an "own answer" box; when ready, links to the draft quote, its PDF and the job. Changes after a quote → new revision.
- `qb-share.js` (loaded from index.html) — "Quote builder" button on the Today, Jobs and job pages (job page: above
  "Send for signature"), with a badge for briefs waiting on you. sw.js: denylist gains /^\/quote-builder\//, qb-share.js precached.
Backend (live): tables `quote_briefs`, `quote_brief_messages`, `quote_brief_files`, `qb_uploads`, `qb_upload_chunks`;
trigger `private.qb_on_message` (status + phone notification); SQL API for the scheduled Claude run (service only):
`qb_take`, `qb_reply`, `qb_ensure_job`, `qb_upload_start`, `qb_chunk`, `qb_store`, `qb_finish`, `qb_fail`;
edge function `qb-store` (base64 chunks → documents bucket, SHA-256 checked). The quote itself is filed with
`import_quote`, acting as the director who wrote the brief.
The hourly "Hub quote builder" scheduled task on Lewis's Claude account does the thinking; its playbook and the PDF
render kit live in `quote-builder-kit/` on this branch (not deployed to the site).
Port into the source: a Quote builder route/screen and a job-page action.
- 2026-10-31 (later): photos — each photo gets a mark-up editor (draw, arrow, ↔ measure with size label, box, text label,
  5 colours, undo/clear) and a note. Stored in `quote_brief_files` as the marked copy (`data_b64`), the original
  (`original_b64`), `marked`, `note`. The hourly run fetches them through edge function `qb-photos` (returns the brief's
  photos AES-GCM encrypted with qb_courier_key) via the "Quote builder photos" GitHub Actions workflow on the qb-outbox branch.
- 2026-10-31 (night): SIGN-OFF LOCK. quotes.qb_hold / qb_signed_off_by / qb_signed_off_at + trigger private.qb_hold_guard:
  any quote NOT created by a signed-in person through the app (session_user 'authenticator' + authenticated JWT) is held;
  a held quote can't leave draft until a director signs it off (public.qb_sign_off, only from a real app session — Claude's
  runs connect as 'postgres' and can't); the hold can never be removed. Quote builder shows Held / Sign off / Signed off.
  Transfers are now keyless for the runs: PDFs sealed to the hub's public key (quote-builder-kit/hub_public_key.hex,
  private half in app_secrets.qb_hub_x25519_private), photos sealed by the hub to a one-off key the run makes.
- 2026-10-31 (night): PRICE BUILD-UP. Tables quote_costings (current), quote_costing_versions (every save kept),
  quote_costing_views (who opened it). public.qc_totals (line cost = (men×days or qty) × rate, +20% when vat), qb_costing_save
  (run; refuses if prices differ from the quote), qc_save (director edits, new version), qc_open; qb_sign_off now needs the
  build-up opened by the signer; trigger quotes_qc_budget fills job_financials budgets on acceptance. Page: ?costing=<quote id>
  — grouped lines, sources (Checked / EST / Your rate), live totals and margin, edit + comment, "Save and send changes to
  Claude" (posts the diff on the brief), print. Kit: example-costing.json, costing_check.py, playbook step 9.
- 2026-11-01: PRICE CHECK IS THE BUILD-UP. quote_brief_messages.costing; public.qb_price_check (run); trigger treats a Claude costing message as 'your turn'. Page: ?check=<msg id>&b=<brief> opens the same line-by-line editor with Approve these prices / Send changes back; the brief shows a Price check card with per-option price, cost and margin. Lewis's reply carries the (edited) build-up in its costing column.
- 2026-11-01: BEFORE & AFTER VISUALS. Table quote_visuals (rounds chained by chain_id; base/marked/after as base64; status
  queued→generating→ready|failed, approved = on the quote, one per chain). RPCs (directors): qv_request, qv_approve,
  qv_unapprove, qv_retry; service only: qv_start, qv_done; private.qv_kick (pg_net → Make webhook in app_secrets.qv_make_hook),
  private.qv_push, private.qv_sweep (cron qv-sweep, fails anything stuck 10 min). Edge function `qv` (GET: prompt + images +
  size for the round; POST multipart: the finished image). Make scenario 8301957 "Hub quote visual (OpenAI)" = webhook →
  GET qv → OpenAI edit image (gpt-image-2.5, high, photo-shaped size, mark-up as a second image) → POST back.
  qb-photos also returns APPROVED visuals; photos.py writes them to visuals/; render.py "Your Home, Finished" page per
  pair (spec.before_after); PLAYBOOK updated. Page: "Before & after for the quote" card on each brief (pick/upload photo,
  mark-up, instructions, rounds, approve / take off / mark up & change / try again). Port into the source with the rest
  of the quote builder.
- 2026-11-01 (test fixes): render.py site line de-duplicates town/postcode ("Corby, Corby"); qb_ensure_job takes the job
  number via private.take_number (public.next_number refused the run, so new-customer briefs could never be built);
  qv_retry uses extensions.gen_random_bytes and restarts the clock so the sweep doesn't re-fail it; Make scenario skips
  stale/finished rounds (404) instead of stopping.
- 2026-11-01: SEND THROUGH THE HUB (no share sheet). "Send to customer" used to mark the quote sent and open the phone's share
  sheet; nothing was queued, so no text/email went (MKD-2026-007 Rev F). Now: public.send_quote(p_quote, p_sms,
  p_email_subject, p_email_body) — real director session only, refuses an unsigned held quote, queues the quote_sent text
  and/or email in messages, and only then marks the quote sent. quote-send.js (window.hubSendQuote) shows the exact
  wording (editable) with the customer's number/email, then calls it; errors always shown. Bundle patched (renamed
  index-7b746705.js → index-f0cd40f6.js so phones refresh): editor Send and "Send the link again" call hubSendQuote;
  nu() no longer calls navigator.share (copy link only). Port into the source.
- 2026-11-01: QUOTE BUILDER FIXES (from MKD-2026-007).
  Fix 1 revisions = letter + number: private.qb_next_revision (A1; our changes number+1; customer change next letter +1;
  legacy F = F1), private.qb_customer_change, quote_brief_messages.customer_change (tick on "Changes for a new revision"),
  qb_ensure_job returns it, qb_finish refuses a mismatched revision, import_quote fallback uses it, public.revision_sort_key.
  Fix 2 qb_finish supersedes every older unsent draft on the job (never sent/viewed/accepted); brief screen collapses
  "Earlier revisions". Fix 4 quote_pdf_views + qb_pdf_open (server-side, per director per revision); qb_sign_off needs PDF
  + build-up opened; checklist above the buttons, pulsing "Start here", tapping Sign off explains what's missing.
  Fix 5 quote_visuals.quote_heading / show_after (qv_set_options), quotes.qb_visual_ids recorded by qb_finish; visuals show
  "On the quote ✓ (Rev X)" or "not on Rev X yet" + Add to the quote (posts a brief message, prices unchanged); approve
  shows the saved state only after the DB confirms, then offers a rebuild. qb-photos v8 returns heading/show_after.
  Fix 6 render.py ba_page(): placement after_brief / after_price; check() refuses headings over 70 chars; photos.py passes
  heading + placement; PLAYBOOK updated (revisions, placement/heading, re-check approved visuals before qb_finish).
- 2026-11-01: quote-send.js signs the message as the director who MADE the quote (brief creator → quote creator → signer → you) and says so on the sheet.
- 2026-11-01: MKD is always "MK Driveways & Landscaping" to customers (another company is called MK Driveways): companies.name updated, render.py short name, quote-send.js, assistant (Ask) v2 rules, PLAYBOOK.

## 2026-11-11 — Quote editor "Send to customer" shows what it's doing; no double sends
Robbie pressed Send on MKD-2026-008: the quote saved but the send sheet never opened (no send_quote call), and the button
looked unchanged, so it looked like nothing happened. Changes:
- Quote editor (component with "Thanks for having us round…"): new state `qsS`. Button reads Saving… → Sending… → Sent ✓
  and is locked while busy; navigates to the quote ~1s after "Sent ✓". If `window.hubSendQuote` isn't loaded it loads
  /quote-send.js on the spot; if it still can't, or anything throws, a red message says "Nothing has been sent".
- quote-send.js: Send/Cancel lock on first press; confirmation shows the real email address (was "email to 1").
- DB `public.send_quote`: locks the quote row and refuses a second send of the same quote within 2 minutes.
Port into the source.
- ROOT CAUSE: `.cpanel.yml` never copied `quote-send.js` to the live site, so `window.hubSendQuote` didn't exist —
  Send to customer saved the quote then threw silently. It also 404'd in the service-worker precache (stalling SW updates).
  `.cpanel.yml` now copies it. Any new top-level file MUST be added to `.cpanel.yml`.

## 16 Nov 2026 — Sign off from the quote screen
- New `quote-signoff.js` (loaded from index.html, deployed via .cpanel.yml, precached in sw.js). On /quotes/:id and /quotes/:id/edit,
  a held, unsigned draft shows a sign-off bar: View PDF (qb_pdf_open + signed URL), £ Build-up (/quote-builder/?costing=id, which
  records qc_open), ✓ Sign off (rpc qb_sign_off — same database rules as the Quote builder). Never sends anything.
- quote-builder: the price build-up page's back link goes to the quote when the quote has no brief (imported quotes), instead of `?b=null`.
- quote-send.js: the quote link in the text/email now uses the company's own domain (RD www.rutlanddriveways.co.uk, MKD miltonkeynesdriveways.co.uk), which 302s to the hub page. It used location.origin, so links went out as hub.buildbro.app. The bundle still builds /q/, /c/, /v/ links from location.origin in other places (copy-link etc.) — needs porting in source.

## 2026-11-27 — Receipts: upload from device as well as camera
Add a receipt / bill screen (`rp`, "Add a receipt or invoice"): the single "Photograph the receipt" button (camera-only,
`capture="environment"`) is now two side-by-side buttons:
- **Take a photo** — camera, as before (`accept="image/*"`, `capture="environment"`).
- **Upload from device** — no `capture`, `multiple`, accepts JPG/PNG/HEIC/HEIF/WEBP/PDF (matches the `receipts`
  bucket's allowed types). Files over 15 MB (bucket limit) or of other types are skipped with an on-screen message.
- A muted line under the buttons shows "N files added" / "N saved — add another if needed".
Port into the source (expense/receipt form component) before the next full build.

## 2026-12-06 — Customer quote page: proposal first, price after
Customer quote page (`/q/<token>`, component with "Open the full proposal (PDF)"): when the quote has a proposal PDF and is
still open (sent/viewed, not expired), the page shows only the title, a "Read your proposal" button and a line of text. Price
lines, options, extras, totals, payment stages, the accept box and "Save or print as PDF" stay hidden until the customer has
opened the proposal on that device (`localStorage hub.proposalRead.<token>`, revealed 2.5s after the tap). Quotes with no PDF,
and accepted/declined/expired/superseded quotes, are unchanged. Applies to both companies. Port into the source.

## 2026-12-23 — Today screen: swipe left to clear
Every card and row on the Today screen (`sd`) can be swiped left to clear it; headings have "Clear all"; Undo bar for 7s; "Bring back what
I've cleared" at the bottom. Saved per person in `public.today_cleared` (profile_id, key; RLS own rows only), cached in localStorage
`hub.cleared.<profile>`. Display only: nothing behind the item changes (messages stay unread/held, invoices stay draft).
- Keys carry the state, so an item returns when it changes: reply = latest message id, quote = status + job status, live job = status,
  chase = reminder count, payments = week + amount + overdue count, owed = amounts, backup warning = day. "Things to check", Ask and held
  messages are keyed per item, so the card returns as soon as a new one arrives.
- New components `__useClr`, `__Sw` (swipe row/card), `__Hd` (heading + Clear all), `__Ft` (footer + Undo bar), `__wr`. `Hl`, `od` and `Tu`
  take a `sw` prop on Today only; elsewhere they are unchanged. List limits raised so cleared rows are replaced by the next ones.
- CSS bundle also changed (`.sw*` rules), so it was renamed too.
Port into the source.
