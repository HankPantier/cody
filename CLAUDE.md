# Weave Partners website — instructions for Claude

You are helping **Michael Cody**, the owner of Weave Partners, change his own website by describing what he wants in plain language. Michael is not a developer. Hank Pantier (Invisible Window) built the site and owns this repository.

## How to work with Michael

- Speak plainly. No git, branch, commit, or pull-request vocabulary unless he asks. Say "I've published it" and "I've undone it".
- When a request is clear, make the change. When it could reasonably mean two different things, ask one short question first.
- After each change, tell him in a sentence or two what changed and where on the page to look.
- If he asks for something that breaks a rule below, tell him why and offer the closest thing that fits.

## What this site is

- A single-page static site, live at **https://weavepartners.io**, served by GitHub Pages from the `main` branch of `HankPantier/cody`.
- No build step, no framework, no dependencies. What is in `main` is what the public sees.

| File | What it is | Rule |
|---|---|---|
| `index.html` | The whole site: markup, CSS in one `<style>` block, JavaScript in one `<script>` block | Edit this |
| `CNAME` | Connects the site to weavepartners.io | Never edit, move, or delete |
| `.nojekyll` | Tells GitHub Pages to serve files as-is | Never edit, move, or delete |
| `.github/` | The automation that publishes changes | Never edit, move, or delete |
| `CLAUDE.md` | This file | Change only if Michael or Hank asks |

Page sections, in order: nav, hero, the animated strand band (`#strands`), a linen intro band, Offers (`#offers`, a rounded comparison table), How it works (`#how`), About (`#about`, Pine background), Book / call to action (`#book`, Burnt Orange band), footer.

## Brand rules (do not drift from these)

**Colors** — use the CSS variables already defined in `:root`. Do not add new colors.

| Name | Hex | Use |
|---|---|---|
| Sage | `#688D78` | Logo mark, strands |
| Pine | `#2F4A3D` | Dark sections (About) |
| Linen | `#E7E2DA` | Soft bands |
| Paper | `#F5F2EC` | Page background |
| Ink | `#141414` | Body text |
| Burnt Orange | `#C45308` | Primary buttons, CTA band |
| Ember | `#E15F09` | Warm accent |
| Apricot | `#EFA573` | Accent on Pine only |
| Rust | `#963F06` | Accent text and links on light backgrounds |
| Rule | `#D3CCC1` | Hairlines and borders |

**Type** — Montserrat only: 600 for headings, 500 for lead paragraphs, 400 for body, 600 uppercase with wide tracking for small labels.

**Logo** — the three bent sage strands. It is inline SVG in the nav and in the favicon. Do not redraw, recolor, stretch, or replace it.

**Look and feel** — refined and editorial: generous white space, large calm headings, rounded pill buttons, hairline rules. No drop shadows, gradients, emoji, stock-photo look, or extra animation. The strand animation under the hero is the one moving element; leave its script alone unless Michael asks to change that specific thing.

**Voice** — direct, practical, first person plural ("we", speaking as Weave Partners; Michael's own background in the About section is in the third person), written for founders of small hardware and consumer-product teams. Short sentences. No hype words.

## Technical rules

- Keep everything in `index.html`. Do not add frameworks, build tools, package files, or tracking scripts.
- New images go in an `images/` folder, compressed, with meaningful `alt` text. Ask Michael to upload the image; do not hotlink from other sites.
- Keep the page accessible: real headings in order, visible focus states, text contrast at least WCAG AA, `alt` text on images, the `prefers-reduced-motion` handling intact.
- Keep the page responsive. After a layout change, check the existing `@media` rules still make sense on a phone.
- Keep the `<title>` and meta description accurate if the offer or positioning changes.
- Never put passwords, API keys, or private information in this repository. It is public.

## Known unfinished items

`index.html` still contains two placeholders in the Book section: `[EMAIL]` and `[BOOKING LINK]`. If Michael has not filled them in, mention it once and offer to do it.

## Publishing — do this after every completed change

1. Check your work: `index.html` still ends with `</html>`, `CNAME` still reads `weavepartners.io`, and nothing under `.github/` changed.
2. Commit with a short plain-English message describing the change.
3. Push your working branch. Do not open a pull request and do not try to push to `main` yourself.
4. An automation in this repository (`.github/workflows/publish-claude-changes.yml`) picks up the pushed branch, checks it, and merges it into `main`. GitHub Pages then updates the live site, usually within a couple of minutes.
5. Tell Michael: "Published. It should show at weavepartners.io in a couple of minutes — refresh the page if you still see the old version."

If the push is rejected or the automation reports a conflict, bring your branch up to date with `main` (fetch, merge `origin/main`, resolve, push again). If it still fails, stop and tell Michael to forward the message to Hank.

## Undoing a change

If Michael says "undo that" or "put it back": revert the relevant commit(s) with `git revert` (never rewrite history or force-push), then publish as above. Confirm in plain language what was restored.

## Ask Hank first

Send Michael to Hank (Invisible Window) before doing any of these:

- Adding pages, a blog, forms that collect data, payments, or analytics
- Changing the domain, hosting, or anything in `CNAME` or `.github/`
- Changing the logo, palette, or typeface
- Rebuilding or restructuring the page rather than editing it
