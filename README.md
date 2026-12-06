# CTPS · Till, stock and shifts for PlayStation clubs

**CTPS runs a PlayStation club's front desk: console sessions, payments, snack sales, stock and staff shifts. It runs on the club's own computer and keeps working without internet.**

![CTPS Consoles screen: console tiles with timers and running bills, a booking on PS 2, and the side panel of the session on PS 5](images/01-consoles.jpg)

CTPS is sold to clubs in Uzbekistan as a subscription. It is the third version of the product, rebuilt from scratch after an earlier Next.js app and a Django + Docker app. The goals of the rebuild were fewer taps for the cashier, simpler installation and correct numbers for the owner.

**Who uses it**

| Role | What they do in CTPS |
|---|---|
| Cashier | Starts and ends sessions, sells snacks and drinks, takes payment, opens and closes the shift. |
| Owner or manager | Reads reports, reviews shifts, manages stock, prices, staff and settings. Managers do not see money in the Telegram bot. |
| Superadmin (the vendor) | Connects clubs and manages their subscriptions from a separate cloud panel. Does not see any club's money, sales or stock. |

The interface is available in Russian, Uzbek and English.

## Walkthrough

### 1. The hall at a glance

Every console is a live tile: free, busy, in maintenance or booked. Busy tiles show the timer, the running bill and the products ordered. A session with a time limit counts down and shows a progress bar (PS 3, "15 min left"). Upcoming bookings appear on the tile before they start (PS 2, "Booked 22:00"). Filters at the top show each hall or zone with its number of free consoles.

Starting a session takes about two taps: choose the number of players and, if needed, a time limit. Products can be added in the same step. The side panel of a running session (PS 5 above) handles everything else: add products, including a one-off item at its own price, change the number of players, move the session to another console, pause, extend or set a limit. Cancelling is free only in the first few minutes; after that it needs a PIN.

### 2. Payment and change

![Payment panel for PS 1: bill of 84,500, guest pays 100,000, change 15,500; card and transfer are greyed out](images/02-payment.jpg)

The amount field is filled with the bill. The cashier changes it to what the guest actually hands over, with a quick amount or by typing it in.

- **More than the bill, in cash:** the screen shows the change. Card and transfer are disabled, because change can only come from the till.
- **Less than the bill:** the gap is recorded as "waived at payment". Up to a limit, the cashier needs no PIN, and the owner sees every case in the reports.
- Cash, card, bank transfer or a split between them. Discounts can be a preset or a custom percent or amount; above the cashier's limit (10% by default) a manager or owner PIN is needed.

### 3. Selling without a console

![Sale without console window: category chips, product cards with price and stock, and a cart totalling 43,000](images/03-sale.jpg)

Guests who are not playing pay right away. The window shows large product cards with price and stock; a tap adds an item, and no keyboard is needed. Treats for friends ("For friends") are free items with their own limit per shift, so they stay visible in reports.

A product can be sold per piece, by weight in portions, or as a recipe that uses up its ingredients (for example, a cup of tea uses a tea bag, sugar and a cup).

### 4. The cashier closes the shift

![Close shift, step 1: a keypad to enter the counted cash](images/04-close-shift.jpg)

The cashier closes the shift alone, with no manager present. First they count the cash in the till. Then they count the goods on the shelf without seeing the expected numbers, so the count is honest. Sessions that are still running carry over to the next shift.

Differences do not block closing. The shift is closed and marked for the owner instead.

### 5. The owner reviews the shift

![Shift report: revenue by payment method, expected 329,000 vs counted 327,000 in the till, one Snickers short; marked Discrepancy with a Mark as reviewed button](images/05-shift-review.jpg)

The shift report shows revenue split by time and products and by payment method, the expected and counted cash, and every product whose shelf count did not match, valued at purchase price. The owner looks into it and clicks **Mark as reviewed**. Actions are also recorded in a full action log.

### 6. Reports

![Reports overview for today: revenue, product profit, payment methods, discounts, waived amounts, stock shortage and an hourly revenue chart](images/06-reports.jpg)

Reports cover any period: revenue from console time and from products, product profit, payment methods, discounts, waived amounts, treats, write-offs and stock shortages. Below the chart of revenue by hour there are console usage, top products and totals per cashier.

### 7. Stock

![Stock screen filtered to Snacks: summary tiles, product table with sale and purchase prices, low-stock rows and Restock buttons](images/07-stock.jpg)

Products are grouped by category, with sale and purchase prices, low-stock alerts, and the stock value and potential profit at the top. Restocking accepts either the price per piece or the total paid (useful for goods bought by weight and sold per piece), and the purchase can be paid from the till. Write-offs, stock corrections, the movement history and the price history are on the same screen.

### 8. On a phone

