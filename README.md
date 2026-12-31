<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Mustari Shafiq" width="100%">
</picture>
</p>

**I build business systems, connect them to AI, and run the infrastructure under them.**

Senior IT Executive in Malaysia. I lead and manage more than 20 deployed systems serving about 180 staff.

[mustari.my](https://mustari.my) · [LinkedIn](https://www.linkedin.com/in/mustarishafiq)

<a href="https://ko-fi.com/mustarishafiq"><img src="assets/ko-fi.png" alt="Support on Ko-fi" width="160"></a>

## [MCP Gateway](https://github.com/mustarishafiq/mcp-gateway)

**Turn any HTTP API into tools an AI app can use.** Import an API, choose which endpoints the AI may call, and connect Claude, ChatGPT or Cursor. The original system does not change.

<a href="https://github.com/mustarishafiq/mcp-gateway"><img src="assets/mcp-gateway.gif" alt="MCP Gateway live map: business systems on the left, the gateway in the middle, AI apps on the right" width="100%"></a>

- Client login with OAuth 2.1 and PKCE, and stored credentials encrypted with AES-256-GCM
- A write tool runs only if an admin turns it on and the user allows it when connecting

TypeScript, Node.js, Express, PostgreSQL, Docker

## [DockNet](https://github.com/mustarishafiq/docknet)

**Weigh lorries in and out, and know what the goods weigh.** It reads the weighbridge indicator, waits until the weight is steady, then saves it. In English and Malay.

<a href="https://github.com/mustarishafiq/docknet"><img src="assets/docknet.gif" alt="DockNet: a lorry is weighed in with its load, then out empty, and the ticket shows the net weight" width="100%"></a>

- Works out the weight of the prime mover, each container and the goods from the differences between weighings
- Asks before saving when a lorry's empty weight is far from its usual one
- Weighs a regular lorry once, with the empty weight it already has, and takes off moisture, dirt or packaging
- Calls lorries by number, follows each order, makes invoices from the tickets and records part payments with a receipt
- Shows who owes you and since when, and exports invoices to SQL Account, AutoCount, Xero and QuickBooks
- Lets drivers weigh themselves on a touch screen, and gives each customer a private page
- Sends slips, invoices and statements on WhatsApp by itself
- Reminds you before road tax, PUSPAKOM, driving licences and calibration certificates expire
- Sends e-invoices to MyInvois: sales, self-billed purchases, credit, debit and refund notes, and one combined invoice a month
- Shows several sites on one page at the head office, and each site keeps weighing without internet
- Works with cameras, lights, a barrier and an outdoor screen, on more than one weighbridge
- I have handled more than 50 weighbridges of several brands, for three clients

Node.js, SQLite, JavaScript

## [Asetra](https://github.com/mustarishafiq/asetra)

**Know who has every laptop, licence and box of pens in the office.** Staff ask for what they need, the right people approve it, and every handover is recorded. In English and Malay.

<a href="https://github.com/mustarishafiq/asetra"><img src="assets/asetra.gif" alt="Asetra: a request is approved, a laptop is handed to a colleague, then the report shows what the office spent" width="100%"></a>

- Approval can be on or off for devices, licences, stationery and stock transfers, with up to four steps or only above an amount
- Licence keys are encrypted, and each time someone opens one it is recorded
- Each branch keeps its own stationery stock, with a buying list and transfers between branches
- Reports show spending, what devices are worth now, seats nobody uses and repair costs
- One installation serves many companies, each on its own plan, with five Malaysian payment gateways to choose from

Laravel, SQLite, MySQL

## [PadanBank](https://github.com/mustarishafiq/padanbank)

**Find out who paid which invoice.** It matches bank payments to unpaid invoices, explains every match, and learns from each confirmation.

<a href="https://github.com/mustarishafiq/padanbank"><img src="assets/padanbank.gif" alt="PadanBank: 27 certain matches are confirmed together, then one is checked with the reasons behind it" width="100%"></a>

- All 1,402 payments it marked as certain were correct, in a [benchmark of 3,866 synthetic payments](https://github.com/mustarishafiq/padanbank#accuracy)
- PostgreSQL row-level security keeps each company's data apart

Laravel, React, TypeScript, PostgreSQL, Docker

## [Selaras](https://github.com/mustarishafiq/selaras)

**Project management that every team can use, not only developers.** Start from a template for IT, marketing, finance, HR, support or operations, then change the statuses, fields and approvals without code. In English and Malay.

<a href="https://github.com/mustarishafiq/selaras"><img src="assets/selaras.gif" alt="Selaras: a request is approved, a card is dragged to Testing, and the timeline and the monitor page follow" width="100%"></a>

- Weekends, public holidays and linked tasks are counted when a date moves
- An AI assistant turns a plan or meeting notes into tasks, and adds nothing until you have reviewed the draft

TypeScript, Node.js, React, PostgreSQL

## [Sahut](https://mustari.my/sahut)

**One inbox for every WhatsApp number and mailbox a business has.** The team sees who is waiting, who is answering and what was promised. In English and Malay.

<a href="https://mustari.my/sahut"><img src="assets/sahut.gif" alt="Sahut: a waiting customer gets an answer and writes back, then the live page shows every conversation" width="100%"></a>

- Works with the official WhatsApp API, numbers linked by QR code, Gmail, Microsoft 365 and other mailboxes
- A complaint can become a ticket with an owner and a priority, opened by hand or by a rule
- The code is [on GitHub](https://github.com/mustarishafiq/sahut)

Laravel, React, TypeScript, Tailwind CSS

## [Keepslip](https://github.com/mustarishafiq/keepslip)

**Snap a receipt, find it later, get reminded before the warranty ends.** Send a photo to your own Telegram bot. It reads the receipt and asks you to check before saving.

<a href="https://github.com/mustarishafiq/keepslip"><img src="assets/keepslip.gif" alt="Keepslip: a receipt is read from its photo, gets a two-year warranty, and joins the list of warranties" width="100%"></a>

- Date, currency and total were right or flagged on [all 24 invented test receipts from 21 countries](https://github.com/mustarishafiq/keepslip/blob/main/docs/reading-test.md)
- The demo needs no account or API key, and starts with one Docker command

Laravel, React, Telegram, Docker

## [BahagiBil](https://github.com/mustarishafiq/bahagibil)

**Split a restaurant bill from one photo.** Send one link, and friends tap what they had. Everyone sees their share, with service charge and tax included. No app or account, in English and Malay.

<a href="https://github.com/mustarishafiq/bahagibil"><img src="assets/bahagibil.gif" alt="BahagiBil: a receipt becomes a shared bill, three friends tap what they had, and each share adds up" width="100%"></a>

- Tries a free reading on its own server first, accepts it only if the lines add up to the printed total, and [otherwise asks AI](https://github.com/mustarishafiq/bahagibil#when-ai-is-used)
- Shares are divided in whole sen and always add up to the bill, tested on 3,000 random bills

Laravel, React, Tesseract, SQLite, Docker

## [AlatPinjam](https://github.com/mustarishafiq/alatpinjam)

**Know who has each tool, where it is, and when it is due back.** People scan a tool when they borrow it, hand it over or bring it back. The first page shows what is out and who is late. In English and Malay.

<a href="https://github.com/mustarishafiq/alatpinjam"><img src="assets/alatpinjam.gif" alt="AlatPinjam: a hammer is borrowed for a site, then shows on the map and in the activity feed" width="100%"></a>

- Opens a tool by QR code, NFC, factory barcode or its engraved code, so a lost tag does not lose the record
- Tool kits, bookings, service schedules, stock audits and a store tablet, with reminders by email and WhatsApp

Laravel, SQLite, MariaDB, PostgreSQL, Leaflet

## Also

- [**DevOps final project**](https://github.com/mustarishafiq/devops-bootcamp-project): AWS infrastructure as code, deployed without opening SSH, with monitoring. Terraform, Ansible, GitHub Actions, Prometheus, Grafana.
- [**mustari.my**](https://github.com/mustarishafiq/mustari.my): my website, with a 3D bridge. Next.js, TypeScript, Three.js.

*The names and figures in these recordings are sample data.*
