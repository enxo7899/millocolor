# Millocolor: website for an Albanian paint and refinishing distributor

Bilingual website for Millocolor sh.p.k., a distributor of paints, coatings, abrasives and spray equipment for car refinishing, industrial painting and furniture finishing, with branches in Tirana, Elbasan and Pristina. There is no online shop: the site's job is to show which brands and services the business offers and get a visitor to call, send a WhatsApp message or visit a branch.

**Live site: https://millocolor.vercel.app** (English and Albanian)

## What it does

| Page | Detail |
|---|---|
| Home | A 3D hero where a spray gun paints the Millocolor wordmark, followed by the brand wall, product range, services, branch locations and a contact band |
| Products | The product range by category |
| Brands | The manufacturers Millocolor is a dealer for, with their logos |
| Services | Colour matching, technical training, body-shop consulting, equipment supply, process audits and industrial coatings |
| About | Company history since 1993 and the branches |
| Contact | Phone, WhatsApp and email, opening hours, the branch locations and an FAQ |

## How the hero works

- `HeroScene.tsx` (React Three Fiber) loads a spray-gun model (`public/models/spray_gun.opt.glb`) and the real logo letterforms, traced to `public/models/millocolor-wordmark.svg`. A shader reveals the wordmark along the gun's path with a soft spray-fan footprint, and point particles render the droplets and mist; post-processing adds bloom and grain.
- The scene is loaded client-side only, behind a loader; the model and wordmark start downloading in parallel with the code.
- Phones and touch screens get a lighter version, and `prefers-reduced-motion` is respected. An error boundary keeps the page usable if WebGL fails.

## Content

- Contact details and WhatsApp links are generated from `data/contact.ts`; brands and services are in `data/brands.ts` and `data/services.ts`; all copy is in `messages/en` and `messages/sq` (next-intl).
- Photos of the branches, products and partner logos are the business's own assets in `public/images/`. `PRODUCT.md` is the brief the design follows, including what not to claim (no invented statistics, testimonials or prices).

## Stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 3, next-intl, React Three Fiber, drei and postprocessing, GSAP, Framer Motion. Deployed on Vercel with Vercel Analytics and Speed Insights.

## Run it

```bash
npm install
npm run dev        # http://localhost:3000
npm run build
```

## Licence

MIT (see `LICENSE`). The Millocolor name, logo, photos and partner logos belong to their owners and are not covered by the licence.
