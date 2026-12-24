# Full-stack web systems for booking, commerce, and operations

I build booking engines, B2B commerce and ERP sync flows, operational dashboards, and bilingual English and Persian interfaces that work in both reading directions.

**Portfolio:** [adelehshafi.github.io](https://adelehshafi.github.io/)

## Demos you can open now

These are interactive architecture demos that run in your browser on sample data. No live payments, ERP, or clinic systems are connected. Each one shows how the product behaves when something goes wrong, as well as when it goes right.

| Demo | Domain | Live preview | Engineering problem | Languages |
| --- | --- | --- | --- | --- |
| **Aurelia Atelier** | Healthcare and luxury booking | [Live demo](https://adelehshafi.github.io/aurelia-atelier/?lang=en) | Three-question treatment matcher, before and after comparison, five-step booking with `.ics` export, and matching LTR and RTL layouts | EN / FA |
| **AdMetrics AI Pro** | AdTech and automation | [Live demo](https://adelehshafi.github.io/admetrics-ai-pro/) | Fake-click freeze (`403`), token-bucket rate limiting (`429`), seven-day backtesting, and CSV reports | EN / FA |
| **OmniSync Pro** | E-commerce and ERP sync | [Live demo](https://adelehshafi.github.io/ecommerce-erp-sync-demo/) | Stock sync across channels, offline retry queue, repeat-safe events, price checks, and printable invoices with a QR code | EN / FA |
| **Estima** | InsurTech and automotive B2B | [Live demo](https://adelehshafi.github.io/estima-demo/) | Damage estimating on a vehicle model, labor overlap deductions, total-loss threshold, and printable claim documents | EN / FA |
| **Villa Booking Demo** | Travel and reservations | [Live demo](https://adelehshafi.github.io/villa-booking-demo/) | Gregorian and Jalali reservations, server-confirmed pricing, and a live `409 Conflict` drill backed by a concurrency test | EN / FA |
| **Music Platform Demo** | Media and streaming | [Live demo](https://adelehshafi.github.io/music-platform-demo/) | Player that keeps running between pages, Guest, Free, and Pro access, and filters with shareable addresses | EN / FA |
| **Meridian Wholesale** | B2B partner portal | [Live demo](https://adelehshafi.github.io/meridian-wholesale/) | Spreadsheet-style ordering, volume prices, buyer approvals, and freight terms | EN / FA |
| **FleetFlow** | Logistics and dispatch | [Live demo](https://adelehshafi.github.io/fleet-dispatch-demo/) | Courier assignment on real street routes, live tracking, and `409` when two managers assign one order | EN / FA |
| **Farshid** | Local business guide | [Live demo](https://adelehshafi.github.io/farshid/) | Map search, reviews, bookings, and separate owner and admin areas | EN / FA |
| **Ninikolah** | Online store | [Live demo](https://adelehshafi.github.io/ninikolah/) | 3D product you can recolor, with sizing by age or head measurement | EN / FA |

The OmniSync and Villa Booking repositories also include a Laravel back end with tests, and FleetFlow includes a tested Node.js server. AdMetrics includes a tested Python reference for its server-side parts.

## How I approach engineering

- **Failure comes first.** I plan for repeated requests, two people wanting the same slot, and lost connections, using idempotency keys, locks, and clear `409` responses.
- **Both languages are first-class.** English and Persian each get the right layout direction, digits, dates, currency, and typography.
- **Pages stay light and usable.** Keyboard workflows and accessible markup are part of the build, with WCAG 2.2 AA as the target.
- **Scope is written down.** You know what is included, what is a demo, what production still needs, and how to maintain the result.

## Focus areas and stack

| Area | What I work with |
| --- | --- |
| Frontend and UX | React, Next.js, TypeScript, JavaScript, Tailwind CSS, MapLibre, interactive SVG, RTL and LTR design |
| Backend and data patterns | Laravel, Node.js, WebSocket, REST APIs, Python, Redis, queues, idempotency, row locks, integer money |
| Reliability and testing | PHPUnit, pytest, Playwright, concurrency tests, retry and rate-limit handling |
| Integrations | Signed webhooks, accounting and marketplace connectors, CSV and JSON export, calendar files, print and PDF |

## Working together

- **Email:** [shafi.rahimi1367@gmail.com](mailto:shafi.rahimi1367@gmail.com)

For a useful first reply, send me:

1. The goal: who will use it, and what should be easier afterward.
2. Your target timeline, including any fixed date.
3. A link to the existing repository or site, if there is one.

<details>
<summary>خلاصهٔ فارسی (Persian Summary)</summary>

<div dir="rtl">

سامانهٔ رزرو، فروش B2B و هماهنگی با ERP، داشبورد عملیاتی و رابط دوزبانهٔ فارسی و انگلیسی می‌سازم.

دموهای بالا در مرورگر و با دادهٔ نمونه اجرا می‌شوند و به پرداخت، حسابداری یا سامانهٔ درمانی واقعی وصل نیستند. همه نسخهٔ فارسی و راست‌به‌چپ دارند.

مخزن‌های OmniSync، رزرو ویلا و FleetFlow کد سرور و آزمون‌هایش را هم دارند.

برای شروع همکاری، هدف پروژه، زمان مورد نظر و لینک سایت یا کد فعلی را بفرستید.

</div>

</details>
