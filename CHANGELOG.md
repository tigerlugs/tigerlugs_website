# tigerlugs.com: public versions

Every version that goes live is tagged `public-YYYY-MM-DD-<name>`. To see
exactly what was public, open
`https://github.com/tigerlugs/tigerlugs_website/tree/<tag>`. To restore one,
check out its files and publish them again.

Homepage source: `tool/website/index.template.html` in the app repo.
Legal pages: built from `docs/legal/` by `tool/build_legal_site.py`.

## public-2026-12-16-wave2-legal

Privacy policy and terms for Australia, New Zealand and Singapore (Wave 2),
effective December 16, 2026. Privacy: access/correct/copy and withdraw
consent, section 8 "Where your data goes, and your rights outside the US"
with the three regulators, breach notice, privacy officer contact. Terms:
consumer-rights clause (Australian Consumer Law etc.), refunds and "as is"
limited by law, local mandatory laws kept. Homepage, blog and Delete
Account page unchanged.

## public-2026-12-15-delete-path

- /delete-account and /privacy: the in-app path is now Settings › Manage
  Account › Delete Account (1.0.3). /delete-account also tells people on older
  versions where to find it (Settings, under Sign Out). Nothing else changed:
  the unpublished country-expansion edits in docs/legal/ are not included.

## public-2026-12-15-android

- Tiger Lugs is live on Google Play: "Now on iPhone and Android" above the
  headline, a Google Play badge beside the App Store badge (hero and finale),
  FAQ "Is Tiger Lugs on Android?" answers Yes with both store links, structured
  data lists iOS and Android with both download links.
- Android notify-me form removed (section, styles and its Supabase script).
- Hero line: "let insights like cost per wear show which pieces earn their place."
- New hero picture (current Home beside the full 12-watch box), 10 gallery
  panels matching the App Store screenshots, new share image.
- Blog post card: "Tiger Lugs is on iPhone and Android." with both badges
  (was "Android is on its way: get notified").
- Footers: Google Play trademark line beside Apple's; blog footer gains both.

## public-2026-12-07-header-sync

- The homepage and blog headers are now identical: same height, wordmark
  size, rule underneath and link styling; the selected link is the same dark
  gold on both; fixed line heights, so the header no longer inherits each
  page's text spacing (it was 3px taller on the blog).

## public-2026-12-07-header

- Homepage header matches the blog's: wordmark left, Home and Blog right.
  The centred wordmark collided with Home on phones.

## public-2026-12-07-blog-list

- /blog: list page redesigned. Compact header ("The Tiger Lugs Blog."), posts as
  cards with their own picture on the left; everything on the header's column.

## public-2026-12-07-nav

- Header on the homepage and blog: Home and Blog, with the current page in
  gold and underlined.

## public-2026-12-07-blog-link

- Homepage: a Blog link in the header (right of the wordmark) and in the
  footer. Nothing had linked to /blog.

## public-2026-12-07-analytics

- Cloudflare Web Analytics on every page (homepage, blog, legal): page views,
  country, referrer, no cookies, no visitor IDs.
- /privacy: says so (website analytics paragraph and the providers table);
  effective date December 7, 2026.

## public-2026-12-07-launch

- Tiger Lugs 1.0 is on the App Store (US). The homepage is no longer a
  waitlist: hero with the App Store badge and the Watch Box, a gallery of the
  ten App Store panels, the Watch Box section, "Beyond the box" cards, trust
  strip, an Android notify-me form (same launch list, platform "android"),
  FAQ, and a closing badge. Smart App Banner and App Store JSON-LD added.
- /blog: first post, "Why I Built Tiger Lugs" (built by
  `tool/website/build_blog.py` from `docs/blog/`), plus a list page.
- robots.txt and sitemap.xml added.
- Pictures: all from the invented demo collection (no real brands); the
  celebrating cub redrawn (one watch, no teeth).

## public-2026-12-06-analytics-traits

- /privacy: the usage-analytics paragraph now says events can include the brands
  you pick and general traits (membership, plan, roughly how many watches,
  light/dark and text size), and never what you search for. Effective date
  December 6, 2026. Nothing else changed.

## public-2026-12-05-ai-provider

- /privacy: watch lookups are described as going to "our AI service
  provider", and the providers table lists an "AI web-search provider",
  instead of naming the company. What is sent, and why, is unchanged.

