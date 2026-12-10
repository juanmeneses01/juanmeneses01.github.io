# Juan Meneses portfolio: project notes for Claude

## Who and what
- Owner: Juan Meneses (@juanmeneses), Digital Marketing Coordinator at a sports marketing agency in Houston, TX. Bilingual (EN/ES), 3+ years. Audience: hiring managers for marketing roles.
- Career target (Dec 2026): moving into entertainment marketing (film/TV first, then games and music; sports last), relocating (NYC preferred; LA, Chicago, Miami, SF also fine). The site is positioned for that: sports work framed as launches, talent content, live events and fan engagement.
- Juan is not a developer. Explain changes in plain language, avoid jargon, and give click-by-click steps for anything he has to do himself.
- Live site: https://juanmeneses01.github.io (GitHub Pages, repo juanmeneses01/juanmeneses01.github.io, branch main, root folder).
- Publishing workflow: Juan commits and pushes with the GitHub Desktop app. Pages redeploys 1-2 minutes after a push.
- Backup of the pre-GitHub version: Desktop\Juan Portfolio Backup.

## What the site is
- One self-contained `index.html` (inline CSS + JS, no frameworks, no build step), styled as a dark-mode social profile grid. No platform names, logos or trademarked icons.
- Design tokens are fixed: background #0a0a0a, borders #262626, text #f5f5f5, muted #a8a8a8, single accent hot magenta #ff3d7f (was coral #ff6b4a; also set in the favicon, `.facts__row--result` tint and the PALETTES sample-art colors). System sans-serif font stack.
- Layout: profile header (avatar ring, name, handle, stats, bio, Resume + Contact links), scrollable "highlight" category filters (All, Video, Launches, Talent, Live events, Fans, Partners, Design, Decks; ids video/launches/talent/events/fans/partners/design/decks; empty ones are hidden automatically), 3-column grid, modal post view.
- Grid tiles are 3:4 (1080x1440, matching the current Instagram grid). Desktop hover: tile scales ~7%, others dim, overlay shows title/type; video tiles play a muted preview. Respects prefers-reduced-motion.
- Post view: two panels on desktop, full screen on mobile. Posts whose `aspect` is wider than ~6:5 (e.g. "16/9", Facility Field Maps) automatically get a wide desktop layout: media full width, caption underneath in two columns (`.post__shell.is-wide`). All carousel slides load eagerly when a post opens.
- The app's Browser preview pane shows index.html as a static snapshot, so carousel slides after the first can look missing there. Test with a local web server or the live site instead. Carousel (arrows, dots, swipe, keyboard), native video with sound toggle, reels shown at true 9:16, Adobe-player embeds, optional behind-the-scenes slide. Caption panel: description, Role / Tools / Result rows, clickable hashtag tags that filter the grid, optional "View original post", "Verified on Gondola" and "Read full case study" links (hidden when empty).
- Deep links: #post-<id> opens a post. Focus is trapped in the modal and returned to the tile on close.
- A missing image shows "Image not found" plus its path (deliberately, so broken paths are obvious).

## Where content lives
- All projects are in the `PROJECTS` array near the top of the `<script>`. Adding a project = adding one object; no layout code changes.
- Fields: id, title, type ("image" | "carousel" | "video" | "reel" | "deck" | "campaign"), categories, aspect (optional, e.g. "4/5", "9/16"), thumbnail, media (array), posters (optional video covers, same order as media), description, role, tools, result, tags, originalUrl, gondolaUrl, caseStudyUrl, behindTheScenes (optional).
- `PROFILE_PHOTO` is "assets/profile.jpg": a 640px square crop of Juan with a costumed fan at FIFA Fan Festival Houston. Juan wants both people fully in frame or neither, never one half cut off. He may swap in a headshot later.
- Graphics: `assets/*.png` (1080px web versions downloaded from his Behance project behance.net/gallery/253922901). Videos and their cover JPGs: `assets/video/`.
- Projects 8 (Fan Festival Venue Reels) and 11 (Athlete Appearance Recap) still play through Adobe's Behance player (`CCV + "<id>/embed?..."`), because Juan hasn't supplied those files.