<img src="images/08-phone.jpg" alt="The Consoles screen on a phone, with a bottom tab bar" width="300">

The same screens work on a phone with a bottom tab bar. With LAN mode switched on, the owner can open CTPS from a phone on the club's Wi-Fi.

## Under the hood

```mermaid
flowchart LR
  subgraph club["Club computer (Mac or Windows)"]
    screen["Cashier screen<br/>React + Vite"] <--> app["Club app<br/>Fastify + node:sqlite"]
    app --- db[("ctps.db")]
    app --- bots["Owner and guest<br/>Telegram bots"]
  end
  bots <--> tg["Telegram"]
  app -- "licence check and<br/>technical status only" --> cloud["Vendor cloud<br/>(clubs and subscriptions)"]
```

- **The club app runs on the club's computer.** It is a Fastify 5 server on Node.js 22 with Node's built-in `node:sqlite`, so there is no database server and no Docker. By default it listens only on that computer; LAN mode is optional.
- **One file per club.** All of a club's data is one SQLite file plus a folder of product images. A backup copy of the database is made automatically after every shift closes. Every write is a single database transaction, and the server checks the user's role on every route.
- **Shared billing module.** Time and money are calculated by the same TypeScript code on the server and in the browser. Money is kept as whole sums and time as milliseconds, with one rounding step at the very end. Night and weekend prices follow the club's own time zone, not UTC.
- **Cashier screen.** React 19, Vite, TanStack Query and lucide icons, a dark theme and three languages.
- **Licensing that never sees money.** A separate cloud program lets the vendor connect clubs and warn, suspend or re-enable a subscription; a suspended club keeps its history. Licences are signed with Ed25519. A new install announces itself to the cloud and shows up in the panel as not connected; the vendor checks its 12-character install number and connects it. Licence checks carry only technical status, and an automated test checks that nothing about money, sales or stock is sent. Without contact with the cloud, the till keeps working for 14 days.
- **Fully offline clubs.** An installer can carry a signed "offline until" date. That club needs no cloud contact at all until then, and the permission is checked against the public key shipped with the program.
- **Telegram bots.** Two bots run on the club computer and talk to Telegram directly; their tokens never leave the club. The owner bot sends alerts (shift closed, discounts, treats, cancellations, low stock, outages, bookings) and has menus for consoles, reports, stock and bookings. The guest bot handles sign-up, bookings with buttons (at most two future bookings per guest), cancel and move requests that staff approve, and a reminder 30 minutes before.
- **Installers.** `npm run package` builds a macOS `.dmg` (the program runs as a background service that starts at login and restarts itself) and a Windows `.zip`. Data lives apart from the program, so an update installs over the top and keeps the data. Node.js is installed separately.
- **Tests.** 395 automated tests with `node:test`, one or more for each business rule: billing, payments, shifts, stock, permissions, licensing, bookings and both bots against a fake Telegram server.

## Design decisions

1. **The till lives in the club, not in the cloud.** A club cannot stop taking money because the internet is down. Running locally also keeps each club's numbers on its own computer and makes the whole history easy to back up or move.
2. **Fewer taps than the previous version.** Starting a session takes 2 taps and ending it with payment takes 3. Snack sales use big cards instead of a search box, and products can be added while starting a session.
3. **The cashier closes the shift alone.** Closing does not need a manager. The cashier counts the cash and the goods, the goods count is blind, and a difference never blocks the close. The owner sees a "needs review" mark and decides later.
4. **Power cuts must not break the reports.** When the program starts after an outage, it detects the downtime and asks what to do with the sessions that were running, so the hours without power are not billed or lost by accident.
5. **Money is exact.** Whole sums, time in milliseconds, one rounding step at the end, and one billing module shared by the server and the screen, so the screen and the reports always work out the same bill.

## Status

- Version 0.1.0. The till, sessions, payments, sales, stock, shifts, reports, bookings, opening hours, licensing, the superadmin panel, three languages and the installers are built. All 395 tests passed on 6 December 2026.
- It is being prepared with test clubs before a wider rollout.
- Not verified yet: both Telegram bots with real Telegram, the cloud on a permanent server (today it runs only as a demo), the installers on an Intel Mac and on Windows, and a review of the Uzbek translation by a native speaker.

## About this repository

- The source code of CTPS is private. This repository only shows the product.
- The screenshots come from a local install of CTPS 0.1.0 with a fictional "Demo Club". All names, products, prices and transactions are sample data entered through the program itself. No real club, guest or payment appears.
- The "Trial days left: 14" banner is shown because a fresh install without a cloud connection starts a 14-day trial.
- Product cards show coloured initials because no product photos were uploaded; the program supports photos.

Made by [khurik662](https://github.com/khurik662) · [Portfolio](https://khurik662.github.io)
