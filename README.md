<p><img src="images/banner-en.webp" alt="Juan Pablo Meza, full-stack developer in Guatemala, UTC−6. Five slices of his projects: a delivery map, a workflow, a booking calendar, a 3D cabin at night and a paper kite." width="100%"></p>

I build complete web products: the interface people touch, the server behind it and the database that keeps it honest. The five projects below are online, so you can try each one before reading any code.

[Leer en español](README.es.md)

## Projects

<p><a href="https://despacho-live-operations.vercel.app"><img src="images/despacho.webp" alt="Despacho: map of Guatemala City with couriers, recalculated routes and new arrival times" width="100%"></a></p>

### Despacho, live delivery dispatch

Forty couriers move through the real streets of Guatemala City. Close a street and watch the routes recalculate, orders change hands and arrival times move.

- Route search and order assignment written from scratch, checked in tests against an exhaustive search.
- The customer follows the delivery on a phone, in sync with the panel, and can see only that order.

**[Open the demo](https://despacho-live-operations.vercel.app)** · [Code](https://github.com/jpmevi/despacho-live-operations) · Next.js, TypeScript, PostgreSQL, MapLibre

<br>

<p><a href="https://antesala-desk.vercel.app/en"><img src="images/antesala.webp" alt="Antesala: a customer conversation next to a calendar with the times on offer" width="100%"></a></p>

### Antesala, a receptionist that books appointments

A customer writes or speaks, and gets an answer, a free time and a booking. The owner watches the calendar fill up and can step into the conversation at any moment.

- Double bookings are refused by the database itself. A test sends 20 requests for one slot and only one wins.
- Reminders go out from AWS Lambda, once each, with retries.

**[Open the demo](https://antesala-desk.vercel.app/en)** · [Code](https://github.com/jpmevi/antesala-virtual-receptionist) · Next.js, NestJS, PostgreSQL, AWS Lambda

<br>

<p><a href="https://relevo-workflow-builder.vercel.app"><img src="images/relevo.webp" alt="Relevo: an order travelling through connected blocks while one of them retries" width="100%"></a></p>

### Relevo, a visual workflow builder

Connect blocks on a line and watch real data travel through them: an order arrives, the invoice is created, the row is saved and the team is told.

- Runs survive a server crash. Every step is saved, and another worker picks up where the last one stopped.
- Failed steps retry by themselves, and repeating one never creates the same document twice.

**[Open the demo](https://relevo-workflow-builder.vercel.app)** · [Code](https://github.com/jpmevi/relevo-workflow-builder) · Next.js, TypeScript, PostgreSQL, React Flow

<br>

<p><a href="https://ocote-cabins.vercel.app/en"><img src="images/ocote.webp" alt="Ocote: a dark timber cabin at night in 3D, with size, wood and window options" width="100%"></a></p>

### Ocote, a 3D product configurator with checkout

Design a timber cabin in 3D, by day or by night, and see the price follow every choice. Then share it, download a PDF quote and reserve it with a test deposit.

- 2,592 possible cabins built in code, with no 3D model files.
- Prices are decided on the server. Stripe runs in test mode, with verified webhooks and an order panel.

**[Open the demo](https://ocote-cabins.vercel.app/en)** · [Code](https://github.com/jpmevi/ocote-cabin-configurator) · Next.js, Three.js, PostgreSQL, Stripe

<br>

<p><a href="https://barlovento-landing.vercel.app/en"><img src="images/barlovento.webp" alt="Barlovento: a large paper kite over a yellow page" width="100%"></a></p>

### Barlovento, a landing page with one flying kite

A paper kite flies with real wind physics, comes apart into its pieces, gets built as you scroll and takes the colors you choose.

- Custom WebGL with no 3D library, running off the main thread.
- Lighthouse on the live site: 96 to 99 on mobile, 100 on desktop, and 100 for accessibility, best practices and SEO.

**[Open the demo](https://barlovento-landing.vercel.app/en)** · [Code](https://github.com/jpmevi/barlovento-landing) · Next.js, TypeScript, WebGL

<p><sub>These are demonstration projects. Their brands, people and data are invented.</sub></p>

## What you need, and where to see it

| If you need | Look at |
| --- | --- |
| A panel that updates live, with maps or tracking | [Despacho](https://github.com/jpmevi/despacho-live-operations) |
| Online booking, chat or reminders | [Antesala](https://github.com/jpmevi/antesala-virtual-receptionist) |
| Automation between forms, documents and APIs | [Relevo](https://github.com/jpmevi/relevo-workflow-builder) |
| A product customizer, quotes or payments | [Ocote](https://github.com/jpmevi/ocote-cabin-configurator) |
| A landing page people remember | [Barlovento](https://github.com/jpmevi/barlovento-landing) |

## What comes with every project

- **Tests in a real browser**, on desktop and phone, run on every change.
- **English and Spanish**, with a layout made for phones.
- **Keyboard access** and respect for reduced motion.
- **Security from the start:** validated input, strict content policies and no secrets in the code.

## Tools

**Interface:** TypeScript, React, Next.js, Three.js, WebGL, MapLibre, React Flow<br>
**Server:** Node.js, NestJS, PostgreSQL, Drizzle, Zod, Stripe, AWS Lambda<br>
**Quality and delivery:** Playwright, Vitest, GitHub Actions, Docker, Vercel, Neon
