# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A minimal static website with no build system, bundler, or package manager. Three HTML pages share a single stylesheet.

## Previewing the site

Open any `.html` file directly in a browser, or serve locally:

```
python3 -m http.server 8080
```

## Architecture

- `styles.css` — single shared stylesheet for all pages
- `index.html`, `about.html`, `contact.html` — standalone pages; nav and footer are duplicated across all three (no templating layer)

### Nav active state

The `active` class on nav links is set manually in each page's HTML. When adding a new page, copy the nav block and update which `<a>` gets `class="active"`.

### Dark mode

Dark mode is handled entirely via `@media (prefers-color-scheme: dark)` in `styles.css` — no JavaScript toggle, no class switching. It responds to the OS-level setting.

### Layout constants

Content is capped at `max-width: 1100px` and centered. Nav is sticky at `z-index: 100` with a frosted-glass `backdrop-filter`.
