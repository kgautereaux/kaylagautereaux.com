# kaylagautereaux.com

Kayla Gautereaux's personal website. Quarto site, published to GitHub Pages, live at https://kaylagautereaux.com since November 2, 2026. It replaced a Squarespace site.

Read `DEPLOY.md` for launch history and the DNS records. This file is the working guide.

## Build, preview, publish

```bash
cd /Users/kgautereaux/Projects/teaching/web/kaylagautereaux.com
quarto preview            # local preview (or the "kaylagautereaux-site" entry in ~/Projects/.claude/launch.json, port 4848)
quarto render             # builds into docs/ (gitignored)
git add -A && git commit -m "..." && git push origin main
quarto publish gh-pages --no-prompt --no-browser
```

- Source: `main` branch of github.com/kgautereaux/kaylagautereaux.com (public). Built site: `gh-pages` branch, written only by `quarto publish`.
- Stop a running `quarto preview` before `quarto render` or `quarto publish`. Rendering while the preview runs leaves the preview serving stale or broken pages.
- After publishing, confirm with `curl -s https://kaylagautereaux.com/<page>.html | grep "<new text>"`. GitHub Pages usually updates within a minute.
- Never commit to or check out `gh-pages` by hand.

### Domain gotchas (learned the hard way)

- The root `CNAME` file (`kaylagautereaux.com`) is required. `quarto publish` copies it to `gh-pages`, which keeps the custom domain attached. Removing it detaches the domain.
- `site-url` in `_quarto.yml` must stay `https://kaylagautereaux.com` (used for Open Graph and the sitemap).
- HTTPS certificate: GitHub only requests one when the domain is saved after DNS is correct. If the cert ever shows as missing, re-save the domain: `echo '{"cname": null}' | gh api -X PUT repos/kgautereaux/kaylagautereaux.com/pages --input -`, then the same with `"kaylagautereaux.com"`, then `echo '{"https_enforced": true}' | gh api -X PUT ... --input -`.
- The domain is registered at GoDaddy (since 2013, paid through July 18, 2028), and DNS lives there too. Squarespace never held the domain or email. Apex `@` A records point to GitHub (185.199.108–111.153); `www` CNAME to `kgautereaux.github.io`; `research` and `studio` CNAMEs to `kgautereaux.github.io`. The MX and TXT records run Kayla's email: never touch them.
- Shell DNS lookups (`dig`) don't work from Claude's sandbox. Use `https://dns.google/resolve?name=...&type=...` in the browser pane instead.

### Never commit or publish

`.gitignore` excludes these, and `_quarto.yml` `render:` lists only the six public pages (the timeline in `tools/` is copied as a resource, not rendered):
- `Kayla Gautereaux Headshots/` and the 1.9GB headshot zip
- `brand-strategy.md` (private March 2026 career notes)
- `brand-options/` (old logo previews and palettes)
- the `shared-design` symlink

## Site structure

Top menu: About · Teaching · Research (→ research.kaylagautereaux.com) · Voice Studio (→ studio.kaylagautereaux.com) · AI & Learning · Contact. The footer also links Research Archive, Studio, Presentations & Media, and social icons (LinkedIn, Instagram, TikTok, Facebook, YouTube).

