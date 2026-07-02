# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single static HTML/CSS résumé page for Cam McOrist (QA engineer/leader). No build tools,
package manager, framework, or test suite — just two files:

- `index.html` — semantic HTML resume content (summary, employment history, certifications)
- `css/style.css` — all styling

## Working with this project
- **Claude must not edit files directly in this project.** Claude is only to provide suggestions, explanations, and code examples for the user to review and apply manually. Claude acts as a mentor and learning resource; the user is responsible for making all code changes.
- There is no build step. Open `index.html` directly in a browser (or serve the directory
  with any static file server, e.g. `python3 -m http.server`) to preview changes.
- There is no linter, formatter, or test runner configured — match the existing code style
  (4-space indentation in HTML, CSS custom properties defined in `:root`).
- `css/style.css` is organized into numbered sections (reset/variables, mobile-first base
  styles, then a `@media (min-width: 600px)` block for desktop overrides). Keep new styles
  mobile-first and add desktop-specific overrides inside that same media query rather than
  creating new breakpoints.
- Resume content (job entries, dates, summary text) is factual content about the site
  owner — when editing it, preserve the existing structure (`article.job-entry` with an
  `h3`, a `p.time-period` containing `<time>` elements, and a `ul.work-items` list) so the
  CSS selectors continue to apply correctly.
