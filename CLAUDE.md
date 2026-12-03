# House219 website — guide for anyone editing (and their Claude)

House219 is a church plant of Within Reach Global (WRG) for Thai university students in Chiang Mai. This repo is the live site at https://house219.church.

## How publishing works
- The site is a single static page (`index.html`) hosted on GitHub Pages from the `main` branch.
- Anything saved (committed and pushed) to `main` goes live on house219.church within a minute or two. Check the page on a phone and a laptop after every change.
- Do not delete or edit `CNAME` — it keeps the house219.church domain connected.
- Ask David Joannes before big changes to the design, the name, or the logo.

## Who the site is for
- Students and visitors, not donors. Write to the visitor ("you"), not about the church ("our vision, our mission").
- No fundraising or donation content. The only WRG link is the small footer link to withinreachglobal.org/project-thai-campus-church, worded "A church plant of Within Reach Global" (never "a WRG project").
- Tone: warm, inviting, youthful, simple. Themes: belonging and community; Identity, Purpose, Destiny.

## Facts to keep consistent
- Name: **House219** — one word, no colon or space (the Instagram handle is @house219.church; the old handle was @house2.19). The name comes from Ephesians 2:19.
- Meets **Sundays, 4–6 pm** at **Red Panda Cafe**, 100 70-71 Huay Kaew Rd, in front of Chiang Mai University (CMU). Free ice cream after the service. The cafe itself is not operating on Sundays, so never mention ordering coffee, drinks, or food, or the game room, on Sundays.
- Map button links straight to https://maps.app.goo.gl/kydpeEmPuFSHrFXv5
- Instagram: https://www.instagram.com/house219.church/

## Languages
- English and Thai on every piece of text. The page opens in English; the EN/ไทย toggle switches language.
- Plain text: put English in the element and Thai in a `data-th="..."` attribute.
- Text containing a highlight (`<mark class="hl">`): put the Thai HTML in `data-th-html="..."` (escape `<` `>` `"` as `&lt;` `&gt;` `&quot;`).
- Thai copy should be checked by a native speaker before going live.

## Look and feel
- Colors (CSS variables at the top of `index.html`): turquoise `#1FC8BE` (--sky), sunny yellow `#FFC94D` (--pop, used for highlights and the main button), deep teal ink `#0D2B30` (--ink/--deep), slate backgrounds (`#15191C` ground, `#1E2429` alternate sections, `#262E34` cards, `#0E1113` darkest bands). The site is dark slate for everyone; highlights are solid yellow with dark text.
- Fonts: Bricolage Grotesque (big bold headings), Anuphan (body text, supports Thai), Space Mono (small uppercase labels).
- Youthful elements: yellow highlighter on key words, the scrolling ticker band, the sideways-sliding "Identity · Purpose · Destiny" band, the rotating house mark, fade-in on scroll. All motion turns off for visitors who set "reduce motion".
- Logo: David's house mark (slanted-top blocks) with HOUSE219 in wide-spaced caps. On the site the mark is turquoise. The vector logo files live in David's "WRG House219/Logo Final" folder, not in this repo.

## Search (SEO) and the Thai page
- `th/index.html` is a Thai copy of the page that Google can read (house219.church/th/). It is **generated**: never edit it by hand.
- After every change to `index.html`, run `python3 tools/build_th.py` from the repo root and commit `th/index.html` together with `index.html`. If the script stops with an error, fix the markup it names.
- The Thai page title and description live at the top of `tools/build_th.py`.
- `index.html` holds the English title, description, `canonical`/`hreflang` links, and the "Church" structured data (JSON-LD) in the `<head>`. Keep the address and meeting times there in step with "Facts to keep consistent".
- `robots.txt` and `sitemap.xml` sit in the repo root. Add any new page to `sitemap.xml`.

## Photos
- Use landscape photos on the site (not portrait), brightened and compressed. Save as `.webp` in `images/`, about 700–1200 px wide and well under 300 KB each so the page stays fast.
- Every photo needs a short `alt` description.
- `og-image-v2.jpg` (1200×630) is the preview image when the link is shared on social media.

## Instagram "Recent posts" section
- The section above the footer reads `instagram.json` (time `t` with +07:00, `img`, `alt`, optional `url`) and shows, newest first, every post whose time has passed (up to 12). It hides itself when none have gone out yet.
- It mirrors the posting schedule, not Instagram itself: when a post is added, moved or cancelled in Meta Business Suite, update `instagram.json` (and add the image as a ~480×600 `.webp` in `images/ig/`).
