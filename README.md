# Princess Immanuel — Website Designer & Developer

A new, interview-led professional portfolio and seven interactive website concept experiences.

## Development
This first implementation is a dependency-light, framework-free application using semantic HTML, CSS and modern JavaScript modules. It uses the browser History API for client-side navigation and Vercel rewrites for direct route access.

Run locally with any static server, for example:
`npx serve .`

## Routes
- `/` — portfolio homepage
- `/work/her-digital-playbook` — real project case study
- `/work/campusify` — real project case study
- `/concept-lab` — concept index
- `/concepts/:slug` — seven interactive concept experiences
- `/about`, `/expertise`, `/approach`, `/interview`, `/evaluation`, `/contact`

## Interaction notes\n- Product search, category filtering, sorting, favourites and demo bag use local browser state only.\n- The Olive Table reservation form validates a sample request but does not transmit or confirm a booking.\n- Estate & Co. filters sample listings and reveals local detail panels; all listings and prices are fictional.\n- Flowspace is a sample dashboard with local tabs and task controls; metrics and team data are illustrative.\n- No real payment, account, booking, property enquiry or email service is connected.\n\n## Status
The first foundation pass is a frontend implementation. Concept commerce, booking, enquiry and SaaS interactions use local demonstration state; no real payments, reservations, customer accounts or production backend are connected.