| File | Page | Notes |
|---|---|---|
| `index.qmd` | Home | Split hero (lab spectrogram photo; opening sentence starts with her Instagram bio line), stats strip (27 / 35, then the two awards as names in `.stat-word`, not years), "Singing for health" row with Berklee Office Hours video (autoplays muted with captions; browsers block sound; links to Presentations & Media), alternating rows: Research, Teaching, AI and learning, How to Love Your Voice (vertical YouTube Short `erlFNsOJ6rQ` in `.video-embed.vertical`, text adapted from Kayla's Nov 7, 2026 caption, links to Instagram, TikTok, Facebook, YouTube); "Work with me" strip (`.work-strip`: lessons and coaching, talks and workshops, consulting); closing photo band (Kayla as the Mother in *Amahl and the Night Visitors*) |
| `about.qmd` | About | Chronological story: San Diego, New England Conservatory, Boston Conservatory, How I teach (+ VocalFri podcast), What I'm building now, Presentations and publications (selected), Performing (+ Earthshot video), Awards / Education |
| `teaching.qmd` | Teaching | Two degrees + "Program details and how to apply" button (bostonconservatory.berklee.edu/vocal-pedagogy), then "How students move through the program" (Arriving, Every week, The teaching exam links the rubric on the program Google Site; Research; After graduation links the Google Site alumni and student-profile pages), Workshops (VPPW + sign-up), Vocal Academy (+ sign-up), Private studio |
| `ai-learning.qmd` | AI and Learning | Opens with Kayla's own text (Nov 2026) on the fear of losing human intelligence and the "sweet spot" of experts using AI to build tools that deepen learning. Podcast, studio portal (3 screenshots, demo buttons), research archive, History of Vocal Pedagogy timeline (interactive, embedded full-width from `tools/vocal-pedagogy-timeline.html`, a copy of the vertical version `course-teaching/courses/history-of-vocal-pedagogy/course/timeline/Vocal_Pedagogy_Timeline_Vertical.html` that the BCB Google Site also uses; replace the copy when the class adds to it, then re-apply the one-line patch that reads `?zoom=` from the URL and the `?bp=` mobile breakpoint (the embed loads `?zoom=0.5&bp=500`, laid out at 960x640 and scaled to the column width by the script in `ai-learning.qmd`, so it matches the photos; under 500px it shows unscaled in the timeline's phone layout); students used widely available sources and gave consent), consent, privacy, and data security (portal consent form described, not linked: consent.html redirects to login), consulting |
| `speaking.qmd` | Presentations & Media | Watch and listen (Office Hours video, World Voice Day acoustics video `-FOSSUIun54`, 2 podcast players), Presentations and publications by year (generated from `career-manager/voice-faculty-portfolio/cv-draft.md` plus 2026 talks), VocalFri episodes, topics |
| `contact.qmd` | Contact | kgautereaux@gmail.com, Boston area, links to LinkedIn, Instagram (@kaylajanegautereaux), TikTok (@kaylajanegauterea), Facebook (facebook.com/KaylaGautereaux), YouTube (@voiceboxchannel) |

Page IDs: the old `ai-voice`, `learning-tools`, `research`, and `studio` pages were removed or renamed; don't recreate them.

## Design system (chosen November 2026)

