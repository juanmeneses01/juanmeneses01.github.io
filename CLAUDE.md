# Juan Meneses portfolio: project notes for Claude

## Who and what
- Owner: Juan Meneses (@juanmeneses), Houston, TX. He was a Digital Marketing Coordinator at PSP (Professional Sports Partners), a sports marketing agency, and is no longer there (told Claude 2026-12-11). Every client on the site was a PSP client and none are current, so never word anything as if he still works with them. Bilingual (EN/ES), 3+ years. Audience: hiring managers for marketing roles.
- Career target (Dec 2026): moving into entertainment marketing (film/TV first, then games and music; sports last), relocating (NYC strongly preferred; open to anywhere. LA is not a personal preference, only a place with many entertainment jobs). The site is positioned for that: sports work framed as launches, talent content, live events and fan engagement.
- Juan is not a developer. Explain changes in plain language, avoid jargon, and give click-by-click steps for anything he has to do himself.
- Live site: https://juanmeneses01.github.io (GitHub Pages, repo juanmeneses01/juanmeneses01.github.io, branch main, root folder).
- Publishing workflow: Juan commits and pushes with the GitHub Desktop app. Pages redeploys 1-2 minutes after a push.
  - Since 2026-12-12 Claude can push too. Rule: push only after Juan has approved the change in the current conversation, because every push goes live.
  - Credentials: a fine-grained GitHub token, limited to this repo with Contents read/write and a 90-day expiry. It is stored in Windows Credential Manager under `git:https://juanmeneses01@github.com/juanmeneses01/juanmeneses01.github.io.git`. Nothing is in the git config.
  - Push with GitHub Desktop's bundled git (`%LOCALAPPDATA%\GitHubDesktop\app-*\resources\app\git\cmd\git.exe`): `git -c credential.helper= -c credential.helper=wincred -c credential.useHttpPath=true push origin main`, with `GIT_TERMINAL_PROMPT=0`.
  - If the push fails with an auth error, the token has expired or been deleted. Ask Juan to make a new one (same settings) and collect it with request_secret (`delivery: "file"`). Store it with `git credential approve` using the same `-c` flags, then delete the file.
- Backup of the pre-GitHub version: Desktop\Juan Portfolio Backup.

