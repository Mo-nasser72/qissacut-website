# QissaCut — Website (GitHub Pages)

Files prepared for the public website of QissaCut. **NOT published yet** — these
files are ready to be placed in a public repo named `qissacut-website` under the
GitHub account `Mo-nasser72`, with GitHub Pages enabled. Publishing is a separate
step (needs GitHub sign-in; the `gh` CLI is not logged in on this machine).

## Files

| File | What it is |
|---|---|
| `index.html` | Landing page (Arabic + English), links to the two pages below. |
| `privacy-policy.html` | The public privacy policy — ONLY sections 1 (Arabic) and 2 (English) of `../PRIVACY-POLICY-v1.2.0.md`, faithfully converted to HTML. |
| `delete-data.html` | User Data Deletion page (Arabic + English), based strictly on §5 of the policy. |

## URLs once published

- Site: https://mo-nasser72.github.io/qissacut-website/
- Privacy Policy (for Meta): https://mo-nasser72.github.io/qissacut-website/privacy-policy.html
- User Data Deletion (for Meta): https://mo-nasser72.github.io/qissacut-website/delete-data.html

## What is NOT in these files (safety)

- Section 3 of the source policy (Data Safety form mapping + SDK inventory) is
  internal documentation and was NOT included anywhere.
- No secrets: no passwords, API keys, tokens, App Secret, Supabase keys, or
  keystore material. Verified by grep — zero hits for
  `key|token|secret|password` (see note below: the word "password" appears
  inside the policy's own sentence "keys, passwords or payment data" under
  "What we never collect" — that is policy wording about data the app does
  NOT collect, not a credential).
- No personal data beyond the single support email `monasse72@gmail.com`
  (already the app's official contact email at Meta). No phone number, no ID
  numbers, no home address, no personal names.
- No external resources: no CDN fonts/scripts, no trackers, no analytics.
  All CSS is inline; pages are fully self-contained and readable offline.

## Wording adjustments (from the source)

1. The `[SUPPORT EMAIL — TO BE SUPPLIED BY MOHAMED]` placeholder was replaced
   with `monasse72@gmail.com` (the app's official contact email at Meta).
2. The source header's quote block said the policy "is written to match the
   Google Play Data Safety form (§6) word for word". That sentence was dropped
   because it points at section 3 (Data Safety mapping), which is internal and
   excluded from the public pages. The rest of the quote is verbatim.
3. The source header's "OPEN ITEM — hosting" block (internal process note:
   "Do NOT submit to Play", "Mohamed's call") was excluded — it is not policy
   content.
4. FIXED 2026-11-30 (main agent, verified against the source): the Arabic §2
   parenthetical "(تفصيل الموقع في §٣: زر GPS اختياري في تبويب مواقيت
   الصلاة.)" and the English §2 parenthetical "(see §3 for the optional
   prayer-times GPS button)" CONTRADICTED §3 of the same policy ("no GPS
   button and no geolocation API call in the current build") and the Data
   Safety mapping ("the prayer-times GPS path was removed in v1.2.0", no
   location permission in the manifest). The stale parentheticals were
   REMOVED from both the source `PRIVACY-POLICY-v1.2.0.md` and
   `privacy-policy.html` — the GPS button does not exist in v1.2.0, so the
   public policy no longer mentions one.
