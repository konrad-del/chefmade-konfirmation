# Chefmade Konfirmation (draft)

Konfirmation-themed landing page, built as a full copy of the Chefmade wedding draft (chefmade-hochzeit at 6df0278) with only the content re-themed. Same sections, components, flags and hooks.

**This is a separate site. Its host is still TBD.** Nothing here is deployed or published. The page is `noindex,nofollow`.

## Structure

- `index.html` page markup, inline head script (flags and live guard)
- `css/style.css`, `css/inklusive-c.css`, `css/feedback-dec1.css` copied unchanged from the wedding repo
- `css/konfirmation.css` konfirmation-only additions (`.kd-*` blocks, hero tweak, live-guard layout overrides)
- `js/app.js` region chefs, region preselect, reviews, accordions, CTA tracking (patched for konfirmation)
- `assets/` Chefmade photos only (no wedding-specific imagery used on the page)

Sections, top to bottom: hero and trust line, reviews strip, spring booking band, region chef tabs (DK + DE) with cards, worries list and promise card, "not a delivered buffet" block, Always included cards (with hover), add-ons accordion with image rows, CTA band, price band, CTA band, "Konfirmationsdagen" timeline case study, features band, 3-step flow, "Andre private fester", FAQ, final CTA, footer.

## Flags (`window.FEATURES` in the head of index.html)

| Flag | Default | Effect |
|---|---|---|
| reviews | true | reviews strip |
| pricing | false | price band and price bits |
| casestudy | true | "Konfirmationsdagen" timeline section |
| faq | true | FAQ |
| addons | false | add-ons block |
| addonrows | true | image rows inside add-ons |
| regionchefs | true | region chef tabs |
| webinar | false | webinar link in the hero |
| email | false | email contact |
| langtoggle | false | language toggle |
| stagingPlaceholders | true | show `[bracket]` placeholders (off on the live host) |

Blocks use `data-feature="..."` and start `hidden`. `data-placeholder` marks anything with placeholder content.

## Hooks

- `window.MARKET = "all" | "dk" | "de"` (default `all`). `?market=dk|de|all` overrides it. Hides the other market's `[data-market]` blocks.
- `?region=copenhagen|aarhus|odense|berlin|hamburg|munich|rhineland-ruhr|rhine-main` (or `#region-...`) preselects a chef tab and sets the hero title and chef heading ("Konfirmation med privat kok i {region}").
- Live guard: when `location.hostname === LIVE_HOSTNAME`, `stagingPlaceholders` is forced off and `html.hide-placeholders` hides every `[data-placeholder]`. Empty sections (reviews strip, chef section, add-ons) are hidden too.
  - `LIVE_HOSTNAME` is currently the guess `konfirmation.chefmade.dk`. **TODO: set the real host.**
  - `?hostname=<LIVE_HOSTNAME>` forces the guard on for testing. It can only turn the guard on.
- `?shot=1` forces the reveal animations on for full-page screenshots.

## CTAs and tracking

All CTAs link to `https://chefmade.dk/dinings/create`. `applyGclidToCreateLinks()` in `js/app.js` appends `gclid`, `gbraid`, `wbraid` and `utm_*` from the current URL or from localStorage (`chefmade_konfirmation_tracking`; a visit with tracking params replaces the stored set). It runs again after the region chef cards render. No `occasion` param is sent: **TODO (CTO) confirm the occasion code for konfirmation.** The webinar link sits behind the false `webinar` flag.

## Placeholders (replace before launch)

- Chef cards and menus: the real DK and DE wedding chefs and menus are stand-ins (`PLACEHOLDER: wedding chefs/menus, replace with konfirmation picks`). Prices show `[Pris pr. person]`. The Mikkel card is a bracket stub.
- Timeline: step times `[tid]`, the optional night-snack step, chef, family and price example cards.
- Add-ons list (no prices), price band, FAQ items on host duties, booking deadline, guest-count changes and price.
- Contact: DK phone, WhatsApp, email.
- Head: canonical, og:url, og:image. Footer legal URLs. Live host.
- "Andre private fester" dish photo is a neutral stand-in; a family-table photo is wanted.

## Reviews

The reviews strip is the wedding page's sample reviews, kept verbatim (text, names, dk/de tags). Only the heading, aria-labels and the score format (5,00) are Danish. They are `data-placeholder`, so the live guard hides them like on the wedding page.

## Notes

- The wedding form, handoff and I18N code in `js/app.js` is dead and kept only to stay close to the wedding repo.
- Copy rules: "5,00 (Trustpilot)", no "<24h", no "100,000 guests", no "Michelin-level", no em dashes in new copy, no invented numbers or prices.

## Local preview

    python3 -m http.server 8000
    # http://localhost:8000/?market=dk
    # http://localhost:8000/?hostname=konfirmation.chefmade.dk   (live guard)

Shots are in `shots/`.
