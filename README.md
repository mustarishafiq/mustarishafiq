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

## [PadanBank](https://github.com/mustarishafiq/padanbank)

**Find out who paid which invoice.** It matches bank payments to unpaid invoices, explains every match, and learns from each confirmation.

<a href="https://github.com/mustarishafiq/padanbank"><img src="assets/padanbank.png" alt="PadanBank dashboard: money received, split into confirmed, certain, in approval, to review and no match" width="100%"></a>

- All 1,402 payments it marked as certain were correct, in a [benchmark of 3,866 synthetic payments](https://github.com/mustarishafiq/padanbank#accuracy)
- PostgreSQL row-level security keeps each company's data apart

Laravel, React, TypeScript, PostgreSQL, Docker

## [Keepslip](https://github.com/mustarishafiq/keepslip)

**Snap a receipt, find it later, get reminded before the warranty ends.** Send a photo to your own Telegram bot. It reads the receipt and asks you to check before saving.

<a href="https://github.com/mustarishafiq/keepslip"><img src="assets/keepslip.jpg" alt="Keepslip on a computer and a phone, showing warranties that end soon" width="100%"></a>

- Date, currency and total were right or flagged on [all 24 invented test receipts from 21 countries](https://github.com/mustarishafiq/keepslip/blob/main/docs/reading-test.md)
- The demo needs no account or API key, and starts with one Docker command

Laravel, React, Telegram, Docker

## [BahagiBil](https://github.com/mustarishafiq/bahagibil)

**Split a restaurant bill from one photo.** Send one link, and friends tap what they had. Everyone sees their share, with service charge and tax included. No app or account, in English and Malay.

<a href="https://github.com/mustarishafiq/bahagibil"><img src="assets/bahagibil.png" alt="BahagiBil on a computer and a phone: each friend's food is marked in their own colour on the receipt, next to what each person owes" width="100%"></a>

- Tries a free reading on its own server first, accepts it only if the lines add up to the printed total, and [otherwise asks AI](https://github.com/mustarishafiq/bahagibil#when-ai-is-used)
- Shares are divided in whole sen and always add up to the bill, tested on 3,000 random bills

Laravel, React, Tesseract, SQLite, Docker

## [AlatPinjam](https://github.com/mustarishafiq/alatpinjam)

**Know who has each tool, where it is, and when it is due back.** People scan a tool when they borrow it, hand it over or bring it back. The first page shows what is out and who is late. In English and Malay.

<a href="https://github.com/mustarishafiq/alatpinjam"><img src="assets/alatpinjam.jpg" alt="AlatPinjam on a computer and a phone: six tools out and one late on a map, and a hammer's page showing who has it" width="100%"></a>

- Opens a tool by QR code, NFC, factory barcode or its engraved code, so a lost tag does not lose the record
- Tool kits, bookings, service schedules, stock audits and a store tablet, with reminders by email and WhatsApp

Laravel, SQLite, MariaDB, PostgreSQL, Leaflet

## Also

- [**DevOps final project**](https://github.com/mustarishafiq/devops-bootcamp-project): AWS infrastructure as code, deployed without opening SSH, with monitoring. Terraform, Ansible, GitHub Actions, Prometheus, Grafana.
- [**mustari.my**](https://github.com/mustarishafiq/mustari.my): my website, with a 3D bridge. Next.js, TypeScript, Three.js.

*The names and figures in these screenshots are sample data.*
