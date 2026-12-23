<p><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/banner-en-still.webp"><img src="images/banner-en-motion.webp" alt="Juan Pablo Meza, full-stack developer in Guatemala, UTC−6. Five slices of his projects: a delivery map, a workflow, a booking calendar, a 3D cabin at night and a paper kite." width="100%"></picture></p>

I build complete web products: the interface people touch, the server behind it and the database that keeps it honest. The five projects below are online, so you can try each one before reading any code.

<p><a href="https://www.upwork.com/freelancers/~01f597e0b783ebc0e2"><img src="images/upwork-en.png" alt="Hire me on Upwork" height="44"></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/juanmezavi/"><img src="images/linkedin-en.png" alt="Message me on LinkedIn" height="44"></a></p>

[Leer en español](README.es.md)

## Projects

<p><a href="https://despacho-live-operations.vercel.app"><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/despacho-still.webp"><img src="images/despacho-motion.webp" alt="Despacho: a street is closed on the map of Guatemala City, routes are recalculated and arrival times change" width="100%"></picture></a></p>

### Despacho, live delivery dispatch

Forty couriers move through the real streets of Guatemala City. Close a street and watch the routes recalculate, orders change hands and arrival times move.

- Route search and order assignment written from scratch, checked in tests against an exhaustive search.
- The customer follows the delivery on a phone, in sync with the panel, and can see only that order.

**[Open the demo](https://despacho-live-operations.vercel.app)** · [Code](https://github.com/jpmevi/despacho-live-operations) · Next.js, TypeScript, PostgreSQL, MapLibre

<br>

<p><a href="https://antesala-desk.vercel.app/en"><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/antesala-still.webp"><img src="images/antesala-motion.webp" alt="Antesala: a customer books a dental cleaning by chat and the appointment appears on the calendar" width="100%"></picture></a></p>

### Antesala, a receptionist that books appointments

A customer writes or speaks, and gets an answer, a free time and a booking. The owner watches the calendar fill up and can step into the conversation at any moment.

- Double bookings are refused by the database itself. A test sends 20 requests for one slot and only one wins.
- Reminders go out from AWS Lambda, once each, with retries.

**[Open the demo](https://antesala-desk.vercel.app/en)** · [Code](https://github.com/jpmevi/antesala-virtual-receptionist) · Next.js, NestJS, PostgreSQL, AWS Lambda

<br>

<p><a href="https://relevo-workflow-builder.vercel.app"><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/relevo-still.webp"><img src="images/relevo-motion.webp" alt="Relevo: an order travels through connected blocks, the invoice fails twice, retries and finishes" width="100%"></picture></a></p>

### Relevo, a visual workflow builder

Connect blocks on a line and watch real data travel through them: an order arrives, the invoice is created, the row is saved and the team is told.

- Runs survive a server crash. Every step is saved, and another worker picks up where the last one stopped.
- Failed steps retry by themselves, and repeating one never creates the same document twice.

**[Open the demo](https://relevo-workflow-builder.vercel.app)** · [Code](https://github.com/jpmevi/relevo-workflow-builder) · Next.js, TypeScript, PostgreSQL, React Flow

<br>

<p><a href="https://ocote-cabins.vercel.app/en"><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/ocote-still.webp"><img src="images/ocote-motion.webp" alt="Ocote: a 3D cabin grows, changes wood and goes from day to night while the price updates" width="100%"></picture></a></p>

### Ocote, a 3D product configurator with checkout

Design a timber cabin in 3D, by day or by night, and see the price follow every choice. Then share it, download a PDF quote and reserve it with a test deposit.

- 2,592 possible cabins built in code, with no 3D model files.
- Prices are decided on the server. Stripe runs in test mode, with verified webhooks and an order panel.

**[Open the demo](https://ocote-cabins.vercel.app/en)** · [Code](https://github.com/jpmevi/ocote-cabin-configurator) · Next.js, Three.js, PostgreSQL, Stripe

<br>

<p><a href="https://barlovento-landing.vercel.app/en"><picture><source media="(prefers-reduced-motion: reduce)" srcset="images/barlovento-still.webp"><img src="images/barlovento-motion.webp" alt="Barlovento: a paper kite is pulled by the cursor, comes apart and is built again step by step" width="100%"></picture></a></p>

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

## Skills

**Frontend and mobile**

<p><img src="images/skills/react.svg" alt="React" height="38">
<img src="images/skills/nextjs.svg" alt="Next.js" height="38">
<img src="images/skills/typescript.svg" alt="TypeScript" height="38">
<img src="images/skills/react-native.svg" alt="React Native" height="38">
<img src="images/skills/vue.svg" alt="Vue" height="38">
<img src="images/skills/tailwind-css.svg" alt="Tailwind CSS" height="38">
<img src="images/skills/threejs.svg" alt="Three.js" height="38"></p>

**Backend**

<p><img src="images/skills/nodejs.svg" alt="Node.js" height="38">
<img src="images/skills/nestjs.svg" alt="NestJS" height="38">
<img src="images/skills/laravel.svg" alt="Laravel" height="38">
<img src="images/skills/python.svg" alt="Python" height="38">
<img src="images/skills/graphql.svg" alt="GraphQL" height="38"></p>

**Data**

<p><img src="images/skills/postgresql.svg" alt="PostgreSQL" height="38">
<img src="images/skills/mysql.svg" alt="MySQL" height="38">
<img src="images/skills/mongodb.svg" alt="MongoDB" height="38"></p>

**Cloud and delivery**

<p><img src="images/skills/aws.svg" alt="AWS" height="38">
<img src="images/skills/docker.svg" alt="Docker" height="38">
<img src="images/skills/github-actions.svg" alt="GitHub Actions" height="38"></p>

## Have something to build?

Tell me what you need and which of these projects comes closest. That is enough to start.

<p><a href="https://www.upwork.com/freelancers/~01f597e0b783ebc0e2"><img src="images/upwork-en.png" alt="Hire me on Upwork" height="44"></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/juanmezavi/"><img src="images/linkedin-en.png" alt="Message me on LinkedIn" height="44"></a></p>
