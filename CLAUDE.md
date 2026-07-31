# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-page brochure site for the tattoo studio "МыслЯ" (Yekaterinburg, master Евгений). No build tools, no package manager, no framework — the entire site is one self-contained `index.html` with inline `<style>` and `<script>`.

## Running

Open `index.html` directly in a browser (double-click or `file://` path). No server, build step, or dependency install required. There are no lint/test commands — verify changes by opening the file and checking the affected section visually.

## Architecture

Everything lives in `index.html`:
- CSS custom properties in `:root` (`--bg`, `--bg-soft`, `--text`, `--bronze`, `--gold`, `--radius`) drive the whole dark/bronze/orange color system — change a color once at the top rather than hunting for hardcoded hex values (check for stray `rgba(...)` copies of the theme colors too, e.g. the `.form-success` background).
- Page is a straight vertical stack of `<section>` blocks (`#top` hero, `#philosophy`, `#styles`, `#master`, `#prices`, `#booking`) plus a fixed `<header>` and a `<footer>`. Nav links are plain in-page anchors (`#section-id`).
- The booking form (`#bookingForm`) is client-side only: `handleBooking()` in the inline `<script>` just prevents default submit and reveals `#formSuccess` — there is no backend, no real submission, and no validation beyond native `required` attributes.
- Image assets referenced by relative path with Cyrillic filenames: `Мастер.png` (master photo, used in hero background and the `#master` section), and `Минимализм.png` / `Графика.png` / `Леттеринг.png` / `Blackwork.png` (style examples in the `#styles` grid). When adding new imagery, keep filenames consistent with how they're referenced in `<img src="...">`/CSS `url(...)`.
- `portfolio-brief-myslya.pdf` is the source design brief (color palette, copywriting, section-by-section content) that the page content and palette were derived from — consult it before changing copy or colors so changes stay consistent with the original brief.
- Contact details (phone, Telegram, MAX handle, address, hours) in the `#booking` section and footer are placeholder/invented values, not real business data.
- Layout is responsive via a small set of `@media` breakpoints at the bottom of the `<style>` block (860px, 480px) — grids collapse to single/double columns and the nav collapses to a burger button (note: the burger toggle currently has no corresponding open-state CSS, so mobile nav visibility should be checked when touching header styles).
