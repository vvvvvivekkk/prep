# Mugdha Realty — concept website redesign

**Repo:** [vvvvvivekkk/web_mugdha-reality](https://github.com/vvvvvivekkk/web_mugdha-reality) · **Last commit:** Oct 2026 · **Type:** client pitch / web design

## Intro
A cinematic spec redesign of a real-estate developer's website, built as a pitch asset. Clearly labelled "Concept redesign — not affiliated".

## Tech stack
React 19, TypeScript (strict), Vite 6, Tailwind 3, Lenis smooth scroll, vanilla JS animation hooks (no GSAP/Framer). Deploys to Cloudflare Pages.

## Structure
Scroll-scrubbed construction video opener (`ScrollVideo.tsx`), chapter sections (Located, Approved, Amenities, Financed, Owned, Trusted, Contacted), hooks for reveal, scroll progress, smooth scroll and 3D tilt.

## Strengths
Strong front-end craft with a light dependency footprint; typed and builds with `tsc --noEmit`.

## Limitations
The README's structure list still names older `.jsx` components (Hero, EMI, Testimonials) that don't match the current `chapters/` files. Placeholder images.

## Real brief
"Designed and built a scroll-driven React 19 + TypeScript concept site for a real-estate developer as a sales pitch, with a scroll-scrubbed video hero and custom animation hooks instead of animation libraries."
