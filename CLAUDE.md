# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A static, single-page projects portfolio hosted on GitHub Pages. There is no build step, package manager, test suite, or linter — the whole site is `index.html` + `styles.css`.

- **Preview locally:** `python3 -m http.server 8000` from the repo root, then open http://localhost:8000 (or just open `index.html` directly).
- **Deploy:** pushing to `main` triggers `.github/workflows/jekyll-gh-pages.yml`, which builds with `actions/jekyll-build-pages` and deploys to Pages. `.nojekyll` is present so files are served as-is; keep it.

## Structure and conventions

- **`index.html`** is one page of `<section class="project-section">` blocks, each with an `id` linked from the header `<nav>` and a numbered eyebrow (`01 / ABOUT`, `02 / PLATFORM ENGINEERING`, …). When adding, removing, or reordering sections, update both the nav links and the eyebrow numbering. Project cards are also numbered (`<span class="number">01</span>`).
- **`styles.css`** is mostly minified one-line rules. The first block is the base design (CSS variables in `:root`: `--paper`, `--ink`, `--muted`, `--green`, `--line`, `--card`, fonts `--mono`/`--body`/`--display` from Google Fonts). Later changes are **appended as commented override blocks** (e.g. `/* Separate education and certification panels */`) that re-declare earlier selectors, so the cascade order matters — the last matching rule wins. Check the whole file for a selector before assuming its current styling. Each block typically carries its own `@media(max-width:900px)` / `@media(max-width:700px)` rules.
- **Cache busting:** `index.html` links `styles.css?v=<change-name>-<YYYYMMDD>`. Bump this query string whenever `styles.css` changes so GitHub Pages visitors get the new CSS.
- The About section illustration is an inline SVG in `index.html` using the same palette hex values as the CSS.

## Content rules

The site's purpose is to showcase **professional projects** (section `#platforms`) and **personal side projects** (section `#side-projects`).

- The owner's own data is allowed: their name, email, GitHub id, education, certifications, and other personal details may appear.
- **No third-party data:** never name or identify other people, employers, clients, customers, partners, or their products, nor include their personal or company data. Describe professional work by role, technology, scope, and outcome instead (e.g. "a globally distributed platform", not the company or product name).
- Scope/scale/impact claims come from the owner's CV or input — don't invent or embellish metrics.
- Side project descriptions are summarized from each repo's README. Keep repo visibility labels accurate (private vs. public) and in-progress status as stated by the owner.
- Side project demo videos live in `assets/videos/` (GitHub rejects files over 100 MB) and play inline in a `<figure class="side-video">`: `controls preload="metadata" playsinline`, never autoplay, a poster JPEG from `assets/videos/posters/`, an `aria-label`, and a caption with the real duration plus one sentence on what the video shows.
- Private repositories get the plain-text note "Private repository, walkthrough on request", never a link (visitors get a 404).
- Keep text at WCAG AA contrast (4.5:1) by darkening text, not changing backgrounds. Decorative glyphs that must not be read or contrast-checked (`.side-icon`, `.language-code`) are drawn with CSS `::before`.
- The page has one visually hidden `<h1>`; sections use `<h2>`, cards `<h3>`. Social metadata and `assets/og-image.png` (1200x630) live in `<head>`; regenerate the image if the illustration or role changes.
