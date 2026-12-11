# scryware.tech: agent instructions

Read this file and `CONTEXT.md` first. This is a public repo and the
primary website for Scryware Command: static HTML and CSS on GitHub
Pages, and `main` is what publishes. Company, apps, and games live at
https://scryware.io. Verify live branch and open PRs before editing;
other lanes may be working here, and dirty work is preserved.

## Shared rules

Maintainers: the canonical shared rules home is `SHARED-RULES.md` in
the private scryware-games-hub repo (decided 2026-12-11). This file stands
on its own for anyone without that access. Precedence: the owner's
active ruling, then this repo's AGENTS/CONTEXT, then verified live
state for facts, then shared rules. Flag conflicts; do not silently
pick a side.

## Site rules

- Public copy needs the owner's exact approval before it goes live,
  apart from standing exceptions recorded in the shared rules. New or
  changed graphics need approval first. A docs-only change is not a
  license to touch page copy.
- Product claims must match what Scryware Command actually ships.
  Source and release truth live with the Command lane and the public
  scryware-command-releases repo; check there before changing feature,
  platform, price, or availability wording. Do not promise dates the
  lane has not committed to.
- No credentials, tokens, private hostnames, customer data, or personal
  details in copy, screenshots, or captures, ever. Sweep every public
  image before use. No personal name or location in public copy.
- Privacy text, consent experience, and actual loading behavior must
  match. Analytics may stay only with consent and disclosure before it
  loads; no collection before consent. Do not edit privacy or
  analytics behavior outside a task that names it.
- Keep it static: no build step, no framework, no trackers or embeds
  added without a ruling. Preserve existing URLs. Update
  `sitemap.xml` when pages are added or removed.

## Git and publishing

- Small single-theme PRs by default, especially while another lane may
  be active; merge ready, reviewed work, and remember the merge to
  main is the publish. There is no CI in this repo, so check pages
  yourself (links, images, valid structure) and read the live site
  back after publishing.
- Never commit secrets, credentials, private links, or personal data.
  This repo is public.
- Money, credentials/accounts, deletions, third-party commitments,
  archive/retirement, and anything that would greatly change the
  outcome go to the owner.
