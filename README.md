# Officium — Support

Support site for **Officium: 1962 Roman Breviary**, an iOS and Android app for
praying the traditional Roman Breviary (1962 typical edition; since 1.11.0 the reader can choose
the books before 1955 instead, for Holy Week or for the whole year) — Latin beside English,
Brazilian Portuguese, Latin-American Spanish, French, Italian, German or Polish, correct for every day and
fully offline.

This directory is the canonical GitHub Pages source mirrored to the separate
`branicio/officium-support` repository. The root release checklist records the
last verified deployment; do not infer that local source changes are live until
the public pages have been fetched and checked.

## Links

- **Support website & FAQ:** https://branicio.github.io/officium-support/
- **Privacy Policy:** https://branicio.github.io/officium-support/privacy.html
- **Terms of Use:** https://branicio.github.io/officium-support/terms.html

Every page is in English, Brazilian Portuguese, Latin-American Spanish, French, Italian,
German and Polish — switched by the EN / PT / ES / FR / IT / DE / PL tabs in the hero (Italian from 1.6.0,
deployed 2026-10-27 as `branicio/officium-support` `1b7b35c` and verified byte for byte;
German from 1.7.0, deployed 2026-11-03 as `7050481` and `d15e928`, with `impressum.html`; the
review fixes of 2026-11-04 are `e66ab44` (it) and `71fef86` (fr); no page states a price since
2026-12-30, because prices differ by country: the app and the stores show them, Terms effective
December 30, 2026, and no amount goes back in; Polish from 1.9.0, 2026-11-28; the free Marian prayers in the list of what is free, and the
Latin reading in the answer about listening, 2026-12-23). A `#en` / `#pt` / `#es` / `#fr` / `#it` / `#de` / `#pl`
URL fragment deep-links straight into a language (it also wins over the
remembered choice); these are the URLs the app uses:

- **Privacy Policy (PT):** https://branicio.github.io/officium-support/privacy.html#pt
- **Privacy Policy (ES):** https://branicio.github.io/officium-support/privacy.html#es
- **Privacy Policy (FR):** https://branicio.github.io/officium-support/privacy.html#fr
- **Privacy Policy (IT):** https://branicio.github.io/officium-support/privacy.html#it
- **Privacy Policy (DE):** https://branicio.github.io/officium-support/privacy.html#de
- **Privacy Policy (PL):** https://branicio.github.io/officium-support/privacy.html#pl
- **Terms of Use (PT):** https://branicio.github.io/officium-support/terms.html#pt
- **Terms of Use (ES):** https://branicio.github.io/officium-support/terms.html#es
- **Terms of Use (FR):** https://branicio.github.io/officium-support/terms.html#fr
- **Terms of Use (IT):** https://branicio.github.io/officium-support/terms.html#it
- **Terms of Use (DE):** https://branicio.github.io/officium-support/terms.html#de
- **Terms of Use (PL):** https://branicio.github.io/officium-support/terms.html#pl
- **Impressum:** https://branicio.github.io/officium-support/impressum.html

## Store badges (2026-12-06)

The top of every language panel of `index.html` carries one App Store badge and one Google Play badge
(`<section class="get">`). The row sits inside each `[data-lang]` panel and not in the hero: `site.js`
activates one `[data-lang]` element per language, so a second one in the hero would hide the panel.

- The App Store link is `https://apps.apple.com/app/apple-store/id6793699399?pt=121837520&ct=support-site&mt=8`.
  `pt` and `ct` are both required, or App Store Connect (Analytics, Acquisition, Campaigns) ignores the
  download; the campaign name is `support-site`. Apple shows a campaign only above about five downloads.
- The Google Play link is `https://play.google.com/store/apps/details?id=com.branicio.officium&referrer=utm_source%3Dsupport-site`.
- `badges/` holds Apple's and Google's own artwork, byte for byte, one pair per site language: never edit
  the files. Apple: `https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/<locale>?size=250x83`
  (it answers with a redirect: fetch with `curl -L`), locales `en-us`, `pt-br`, `es-mx`, `fr-fr`, `it-it`, `de-de`, `pl-pl`. Google:
  `https://play.google.com/intl/<lang>/badges/static/images/badges/<lang>_badge_web_generic.png`, languages
  `en` (under `intl/en_us`), `pt-br` (under `intl/pt-BR`), `es`, `fr`, `it`, `de`, `pl`.
- The sizes are in `style.css`. Apple's file is all badge; Google's translated files are 76.8% badge, with padding above
  and below, and its English file 67.2%, with padding at the sides too. The English Play image therefore carries
  the class `gp padded`, and the heights give both badges the same visible height (50 px, 44 px up to 460 px).
- A new site language needs its two badge files and one more row (seven today).

Questions, corrections to a text, or feature requests: **braniapps@gmail.com**
