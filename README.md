# Ana Barra (أنا برا)

> Order from your car, tap "I'm outside", and the café brings it to you. English and Arabic.

**Live:** https://barra.abdulrahmanbh.com

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![D1](https://img.shields.io/badge/D1-555555?style=flat-square&logo=sqlite&logoColor=white) ![Durable Objects](https://img.shields.io/badge/Durable%20Objects-555555?style=flat-square&logo=cloudflare&logoColor=white)

## Overview

A web platform for cafés and restaurants, with no app to install. Customers order ahead, the place sees the car colour and plate on a live screen, and payment is made at the car. One sign-in page takes each person to their own side: customers continue with Google, and places and the admin sign in with a password behind their own link.

## Features

- Places sorted by distance, with directions; search that forgives Arabic spelling differences
- Share a place with one tap, and a clear notice when the internet drops
- Live order screen with a waiting timer for cars outside
- Saved cars, favourites and a loyalty card for each place
- Order the same as last time in one tap, and an optional notification when the order is ready
- The place screen stays awake and rings until answered; an unanswered order is cancelled and the place pauses
- A notification if an order is cancelled, so nobody waits for it
- A whole menu can be pasted at once and checked before saving
- The day's summary goes to WhatsApp in one tap
- "Sold out" for today comes back by itself the next morning
- Site files stay on the phone for faster opening
- Search finds a dish and shows which places have it and the price
- See how many orders are ahead of yours
- Add to an order before the place starts making it
- Most ordered items shown from real orders only
- An About page with the idea and features in Arabic and English
- Sales, hourly and top-item charts with a number on every bar
- A clearly labelled demo café to try without signing in; nothing is sent or saved
- A clear alert and a large button when you are close to the place
- Places and the admin can sign in with a fingerprint or face
- A printable QR poster for each place, WhatsApp sharing, and add to home screen
- A Report a problem button on every page, with an optional note and photo
- Each place manages its menu, photos, offers, points rules and reports
- The admin adds places, sets each subscription price and period, and records payments
- Prices and points are calculated on the server, sign-in attempts are limited and repeated sends do not repeat an order

## How it works

```mermaid
flowchart LR
    A[Customer orders] --> B[Place sees the order]
    B --> C[Customer arrives and taps I'm outside]
    C --> D[Car and plate shown on the place screen]
    D --> E[Order handed over, paid at the car]
    E --> F[Points added to the card]
```

## Screenshots

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="images/barra1.jpg" alt="Nearest places"><br><sub>Nearest places</sub></td>
<td width="50%" align="center" valign="top"><img src="images/barra2.jpg" alt="A place and its loyalty card"><br><sub>A place and its loyalty card</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="images/barra3.jpg" alt="The customer's order"><br><sub>The customer's order</sub></td>
<td width="50%" align="center" valign="top"><img src="images/barra4.jpg" alt="The place order screen"><br><sub>The place order screen</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="images/barra5.jpg" alt="Admin"><br><sub>Admin</sub></td>
<td width="50%" align="center" valign="top"><img src="images/barra6.jpg" alt="Arabic interface"><br><sub>Arabic interface</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="images/barra7.jpg" alt="Sign in"><br><sub>Sign in</sub></td>
<td width="50%" align="center" valign="top"><img src="images/barra8.jpg" alt="About"><br><sub>About</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="images/barra9.jpg" alt="Reports"><br><sub>Reports</sub></td>
<td width="50%" align="center" valign="top"><img src="images/barra10.jpg" alt="Demo café"><br><sub>Demo café, try it without signing in</sub></td>
</tr>
</table>

## Tech stack

- TypeScript on Cloudflare Workers
- D1 database
- Durable Objects with WebSockets for live updates
- Plain HTML, CSS and JavaScript

> [!NOTE]
> All places, people and orders shown are made up. Photo credits are in [images/CREDITS.md](images/CREDITS.md).
