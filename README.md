# LinkVoyage — Instant Travel Booking Link Generator

LinkVoyage is a lightweight landing page that generates Booking.com search URLs from a destination and exact dates. It is designed for affiliate marketers, SEO builders, and travel bloggers who need fast, shareable booking links without building a full booking engine.

## How it works
1. Enter a destination, check-in date, and check-out date.
2. Add traveler counts (adults and rooms).
3. Generate a Booking.com search link with your exact dates and destination.

## Customize Booking.com parameters
The Booking.com URL is assembled in `index.html` inside the form submit handler. Update the parameters in the `bookingUrl` string to add affiliate IDs or adjust defaults:

```html
const bookingUrl = `https://www.booking.com/searchresults.html?ss=${encodedDestination}&checkin=${checkin}&checkout=${checkout}&group_adults=${adults}&no_rooms=${rooms}&group_children=0`;
```

Common adjustments:
- Add your affiliate ID or tracking parameters after the existing query string.
- Change `group_children` or add child ages if needed.

## Live demo
https://etayasher.github.io/my-travel-site/