## What the site is
- One self-contained `index.html` (inline CSS + JS, no frameworks, no build step), styled as a dark-mode social profile grid.
- Platform look (rule reworded by Juan's choice, 2026-12-12): the site deliberately uses the familiar social-profile layout (grid, ring filters, post pop-up). That's a shared pattern, not anyone's brand, so it's fine. Don't copy any one platform's identity: no Instagram/TikTok/etc. names, logos, icons, signature colors or fonts in the site's own design.
  - Exception: logos are fine on links to Juan's own profiles (e.g. LinkedIn), used as that platform allows: the official logo, unaltered, in its own color or plain white/black.
  - (The old wording, "No platform names, logos or trademarked icons", was written by an earlier Claude session, not by Juan.)
- Design tokens are fixed: background #0a0a0a, borders #262626, text #f5f5f5, muted #a8a8a8, single accent hot magenta #ff3d7f (was coral #ff6b4a; also set in the favicon, `.facts__row--result` tint and the PALETTES sample-art colors). System sans-serif font stack.
- Design layer (Dec 2026; Juan approved it and it is live as of 2026-12-11, though he may revisit it), all in one marked CSS block "DESIGN LAYER" plus `setAmbient()` in the script:
  - film grain behind the page and a magenta/violet glow behind the header
  - a blurred, darkened copy of each post's cover fills the screen behind the open post, using posters[0] or an image thumbnail; embedded-player (YouTube/Vimeo) posts fall back to dark
  - frosted-glass floating controls and a sticky glass "Work" bar
  - solid fallbacks for prefers-reduced-transparency
  - heading font Unbounded Bold, chosen by Juan, stored at assets/fonts/unbounded-700-latin.woff2 (21 KB, Latin only) with its license, Unbounded-OFL.txt. It is used for the name, the stats numbers, post titles and tile hover titles; body text stays the system font.
- Color layer (2026-12-11, approved by Juan, with extra space added around the pill buttons). It is one marked CSS block, "COLOR LAYER", plus the `tileGlow()` / `tileColor()` lines in the script:
  - `--grad` (magenta #ff3d7f to violet #7c4dff) on the avatar ring and the active filter ring, as a Resume gradient pill and Contact outline pill, on the "Work" underline, and on post button hover.
  - A fixed `.page-tint` glow that takes the hovered tile's main color, centered on that tile. Desktop only; the color is read once from the cover with a canvas.
  - Juan chose this over a light/dark device theme.
- Layout: profile header (avatar ring, name, handle, stats, bio, Resume + Contact + LinkedIn links), scrollable "highlight" filters, simplified 2026-12-11 to All, Video, Design, Photography, Talent, Live events (ids video/design/photo/talent/events; empty ones are hidden automatically), 3-column grid, modal post view.
- Grid tiles are 3:4 (1080x1440, matching the current Instagram grid). Desktop hover: tile scales ~7%, others dim, overlay shows title/type; video tiles play a muted preview. Respects prefers-reduced-motion.
- Post view: two panels on desktop, full screen on mobile. Posts whose `aspect` is wider than ~6:5 (e.g. "16/9", Facility Field Maps) automatically get a wide desktop layout: media full width, caption underneath in two columns (`.post__shell.is-wide`). All carousel slides load eagerly when a post opens.
- The app's Browser preview pane shows index.html as a static snapshot, so carousel slides after the first can look missing there. Test with a local web server or the live site instead. Carousel (arrows, dots, swipe, keyboard), native video with sound toggle, reels shown at true 9:16, YouTube/Vimeo embeds (none used now), optional behind-the-scenes slide. Caption panel: description, Role / Tools / Result rows, clickable hashtag tags that filter the grid, optional "View original post", "Verified on Gondola" and "Read full case study" links (hidden when empty).
- Deep links: #post-<id> opens a post. Focus is trapped in the modal and returned to the tile on close.
- A missing image shows "Image not found" plus its path (deliberately, so broken paths are obvious).

## Where content lives
- All projects are in the `PROJECTS` array near the top of the `<script>`. Adding a project = adding one object; no layout code changes.
- Fields: id, title, type ("image" | "carousel" | "video" | "reel" | "deck" | "campaign"), categories, aspect (optional, e.g. "4/5", "9/16"), thumbnail, media (array), posters (optional video covers, same order as media), description, role, tools, result, tags, originalUrl, gondolaUrl, caseStudyUrl, behindTheScenes (optional).
- `PROFILE_PHOTO` is "assets/profile.jpg": a 640px square crop of Juan with a costumed fan at FIFA Fan Festival Houston. Juan wants both people fully in frame or neither, never one half cut off. He may swap in a headshot later.
- Graphics: `assets/*.jpg` (1080px web versions originally downloaded as PNGs from his Behance project behance.net/gallery/253922901; converted to JPG in Phase 3, see below). Only `commitments-4.png` is still a PNG. Videos and their cover JPGs: `assets/video/`.
- No post uses Adobe's Behance player any more; the `CCV` constant and Adobe support were removed on 2026-12-12. Since 2026-12-10:
  - Project 8 plays local files from D:\FIFA WC\FANFEST REELS: HoustonHall_v2, Club104_v2 and ReliantActivation (the giant boot). Juan confirmed on 2026-12-11 that these are the posted versions.
  - Project 11 plays the full 29 s D:\PSP\Social\CJ Appearance Recap\CJ_Recap_v2.mp4. It is C.J. Stroud at a TDECU event. The cover is the autograph-signing frame.
- Fan Festival photos Juan shot are in D:\FANFEST. They are sorted by date folder (623–630, 71–719, DAY 1–9) with EDITED/RAW subfolders, about 6,000 files, and are not sorted by who is in them. Talent in them includes Paul Wall and IShowSpeed. The talent photos are covered by post 29 (Fan Festival Talent); Juan considers that item done (2026-12-12).

## Current projects (by id; the grid order is set by the GRID_ORDER list just below the PROJECTS array)
1 College Commitments Campaign (HTX Soccer) · 2 Comets 10.29 Teasers (4 reels) · 3 FIFA Fan Festival Houston · 4 Mattress Firm × Cameron Brink (season 2 "Questions with Cam" reels + link to season 1 video) · 5 Coaches vs. Cancer · 6 HTX Soccer Media Day (BTS reel) · 7 HTX Soccer Player Spotlights · 8 Fan Festival Venue Reels · 9 TDECU Gameday Graphics (UH football and basketball home openers, plus "Full Speed Ahead" for C.J. Stroud and the Texans' 2025 playoffs, made for TDECU's socials) · 10 TDECU Member Gift Activation · 11 C.J. Stroud × TDECU Appearance
· 12 GOOOL Panorama Carousel · 13 Fan Festival Highlights · 14 Houston Stadium Highlights · 15 Find the Meccha Chameleon · 16 World Cup Social Graphics · 17 World Cup Community Impact · 18 Coaches vs. Cancer Reels (3 videos) · 19 Girls Academy Champions Cup · 20 Player Call-Ups & Talent IDs · 21 Facility Field Maps · 22 HTX Soccer Club Promos · 23 TDECU #ForTheCity · 25 OZFC Academy Celebration · 26 Website & Email Graphics (wide pieces pulled out of projects 1, 19 and 23 so each post has one shape) · 27 Pixel Stretch Trend (FIFA Fan Festival, 5 slides) · 28 Hall of Fame Classic LEDs (wide 16:9 video post, added 2026-12-11) · 29 Fan Festival Talent (photos, 4:5) · 30 Fan Festival Fans (photos, 2:3) · 31 Fan Festival Atmosphere (photos, wide 3:2)

Keep each post to one image shape. Landscape pieces go in a wide post (aspect wider than ~6:5), where images are never enlarged past their real size (`object-fit: scale-down`).

Projects 12-25 were added 2026-12-09 from Juan's work SSD (drive D:, one folder per client), using files he chose on a private shortlist page. New graphics are 1080px-wide JPGs (q88) in assets/ rather than PNGs, to keep the repo small. ffmpeg is installed via winget (Gyan.FFmpeg).

## Still to do
- Role and Result are filled in on every post (no "[Replace]" left). They use only Juan's own answers from 2026-12-10. An empty `result` hides the Result row, which is better than a placeholder. Never invent results or numbers.
  - Juan deliberately left the low view counts off: C.J. Stroud × TDECU Appearance 1.2K, Coaches vs. Cancer Reels about 500 on average.
  - Comets: the series had 6 posts (30.5K, 96.9K, 99K, 150K, 37.5K, 39.2K = about 453K views). The post shows the best 4 by Juan's choice, and both the description and the Result say "6-post series".
  - Possible later upgrade: engagement rate or "vs. the account's average" for the small-audience posts, but only if Juan pulls the numbers from his account analytics.
  - "Concept and design" means the idea was Juan's own. "Design, with concept ideas developed together with the team" is for posts 5, 10 and 26.
- Resume: assets/resume.pdf is a public copy with the phone number removed (and "December, 2023" shortened to "Dec. 2023" so it fits on one line). It was exported with Word from Documents\Resume\Juan Meneses Resume 08.30.26.docx; that original still has the phone. Any future public copy must also leave the phone and home address off. Its "Portfolio" link points to https://juanmeneses01.github.io/; the original Word file still links to Behance until Juan changes it.
- World Cup posts (3, 8, 12-17) have Role filled in, and Result filled with the team-level total from Juan's resume: 79.9M+ impressions and 1.8M+ engagements across the Host Committee's platforms, from a 3-person team. That figure is for the whole team, not per post; always label it that way. Juan confirmed the Meccha Chameleon game (15) and the Pixel Stretch Trend (27, from D:\FIFA WC\Social\pixelstretch) were his ideas, so both are credited as "Concept and design". The GOOOL panorama (12) was design only, not his idea, so its Role stays "Design". - Project 4 is now "Mattress Firm × Cameron Brink". It shows the season 2 "Questions with Cam" reels. Its Result is the season 1 video: 974K+ views, the client's most-viewed social video "at the time". Always keep "at the time": Juan says later videos have since passed it. The button links to the season 1 reel; the button text comes from the optional `originalLabel` field. Juan confirmed his role was video editing only (Premiere Pro), not the talent side. Pickleball One and Houston Food Network results stay resume-only: Juan decided (2026-12-12) their work samples are not as polished as the site's posts, so no posts for them. The Contact mailto is juanmenesesrubiano@gmail.com.
- Bio was rewritten for the entertainment pivot (Dec 2026). The "Yes, this looks like a social profile..." line was removed because it read as AI-written. Juan may still rewrite the bio in his own words.
- Captions: the optional `note` field holds Juan's own first-person line. Since 2026-12-11 it shows as a plain second paragraph of the description; Juan found an "In my words" label odd, so it has none. Since 2026-12-10, posts 2, 3, 4, 6, 12, 13, 15, 18 and 27 have one: Juan's notes, tightened by Claude with no added facts. The other posts are waiting on his lines from the worksheet.
  - Spellings checked: "Meccha Chameleon" (the official game name) and "Aaron Wan-Bissaka".
- Descriptions were trimmed on 2026-12-11 to one short line each (about 12–20 words, same facts) so posts can be skimmed. Juan's `note` carries the story. Keep new descriptions that short.
- Tools: no post shows a Tools row any more (every `tools` is ""). Since 2026-12-11, Juan's tools are listed once, as small gray square-cornered tags (`.toolkit`) under the bio: Photoshop, Illustrator, Premiere Pro, After Effects, Lightroom and Canva. Juan chose this.
  - Left off on purpose: DaVinci Resolve (covered by Premiere Pro). Microsoft and Google office suites are assumed baseline skills, so they belong on the resume, not here. After Effects was added because post 28 backs it up. His college Spider-Man fan-film intro was left off on purpose: it followed a tutorial and uses Marvel IP. They are deliberately styled differently from the round gradient Resume/Contact buttons.
- Sideways scrolling: `html { overflow-x: clip }`, with a `hidden` fallback for older phones, stops the wide header glow from making the page scroll sideways. Don't put overflow on `body`; that would break the sticky Work bar.
- Caption worksheet: captions-worksheet.md in the repo root is git-ignored, so it never goes live. When Juan fills it in, tidy his lines lightly and add them to the matching descriptions.
- Link preview: assets/preview.jpg (1200x630, made 2026-12-11) holds Juan's name, title, the site address and 6 tiles; og:url and og:image are set. To remake it, render a 1200x630 HTML card with headless Edge (msedge --headless=new --screenshot).
- View-only artwork (2026-12-11): right-click and long-press save menus and dragging are blocked on images and videos, and videos hide their download, picture-in-picture and cast options. Links, including the resume, still work normally. Screenshots can't be stopped, and Juan knows that.
- `assets/video/htx-media-day.mp4` in this repo is the 21 MB version; a 9.4 MB 720p version also exists. Either is fine for git (GitHub blocks files over 100 MB and the website uploader blocks over 25 MB).

## Visitor stats (2026-12-12, Juan chose private stats)
- GoatCounter, code `juanmeneses`, dashboard https://juanmeneses.goatcounter.com (Juan's own account; he holds the login). No cookies, so no cookie banner. Only Juan sees the numbers; nothing is shown on the site.
- Counted: page visits (script at the end of body), each post viewed as an event `post-<id>` (track() in renderPost), and clicks on Resume, Contact and LinkedIn (`data-goatcounter-click` on the header links).
- This is the one deliberate external script, an exception to "no external dependencies". If it is blocked (ad blockers), the site works normally.
- Tests must block gc.zgo.at and goatcounter.com so they don't add fake visits.

## Rules of thumb
- Keep everything in the single index.html; no external dependencies.
- Encode new videos for web before adding them: H.264 MP4, about 1080x1920, `-movflags +faststart`, aim for under 10-15 MB each. Keep originals out of the repo.
- After edits, check desktop and phone sizes, keyboard use, and that there are no console errors.

## Project 28: Hall of Fame Classic LEDs
- Source: D:\ACS\CVC\2026\HOF CLASSIC, with the After Effects project and 30 s renders; v2 is the latest. It has two slides:
  - hof-led-videoboard.mp4: the 1920x1080 video board.
  - hof-led-strips.mp4: courtside, upper ring, lower ring and lower fascia, stacked and labeled with their real sizes on a 1920x1080 dark frame. It is built with ffmpeg; the filter is in the scratchpad (stack-filter.txt).
- The grid cover is a separate 3:4 image, hof-led-tile.jpg.
- Role: Juan got the brief and examples, took ideas from coworkers, and did the design himself, so it reads 'Design and animation, with concept ideas developed together with the team'.
- Result: the event hasn't happened yet ('Set to run December 18, 2026 at T-Mobile Center in Kansas City'). After the event, update it to past tense, and add photos if Juan gets any.
- D:\811 also has static arena LED packages (AAC and Toyota Center sets). They aren't on the site yet.
  - Juan had the scorer's table and ribbon board removed from that slide (2026-12-11).
- The last grid row has a single tile (21 Field Maps); Juan is fine with that.


## Photography posts 29-31 (added 2026-12-11)
- Source: Juan's edited Lightroom exports in Desktop\Fan Fest Photos\selects\Fan Fest Photos (FanFest_JuanM_Portfolio-1..20, 2000 px long edge). The notes, sheets and recommendation files in that folder came from an earlier review pass.
- Web copies: assets/photo-talent-1..6 (1080x1350), photo-fans-1..8 (1080x1620), photo-scene-1..4 (1600x1066), JPG q3. Each post is cropped to a single shape.
- Talent order: IShowSpeed, Paul Wall, Camryn Marie, Baby Bash (names confirmed by Juan), taiko drummer, mascots Maple/Zayu/Clutch.
- Role: 'Event photography and editing for the FIFA World Cup 26 Houston Host Committee'. Juan shot them at work (his agency was the Host Committee's agency of record), but he doesn't want the agency named on the post. photo-fans-1 (the Egypt fan) is cropped centered on his face (crop x=160 of 1600). Result: the World Cup team-total line, labeled as a team total.
- Minors: the Host Committee had release coverage and posted kids on its socials, so the fan shot of a boy (photo-fans-4) is in. Export 8 (youth girls' soccer) and export 4 (stadium locker room) are left out: neither fits the three groups.
- New 'Photography' filter (id photo, camera icon) sits between Design and Talent.

## Labels, filters and stats (changed 2026-12-11, Juan approved)
- The small line under @juanmeneses in a post now shows the client (optional client field), not the format. An empty client hides the line.
  - The client also shows in pink above the title in the grid hover overlay (replacing the format label). Juan confirmed Houston Comets for post 2.
  - Post 24 (Masters newsletter, an internal template for Juan's agency) was removed 2026-12-11 at Juan's request, so the grid is 30 posts = 10 full rows. Its unused images (masters-newsletter-*.jpg) were deleted on 2026-12-12; they remain in git history.
- Stats row: 3+ Years · 8+ Brands · EN/ES Bilingual. It used to show Projects and Languages. 7 brands are visible on the site; the + covers resume-only clients such as Pickleball One and Houston Food Network.
  - Keep World Cup team totals out of the stats row: the row has no room for the 'team total' label.

## Hashtags (retagged 2026-12-11, Juan approved)
- Hashtags show the marketing skill a post shows; the filters show what was made. Use only this set, 1-3 per post: TalentContent, FanEngagement, LaunchCampaign, BrandPartnerships, EventMarketing, CauseMarketing, ShortFormVideo, TrendContent, MotionGraphics, EventPhotography.
- Posts 21 (Field Maps) and 26 (Website & Email Graphics) have no tags; an empty list hides the tag row.
- Hashtag click fix (2026-12-12, from the Phase 4 browser checkup): closing a post opened from a tile calls history.back(), and the browser's scroll restoration used to cancel the scroll to Work; a shrinking grid then made it bounce. Now history.scrollRestoration is set to manual on the page's own entry before the post's entry is pushed (browsers keep it per entry and use the one they go back TO; real iPhone Safari restores ~0.2 s late, after the grid has changed), the close handler waits for the popstate before running the follow-up, restoration goes back to auto 1.5 s later, and the tag handler scrolls up to Work FIRST and filters in place once Work has reached the top of the screen (whenAtTop; waiting for "no movement" fired too early on a busy page). If Work has not arrived after 1.5 s (visitor grabbed the page), it jumps there before filtering. On startup restoration is set to auto (a reloaded post entry could carry manual). Both from Codex review 2026-12-13. #work has min-height: 100vh (PHASE 2 block) so a short result still sits at the top of the screen and the page never snaps shorter while scrolled: on iPhone 17 / iOS 26, a page shrinking under a far-down scroll position flashed the old position for one frame (visual viewport lag), even with scroll restoration off.
- Real-device QA (2026-12-13): BrowserStack Automate (Juan's free account; username and access key were given through request_secret and are not stored anywhere permanent). Script: scratchpad checkup\bs.js, plain W3C WebDriver over fetch, 6 devices (iPhone 17 iOS 26, iPhone 15 iOS 17, iPad Air 13, Galaxy S25, Mac Safari 26, Windows Firefox). It sets localStorage skipgc=t on a same-site 404 page first so test visits never reach GoatCounter. Driver clicks on iOS are synthetic (not a user gesture), so the sound-button check needs `appium:nativeWebTap` (with a real tap it unmutes and keeps playing). BrowserStack Local (tunnel to this PC) needs Juan's explicit OK; by default, publish and test the live site.
- Browser checkup script (headless Edge over the DevTools protocol, 5 screen sizes, every post, filters, hashtags, keyboard, deep links, Back button, Contact toast): scratchpad checkup\check.js plus serve.js (local server with video byte ranges). Scratchpad can be wiped; it is easy to rebuild.
- Testing note: in the app's Browser pane the dialog 'close' event never fires, even for a bare test dialog, so clicking a tag closes the post without filtering there. Test tag clicks in a normal browser.

## Bio (2026-12-11, Juan approved)
- Social, video and photo for brands, talent and fans. / Work for the World Cup 26 Houston Host Committee, Mattress Firm, TDECU and more. / Looking to bring that to film, TV, games and music. / [pin] Houston · Open to relocating (NYC preferred)
- Wording choices: 'Work for' has no tense because none of the clients are current. 'Looking to bring that to' names the target industries, because sports is technically part of entertainment. Relocation is open, with NYC as the clear preference.
- Location line (2026-12-12, Juan chose it): `.bio__loc` in the PHASE 2 CSS block, 14px gray (--muted) with a thin-line pin, so it reads as a profile detail and fits one line on phones down to 360px. Gray, not pink, because pink marks things to act on (Juan agreed). LA was dropped: Juan doesn't actually prefer LA, he had only listed it for its entertainment jobs; NYC is where he'd "move in a heartbeat". The meta description was changed to match ('NYC preferred').
- The meta description and og:description were updated to match. (The preview image was later remade with the title 'Digital Marketer'; see below.)
- 2026-12-12: the page title and og:title are now 'Juan Meneses | Digital Marketer' to match the preview card. og:description now says 'with the role behind every project' (every post has a Role; 14 have no Result, so it no longer promises a result).

## Phase 2 audit fixes (2026-12-12, Juan approved)
- All in one marked CSS block "PHASE 2" (just after the Color Layer) plus a "Contact: also copy the email address" script block.
- Phone tiles: on touch screens (`hover: none`) every tile always shows the client (pink, one line) and the title (two lines max) on a dark fade at the bottom. Juan chose client + title over title only.
- Resume pill: a deeper version of the gradient (#d6266a to #9a2fd6 to #6a3df0) so its white text passes 4.5:1 contrast. `--grad` itself is unchanged everywhere else. It needs `background-origin: border-box`: without it the fill repeats under the transparent 1.5px border and leaves thin violet/pink slivers on the left/right edges (this bug was there since the Color Layer; fixed 2026-12-12).
- Button labels: each pill's text (and its sr-only "opens in a new tab" note) sits inside one `<span>`. A loose sr-only span became its own flex item and added a 7px gap on the right of Resume and LinkedIn.
- Contact still opens the email app, and also copies the address and shows "Email copied: ..." at the bottom of the screen, for webmail users.
- LinkedIn button: https://www.linkedin.com/in/juanmeneses01/ (taken from his resume). Outline pill like Contact, with the official LinkedIn "in" logo in plain white (currentColor, class `i--brand`, 14px with 2px side margins: the logo fills its box while the 18px line icons have ~2px of built-in space, so this matches their visible size and spacing). All three header icons are nudged down 1px to sit on the text's visual center. Pixel measurements (2026-12-12): every button within ~1px for left space, icon-to-text gap, right space and vertical center. Juan picked the white logo over a briefcase icon and the blue logo. On phones 420px and narrower the pills are tighter so all three fit on one row.
- New 3:4 grid covers for the wide posts (made by Gemini, picked by Juan): 21 uses assets/fieldmaps-tile.jpg (the three maps stacked), 26 uses assets/web-email-tile.jpg (slider, commitment card and two email headers stacked), and 31 uses assets/photo-scene-tile.jpg (a crop of photo-scene-1 centered on the canopy). The original wide images are still the posts' media.
- How Juan likes to work: Claude implements, Gemini handles visual design tasks, and Codex reviews, all coordinated through T3 Code delegation.
- Footer credit (2026-12-12, Juan's wording choice): "Built in T3 Code with a multi-agent AI workflow: Claude Code, OpenAI Codex and Google Antigravity." It replaced "Juan Meneses, Houston, TX. Open to relocation." (the bio's location line now covers that). Juan wants to show hands-on AI use to recruiters. It names the agent tools, not the models, to match "multi-agent" (Juan's correction: the first version mixed models and tools). Keep it accurate: Claude Code builds, OpenAI Codex reviews, Google Antigravity (running Gemini) did the visual design work (the cover images), Juan directs and approves. No version numbers. Entertainment is sensitive about generative AI, so AI is framed as how the site was built, never as the maker of his creative work. "Back to top" is `nowrap` so the longer credit can't squeeze it on phones.

## Phase 3: speed (2026-12-12, Juan approved)
- Grid covers: the grid loads small copies from `assets/thumbs/<thumbnail base name>.jpg` (600x800, center 3:4 crop, the same area the tile already showed). 10.3 MB down to 2.4 MB. The full thumbnail is still used for the blurred backdrop in the post view.
- Hover previews: desktop hover plays `assets/video/previews/<video base name>.mp4` (the first 4 s, silent, 540px on the short side, CRF 28, faststart), about 64–520 KB each, 1.8 MB in total. Before, hovering downloaded the entire video (up to 20 MB) just for the muted preview.
- Both fall back automatically: if the small copy is missing, the tile uses the full cover or the full video. A new post therefore works without them; it is just heavier until they are made.
  - Small cover: `ffmpeg -i <thumbnail> -vf "crop='min(iw,ih*3/4)':'min(ih,iw*4/3)',scale=600:800:flags=lanczos" -q:v 4 -pix_fmt yuvj420p assets/thumbs/<name>.jpg`
  - Preview clip: `ffmpeg -t 4 -i assets/video/<name>.mp4 -an -vf "scale='if(gt(iw,ih),-2,540)':'if(gt(iw,ih),540,-2)':flags=lanczos" -c:v libx264 -preset slow -crf 28 -pix_fmt yuv420p -movflags +faststart assets/video/previews/<name>.mp4`
- Graphics: 21 of the 22 Behance PNGs are now JPGs (`ffmpeg -q:v 5 -pix_fmt yuvj444p`; 4:4:4 keeps colored text edges clean). 15.8 MB down to 5.7 MB. Gemini checked every file at 1:1 against the original: 21 show no difference at normal size (12 show tiny grain smoothing or text softening only at 2–3x zoom). `commitments-4.png` stays a PNG because JPG left visible haze around its small black text on white. Juan chose this mix. The PNGs are still in git history.
- Full videos were left as they are: they are already reasonably compressed (big ones are big because they are long), they only load when a post is opened, and squeezing them further would visibly hurt the work.
- Load order (2026-12-13, from a slow-connection test): the first 6 grid covers are `loading=eager fetchpriority=high`, the rest `lazy`/`low`, and the profile photo is `fetchPriority = high`. Before, on a slow phone all 30 covers started together and shared the bandwidth (first row ~27-52 s, profile ~48 s on a 400 kb/s simulation; after: ~9-16 s and ~13 s).
- Bio paragraphs use `text-wrap: pretty`, so supporting browsers don't leave a single word alone on the last line (e.g. "fans." on 360px Galaxy phones).
- The only path in index.html that doesn't exist is `assets/projects/x-thumb.jpg`, a sample inside the editing instructions comment. That is fine.

## Resume, preview card and glow (2026-12-11)
- Resume: PSP dates are now 'May 2024 – Dec. 2026'. Technologies now reads 'Adobe Photoshop, Illustrator, Premiere Pro, After Effects, Lightroom; Canva; Microsoft/Google Suite'.
  - Juan's private updated copy, with his phone: Documents\Resume\Juan Meneses Resume 12.11.26.docx. The 08.30.26 original was not touched.
  - assets/resume.pdf was re-exported from it without the phone, with 'Dec. 2023' and the Portfolio link pointing to the site.
  - The resume is laid out with tabs and spaces and sits right at the one-page limit. To keep the PSP date right-aligned on one line: 5 tabs + 11 spaces before it. Replace only the tool names, not the 'Technologies:' label, or the label's Cambria styling spreads to the list.
- Link preview card: the title is now 'Digital Marketer'. The tagline matches the bio, and IShowSpeed replaced the athlete-recap tile.
- Header glow (.wrap::before): now full screen width (100vw), with gradient sizes and positions in clamp() px/vw. Before, it was a 1200px box with % gradients, which ended in a hard vertical edge on screens wider than about 1300px.