## Current projects (by id; the grid order is set by the GRID_ORDER list just below the PROJECTS array)
1 College Commitments Campaign (HTX Soccer) · 2 Comets 10.29 Teasers (4 reels) · 3 FIFA Fan Festival Houston · 4 Mattress Firm × Cameron Brink (season 2 "Questions with Cam" reels + link to season 1 video) · 5 Coaches vs. Cancer · 6 HTX Soccer Media Day (BTS reel) · 7 HTX Soccer Player Spotlights · 8 Fan Festival Venue Reels · 9 Football Gameday Graphics · 10 TDECU Member Gift Activation · 11 Athlete Appearance Recap
· 12 GOOOL Panorama Carousel · 13 Fan Festival Highlights · 14 Houston Stadium Highlights · 15 Find the Meccha Chameleon · 16 World Cup Social Graphics · 17 World Cup Community Impact · 18 Coaches vs. Cancer Reels (3 videos) · 19 Girls Academy Champions Cup · 20 Player Call-Ups & Talent IDs · 21 Facility Field Maps · 22 HTX Soccer Club Promos · 23 TDECU #ForTheCity · 24 Masters Hospitality Newsletter · 25 OZFC Academy Celebration · 26 Website & Email Graphics (wide pieces pulled out of projects 1, 19 and 23 so each post has one shape) · 27 Pixel Stretch Trend (FIFA Fan Festival, 5 slides)

Keep each post to one image shape. Landscape pieces go in a wide post (aspect wider than ~6:5), where images are never enlarged past their real size (`object-fit: scale-down`).

Projects 12-25 were added 2026-12-09 from Juan's work SSD (drive D:, one folder per client), using files he chose on a private shortlist page. New graphics are 1080px-wide JPGs (q88) in assets/ rather than PNGs, to keep the repo small. ffmpeg is installed via winget (Gyan.FFmpeg).

## Still to do
- Role and Result are filled in on every post (no "[Replace]" left). They use only Juan's own answers from 2026-12-10. An empty `result` hides the Result row, which is better than a placeholder. Never invent results or numbers.
  - Juan deliberately left the low view counts off: Athlete Appearance Recap 1.2K, Coaches vs. Cancer Reels about 500 on average.
  - Comets: the series had 6 posts (30.5K, 96.9K, 99K, 150K, 37.5K, 39.2K = about 453K views). The post shows the best 4 by Juan's choice, and both the description and the Result say "6-post series".
  - Possible later upgrade: engagement rate or "vs. the account's average" for the small-audience posts, but only if Juan pulls the numbers from his account analytics.
  - "Concept and design" means the idea was Juan's own. "Design, with concept ideas developed together with the team" is for posts 5, 10 and 26.
- Resume: assets/resume.pdf is a public copy with the phone number removed (and "December, 2023" shortened to "Dec. 2023" so it fits on one line). It was exported with Word from Documents\Resume\Juan Meneses Resume 08.30.26.docx; that original still has the phone. Any future public copy must also leave the phone and home address off. Its "Portfolio" link points to https://juanmeneses01.github.io/; the original Word file still links to Behance until Juan changes it.
- World Cup posts (3, 8, 12-17) have Role filled in, and Result filled with the team-level total from Juan's resume: 79.9M+ impressions and 1.8M+ engagements across the Host Committee's platforms, from a 3-person team. That figure is for the whole team, not per post; always label it that way. Juan confirmed the Meccha Chameleon game (15) and the Pixel Stretch Trend (27, from D:\FIFA WC\Social\pixelstretch) were his ideas, so both are credited as "Concept and design". The GOOOL panorama (12) was design only, not his idea, so its Role stays "Design". - Project 4 is now "Mattress Firm × Cameron Brink". It shows the season 2 "Questions with Cam" reels. Its Result is the season 1 video: 974K+ views, the client's most-viewed social video "at the time". Always keep "at the time": Juan says later videos have since passed it. The button links to the season 1 reel; the button text comes from the optional `originalLabel` field. Juan confirmed his role was video editing only (Premiere Pro), not the talent side. Resume figures not yet placed: Pickleball One and Houston Food Network results, which have no posts. The Contact mailto is juanmenesesrubiano@gmail.com.
- Bio was rewritten for the entertainment pivot (Dec 2026). The optional "Yes, this looks like a social profile..." line can stay or go.
- CJ_Recap_v2 (athlete recap): Juan's copy was truncated (only ~15 of 29 s). When he supplies a complete file, encode it for web and swap it into project 11.
- "Full Speed Ahead" (gameday-3.png): team not confirmed. Check with Juan before naming the team.
- Optional: add og:image and og:url meta tags now that the site has a live address.
- `assets/video/htx-media-day.mp4` in this repo is the 21 MB version; a 9.4 MB 720p version also exists. Either is fine for git (GitHub blocks files over 100 MB and the website uploader blocks over 25 MB).

## Rules of thumb
- Keep everything in the single index.html; no external dependencies.
- Encode new videos for web before adding them: H.264 MP4, about 1080x1920, `-movflags +faststart`, aim for under 10-15 MB each. Keep originals out of the repo.
- After edits, check desktop and phone sizes, keyboard use, and that there are no console errors.
