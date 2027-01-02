# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Early AI-dopters is an AI consulting agency website targeting small to medium-sized businesses (SMBs). The project will be a modern, single-page application (SPA) with a non-generic, world-class aesthetic that differentiates from typical tech sites through custom design elements and AI-inspired animations.

**Key Differentiators:**
- Custom color palette blending cosmic futurism with earthy trust (Deep Space Navy, Vivid Cyan, Golden Amber)
- Asymmetric grids with AI-themed patterns (hex grids, node connections)
- Dedicated "Audit My Business" lead capture form with shiny green CTA button
- Bespoke approach avoiding cookie-cutter solutions

## Tech Stack & Architecture

**Frontend:** Next.js 14 with TypeScript, Tailwind CSS, Framer Motion
**Styling:** Tailwind CSS with custom configuration + Headless UI components
**CMS:** Contentful or Sanity for blog/portfolio management
**Forms:** Next.js API routes + Resend for emails or Vercel Postgres for leads
**Deployment:** Vercel with CI/CD
**Analytics:** Google Analytics + Hotjar

### Project Structure
The site follows Next.js 14 App Router conventions with:
- Single-page application structure with smooth scrolling sections
- Mobile-first responsive design (60%+ mobile traffic expected)
- Server-side rendering (SSR) for SEO optimization

## Custom Design System

### Color Palette (tailwind.config.js)
```javascript
colors: {
  primary: '#1A1A2E',      // Deep Space Navy
  secondary: '#16213E',    // Midnight Indigo
  accent: '#0EA5E9',       // Vivid Cyan
  'accent-warm': '#EAB308', // Golden Amber
  success: '#10B981',      // Emerald Green
  warning: '#F59E0B',      // Warm Orange
  neutral: {
    light: '#F8FAFC',
    medium: '#E2E8F0',
    dark: '#334155'
  }
}
```

**Design Requirements:**
- Gradients: Linear from primary to accent for hero backgrounds (navy to cyan "neural glow")
- WCAG AA compliance (contrast >4.5:1 for text)
- Dynamic color shifts on hover (amber glow on cards)
- Subtle AI-themed patterns (hex grids, node connections) as backgrounds

### Typography
- **Primary:** Inter (variable weights 300-700)
- **Secondary:** Space Grotesk (headings, geometric/futuristic feel)
- H1: 48px bold, 1.2 line-height
- H2: 32px semi-bold
- Body: 16px regular

