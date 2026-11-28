# Agent guidance — HER Leadership – Our Future

## Project and production behavior

This repository is a static HTML/CSS event site. The homepage is `index.html`; the linked draft privacy notice is `privacy.html`; the approved homepage styling is in `styles.css`; static media is under `assets/`. Vercel serves the production site at <https://mp-solutions-her-leadership-demo.vercel.app/>. Per `README.md`, pushing to `main` triggers a production deployment. Treat every `main` push as a live-site change; use a review branch unless the user explicitly authorizes production publication.

The live work and audit tracker is [GitHub issue #1 — Agents board](https://github.com/LilyCaramel2/mp-solutions-her-leadership-demo/issues/1). Keep its completion notes and open follow-ups accurate.

## Preserve approved design and facts

The approved custom HTML/CSS UI was restored from the Nov 2 baseline commit `17e6dcd` in restoration commit `7dd1731`. Do not replace it with a Tailwind rewrite, alter its visual system, or reorganize the page as part of factual edits. Treat the current typography, palette, spacing, layout, hero treatment, and section order as approved. Make only scoped, explicitly authorized changes; accessibility improvements must retain the intended visual design and should be recorded in issue #1.

Preserve verified event details and all client-provided URL destinations. In particular, retain Tina’s displayed telephone number `+27 61 469 0479` and `tel:+27614690479`, the official event/ticket/email links, and the current SEO/social metadata unless an authorized source update requires a change. Do not substitute URLs or invent client facts.

The privacy/cookie notice at `privacy.html` is explicitly a draft, currently `noindex,nofollow`, and disallowed in `robots.txt`; it is not a final approved compliance statement. Do not describe it as final or legally approved without confirmation from 1000 Women Trust.

## Required quality checks

Before completing a change, check the rendered page and repository diff. Confirm every local asset and internal anchor resolves, compare link destinations against the current page, and verify external destinations and local pages return successfully. Check the homepage at 1440, 768, 390, and 320 CSS px; check the privacy page at desktop and mobile widths. Confirm no horizontal overflow and test the actual `tel:` target geometry, not only the text appearance.

Run an automated accessibility scan (axe-core, WCAG 2.2 A/AA plus best-practice checks) at desktop, tablet, and narrow mobile sizes, and inspect keyboard focus and accessible names. Treat automated results as findings, not certification; manually review checks marked incomplete. Do not claim WCAG conformance while findings remain.

For crawl/SEO checks, verify raw initial HTML contains the title, description, canonical URL, Open Graph and Twitter metadata; confirm the social image, `robots.txt`, `sitemap.xml`, and real 404 behavior. If the production origin changes, update canonical/social URLs and the sitemap consistently.

## Audit baseline — 2026-11-28

The live homepage and privacy page rendered without horizontal overflow at the tested mobile widths. Homepage links, internal anchors, images, CSS, social image, privacy page, robots, and sitemap were reachable; the external Webtickets and 1000 Women pages returned HTTP 200. The production deployment matched the recovery files.

Known accessibility follow-ups are tracked in issue #1: the homepage has two low-contrast text elements on the apricot ticket card and undersized footer links; Tina’s phone link is 15 CSS px high. The privacy draft has two contrast findings. Review gradient/background-dependent contrast results manually. Re-run the audit after any approved remediation and update issue #1 and this baseline when results change.
