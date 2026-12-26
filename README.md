# The Amber Pearl Hotel & Suites — Demo Website

A complete demo hotel website built for Muhammad Ali's website-clients sprint.
Sample hotel in Lahore with sample rooms, PKR prices, reviews and contact details
(sample phone 0300-1234567). Footer credit: "Demo website by Muhammad Ali".

## Colour combination
Wine Red + Cream + Bronze (bold, natural professional grading).
- Wine: #5c1122, deep wine #3f0b18, wine accent #7a1a30
- Cream: #f6ecdc, cream tint #efe0c8, page background #faf5ec
- Bronze: #7c4f16 (text), #b07d3c (decorative accents)

## Files
- `index.html` — single-file website (inline CSS/JS, Google Fonts + Unsplash images only)
- `privacy.html`, `terms.html`, `404.html`
- `sitemap.xml`, `robots.txt`, `favicon.svg`, `og-image.svg` (1200x630)

Planned live URL pattern: https://muhammadaliprofser.github.io/hotel-demo/
(used in canonical, Open Graph, sitemap and robots). Not published yet.

## Features
Rooms with photos and PKR prices per night, filter tabs with pill glide, room
search, favourites (liquid heart), recently viewed rooms, room detail modal,
booking with check-in/check-out date pickers, guests selector, nights and total
calculation with 16% taxes, breakfast add-on, saved bookings in localStorage
with hold-to-confirm cancel, WhatsApp booking with prefilled room/dates,
amenities bento grid, gallery lightbox with swipe/drag/keyboard, testimonials
carousel with autoplay, offers countdown timer and fan-out offer cards, FAQ
search and accordion, marquee strip, animated counters, mega menu, dark/light
theme toggle (saved), skeleton loading, sticky header and booking bar, radial
quick-action menu, cookie consent strip, toast notifications, back-to-top
progress ring, tilt cards, hero parallax, magnetic call-to-action, fully
responsive and reduced-motion aware.

## Important notes
- This is a **static preview/demo**. A client's final website will be built on
  **WordPress with proper hosting, an admin panel and a database**, so the hotel
  can manage rooms, prices and bookings itself.
- **Force HTTPS:** after publishing on GitHub Pages, enable
  Settings → Pages → "Enforce HTTPS" so every visitor uses the secure address.
- **Analytics:** placeholder comment only in `index.html`. No fake measurement
  ID is included; add the client's own Analytics ID after launch.
- **Secrets:** no passwords, API keys or secrets are in the front-end code, and
  none must ever be added there. Real credentials belong in server-side
  configuration (for example a private `.env` file on the hosting), never in a
  public repository or web page.
- Booking form includes validation and a spam honeypot field. Demo bookings are
  stored only in the visitor's browser (localStorage); no payment is taken.
