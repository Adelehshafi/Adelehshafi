# Full-stack web systems for booking, commerce, and operations

I am Mohammad Rahimi, a full-stack developer, website designer, and SEO specialist. I build booking engines, commerce and ERP sync flows, and operations dashboards for founders, agencies, and teams whose software has to stay correct when two people click at once or the connection drops. I work in English and Persian.

**Portfolio:** [adelehshafi.github.io](https://adelehshafi.github.io/) · **Email:** [shafi.rahimi1367@gmail.com](mailto:shafi.rahimi1367@gmail.com)

## Systems you can open now

Each demo runs in your browser on sample data, opens in English, and switches to Persian. No live payments, ERP, or clinic systems are connected.

| System | Business problem | Architecture and safety patterns | Built with | Links |
| --- | --- | --- | --- | --- |
| **CadenceLearn** | Online schools need booking, live classes, and SMS that work together | Row locks, signed BigBlueButton links, append-only wallet, SMS retries, 58 tests on SQLite and MySQL | Laravel 12 | [Demo](https://adelehshafi.github.io/cadencelearn/) · [Source](https://github.com/Adelehshafi/cadencelearn) |
| **Villa Booking** | Two guests must never book the same nights | Row lock and unique rule, idempotency keys, `409` conflict drill, server-confirmed prices | Laravel, Next.js | [Demo](https://adelehshafi.github.io/villa-booking-demo/) · [Source](https://github.com/Adelehshafi/villa-booking-demo) |
| **OmniSync Pro** | A shop, its website, and its accounting software disagree about stock | Repeat-safe signed events, offline queue, price-change approval, integer money | Laravel, React | [Demo](https://adelehshafi.github.io/ecommerce-erp-sync-demo/) · [Source](https://github.com/Adelehshafi/ecommerce-erp-sync-demo) |
| **FleetFlow** | Dispatchers need the right courier, not the closest one | Real street routing, WebSocket tracking, versioned orders with `409` | Node.js, React | [Demo](https://adelehshafi.github.io/fleet-dispatch-demo/) · [Source](https://github.com/Adelehshafi/fleet-dispatch-demo) |
| **Estima** | Collision estimates are slow to write and easy to dispute | 3D vehicle, labor overlap rules, total-loss check, edit conflicts, safe CSV | JavaScript, Three.js | [Demo](https://adelehshafi.github.io/estima-demo/) · [Source](https://github.com/Adelehshafi/estima-demo) |
| **AdMetrics AI Pro** | Ad budgets leak while nobody is watching | Fake-click freeze (`403`), token-bucket rate limits (`429`), seven-day backtest | JavaScript, Python reference | [Demo](https://adelehshafi.github.io/admetrics-ai-pro/) · [Source](https://github.com/Adelehshafi/adelehshafi.github.io/tree/main/admetrics-ai-pro) |
| **Meridian Wholesale** | Trade buyers order by spreadsheet and wait for approval | Bulk paste with checks, volume prices, role-based approvals, freight terms | Browser demo | [Demo](https://adelehshafi.github.io/meridian-wholesale/) · [Source](https://github.com/Adelehshafi/adelehshafi.github.io/tree/main/meridian-wholesale) |
| **RidgeLine Roofing** | Homeowners want a roof price before they give a phone number | Live itemized estimate in whole cents, insurance split, five-step booking | Browser demo | [Demo](https://adelehshafi.github.io/ridgeline-roofing/) · [Source](https://github.com/Adelehshafi/adelehshafi.github.io/tree/main/ridgeline-roofing) |
| **Aurelia Atelier** | Clinics lose visitors between interest and appointment | Three-question matcher, slot conflicts, `.ics` export, LTR and RTL layouts | Browser demo | [Demo](https://adelehshafi.github.io/aurelia-atelier/?lang=en) · [Source](https://github.com/Adelehshafi/adelehshafi.github.io/tree/main/aurelia-atelier) |
| **NexusOps AI** | Teams want answers from documents and data without leaks | Exact citations, refusal below a threshold, parsed read-only SQL, masking. No live model | Browser demo | [Demo](https://adelehshafi.github.io/nexusops-ai-demo/) · [Source](https://github.com/Adelehshafi/nexusops-ai-demo) |
| **Music Platform** | Music should not stop when people browse | Persistent player, shareable filters, Guest, Free, and Pro access | Browser demo | [Demo](https://adelehshafi.github.io/music-platform-demo/) · [Source](https://github.com/Adelehshafi/music-platform-demo) |
| **ScopeLedger** | Freelance quotes miss hidden work | Rule-based brief analysis and pricing in USD and toman. Data stays in your browser | Browser tool | [Demo](https://adelehshafi.github.io/scopeledger/) · [Source](https://github.com/Adelehshafi/scopeledger) |

CadenceLearn, Villa Booking, and OmniSync include a Laravel back end with tests, and FleetFlow includes a tested Node.js server. AdMetrics includes a tested Python reference for its server-side parts. The live pages simulate the server in the browser. Two smaller storefront and directory demos: [Farshid](https://adelehshafi.github.io/farshid/) and [Ninikolah](https://adelehshafi.github.io/ninikolah/).

**Website design proposals:** [Global Vision](https://adelehshafi.github.io/global-vision-preview/), a property agency homepage, and [Chargerchi](https://adelehshafi.github.io/chargerchi-redesign/), an EV charger store redesign. Both are proposals, not official company websites.

## Engineering standards

- **Failure comes first.** Repeated requests, two people wanting the same slot, and lost connections are designed for, with idempotency keys, locks, and clear `409`, `422`, and `429` answers.
- **Money is exact.** Totals use whole minor units or are rounded line by line, so an invoice always adds up.
- **Input is not trusted.** Typed text is escaped before it is shown, and CSV exports cannot run as spreadsheet formulas.
- **Both languages are first-class.** English and Persian each get the right direction, digits, calendar, currency, and typography.
- **Accessible and light.** WCAG 2.2 AA is the target, with keyboard use and contrast checked in the browser. No formal audit has been done.
- **Scope is written down.** Every README says what is real, what is simulated, and what production still needs.

## Core stack

| Area | Used in the repositories above |
| --- | --- |
| Frontend | TypeScript, JavaScript, React, Next.js, Tailwind CSS, Three.js, MapLibre, RTL and LTR design |
| Backend and APIs | Laravel (PHP), Node.js, WebSocket, REST, Python |
| Data | SQLite, Redis (rate limiting), queues, row locks, integer money |
| Testing | PHPUnit, pytest, Playwright, concurrency tests |
| Integration patterns | Signed webhooks, accounting and marketplace connectors (tested with sample responses), CSV, JSON, and calendar export |

## Working together

I am based in Mashhad, Iran, and available for freelance projects.

- **Email:** [shafi.rahimi1367@gmail.com](mailto:shafi.rahimi1367@gmail.com)

For a useful first reply, send me:

1. The goal: who will use it, and what should be easier afterward.
2. Your target timeline, including any fixed date.
3. A link to the existing repository or site, if there is one.

<details>
<summary>خلاصهٔ فارسی (Persian Summary)</summary>

<div dir="rtl">

محمد رحیمی هستم؛ برنامه‌نویس، طراح سایت و متخصص سئو. سامانهٔ رزرو، فروش B2B و هماهنگی با ERP، داشبورد عملیاتی و رابط دوزبانهٔ فارسی و انگلیسی می‌سازم.

دموهای بالا در مرورگر و با دادهٔ نمونه اجرا می‌شوند و به پرداخت، حسابداری یا سامانهٔ درمانی واقعی وصل نیستند. همه نسخهٔ فارسی و راست‌به‌چپ دارند.

مخزن‌های OmniSync، رزرو ویلا و FleetFlow کد سرور و آزمون‌هایش را هم دارند.

برای شروع همکاری، هدف پروژه، زمان مورد نظر و لینک سایت یا کد فعلی را بفرستید.

</div>

</details>
