# scryware.tech: context

Last verified against GitHub main: 2026-12-11 (head `7aa333b`).
Recheck before citing. Rules live in `AGENTS.md`.

## Identity

- Primary website for Scryware Command at https://scryware.tech,
  GitHub Pages (`CNAME`), static HTML and CSS, no build step, no CI
  workflows. Company, apps, and games live at https://scryware.io.
- The whole site is small: `index.html`, `privacy.html`, `styles.css`,
  two logo files, `sitemap.xml`, `CNAME`, README.
- Maintainers: shared rules live in `SHARED-RULES.md` in the private
  scryware-games-hub (canonical home decided 2026-12-11).

## State on 2026-12-11

- Recent commits installed the GA4 tag with `sitemap.xml` and a Search
  Console meta tag, then fixed the logo on the white background with
  the dark v3 lockup. An analytics consent and disclosure pass was
  running as a separate slice on 2026-12-11, including the privacy
  wording; this file does not claim the current loading behavior or
  privacy text is correct yet. Recheck both before citing either.
- Open PRs when checked: none, and main was the only branch.
- Command release artifacts are public in scryware-command-releases;
  the source repo is private. This site should not state a version or
  feature the release lane has not verified.

## Not verified

- Live page accuracy and links today.
- Analytics consent behavior and privacy wording after the separate
  consent slice lands.
- Search Console verification and sitemap submission state (outside
  this repo).