- **Look:** deep teal. Panels `#0F3533`, seafoam buttons on dark `#5FBFAE`, headings `#14504C`, links and buttons on light `#1F7A72`, page `#F8FAF9`, light tint `#E8F1EF`, muted text `#4F5F5C`. Teal was sampled from the spectrogram in the hero photo.
- **Never navy** (Boston Conservatory's brand color; the site must not read as institutional). **Plum is retired** for this site.
- **Type:** Newsreader (name, headings, body) and Instrument Sans (menus, buttons, labels, captions), loaded from Google Fonts in `_quarto.yml`. Forum, DM Sans, and Libre Baskerville were dropped.
- **Layout pieces in `styles.css`:** `.hero.hero-split`, `.split` / `.split.reverse` rows, `.photo-band`, `.stats-strip` with `.stat-big` / `.stat-note`, `.lab-photo`, `.screenshot-frame`, `.shot-row`, `.singing-gallery`, `.video-embed`, `.podcast-player`, `.photo-credit`, `.two-col`. The later "Deep teal theme" and "Stats" blocks at the end of `styles.css` override earlier rules.
- **Curves (December 2026):** two rules, both in the last block of `styles.css`. Every photo, video, screenshot, gallery image, player, and callout has the same `--corner` (1rem), with no exceptions. Every page opens and closes on one long arc. On the home page the hero photo's inner edge bows toward the text (its lower edge on phones), and the closing photo band rises on the same arc. On inner pages the arc hangs under the menu bar (`#quarto-content.page-layout-article::before`) and lifts the footer (`footer.footer::before`). Kayla's test for design choices: consistent, elegant, and thoughtful about risk. Earlier tries she rejected as not elegant: a different big corner per photo, rounded tint bands, a wavy line under headings, and arches on photos only.
- **Media first:** put the photo, video, podcast, or screenshot directly under each heading, then the text.
- Favicon: white Newsreader "G" on teal (`favicon.svg`, `images/favicon-32.png`, `images/apple-touch-icon.png`). Social preview: `images/og-card.jpg` (lab photo crop) by default; About, Teaching, and Presentations & Media set their own 1200x630 `image:` (`og-about`, `og-teaching`, `og-speaking`, each also listed under `resources` in `_quarto.yml`), and AI and Learning uses `portal-dashboard.jpg`.
- Check every change at desktop (1280) and phone (375) widths before publishing.

## Media and credits

- Berklee photos by **Simon Simard**, from a Boston Conservatory vocal pedagogy photo shoot (not VPPW, despite the `vppw-` file names; Kayla, Nov 6, 2026): `lab-spectrogram`, `lab-breathing`, `vppw-workshop`, `vppw-piano`, `vppw-ear-model`, `vppw-group`, `class-piano-room`, `coaching-student-teacher` (Kayla coaching a graduate student teacher at the piano). Don't describe them as VPPW in alt text or captions. Every use carries `[Photo: Simon Simard for Berklee]{.photo-credit}`. Originals: `~/Downloads/berklee-mediagraph-download-#4191121.zip`.
- Performance photos (`singing-*`): photographer and event unknown except `singing-costume` (the Mother in Menotti's *Amahl and the Night Visitors*). Headshots (`about`, `about-accent`, `hero`, `studio`, `speaking`): photographer not yet credited.
- Images are web-sized (1600px long side, ~80% JPEG, metadata stripped). Never add full-resolution originals.
- Embeds: YouTube via `youtube-nocookie.com`; VocalFri via Podbean `player-v2/?i=<id>` (88x5b-1998280 = Scientific Method Informed Voice Teaching; 2k3gu-1a9fb06 = AI and the Voice Practitioner).

## Writing rules (Kayla's, firm)

- Plain, collegial, first person. Tell the story; don't punch it. No em dashes.
- No taglines, slogans, wry asides, punchy fragments, colon reveals, "not X but Y" (except her own "partner, not replacement" line for AI), habitual groups of three, or summing-up closers. Lines she rejected: "I liked it more than I expected to," "I still perform," "Each of these roles shapes the others," "That is where I learned how clinical research is run," "Voice teacher, researcher, and builder."
- Spell out acronyms at first use per page (NATS, PAVA, IRB, MGH); outside readers don't know them.

## Facts to get right

- Assistant Professor of Voice and Vocal Pedagogy, Boston Conservatory at Berklee. On this site, do not use "Head of Vocal Pedagogy" (fine on her resume, not here). Never "voice scientist."
- Hired 2022 to lead the research side of two graduate degrees in voice teaching and singing (supporting scholarly reading, research, and publication). Never "degrees with no connection to science."
- Leads the area since 2024: she *leads* the MM in Vocal Pedagogy and MFA in Musical Theater Vocal Pedagogy (never "directs"). The MM is genre-inclusive, never "the classical track."
- *Directs* the Vocal Pedagogy Professional Workshop (VPPW) and Vocal Academy.
- MGH Voice Center partnership predates her; she *strengthened* it.
- Acoustic Vocal Pedagogy Workshop (Embodied Music Lab): organizer 2019 and 2020 (New England Conservatory), launched the online course (2020-2022), faculty 2024-2026 (Kayla, Dec 2, 2026). She did not found or direct it, and the site should not say she currently teaches or organizes it.
- Do not say she taught herself Python.
- Mezzo-soprano. 2022 Earthshot Prize Awards in Boston: backup for Ellie Goulding's "Still Falling for You," with the Prince and Princess of Wales in the audience.
- AI Supported Voice Studio Portal: PAVA 2026 Best Microworkshop/ToolTalk. Privacy facts come from the portal's `consent.html`. Kayla has opted out of Anthropic training on her data (a setting she keeps on); say that, not "Anthropic does not train on API data." Research archive: 35 studies, 17 topics, 2022–2026, built and maintained with Claude. Every entry is the author's own abstract, one figure from their thesis, and the thesis as a download; the interactive Plotly pages were retired 15 Dec 2026, so do not describe the archive as having explorable data or interactive figures.
- 27 conference presentations since 2022 that Kayla co-authored with students she advised, 22 at the Voice Foundation (Kayla, Dec 28 2026). The old "35 by program alumni" figure and its 19/7/6 breakdown are retired; never reuse them. 2023 NATS Voice Pedagogy Award.
- Journal of Singing article is by Mariana Elosúa Serna and Brian Manternach (82, no. 3, 2026, doi 10.53830/sing.00189); it builds on Mariana's thesis, which Kayla supervised.
- Verify enrollment or outcome numbers with Kayla before adding them. The March 2026 outcome stats are commented out in `teaching.qmd` until confirmed.

## Open items

- Squarespace reviewed Nov 6, 2026: nothing else to save (old About/Artistry/Contact text archived privately in `../squarespace-archive-2026-11.md`, not in this repo). Kayla to cancel the website plan only (it renewed Oct 23, 2026 for $242.25); Ian Howell's site is on the same Squarespace account, so don't close the account.
- Optional: add kaylagautereaux.com under GitHub profile Settings → Pages → Verified domains (adds one TXT record in GoDaddy).
- A singing recording for About (placeholder comment in `about.qmd`). Candidates from her 2019 NEC master's recital, on YouTube: "Green Finch and Linnet Bird" (xq0tcbw3pBo) and Price's "Sympathy" (URyTS9XFQKc). They carry deeply personal context (see the archive file); ask Kayla before using either.
- Headshot photographer credit; captions and credits for the other three performance photos.
- Confirm current graduate outcome numbers before restoring them.
- research.kaylagautereaux.com still uses navy and studio.kaylagautereaux.com uses plum; matching them to the teal look is a separate decision.