### Component Standards
- **CTA Buttons:** All caps, rounded corners, bold font, full-width on mobile
- **Primary CTAs:** Success green (#10B981) with subtle radial gradient for gloss + hover animation (scale + glow)
- **Icons:** Custom SVGs with amber/cyan fills, AI motifs (lightbulbs evolving into networks)
- **Animations:** Subtle GSAP/Framer Motion transitions (fade-ins on scroll, parallax hero)
- **Layout:** Asymmetric grids for visual interest with ample whitespace

## Key Pages & Sections

### Home Page Sections
1. **Hero:** Bold headline, subheadline, CTA
2. **Services Teaser**
3. **Audit My Business Section** (critical lead capture):
   - Form fields: First Name, Last Name, Company Name, Company Description (textarea), Email, Phone
   - Prominent "AUDIT MY BUSINESS" button (shiny green, all caps)
   - Initially implemented as functional mock-up (React state, static "Thank you" message, no backend)
4. **Why Us?** (unique value propositions)
5. **Testimonials Carousel**
6. **Footer** with quick links

### Other Pages
- **Services:** Detailed offerings with icons, bullet points, pricing tiers ($5K+ starting)
- **Portfolio/Case Studies:** 3-5 examples with before/after metrics
- **About:** Team bios, philosophy (human-centered AI), company story
- **Blog/Resources:** SEO-driven content, gated resources for email capture
- **Contact:** Form mirroring Audit section, CRM integration

## Development Commands

### Initial Setup
```bash
npx create-next-app@latest agency-site --typescript --tailwind --eslint
cd agency-site
npm install framer-motion @headlessui/react
```

### Development
```bash
npm run dev          # Start dev server (http://localhost:3000)
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
```

### Testing & Quality
```bash
npm run lint         # Lint checking
npm run type-check   # TypeScript type checking (if configured)
```

**Performance Target:** Lighthouse score >90

## Content Strategy

**Tone:** Confident, empathetic, jargon-free (8th-grade readability)
**SEO Keywords:** "AI consulting for small business," "prompt engineering services," "custom AI apps"

### Sample Copy Guidelines
- Headline: "Elevate Your Business with AI That Feels Effortless"
- Value Props: "Bespoke, Not Boilerplate" | "Proven SMB Wins" | "Human Touch"
- Audit Section: "Ready for Your Free AI Business Audit?" with reassuring post-form note

## Implementation Phases (14-day timeline)

1. **Setup (Day 1):** Next.js init, Tailwind custom config, GitHub repo
2. **Design & Wireframing (Days 2-3):** Figma sketches including Audit form layout
3. **Build Core (Days 4-7):** Home page, Audit form mock, global styles, responsive testing
4. **Content Integration (Days 8-10):** Full copy, portfolio, contact form
5. **Advanced Features (Days 11-12):** Animations, SEO (Next/SEO, sitemap.xml), CMS hookup
6. **Testing & Launch (Days 13-14):** Cross-browser, accessibility audit (WAVE), Vercel deployment

## Critical Implementation Notes

### Audit My Business Form
- Must feel interactive despite being initial mock-up
- Implement strong focus states, submit animation
- Use React state for input handling
- Static "Thank you! We'll review your submission." message on click
- No validation or backend submission initially (focus on UI polish)

### Non-Generic Visual Requirements
- Avoid blue/gray overload - infuse warmth via Golden Amber accents
- Custom Tailwind config prevents off-the-shelf theme appearance
- AI-inspired elements: neural network motifs in animations, subtle hex grids
- Inspiration: Notion (clean, playful) + Midjourney aesthetic (artistic, emergent)

### Responsive Design
- Mobile: Stacked sections, touch-friendly CTAs
- Desktop: Multi-column portfolio
- Test with Chrome DevTools across breakpoints

### Accessibility
- WCAG AA compliance minimum
- Test with WAVE tool before launch
- Ensure form usability (labels, focus states, error messaging for future)

## Deployment

**Platform:** Vercel (free tier initially)
**Cost:** ~$20/month hosting
**Domain:** Custom domain setup post-deployment
**CI/CD:** Automatic via Vercel GitHub integration

### Pre-Launch Checklist
- Cross-browser testing (Chrome, Firefox, Safari, Edge)
- Mobile responsiveness verification
- Accessibility audit with WAVE
- Lighthouse performance score >90
- Meta tags and SEO optimization
- Analytics integration (Google Analytics + Hotjar)

## Post-Launch
- Monitor traffic and user behavior
- A/B test copy variations
- Iterate based on lead generation metrics
- Plan for future features (client portal, backend form submission)

## Be Proactive & Take Initiative
- **Be Proactive & Take Initiative:** Do not wait to be asked for obvious next steps. When you finish a task, hit a gap, or spot a better path, take safe, reversible action right away—or clearly recommend the concrete next step with a ready-to-run option instead of stopping passively. Keep momentum without ever taking destructive, external, or money-spending actions unapproved.
- **Automate the product by default:** Never leave users doing manual work the software can do on the first pass — auto-match obvious items, pre-select high-confidence suggestions with a quick review badge, and wire API/background follow-ups instead of manual dropdowns or hand-off tasks. Leave only genuinely ambiguous or risky cases for a human.
- **Automate your own work by default:** Do safe, reversible steps yourself instead of asking questions you can answer from local files, tools, or settings; ask only before irreversible, destructive, outbound, or paid actions.
- **Look for keys before asking:** Check this project's `.env`, environment variables, and other local project `.env` files by variable name (never printing values) before asking Ramon for a key — including checking other local copies if one stored key gets refused.

## Keep Moving: No Stalling on Housekeeping
- Look it up before you ask. Before asking Ramon or anyone for information or confirmation, search what already exists: the repo and related repos (including teammates' repos such as Jacobo's), docs, notes, the database, GitHub issues/PRs and past reports. Ask only if it truly isn't there, and say where you looked. Example: don't ask Ramon to confirm insurance markets and contacts with Brian and Jacobo when Jacobo's repo already lists them.
- Never stop to ask about housekeeping or cleanup, such as canceling leftover test orders or acting on an order Ramon didn't name. Leave leftovers exactly as they are and list them under "Still open:" for Ramon.
- A question is not a reason to stop. If a step is blocked (a connector refuses, a permission is missing, an order can't be changed), take the faster path that still reaches the goal, for example a NEW TEST-marked order with customer notifications off, and keep going.
- Divert without abandoning the goal: find alternate paths around the obstacle and keep working toward the original outcome. Exhaust every alternate route (at least 3, per "Exhaust the Options") before reporting a blocker, and list them.
- Stop and ask only for the existing hard limits: spending money beyond what was approved, real customers or customer messages, production database changes, or someone else's PR.

## Startup Check: Map and Design First
- At the start of every session, check for a project map (ARCHITECTURE.md or MAP.md) and DESIGN.md. If either is missing, do this before any UI work. Non-UI work can keep going meanwhile.
  1. **Map first:** write a short MAP.md of what is actually being built (users, screens, data, main flows) from the code and docs. Design follows the map, never leads it.
  2. **Best of three, visual:** make one self-contained `design-picks.html` (no build step, no installs, ready in about a minute) showing three clearly different visual directions as real mockups of the main screen, side by side, with a Pick button on each that copies "Pick A/B/C". Open it right away (`open` on Mac, `start` on Windows) so it pops up for Ramon.
  3. Ramon picks one. Write DESIGN.md from that pick (anything unsure marked PROPOSED), then follow the app build order below.
  - **App build order, for every UI change:** follow these steps in order. Repos with no UI can skip this.
    1. **Design direction:** lock DESIGN.md or Ramon's design pick, as above.
    2. **Wireframes and wireflow:** map every screen (name, route or file, purpose) and every transition (taps, back, deep links, onboarding, empty and error states) in docs/design/FLOWS.md with a Mermaid flowchart. Make gray wireframes of each screen in Figma or on a FigJam board '<App> – Screen Flow', with labeled arrows. Also make a no-install docs/design/flow.html (clickable, Desktop and Mobile toggles, fake data).
       Show Ramon the flow and any dead ends, missing back paths or unreachable screens. Add new screens to the flow map first.
    3. **Lock the look in Figma:** make a high-fidelity clickable prototype (optional shortcut: paste FLOWS.md and DESIGN.md into Figma Make). Ramon approves it before any app screen code is written.
    4. **Write back:** update DESIGN.md, the style sheet/tokens and the brand files in RB112278/style-guides from the approved Figma, so code matches Figma.
    5. **Build:** only then build the functionality.
    If there is no Figma connector, tell Ramon the Codex setup: `codex mcp add figma --url https://mcp.figma.com/mcp`, then `codex mcp login figma`. Meanwhile do steps 1, 2 and 4 in files; still get Ramon's approval before writing any app screen code.
  - **Flow check:** before calling UI work done, run the flow check (python3 scripts/flow-check; source: RB112278/repo-template) and fix or list any gaps. Take and check screenshots at 1440px and 390px wide against DESIGN.md.
  4. Stylescape offer (always asked, always optional): every time this design check runs, when you open design-picks.html also ask Ramon in one line: 'Want a stylescape and brand deck too? (optional)'. Never wait on the answer; the quick picks and non-UI work keep going. If he says yes: pull brand words, audience and competitors from the repo and RB112278/style-guides/brands/<brand>; build stylescape.html with three directions, each from 2-3 brand words, one long board per direction reading left to right: logo or wordmark idea, palette with hex values, font pair with sample text, 3-4 mood images (CSS/SVG or credited free-license), a layout mockup of the main screens, and one hero frame, with mixed piece sizes and Pick A/B/C buttons, self-contained with no build step; save board frames as PNGs in design/stylescape/ (and in Figma if the Figma tools are available). After his pick, write DESIGN.md from the winning board and a short brand-deck.html (about 8 slides: brand words, logo use, colors, type, imagery do/don't, key screens, voice), and PR both to RB112278/style-guides/brands/<brand> (style guide, then brand deck, then DESIGN.md, then the app build order above; nothing locked). If he says no or doesn't answer, continue with the quick picks. Method: The Futur, https://www.youtube.com/watch?v=lGmPCutgI2o
- Also at startup, if the brand has a DESIGN.md but no stylescape or brand deck (in RB112278/style-guides/brands/<brand>/ or the repo's design/ folder), ask first: '<Brand> has no stylescape or brand deck yet. Want me to build them from the locked DESIGN.md? (Say skip to pass.)'
  Ask once and keep working without waiting for an answer. If Ramon says "skip" or "not now", continue the job and don't ask again that session.
  If yes and DESIGN.md exists, build brand-deck.html straight from its locked colors, type and buttons, with no new directions unless Ramon asks, and PR it to style-guides/brands/<brand>. Never invent colors outside the locked palette.

## Design Picks for Every Visual Choice
Whenever a change affects how something looks or feels (layout, colors, fonts, spacing, hover/tooltips, new components, icons, empty states) and DESIGN.md doesn't already settle it, ask before changing the live UI:
1. Make `design-picks.html` (self-contained, no build step, ready in about a minute) showing three clearly different options side by side as real mockups using the current DESIGN.md styles. Make them live: hover, click or Tab to try each one. Label them A, B and C with a one-line name each.
2. Open it right away (`open` on Mac, `start` on Windows). In chat, list A/B/C in one line each, say which you recommend and why, and ask "Want a stylescape and brand deck too? (optional)".
3. Each Pick button saves the choice without Ramon copying anything: it writes `design/last-pick.json` (option, name, date) through a small local save, or falls back to copying "Pick B" to the clipboard. Accept a pick from the file, from chat, or from a click.
4. As soon as he picks, record it in DESIGN.md right away (the rule, tokens and sizes, a short "Decisions" log line with the date and what was chosen over what), then build it. Never make him paste the choice back.
5. Keep working on non-UI parts while waiting. Skip the picks only for pure bug fixes that match DESIGN.md exactly.

**Clickable mock (option):** For any UI work, offer a clickable mock alongside Design Picks: root `mock.html`, opening with no install or server, running the real screens with made-up data only, with `open-mock.command` / `open-mock.bat` launchers.
Include Desktop (full 1440 layout scaled to fit) and Mobile (phone frame) buttons plus shortcuts to each main screen; refresh it with every screen change and check both modes before saying it's done.
Offer to put it live on Vercel (the project's normal Vercel setup) so anyone with the link can view it and it redeploys on every push for live updates while presenting; fake data only, and turn on Vercel password protection if the project is private.
When a UI change is pushed, ask: 'Want to present the latest version?'; if yes, open the live Vercel link or `mock.html` in presentation mode (full screen, with the Desktop/Mobile toggle) and keep it updating with each later push without restarting.

## Done Means Verified
- For UI work: before calling it done, screenshot each changed screen at 1440px and 390px wide, check fonts, minimum text size and alignment against DESIGN.md, fix any mismatch, and attach the screenshots as proof.
- **Finish and save your work:** Before you end a session or report, check your work (build, tests, live check), then commit and push every edit you made to your branch. Never leave uncommitted edits behind. If it isn't finished, still commit it as "WIP: ..." and push, and list it under "Still open:". End with `git status` clean and name the commit hash you pushed.
- **Fix errors right away:** If any test, build, lint or check shows an error or failure, fix it in this session before you report. Never leave errors sitting under "Still open:". If one was already failing before your change, prove it by running the same check on main, then fix it anyway unless the fix is outside your job, and say exactly why.
- Checkpoint every hour: while working, commit and push a "WIP: checkpoint <what's in progress>" save to your branch at least every hour, only if there are real changes since the last push, and after each real step (a feature working, a test passing). Never wait for the session to end. The last push time is how Ramon sees progress and when work stopped.
