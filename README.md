# LinkVoyage — Instant Travel Booking Link Generator

LinkVoyage is a lightweight, premium landing page that generates Booking.com search URLs from a destination and exact dates. It is built for affiliate marketers, SEO builders, and travel bloggers who want a clean, fast generator without building a full booking engine.

## Live demo
https://etayasher.github.io/my-travel-site/

## Features
- Instant Booking.com link generator with exact check-in/check-out dates.
- Adults and rooms inputs for accurate searches.
- Premium results cards with open + copy actions.
- Mobile-first layout with accessible form labels and focus states.
- Built-in Privacy Policy and Affiliate Disclosure pages.

## How it works
1. Enter a destination, check-in date, and check-out date.
2. Add traveler counts (adults and rooms).
3. Generate and share a Booking.com search link.

## Customize Booking.com parameters
The Booking.com URL is assembled in `index.html` inside the form submit handler. Update the parameters in the `bookingUrl` string to add affiliate IDs or adjust defaults:

```html
const bookingUrl = `https://www.booking.com/searchresults.html?ss=${encodedDestination}&checkin=${checkin}&checkout=${checkout}&group_adults=${adults}&no_rooms=${rooms}&group_children=0`;
```

Common adjustments:
- Add your affiliate ID or tracking parameters after the existing query string.
- Change `group_children` or add child ages if needed.

## Legal pages
- `privacy.html`
- `affiliate-disclosure.html`

## Changelog
- Refreshed the UI with a consistent brand system, premium cards, and mobile-first layout.
- Added inline validation, copy-to-clipboard toast, and loading micro-state.
- Expanded FAQ and legal sections for transparency.
- Added `robots.txt` and enhanced SEO/meta tags.
