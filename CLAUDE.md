# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file static landing page for **Sugar & Bloom**, a boutique bakery. Everything lives in `sugar_and_bloom_v2.html` — HTML structure, CSS, and vanilla JavaScript are all inline in one file. No build step, no dependencies, no package manager.

Open the file directly in a browser to preview. There is no dev server.

## Architecture

The page is divided into five sections rendered in order:

1. **Hero** — fixed nav + full-viewport hero with Unsplash background image and entrance animations (`fadeUp` keyframes with staggered `animation-delay`).
2. **Quiz** — Typeform-style 3-question flow. Cards are `position:absolute` inside a `min-height` wrapper; only the `.active` card is `position:relative` (giving the container height). Transitions use `opacity` + `translateX` with a double `requestAnimationFrame` trick to guarantee the browser paints the start state before animating. Answers are stored in `answers.occasion`, `answers.flavor`, `answers.budget`. Recommendations are keyed off a nested `recs[occasion][flavor]` object (20 entries: 4 occasions × 5 flavors).
3. **Menu** — CSS Grid (`repeat(3,1fr)`). First card has `grid-column:span 2` (`.wide`) for an editorial wide-card layout.
4. **Testimonials** — Static cards with `IntersectionObserver` scroll-reveal (`data-delay` attribute drives stagger).
5. **Contact form** — On submit, the form fades out and a `#f-success` div is revealed.

## Design tokens

All colors and fonts are CSS custom properties on `:root`. The palette is espresso/cream/rose/gold ("Warm Editorial Luxury"). Fonts: **Cormorant Garamond** (serif headings) + **Jost** (sans body), loaded from Google Fonts.

## Images

All images are Unsplash CDN URLs (`https://images.unsplash.com/photo-{id}?w=…&q=80&fit=crop`). To swap an image, replace the URL directly in the `<img src>` or inline `background-image` property.
