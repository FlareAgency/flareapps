# Changelog

All notable changes to FlareApps are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Beta] — 2026-09-08

**Every line below is something the product enforces today.** Where something is not built, it is
in the *Not yet* section at the bottom rather than absent.

### Running a restaurant

- **A price per head, unlimited** — a sitting priced by the head, with the per-head price and the
  total for the headcount shown before a guest books. The bill in the shop is not totalled from the
  headcount, one booking is priced at one rate, and the price reaches a guest only on a booking
  page — a QR menu site does not carry one.

---

## [Beta] — 2026-08-21

FlareApps now has a front door. This entry is about the public pages and the free tools — the
product underneath is unchanged since 19 August except where a line below says otherwise.

**Every line below is something the product enforces today.** Where something is not built, it is
in the *Not yet* section at the bottom rather than absent.

### Pages you can read before signing up

- **A homepage that says what FlareApps is** — one platform for your business and for your own
  life, in Thai, with pictures taken from the running product rather than illustrations.
- **A page for restaurants** that walks one day, from the morning delivery to closing the books —
  and a section that lists what the restaurant tools do **not** do yet, in the words you would
  search for.
- **A page for each product we consider ready.** The first is **Website Studio**, our page builder,
  with its own gallery.
- **A public changelog** — this file, on the site, in Thai and in English.
- **Free tools** at [flareapps.io/tools](https://flareapps.io/tools): a shopping note with a running
  total, a food-cost calculator, a VAT calculator and a withholding-tax calculator. No account
  needed. Everything is worked out in your browser — the numbers you type are not sent to us.
- The VAT and withholding-tax pages show the **rate that is in force, the date it took effect, and
  where it was published** — and say so plainly when a rate has expired or when we have no published
  reference for it yet.
- Every page above exists in **Thai and English**, and the sign-up form now follows the language of
  the page you arrived from.

### What we tell you about ourselves, and where it comes from

- **Who we are**: the registered company behind FlareApps and the year it was registered.
- **Support hours**: Monday–Saturday, 9:00–17:00 Thailand time — and a sentence saying what happens
  when you write outside them, rather than silence.
- **Where your data is processed**: the platform runs in the Thailand region; your Aria
  conversations are stored in Singapore; video transcoding runs in Singapore; and the AI models that
  answer you run in Singapore, in the United States, and on Google's global infrastructure. That
  paragraph is generated from the routing tables the platform actually uses, so it changes when the
  routing changes.
- **Who else sees your data**: the privacy annex now names **every** AI provider the platform can
  send a request to, what each one receives — the content of your request, and the rows Aria fetched
  to answer it — and what none of them receives: a connection to your database.
- **The privacy policy and its annex are published in this repository**, in
  [`legal/`](https://github.com/FlareAgency/flareapps/tree/main/legal), as the same document the
  site serves.
- **How many designs you can start from** on Website Studio — counted from the live template list,
  not typed into the page.
- A **status page** and this changelog are linked from every public page.

### Cookies and consent

- The cookie bar asks before anything non-essential loads, offers accept / reject / choose at equal
  weight, and covers none of the page's buttons.

### Websites

- During the beta an account can create up to **5 websites**; paid packages carry higher ceilings.

### Fixed

- Restaurant tools: the sales-tax note on the restaurant page was wrong about what the product does
  at the counter, and has been rewritten in all ten languages.

---

## [Beta] — 2026-08-19

FlareApps is open, in beta, at [flareapps.io](https://flareapps.io).

**Every line below is something the product enforces today.** Where something is not built, it
is in the *Not yet* section at the bottom rather than absent. Prices live on
[flareapps.io/pricing](https://flareapps.io/pricing) and are the prices we charge — this file
lists capabilities and never prices, so the two cannot drift apart.

### Running a restaurant

- **Your menu, and a QR code on every table.** Photos, prices and options you edit yourself;
  the customer scans and orders from her own phone, with nothing to install.
- **Orders in one screen** — from the table QR and from the counter, on the shop's own tablet.
  Staff sign in to the station, not with a personal account.
- **A kitchen display** that shows what to cook and what is waiting.
- **Taking payment at the counter**, and closing the day.

### Selling, and the books behind it

- Every counter sale becomes a **sale** and a **line in the books**, automatically — with Thai
  VAT applied, and withholding-tax rates read from a rates table.
- Dishes that carry a **recipe** deplete **stock** as they are fulfilled, and you choose at which
  point in the kitchen's flow that happens. Until a dish has a recipe, nothing moves.
- **Customers** — a customer record, segments, a pipeline, activities and tasks.
- **Money in and money out** — chart of accounts, AR invoices, AP bills, journal entries,
  ageing, and suppliers with purchase orders and goods-received notes.
- **Stock** across locations.
- **Staff** — people, roles, availability and shifts, including staff who have no login at all.
- **Belongings** — a register of the physical things the business owns.

### Your own website

- A **page builder** with real blocks, revisions and undo.
- **Publish** to `your-name.flareapps.site` — a real address, live, on your own content.
- **Add a language** to a published site.
- **Collections** — your own data tables, bound into pages.

### Reaching people

- **Consent-gated messaging**: nothing is sent to an address that has no recorded consent, and
  the check is re-run at the moment of sending, not only when the message was written.
- LINE, email and our own in-product channel, each behind the same rule.
- Currently **white-glove only** — we turn it on per organisation, by hand, after a
  conversation. It is not self-serve, and that is deliberate.

### Aria

- An assistant inside each workspace that can read what you are looking at and act on it, with
  the same permissions you have. It proposes; you confirm.

### Your account

- Two-factor authentication (TOTP) with backup codes, session and trusted-device management,
  and a security event timeline.
- Export your account data as a JSON file that declares its own scope; request deletion with a
  30-day grace period.

---

### Not yet

- **Taking payment from *your* customers through the platform.** You can be charged by us; your
  own shop cannot yet be paid through us. When it works, it will appear on the pricing page with
  its price, and here.
- **Orders that do not happen at the table or the counter.** Orders can be recorded from the
  table QR and from the counter — there is **no delivery channel yet, and no Grab or LINE MAN
  connection**.
- **Multiple branches and franchises.** One business account is one shop.
- **A whole-business export, and a one-click organisation-wide delete.** Exports are subject by
  subject today — sales orders, and staff hours. There is no whole-business export and no
  organisation-wide delete. If you need a particular set, write to
  [support@flareapps.io](mailto:support@flareapps.io).
- **A full Thai tax invoice for our own fees.** The receipt you get today comes from the payment
  provider. We do not yet issue a full tax invoice carrying your company name and tax ID, and we
  do not yet handle withholding-tax certificates. If you need one, write to
  [support@flareapps.io](mailto:support@flareapps.io).
- **A public API, webhooks and an SDK.** Nothing is shipped and nothing is dated.
- **Languages beyond Thai and English.** The interface is seeded in ten locales, but only Thai
  and English are complete — the other eight are about a third short, and the personal-side
  panels are English today.
- **Anything not on this page.** If you cannot find it here or on
  [flareapps.io/pricing](https://flareapps.io/pricing), assume it does not exist yet — and
  [tell us you wanted it](https://github.com/FlareAgency/flareapps/discussions/new?category=ideas).

---

<sub>Found something broken? [Open an issue](https://github.com/FlareAgency/flareapps/issues/new/choose). Platform status: [flareapps.io/status](https://flareapps.io/status).</sub>
