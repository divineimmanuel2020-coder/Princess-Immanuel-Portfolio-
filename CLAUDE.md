# Project Instructions — Interview Portfolio

## Vision
Build a premium, editorial, interactive interview-style portfolio for a Website Designer & Developer. The portfolio should let prospective clients understand the professional, inspect two genuine live projects, explore seven self-initiated concept websites, review working methods and independently decide whether to make contact.

## Truth and content rules
- Never invent biography, qualifications, client work, testimonials, performance metrics or project outcomes.
- Her Digital Playbook and Campusify are the only real portfolio projects currently supplied.
- Campusify is live; planned upgrades must remain clearly labelled as future work.
- The seven concept brands are self-initiated demonstrations, never commissioned client work.
- Clearly distinguish frontend demonstrations from production services. No fake payment, booking, authentication or transactional claims.
- Use editable placeholders for personal details, videos, portrait, email, WhatsApp and social accounts.

## Architecture
- Current implementation is a dependency-light static application with semantic HTML, CSS and ES modules.
- `index.html` is the application shell.
- `app.js` owns route resolution, page rendering and interactions.
- `styles.css` owns shared portfolio styles and scoped concept design systems.
- `content/` is reserved for future structured content and assets.
- Vercel rewrite configuration supports direct navigation to application routes.
- Prefer native browser APIs and avoid adding dependencies without a clear benefit.

## Design direction
- Replace the previous black-and-gold product designer identity entirely.
- New foundation: warm paper, ink, muted olive, clay and restrained cobalt accents.
- Editorial serif display typography paired with a highly readable sans-serif.
- Strong whitespace, confident typography, real photography, refined borders and purposeful motion.
- No generic freelancer template, excessive gradients, unnecessary glass effects or decorative animation.
- Mobile-first, keyboard accessible, high contrast and reduced-motion aware.

## Main portfolio routes
/, /about, /work, /work/her-digital-playbook, /work/campusify, /concept-lab, /concepts/aura-skin, /concepts/olive-table, /concepts/maison-elara, /concepts/atelier-noir, /concepts/velvet-beauty, /concepts/estate-and-co, /concepts/flowspace, /expertise, /approach, /interview, /evaluation, /contact.

## Concept identities
- AURA SKIN: modern clinical skincare, soft chalk / moss / citrus.
- THE OLIVE TABLE: warm restaurant hospitality, olive / cream / tomato.
- MAISON ÉLARA: luxury fragrance, ink / parchment / muted brass.
- ATELIER NOIR: contemporary fashion editorial, bone / black / electric red.
- VELVET BEAUTY: expressive cosmetics, blush / plum / soft pink.
- ESTATE & CO.: considered real estate, stone / forest / warm white.
- FLOWSPACE: modern SaaS product, cool mist / navy / vivid blue.

Each concept must feel like its own business with distinct navigation, composition, typography and interactions. Shared utilities are fine; avoid a single recoloured template.

## Functional requirements
- All links and routes must work directly and via client navigation.
- Search/filter controls must operate on local demo data.
- Cart and quantity controls must update local state.
- Forms must validate and clearly identify demo-only submission.
- Candidate scorecard must calculate user-entered ratings.
- Reservation, checkout, login and admin interfaces must clearly disclose demo status.
- Respect reduced motion and keyboard navigation.
- No secrets or production credentials in source.

## Asset guidance
Keep future assets in descriptive folders: assets/profile, assets/videos, assets/projects, assets/concepts, assets/branding. Use centralised references in the application. Avoid broken external image URLs. Replace placeholder image blocks with licensed or generated assets once approved.

## Deployment
Prepare for Vercel. Do not configure DNS, production integrations, or deploy without explicit approval. Proposed portfolio domain is portfolio.herdigitalplaybook.com and is not yet confirmed/configured.

## Current status
- Stage 1 foundation: initial pass committed on `portfolio-redesign`; `main` remains unchanged.
- Static application shell, responsive styling, route resolver and Vercel rewrite added.
- Main portfolio pages and seven concept routes have initial frontend implementations.
- Seven concept routes have now been differentiated with distinct art direction and industry-specific experiences: restaurant menu/request form, property search and listing details, SaaS dashboard, and retail bag/search/filter/favourites with fashion sizing and cosmetics shade controls.\n- These remain frontend demonstrations with illustrative data, not production commerce, booking, real estate inventory or SaaS services.
- Search, sorting, local demo cart, candidate scorecard and enquiry validation are initial frontend interactions; verify edge cases and accessibility in QA.
- Real project details: supplied descriptions only; technical stacks and exact implemented features require verification.
- Backend, Resend, Supabase, Cloudinary and production authentication/payments: not connected.
- QA and deployment: pending.
