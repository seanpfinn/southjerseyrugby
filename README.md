# South Jersey RFC: redesign proposal

[![South Jersey RFC social preview: floodlights flicker on over the men's side celebrating, the shield springs in, "Play your rugby with the Devils" rises, a green ticker scrolls and the mobile tab bar rises last](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **southjerseyrugby.org**, the website of South Jersey Rugby Football Club (the Devils), founded 1969, playing at the Garden State Rotary Complex, 490 E Evesham Road, Cherry Hill, NJ 08003. Replaces the current Squarespace homepage.

## Concept

**Under the lights.** The Devils practice on weeknights at a pitch they built themselves in 1982 (the first club-built regulation pitch in the Eastern US). The page treats that ground as the brand: floodlights flicker on over the hero photo as the page loads, practice times live on a glowing **"When the lights are on"** week board, and the signature set piece is a floodlit pitch diagram that answers the club's own recruiting line ("Rugby has a position for every body type… runners, wrestlers, football players, complete beginners"). Pick what you played before and the matching jersey numbers light up, with a plain-English note on each position. When the pitch scrolls into view, numbers 1 to 15 light up in order.

**Page order:** photo hero → programs (three cards) → practice week board (fall & spring / summer 7s tabs) → where do you fit? (pitch finder) → the pitch we built (1982, timeline, tours, honors) → player quotes → support (donate, sponsor, shop) → FAQ → join (men's / women's forms) → footer.

**Carried over from the live brand:** the shield (traced from the site's 750×875 logo file), Bebas Neue display caps and DM Sans body, the site's UI green `#29B34B`, the shield green `#0B9545` and mint `#8FE0A0` on near-black `#0E1110`, the club's own photos hotlinked from its Squarespace library, and its phrases ("Play your rugby with the Devils," "No experience? No problem," "Once a Devil, always a Devil"). Gelasio italic 600 is added as the accent serif.

## Audit summary (live site, December 2026)

1. **Search and share previews are bare.** No meta description on any page checked; the homepage title is just "South Jersey RFC" (no rugby, no Cherry Hill); `og:image` is the tall portrait logo served over `http://`; `twitter:card` is `summary`; the only structured data is a `WebSite` with an empty description. → Full meta, OG video + image, icons and one JSON-LD graph (SportsOrganization with the three sides, location, FAQPage).
2. **The join flow sends people to the wrong or different forms.** The nav's **Join Us** (`/join-us`) redirects straight to the *men's* Google Form, which asks about "guardian permission to play for a mens club," so women who click the main CTA land on the wrong form. The women's sign-up also points to **two different forms**: the header and women's page use `forms.gle/cwS6…`, while the homepage, history, 7s and support pop-ups use `…/1FAIpQLSfjpiMZ…`. → One chooser with two clear links; confirm which women's form is live.
3. **The history page depends on an old site.** Around 60 Wall of Fame and In Memoriam photos (and the 1970s team photo) load from a *different* Squarespace site ID (`5b9005…`), not the current one (`69e252…`). If that old site is ever closed, those photos break at once. → Re-upload them to the current site.
4. **Schedules are stale.** It's December, and the men's page still leads with the Fall 2026 "Upcoming matches" (August to November) and the 7s page with the 2026 tournament table (May to July). Nothing says what's next. → This build shows weekly practice by season and the women's spring fixtures; date-gate past fixtures.
5. **Inconsistent facts.** "One of the longest-running clubs in the region" (home) vs. "the oldest club in the Eastern Pennsylvania Rugby Union" (support); the support page's tour list drops Scotland; John "Andy" Anderson is "WOF '03" in In Memoriam but 2006 on the Wall of Fame; the Wall of Fame skips 2023; "Stength & Conditioning Coach"; the S&C coach's photo alt text says "Captain." → Confirm and use one set.
6. **Desktop navigation wraps.** At a common laptop width (~1130px) the eight nav items stack into three centered rows, making a tall black header that pushes the hero down. → One-row header, mobile menu and a bottom tab bar on phones.
7. **Accessibility.** Game-day galleries repeat alt text "Game day photo"; leadership headshots use role names ("Head Coach," "Captain") instead of the person's name; the Instagram tiles on the team pages appear to be links with no text; several light-gray labels on dark sections are low contrast; headings jump from H2 to H4. → This build: **0 axe violations** at 1440, 390 and 360px.
8. **Split giving.** Men's donations go to Venmo and women's to PayPal with no single "support the club" option. → Kept both, side by side, with the use of funds underneath; consider one club-wide option.

## What's in the redesign

- **Hero:** the men's side celebrating (club photo), four floodlights that flicker on during the load sequence, "Play your rugby *with the* Devils.", years since 1969 computed from today's date, and a proof card (years, 60+ members, 3 programs, Mid-Atlantic DII).
- **Programs:** men's 15s, women's 15s and summer 7s cards with practice nights and leaders, linking to the existing team pages.
- **When the lights are on:** a 6–10 PM week board with tabs (`role=tablist`, arrow/Home/End keys) for fall & spring and summer 7s; Saturday shows match day / tournaments; the board reserves the height of its taller state so nothing moves.
- **Where do you fit?:** SVG pitch with all 15 positions; background chips (`aria-pressed`), an `aria-live` readout listing position names, a scroll-triggered 1→15 light-up, and a reserved readout height.
- **The pitch we built:** 1982 as a big number, the founding story, a 1969 → today timeline, tour destinations and visiting clubs, World-class Devils, a link to the Wall of Fame & Olde Guarde page, and a photo strip.
- Player quotes, support (Venmo / PayPal / sponsorship / RUGBEE store), a 7-question FAQ matching the JSON-LD, and a green join band with the men's and women's forms.
- **Mobile tab bar** (≤980px): shield · Teams · Position · Support · **Join** pill; scroll-spy on Teams, Position and Support; rises after load; visible through the footer; hidden on desktop.

## Spacing, type & performance

- Tokens 8/12/16/24/32/48/64px; section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--track-label:.12em`; `text-wrap:balance` on headings and `pretty` on paragraphs.
- Fonts: Bebas Neue 400 (display, the club's own), DM Sans 400/500/700 (body, the club's own), Gelasio 600 + italic 500/600 (accents). No Playfair Display or hairline serifs.
- One `backdrop-filter` (sticky header), one rAF scroll handler using `getBoundingClientRect()` (reveals, pitch beat, scroll-spy), no blend modes.
- Load sequence: header slides down → headline lines rise from padded masks → lede and CTAs fade up → proof card springs in → floodlights flicker on one by one → tab bar rises last. Gated on `load` + `fonts.ready` + 250ms (4s fallback); reduced motion shows the final state; without JS everything is visible.
- Phones: program cards, support cards, quotes, timeline and photo strip become snap-scrolling swipe rows; the pitch moves up between the chips and the readout.
- Verified at 1440/390/360: no horizontal overflow, no console errors, axe 0 violations, no targets under 24px, tab bar visible at every scroll position with and without reduced motion, one scroll-spy item per mapped section and none elsewhere, tabs keyboard OK, menu focus/Escape OK, board/readout/next-section positions unchanged across every state.

## Notes before launch

- **Shield:** traced from the live 750×875 logo; replace `<symbol id="brand-logo">`, `logo.svg`, `favicon.svg` and the icons with the club's master vector.
- **Photos** are hotlinked from the club's Squarespace media library (two are on the old `5b9005…` site, see audit item 3). Move them to the new host at launch and confirm the club holds the rights. `og/hero.jpg` is a copy of the hero photo used only for the social video.
- **No invented claims.** Every fact comes from the live site. Confirm: which women's interest form is live; "oldest club in the EPRU" vs. "one of the longest-running"; men's spring fixtures; that Saturdays are still match days. The position finder is general rugby guidance ("a starting point, not a rule"), not a club claim.
- The men's form asks whether players are 18+; the join note says under-18s are referred to youth programs, as the form does.

## Files

`index.html` · `logo.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html` (+ `og/hero.jpg`)

## Social preview & metadata

Live: https://southjerseyrugby.vercel.app

`og:url` and the canonical point at the deploy URL until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace the deploy URL with the real domain** in `index.html`, then run it through the Facebook Sharing Debugger.
