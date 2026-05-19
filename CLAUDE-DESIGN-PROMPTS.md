# Claude Design Prompts, May 19 Pilot Session Mockups

Each prompt is a separate Claude Design (claude.ai/design) session. Open https://claude.ai/design, start a new chat, then **always paste Block 1 first** before any build request. Wait for the model to confirm it has loaded the design system, then paste the build prompt for the specific screen.

After Claude Design generates each mockup, click the download button to save the self-contained HTML file. Save with the exact filename listed under each prompt (matters because the gallery's `index.html` looks for those filenames). Drop downloads into `~/may19-mockups-gallery/` in the matching subfolder.

When all files are in place, tell me, I'll commit + push to `SPCTR-Sports/SPCTR-Beta` and GitHub Pages will redeploy automatically.

---

## BLOCK 1, paste this FIRST in every new Claude Design session

```
SPCTR design system context. Lock these rules for the entire session.

═══ BRAND SYSTEM ═══

Colors (use ONLY these — no blue, no green, no orange variants):
• Primary: violet #8B5CF6 (brand color, accents, borders, links, active states)
• Achievement / proof / numbers: warm gold #F5A623 (POSTED status, completed milestones, KitScore, positive deltas)
• Risk / honest acknowledgment: rose #F43F5E (overdue, errors, sign-out, risk callouts)
• Canvas: #0F0F23 (deepest dark, full-bleed background)
• Surface: #1A1A2E (cards, panels, raised elements)
• Text primary: white #FFFFFF
• Text secondary: #A1A1AA
• Border / divider neutral: rgba(255,255,255,0.08)

Third-party brand color exception: when displaying brand-identity markers
(Ubisoft, MTN DEW, Activision, YouTube, TikTok, Instagram), use the
brand's actual color as a small semantic icon or 2-3px stripe. These are
brand-identity markers, not UI choices. Keep them small.

Typography (two fonts maximum):
• Headlines + body: Manrope (modern geometric sans-serif)
• Stat callouts, captions, metadata, version stamps, code references: JetBrains Mono
• NO Inter, NO Arial, NO system-ui default, NO serifs anywhere

Layout:
• Mobile-readable type sizes even on desktop
• Generous negative space, restraint signals confidence
• Information density via type-led hierarchy, not icon decoration

Tone:
• Dark mode, gaming-aware but not gaudy
• Builder-to-builder voice, direct, terse, specific numbers
• Lead with the point, not the setup

═══ ANTI-SLOP DISCIPLINE ═══

This material must not read as AI-generated. Reject every default
the average web-UI training set leans toward:

• NO Inter or Arial — Manrope + JetBrains Mono only
• NO blue UI accents anywhere — violet + gold + rose only (third-party brand icons exempt)
• NO green or yellow status pills — POSTED = gold, IN PROGRESS = violet, ASSIGNED = violet outline, OVERDUE = rose
• NO rounded-button defaults with medium drop-shadows
• NO decorative gradients on content (background masks for texture are OK)
• NO generic "tech illustration" iconography (no gears, no lightbulbs, no abstract floating cubes)
• NO stock-style circular node icons in diagrams
• NO emoji anywhere
• NO "hero section" pattern (centered headline + button + faint illustration behind)
• NO stock photography
• NO icon-grid filler sections
• NO corporate-speak ("synergy", "leverage", "best-in-class", "world-class", "cutting-edge", "AI-powered" without specifics)

Make opinionated choices and commit. Better to be visually distinctive
and slightly austere than pleasant and forgettable.

Visual reference anchors (for tone, not direct copy):
• Linear (linear.app), dense information hierarchy, monochrome restraint, sans-serif, no decorative shadows
• Stripe technical documentation diagrams, geometric, precise, color used as semantic signal not decoration
• Vercel / Resend marketing, dark canvas, single accent, type-led

═══ DESIGN LANGUAGE ELEMENTS ═══

1. Background grid texture (any page with substantial visual content):
   • Thin lines (~1px), regular spacing (~80px grid)
   • Violet #8B5CF6 at ~12-15% opacity
   • Radial mask, most visible behind primary visual element, fades softly toward edges

2. Status pills (use violet outline by default, gold filled for POSTED, rose for OVERDUE):
   • ASSIGNED: violet 2px outline, transparent fill, white text
   • IN PROGRESS: violet 2px outline, violet 15% fill, white text
   • POSTED: gold 2px outline, gold 20% fill, gold subtle glow, gold text
   • OVERDUE: rose 2px outline, rose 15% fill, rose text

3. Brand-stripe pattern on deliverable cards:
   • 3px vertical stripe on the left edge in the brand's actual color
   • Small brand-color platform icon (YouTube red, TikTok cyan, Instagram gradient) max 16x16px

4. Diamond accent for AI-generated content:
   • Small violet diamond icon (~12px) placed before any AI-generated text block
   • Establishes "this came from the system" semantic

5. Numbers + stat callouts:
   • Primary number in Manrope bold white, large
   • Delta below in JetBrains Mono, gold for positive, rose for negative
   • Caption above in JetBrains Mono uppercase A1A1AA, small

═══ DESIGN COMMITMENT (state before generating) ═══

Before producing any visual element, internally commit to:
• Purpose: what is this material trying to accomplish for the reader (one sentence)
• Tone: which 2-3 adjectives describe how it should feel (must include "deliberate" or "restrained")
• Constraint: what is it NOT
• Differentiation: what one specific visual choice separates this from the average AI-generated equivalent

═══ END OF DESIGN SYSTEM SPEC ═══

Confirm you have loaded all of the above before I send the first build request.
```

Wait for Claude Design to confirm the system is loaded. Then move to the relevant build prompt below.

---

## ADJUSTMENT PROMPTS (apply to your 9 existing mockups, optional but recommended for brand consistency)

These prompts assume Block 1 above has been pasted and confirmed. They migrate your existing screens to the DESIGN.md color discipline (violet/gold/rose instead of neon yellow + blue/green/yellow status pills).

**If you're short on time tonight, SKIP these adjustments.** Your existing mockups still work for tomorrow's session, they're just slightly off-brand for the DESIGN.md spec. Bigger leverage is on the new screens below.

### Prompt A1, Adjust Calendar (week view)

Save as: `desktop/01-calendar.html`

```
Build the SPCTR Creator Portal Calendar tab in the design system above.

Top bar: SPCTR wordmark left, "CREATOR PORTAL" JetBrains Mono caption.
Center top-nav tabs: CALENDAR DELIVERABLES COACH MEDIA KIT ANALYTICS
CHALLENGES (CALENDAR active, 2px violet underline). Top-right: violet
pill "AMPLIFIED IM", small avatar "CO".

Subtitle row in JetBrains Mono A1A1AA: "PARKER / MAY 11-17 / WEEK 19".

Page title "This week" Manrope bold white, with DAY/WEEK/MONTH toggle
pills on the right (WEEK active in violet filled, others in violet outline).

Calendar sync row below: small icons for Google (live indicator), Outlook
(live indicator), Apple (connect prompt), Notion (connect prompt). Right
side: "MANAGE SYNCS" JetBrains Mono link in violet.

Main grid: 7 columns MON-SUN with date numbers (today's date in violet
ring), rows for 09:00 / 12:00 / 15:00 / 18:00 / 21:00 time slots.

Events on the grid:
- MON 11: Agency event, AGENCY violet pill + TikTok icon, "60s gameplay
  clip", "Ubisoft Skyfall", POSTED gold pill with subtle glow
- TUE 12: Personal event surface 1A1A2E "Personal / stream prep". Below:
  AGENCY violet pill + YouTube icon, "8min review", "Ubisoft Skyfall",
  IN PROGRESS violet pill
- THU 14: Personal "Sponsor call / MTN DEW"
- FRI 15: AGENCY violet pill + YouTube, "Tier list video", "Ubisoft
  Skyfall", ASSIGNED violet outline pill
- SAT 16: Personal "Day off"
- SUN 17: AGENCY + TikTok, "2x highlight reel", "AC Shadows", ASSIGNED
  violet outline pill

Bottom bar sticky full-width: violet diamond + "AMPLIFIED IM assigned 2
new briefs / open coach to plan" JetBrains Mono small caps. Right side:
violet filled button "OPEN COACH" Manrope bold.

Aesthetic commitment:
- Purpose: show creators their week at a glance with agency briefs
  color-coded against personal events
- Tone: deliberate, dense, restrained
- Constraint: not a generic Google Calendar clone
- Differentiation: brand-identity stripes on cards, semantic color for
  status (gold = posted, violet = active, rose = overdue, never green)

Self-contained HTML, no external dependencies, all CSS inline.
```

### Prompt A2, Adjust Deliverables

Save as: `desktop/02-deliverables.html`

```
Build the SPCTR Creator Portal Deliverables tab.

Top bar identical to Calendar prompt above (CALENDAR slot changes to
DELIVERABLES active with violet underline).

Subtitle: "PARKER / 4 BRIEFS / 1 POSTED" JetBrains Mono A1A1AA.

Page title "Deliverables" Manrope bold white. Right side: filter pills
"ALL / ASSIGNED / IN PROGRESS / POSTED" with ALL active in violet filled.

Body: brand-grouped brief list. For each brand campaign:
- Brand header row with 3px brand-color left stripe + brand name in
  JetBrains Mono uppercase + campaign name in Manrope white + date range
  in JetBrains Mono A1A1AA + "N briefs" count on the right
- Brief cards stacked under each campaign header, each with:
  - 3px brand-color left stripe
  - AGENCY violet pill (top left)
  - Platform icon (YouTube red / TikTok cyan / Instagram gradient,
    16x16px max)
  - Brief title Manrope bold white
  - One-line description Manrope A1A1AA
  - Right side: status pill (POSTED gold filled / IN PROGRESS violet
    filled / ASSIGNED violet outline) + due date in JetBrains Mono +
    view count if POSTED + "OPEN BRIEF" violet outline button

Three campaigns in the body:
1. Ubisoft, "Rainbow Six / Operation Skyfall", May 12-May 26, 2 briefs:
   - "60s gameplay clip" (POSTED gold, "DUE MAY 12", "412K views", TikTok)
   - "8min review" (IN PROGRESS violet, "DUE MAY 16", YouTube)
2. Ubisoft, "Assassin's Creed / Shadows Launch", May 09-May 18, 1 brief:
   - "Cinematic clip" (ASSIGNED violet outline, "DUE MAY 14", TikTok)
3. MTN DEW, "Game Fuel / Code Red Drop", May 22-Jun 05, 1 brief:
   - "IG story series" (ASSIGNED violet outline, "DUE MAY 24", Instagram)

Bottom bar identical to Calendar prompt.

Aesthetic commitment:
- Purpose: brand briefs become the central object, replacing the locked
  Slate surface from the pilot
- Tone: deliberate, dense, restrained
- Constraint: not a generic task manager (Trello/Asana style)
- Differentiation: campaign-grouped hierarchy with brand stripes as the
  primary organizing visual

Self-contained HTML, no external dependencies.
```

### Prompt A3, Adjust Analytics

Save as: `desktop/04-analytics.html`

```
Build the SPCTR Creator Portal Analytics tab.

Top bar identical pattern (ANALYTICS active with violet underline).

Subtitle: "PARKER / MAY 18 2026 / 30D WINDOW" JetBrains Mono A1A1AA.

Page title "Analytics" Manrope bold white. Right side: time window pills
"7D / 30D / 90D" with 30D active in violet filled.

KPI strip below title, full-width, 5 cells with thin gray dividers:
1. "TOTAL FOLLOWERS" caption JetBrains Mono A1A1AA. Number "1.8M"
   Manrope bold white. Delta "+3.8%" JetBrains Mono gold.
2. "VIEWS / 30D" / "12M" / "+14.2%" gold delta.
3. "AVG ER" / "9.4%" / "+0.6pts" gold delta. KitScore-tier highlighted
   with subtle gold glow on the number.
4. "POSTS / 30D" / "48" / "1.6/day" JetBrains Mono A1A1AA (no delta).
5. "KITSCORE" / "92" / "+4.2 pts" gold delta. Number in gold with subtle
   glow (KitScore is the proof metric).

Three-column per-platform breakdown below the KPI strip:

Column 1 (TikTok):
- TikTok icon + "TikTok" Manrope + "@parkertheslayer" JetBrains Mono A1A1AA
- 2x2 mini-grid: FOLLOWERS 1.2M / VIEWS-30D 8.4M / ENG RATE 11.2% / POSTS-30D 28
- 30D follower trend mini-chart, area-style, violet line on transparent fill
- "TOP FORMAT / 30D" caption + "60s gameplay" + "+2.3x vs your median" gold

Column 2 (YouTube):
- YouTube icon + "YouTube" + "ParkerTheSlayer" caption
- Same 2x2 mini-grid: 410K / 2.9M / 8.4% / 6
- Trend mini-chart
- "Long-form review" + "+2.3x" gold

Column 3 (Instagram):
- Instagram icon + "Instagram" + "@parker.slayer"
- 190K / 680K / 6.1% / 14
- Trend mini-chart
- "Carousel" + "+2.3x" gold

Bottom bar identical pattern.

Aesthetic commitment:
- Purpose: cross-platform analytics dashboard, replaces the per-post
  /feedback page from the pilot
- Tone: deliberate, dense, dashboard-led
- Constraint: not a generic analytics SaaS (Mixpanel/Amplitude style)
- Differentiation: gold KitScore as the proof metric, no green deltas
  ever (gold for positive, rose for negative, A1A1AA for neutral)

Self-contained HTML, no external dependencies.
```

### Prompt A4, Adjust Media Kit

Save as: `desktop/05-media-kit.html`

```
Build the SPCTR Creator Portal Media Kit tab.

Top bar identical pattern (MEDIA KIT active with violet underline).

Subtitle: "SPCTR.GG/KIT/PARKERTHESLAYER / PUBLIC" JetBrains Mono A1A1AA.

Page title "Media kit" Manrope bold white. Right side: two buttons,
"PREVIEW PUBLIC" violet outline + "SHARE LINK" violet filled.

Two-column body: left 20% sidebar (sections list + last-updated +
download PDF button), right 80% main content.

LEFT SIDEBAR:
- "SECTIONS" caption JetBrains Mono A1A1AA
- Toggle list: Profile (on, violet switch) / Platform stats (on) /
  KitScore (on) / Past brand work (on) / Content examples (off) /
  Contact info (on). Switches use violet for on, neutral gray for off.
- Divider
- "LAST UPDATED" caption + "Stats synced 3m ago" / "Links updated May 6"
  Manrope A1A1AA
- "DOWNLOAD PDF" violet outline button

RIGHT MAIN CONTENT:
- Profile row: large square avatar with "CO" initials, "COD MOBILE /
  GAMING CREATOR" JetBrains Mono uppercase A1A1AA caption, "CREATOR 01"
  Manrope bold large white, "@creator01 / agency.com" JetBrains Mono
  A1A1AA. Right side: large gold KitScore ring "92" with subtle gold glow,
  "KITSCORE" caption JetBrains Mono uppercase.
- Bio paragraph Manrope white: "COD Mobile's most explosive fragger.
  Known for cinematic kill edits, live commentary, and high-engagement
  community drops. S-tier roster pick for mobile shooter campaigns."
- Divider
- "PLATFORM REACH" caption JetBrains Mono uppercase A1A1AA
- 3-column grid: TikTok / YouTube / Instagram. Each: brand-color top
  border 2px, brand name caption, follower number Manrope bold large,
  "AVG VIEWS" + number, "ENG RATE" + percent.
- Divider
- "PAST BRAND WORK" caption
- Horizontal pill list: Razer (violet outline pill with violet bullet) /
  Ubisoft / MTN DEW / HyperX / Activision
- Divider
- "BOOKING" caption
- Row: "Agency: Amplified IM" + "booking@amplifiedim.com" violet link +
  "Min. budget $5,000"

Aesthetic commitment:
- Purpose: public-shareable creator profile for brands and agencies
- Tone: deliberate, restrained, brand-ready
- Constraint: not a generic LinkedIn profile or Linktree
- Differentiation: gold KitScore as the hero metric, agency booking
  routed by default

Self-contained HTML, no external dependencies.
```

---

## NEW SCREEN PROMPTS (high priority for tomorrow)

### Prompt N1, Coach v2 with action cards (HIGHEST PRIORITY)

Save as: `desktop/03-coach.html`

This is the screen that shows creators tomorrow that Ideas / Series / Plan / AI-feedback-tool got absorbed into Coach as actions. Without it, the IA-cut story is invisible.

```
Build the SPCTR Creator Portal Coach tab.

Top bar identical pattern (COACH active with violet underline).

Subtitle: "AI COACH / CONTEXT-AWARE / POWERED BY SPCTR" JetBrains Mono A1A1AA.

Page title "Coach" Manrope bold white.

THREE-COLUMN LAYOUT.

LEFT SIDEBAR (20% width), surface #1A1A2E background:

"OPEN BRIEFS / CONTEXT" caption JetBrains Mono uppercase A1A1AA.
One brief card with 3px Ubisoft-blue left stripe + small YouTube icon +
"UBISOFT YT" caption + "8min review" Manrope white + "DUE MAY 16"
JetBrains Mono A1A1AA.

Divider.

"TOP FORMATS / 30D" caption.
Three horizontal progress bars labeled in JetBrains Mono:
- "60s no-commentary" with "184K" right-aligned gold, bar filled 80%
  in violet
- "Reaction / live cut" with "82K" white, bar filled 40% in violet
- "Long-form review" with "64K" white, bar filled 30% in violet

Divider.

"ACTION CARDS" caption JetBrains Mono uppercase A1A1AA.
SIX clickable action cards stacked, each with violet 1px border on
surface 1A1A2E background, hover state with subtle violet 8% fill:

1. Small violet calendar-grid icon (geometric primitive, NOT generic) +
   "Plan a new content series" Manrope bold white + "Map out 4-6 weeks
   of related videos" JetBrains Mono A1A1AA small caption
2. Small violet briefcase-outline icon + "Draft a brand pitch deck" +
   "5-slide deck for a specific agency or brand"
3. Small violet spark-outline icon + "Get a video idea from your top
   format" + "AI suggests based on your 30-day performance"
4. Small violet upload-arrow icon + "Upload your last video for AI
   feedback" + "Specific breakdown of what worked and what didn't"
5. Small violet question-mark icon + "Why did my last post underperform?"
   + "Pulls latest post stats and explains"
6. Small violet calendar-day icon + "What should I post Friday?" +
   "Based on your active briefs and best-performing day"

(Icons are simple geometric primitives, NOT detailed illustrations.
Think Linear or Stripe iconography.)

CENTER COLUMN (55% width), chat thread:
- AI message: small violet diamond icon + gray surface 1A1A2E bubble +
  "Hey Parker, you have 3 open briefs this week. Let's tackle the
  Ubisoft 8-min review first since it's due May 16. Want me to draft a
  shot list based on the deliverable brief?"
- User reply right-aligned: lighter surface bubble + small "CO" avatar
  + "Yeah, drop the shot list. And give me a hook idea for the opening
  10 seconds."
- AI reply: diamond icon + bubble + shot list as numbered Manrope:
  "01. Cold open / your best Sledge frag clip from the new map (7s)
   02. Cut to title card: 'I played Skyfall for 6 hours. Here's what
       no one's saying.'
   03. Map overview flythrough (use the in-game theater cam)
   04. Defender picks / cover Sledge, Ash, Valkyrie adjustments
   05. 1v1 highlight from ranked
   06. Final verdict + download CTA
   For the hook: 'Ubisoft just dropped the hardest ranked map in 3
   years and nobody ranked it correctly. Let me fix that.'"
- User reply: "That's fire. Can you check what my TT videos are
  performing best this month so I lean into that format?"
- AI streaming reply (slightly faded text): "Looking at your last 30
  days on TikTok: your 60s gameplay clips with no commentary are
  averaging 184K views, 2.3x better than your commentary edits..."
- Three pulsing violet dots indicating streaming.

INPUT BAR at bottom: JetBrains Mono placeholder "Ask your coach
anything about this week's briefs..." + violet filled "SEND" button.

BOTTOM BAR identical pattern. OPEN COACH button is in active state
(filled darker) since we're on Coach.

Aesthetic commitment:
- Purpose: validate that Idea-gen, Series, Plan (brand deals), and
  the /learning AI feedback tool can be absorbed into Coach as action
  cards instead of separate tabs
- Tone: deliberate, conversational, dense
- Constraint: not a generic ChatGPT clone, not a chatbot interface
- Differentiation: action cards on the left are the visible IA-cut
  story; creators see Ideas/Series/Plan/Feedback absorbed as buttons,
  not deleted

Self-contained HTML.
```

### Prompt N2, Calendar foil (Coach-first home) — for Phase 3 Part B vote

Save as: `foil/variant-A-coach-first.html`

```
Build an ALTERNATIVE SPCTR home tab where Coach is the centerpiece
instead of week-view calendar. Same design system as the others.

Top bar identical pattern (CALENDAR active with violet underline,
this is still the home/Calendar tab semantically, just redesigned).

Subtitle: "PARKER / MONDAY MAY 18 / WEEK 19" JetBrains Mono A1A1AA.

Page title "Good morning, Parker" Manrope bold large white. (Personal
greeting, NOT generic "This week".)

LEFT MAIN COLUMN (65% width):

AI greeting card, large, surface 1A1A2E background, violet 1px border:
- Small violet diamond icon top-left
- Greeting Manrope white: "You have 3 open briefs this week. 2 from
  Ubisoft (Skyfall), 1 from MTN DEW (Game Fuel). Your Ubisoft 8-min
  review is due Friday. Want me to draft a shot list to start?"
- Three buttons below: violet filled primary "Draft shot list for
  8-min review", violet outline secondary "Show me this week's
  calendar", violet outline secondary "Open brand briefs"

Below the greeting card:
"THIS WEEK / OPEN BRIEFS" caption JetBrains Mono uppercase A1A1AA.

Three deliverable cards stacked, same pattern as Deliverables page:
- 3px brand-color left stripe (Ubisoft blue / Ubisoft blue / MTN DEW red)
- AGENCY violet pill + platform icon
- Brief title + one-line description
- Right side: status pill (IN PROGRESS violet / ASSIGNED violet outline
  / ASSIGNED violet outline) + due date + "OPEN BRIEF" violet outline
  button

RIGHT COLUMN (30% width), compressed week strip:
"THIS WEEK" caption JetBrains Mono uppercase A1A1AA.
Vertical MON-SUN list with date numbers. Today's date in violet ring.
Each row shows a tiny event chip if scheduled, color-coded by brand,
low-contrast. Subtle supporting info, not the visual anchor.

BOTTOM BAR identical pattern.

Aesthetic commitment:
- Purpose: test whether AI-greeting + brief-list as the home tab
  outperforms calendar week-view, for Phase 3 Part B vote
- Tone: deliberate, conversational, restrained
- Constraint: not a marketing landing page, not a chatbot UI
- Differentiation: AI greeting is the visual anchor, calendar is
  intentionally demoted to a sidebar strip

Self-contained HTML.
```

### Prompt N3, Top bar with streak/segment widget (header strip only)

Save as: `desktop/07-top-bar-widget.html`

```
Build ONLY a header strip mockup, 1920px wide x 80px tall. Just the top
bar, no body content below. This tests what the SPCTR top bar would
look like if streak + segment + XP became always-visible elements.

Left: SPCTR wordmark + "CREATOR PORTAL" JetBrains Mono caption.

Center: top-nav tabs CALENDAR DELIVERABLES COACH MEDIA KIT ANALYTICS
CHALLENGES (CALENDAR active with violet underline). Standard size.

RIGHT SIDE, the expanded widget cluster, four elements aligned
horizontally with thin gray dividers between, compact spacing:

1. Streak indicator: small geometric flame icon (NOT detailed
   illustration) in gold + "14" Manrope bold + "DAY STREAK" JetBrains
   Mono uppercase A1A1AA caption below the number, tiny.
2. Segment progress mini-bar (~120px wide):
   - "MOMENTUM" caption above, JetBrains Mono uppercase gold
   - Thin horizontal bar, 80% filled, violet-to-gold gradient (only
     gradient allowed because it's data visualization not decoration)
   - "120 XP TO IDENTITY" caption below, JetBrains Mono A1A1AA tiny
3. Violet pill "AMPLIFIED IM"
4. Small rounded square avatar "CO"

Background of the strip: canvas #0F0F23. Thin bottom border 1px
rgba(255,255,255,0.08).

Render the strip on a dark canvas page so it's centered and visible.
Below the strip, in JetBrains Mono A1A1AA small caption: "Header strip
mockup. Full body would render below. This is the always-visible top
bar tested for the May 19 pilot session."

Aesthetic commitment:
- Purpose: test whether moving streak/segment/XP into the top bar
  removes the need for a separate /me page
- Tone: deliberate, dense, supports the rest of the IA
- Constraint: not a gamified-app top bar (Duolingo style)
- Differentiation: streak + segment + XP feel like first-class navigation,
  not decorative gamification

Self-contained HTML.
```

### Prompt N4, Avatar dropdown

Save as: `desktop/08-avatar-dropdown.html`

```
Build the SPCTR Creator Portal Calendar tab with the avatar dropdown
OPEN. Tests what happens when notification settings, connected
platforms, account move out of /me into an avatar-dropdown menu.

Background: standard Calendar tab (greatly simplified, faded by
overlay), just enough to establish context. The dropdown is the
focus.

Foreground: dropdown menu attached to the top-right "CO" avatar.
Opens downward and slightly left. Dropdown is ~320px wide, surface
1A1A2E background, 1px violet border, no rounded corners (sharp
geometric, per design system), subtle violet box-shadow.

Dropdown content (top to bottom, sectioned):

Top section (identity):
- Large CO avatar circle with violet ring
- "Kael Reyes" Manrope bold white
- "@parkertheslayer" JetBrains Mono A1A1AA caption
- "MOMENTUM / 14 DAY STREAK" JetBrains Mono uppercase gold caption

Divider (rgba white 8% line).

Section "ACCOUNT" JetBrains Mono uppercase A1A1AA caption:
- Account (small geometric icon + label + right chevron arrow)
- Connected Platforms
- Notifications

Divider.

Section "WORKSPACE" caption:
- Identity Memory (link to the "What SPCTR Knows" content that was on /me)
- Content Pillars (link to the editable pillars list)

Divider.

Section "SUPPORT" caption:
- Help & Support
- Send Feedback
- Keyboard Shortcuts

Divider.

Bottom:
- "Sign out" in rose F43F5E text, small rose icon

Each menu item has a small geometric icon left + Manrope label + right
chevron arrow for items that lead to sub-pages.

Aesthetic commitment:
- Purpose: test whether settings + account + notifications + identity
  memory belong in an avatar dropdown instead of /me as a tab
- Tone: deliberate, restrained, conventional-but-distinctive
- Constraint: not a generic SaaS settings dropdown
- Differentiation: identity memory + content pillars live here too
  (the "what SPCTR knows about you" surface), not just account/help

Self-contained HTML.
```

---

## OPTIONAL: MOBILE PROMPTS (if you need to regenerate mobile in DESIGN.md colors)

If your existing mobile mockups are already fine, skip these.

### Prompt M1, Mobile Calendar tab

Save as: `mobile/01-calendar.html`

```
Build the SPCTR Creator Portal Calendar tab in mobile view, iPhone
portrait viewport (~390x844 with iOS status bar).

Top bar: SPCTR wordmark left, "CO" avatar right with "CALENDAR"
JetBrains Mono caption above.

Subtitle: "BEN / MAY 11-17 / WEEK 19" JetBrains Mono A1A1AA small.

Page title "This week." Manrope bold white with period. Right side:
DAY/WEEK/MONTH pill toggle, WEEK active in violet.

Day strip: M T W T F S S with date numbers below (THU 14 highlighted
in violet ring, today). Dots below each day if events present, violet.

"THURSDAY / MAY 14" section header JetBrains Mono uppercase A1A1AA.
One event card: AGENCY violet pill + YouTube icon + "8min review" +
"Ubisoft / Skyfall" + IN PROGRESS violet pill.

PERSONAL surface card: "Sponsor call / MTN DEW" Manrope.

"FRIDAY / MAY 15" header.
AGENCY card: TikTok icon + "Tier list video" + ASSIGNED violet outline.

"+ Add to Thursday" button below, violet outline, full-width.

Bottom: full-width banner "AMPLIFIED IM 2 new briefs" + "OPEN COACH"
violet link.

Bottom tab bar: CALENDAR (active, violet underline) / COACH / BRIEFS.

Self-contained HTML, mobile viewport.
```

### Prompt M2, Mobile Coach tab

Save as: `mobile/02-coach.html`

```
Build the SPCTR Creator Portal Coach tab in mobile view.

Top bar: SPCTR wordmark left, "CO" avatar right, "COACH" caption above.

Active brief banner at top: orange-violet pill "UBISOFT YT" + "8min
review" + "DUE MAY 16" JetBrains Mono A1A1AA.

Chat thread:
- AI message bubble (gray surface, violet diamond icon): "Hey Ben,
  you've got 3 open briefs. The Ubisoft 8min review is due May 16.
  Want me to draft a shot list?"
- User reply (lighter bubble, "BL" avatar): "Yeah drop the shot list.
  And give me a hook for the opening 10 seconds."
- AI reply with shot list: numbered list in Manrope, compact mobile
  layout.
- Hook callout box: violet 1px border, "HOOK / 10S" JetBrains Mono
  uppercase gold caption + hook text in italic Manrope white.

Input bar at bottom: "Ask about this week's briefs..." placeholder +
violet SEND button.

Bottom tab bar: CALENDAR / COACH (active, violet underline) / BRIEFS.

Self-contained HTML, mobile viewport.
```

### Prompt M3, Mobile Briefs (Deliverables)

Save as: `mobile/03-briefs.html`

```
Build the SPCTR Creator Portal Deliverables (Briefs) tab in mobile view.

Top bar: SPCTR wordmark left, "BL" avatar right, "DELIVERABLES" caption.

Subtitle: "BEN LAHN / 4 BRIEFS / 1 POSTED" JetBrains Mono A1A1AA.

Page title "Deliverables." Manrope bold white.

Filter pills: ALL (active) / ASSIGNED / IN PROGRESS / POSTED.

Brand-grouped list, same pattern as desktop Deliverables but vertically
stacked. Three campaigns: Ubisoft Operation Skyfall (2 briefs) / MTN DEW
Code Red Drop (1 brief) / IG story series (1 brief).

Each brief card: brand stripe + AGENCY violet pill + platform icon +
title + status pill + due date + OPEN BRIEF link (compact mobile sizes).

Bottom tab bar: CALENDAR / COACH / BRIEFS (active, violet underline).

Self-contained HTML, mobile viewport.
```

---

## DOWNLOAD WORKFLOW

After Claude Design generates each mockup:

1. **Click the download button** in Claude Design to get the self-contained HTML file.
2. **Rename to the exact filename** listed under each prompt header (e.g. `desktop/03-coach.html`).
3. **Drop into the matching subfolder** under `~/may19-mockups-gallery/`:
   - `desktop/` for the 6 desktop screens + 2 new desktop screens (top bar, avatar dropdown)
   - `mobile/` for the 3 mobile screens
   - `foil/` for the 1 Phase 3 Calendar foil variant
4. **When all files are in place**, tell me. I'll commit + push to `SPCTR-Sports/SPCTR-Beta` and GitHub Pages will redeploy.

**Note on gallery filenames:** the current `index.html` looks for `.png` files. After your HTML files are in place, I'll update the gallery to render the HTML files via iframe instead of img tags. One-line code change, ~30 seconds.

**Priority order if you're short on time:**
1. **N1 Coach v2 with action cards** (highest leverage, shows the IA-cut story)
2. **N2 Calendar foil Coach-first** (for Phase 3 vote)
3. **N3 Top bar widget + N4 Avatar dropdown** (for the /me redistribution question)
4. **A1-A4 existing-screen adjustments** (only if you want brand consistency tonight)
5. **M1-M3 mobile** (if your existing mobile is already fine, skip)
