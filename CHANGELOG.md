# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.4.13] - 2027-01-02

### Changed

- The site is served by nginx 1.31, which closes the security holes fixed since 1.29.
- The site is built with Astro 7.5.5 and Tailwind CSS 4.3.5.

## [2.4.12] - 2026-12-26

### Changed

- The personal AI page and its diagram name Mistral Vibe as a third engine beside Claude Code and Hermes Agent.

## [2.4.11] - 2026-12-25

### Changed

- The homelab SOC page says the security digest comes twice a week, and the personal AI page no longer counts its public clients as two.

## [2.4.10] - 2026-12-16

### Added

- TryHackMe Security Analyst Level 2 (SAL2) with its Credly badge for verification; the CV lists SAL1 and SAL2 together.

## [2.4.9] - 2026-12-01

### Changed

- SAL1, CKAD and Security+ link their Credly badges for verification; CKAD shows its expiry.

## [2.4.8] - 2026-11-30

### Changed

- The cough post's summary names sleep as protection against catching a cold.

## [2.4.7] - 2026-11-30

### Added

- Research post on cough and colds at night: what Wick MediNait contains and costs, cough suppressants, herbal cough syrups and sleep, in English and German.

## [2.4.6] - 2026-11-27

### Fixed

- The CV download carries the SAL1 certification.

## [2.4.5] - 2026-11-27

### Added

- TryHackMe Security Analyst Level 1 (SAL1) under certifications.
- trip-diary and push-relay under "More on GitHub".
- Android client and Garmin watch app links on the personal AI card; Android client link on the MailVerdict card.

### Removed

- twilio-voice-bridge from "More on GitHub", archived on GitHub.

## [2.4.4] - 2026-11-16

### Added

- Update post on EAGxBerlin 2026.

## [2.4.3] - 2026-11-14

### Changed

- The personal AI infrastructure page and its diagram show Hermes Agent as a second engine beside Claude Code, and the models behind both.

## [2.4.2] - 2026-11-13

### Changed

- The README is a short profile intro, which GitHub shows on the account page. Running, content editing and release moved to `docs/development.md`.
- "More on GitHub" lists nextcloud-open-local and mirrorcal-outlook; Prism, archived, is gone from it.
- The Baton card links the watch app in the Connect IQ Store.

## [2.4.1] - 2026-11-11

### Changed

- GitHub links, the repository badges and the CV and image paths name the `frederikberg` account.

## [2.4.0] - 2026-11-11

### Added

- German versions of the blood donation and the footprints and handprints posts, with German charts.

## [2.3.2] - 2026-11-10

### Changed

- The footer links the German explanation of the AI Influence Level on German pages.

## [2.3.1] - 2026-11-10

### Changed

- The AI Influence Level page explains how a level is picked without tying levels to kinds of post.

## [2.3.0] - 2026-11-10

### Added

- Every post shows its AI Influence Level as a badge under the title and names it in the note at the end; an explanation page of the scale exists in English and German and is linked from the footer.

### Changed

- Posts need an `ail` level; a level 0 post has no `disclaimer` and its note says it was written without AI.
- The four research posts are rewritten as shorter articles with a summary box, numbered chapters, numbered sources and their charts as images; the links to their former PDFs redirect to the posts.

### Removed

- The PDF field and embedded PDF reader for blog posts, and the pdf.js dependency.

## [2.2.1] - 2026-11-10

### Changed

- The Zugbindung post marks which of its cases are a reading of the wording rather than stated rules.

## [2.2.0] - 2026-11-10

### Added

- Posts can open with a highlighted TL;DR box.

### Changed

- The Zugbindung post explains both triggers, that the announcement counts, and for which part of the trip a ticket is then valid.

## [2.1.2] - 2026-11-08

### Changed

- The site is built with Node 26 and Astro 7.4.7.

## [2.1.1] - 2026-11-05

### Fixed

- The PDF reader also loads in browsers that cached the worker while it was served with the wrong type.

## [2.1.0] - 2026-11-05

### Added

- Project pages for the personal AI infrastructure, the homelab SOC and the Kubernetes homelab, linked first from their cards.

### Fixed

- The embedded PDF reader loads again: nginx serves `.mjs` files as JavaScript, which the pdf.js worker needs.
- Education dates match the CV.
- The Nextcloud Conference 2023 link points at the 2023 announcement instead of the current conference.

## [2.0.1] - 2026-11-04

### Changed

- `/cv.pdf` serves the updated CV.

## [2.0.0] - 2026-11-04

### Added

- Blog with research posts (summary plus an embedded PDF reader) and short updates, replacing the news section.
- Projects page with active projects, an archive and a list of smaller repositories.
- Full-text search with Pagefind.
- Experience and certifications as YAML data files, shared with the CV.
- `llms.txt`, sitemap and structured data.

### Changed

- Rebuilt with Astro and Tailwind CSS, replacing Hugo and the Wowchemy theme.
- New look in a forest palette with risograph illustrations.
- `www.frederikberg.com` redirects to the apex domain.
- Container images are built from version tags.

### Removed

- News section, GitLab links and the TryHackMe completion certificates.
