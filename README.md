# Qayam Hotel — Hotel Management System

A working hotel management system for **Qayam Hotel (قیام ہوٹل)** — part of the AFAI Developer portfolio.

## What it does

- Front Desk Dashboard — occupancy, today's revenue, arrivals/departures, 7-day revenue chart
- Room Board — 20 rooms, colour-coded (Available / Occupied / Reserved / Cleaning / Maintenance)
- 5 room types with photos and PKR rates (Standard Rs 6,500 to Qayam Suite Rs 25,000)
- Walk-in Check-In and Advance Reservation forms, bookings search/filter
- Billing — extra charges (breakfast, laundry, room service), GST 5%, Cash / Card / JazzCash / EasyPaisa, printable receipt
- Housekeeping — rooms move to cleaning automatically after check-out; Mark Clean returns them to Available

## Theme

Sophisticated neutral palette: Linen #F5F1EA, Khaki #D7C9B8, Camel #B2967D, Cocoa #7D5A44, Espresso #4A342A (dark mode in darker shades of the same palette).

## Notes

- Single self-contained `index.html` — no build step, deploy as a static site (e.g. Vercel).
- Demo system: data lives only in the browser session and resets when the page closes. No database.
- Portfolio: https://afaideveloper.com