## public-2026-12-05-memberships

- /privacy: memberships. Apple or Google takes the payment (we never see
  card details); RevenueCat receives the account ID and the Tiger Lugs
  purchase history (plan, start or renewal, free trial) and is added to the
  providers table. Apple is now also listed for revoking Tiger Lugs' access
  when an account that uses Sign in with Apple is deleted. Saved Timegrapher
  readings (never the audio) are listed with the synced collection.
  Effective date December 5, 2026.

## public-2026-11-09-web-lookups

- /privacy: watch lookups now go to Anthropic (Claude API), which searches
  the web for the watch; Anthropic replaces Google Gemini in the providers
  table. Only the brand and reference number are sent. The specifications
  found, and the pages they came from, are kept and may be shown to other
  collectors who look up the same watch, never who looked it up or what
  they own. Lookup counts are kept 40 days, and network addresses used to
  count lookups before sign-in 2 days. Effective date November 9, 2026.

## public-2026-11-05-crash-reports

- /privacy: crash reports (Sentry) added: what they contain, that they're
  never linked to your account (no name, email, IP, screenshots or
  collection data), Sentry in the providers table, and its retention.
  New use: aggregated, de-identified statistics (e.g. most-worn brands),
  never revealing an individual's collection; anything showing your own
  numbers to others is opt-in. Cloud History is now restored on request
  (the in-app button was removed). Effective date November 5, 2026.

## public-2026-10-29-on-device-photos

- /privacy: photos are now described as processed on your device (Apple
  Vision / Google ML Kit); the Cloudflare row is gone (the app never
  actually reached it, and the upload step was removed). The policy no
  longer mentions a Tiger Lugs web app (the full app is iPhone and Android
  only). Google Fonts now reads "app and website", since the phone apps
  load fonts from Google too.
- Homepage: the small cub logo next to the wordmark is removed and the
  "TIGER LUGS" wordmark is centered. The waving hero cub right below is
  the logo on this page, so the two were a double on phones.

## public-2026-10-29-account-deletion

- /delete-account: explains deleting from the app (Settings > Delete
  Account) with email as a fallback, and the 30-day window to restore by
  signing back in. Lists the launch-list signup among what's deleted.
- /privacy: the account deletion section and retention now describe the
  30-day restore window. Earlier versions said email only.

## public-2026-10-29-waitlist (launch waitlist redesign)

- New homepage built around a launch waitlist, for sharing from Reddit
  (`tigerlugs.com/?ref=reddit` records where each signup came from).
- Headline: "Wear your watches. We'll keep score." (also the app's Welcome
  screen). Eyebrow: "Coming soon to iPhone & Android". No pricing shown.
- The app's light theme (cream, white cards, gold) and the new tiger cub
  art. The cub logo replaces the old Gemini-generated logo, which is
  deleted. The hero cub waves and blinks like the app's Welcome cub.
- Signup card ("Join the launch list"): email plus an optional iPhone or
  Android choice. Saved to Supabase `launch_waitlist` via
  `join_launch_waitlist` (migration 0007, insert-only, repeats ignored, a
  hidden bot trap). The success state shows a share button.
- "A peek inside": a self-playing slideshow of six real features (one-tap
  wear logging, streaks, cost per wear, the virtual watch box, rotation
  insights, bench tools), with arrows, tap and swipe.
- FAQ: launch timing, what we email, privacy, who makes Tiger Lugs.
- Removed claims about features the app doesn't have (serial records,
  market valuations, pressure-test certificates, strap pairing).
- Footer keeps VinDee LLC (California LLC, Vista, CA), support@tigerlugs.com
  and the copyright line. It adds "Not affiliated with any watch brand" and
  links to Privacy, Terms and Delete Account.
- Link preview image (og-image.png), favicon and home-screen icon.
- Privacy policy updated to cover the launch list. The website uses no
  cookies and no analytics.

## public-2026-10-29-legal

- Added /privacy, /terms and /delete-account (full pages). They replace the
  footer pop-ups, whose September text no longer matched what the app
  collects.

## public-2026-09-28-original

- First site: "Elevate your collection with Tiger Lugs", feature cards, the
  original logo, and the footer pop-ups for privacy and terms.
