# Diving Journeys — site export

Nine standalone HTML pages, each self-contained (styles + script inline, no
build step needed). Open `diving-journeys.html` in a browser to start —
all internal links between pages use plain relative filenames, so they work
as-is once the whole folder is opened locally or deployed together.

## Pages
- `diving-journeys.html` — Home
- `about-us.html` — About Us
- `upcoming-trips.html` — Upcoming Trips
- `destinations.html` — Destinations
- `diving-in-greece.html` — Dive in Greece
- `tailor-made-trips.html` — Tailor-Made Trips
- `booking.html` — Book Your Journey
- `tailor-made-offer.html` — Request Your Tailor-Made Offer
- `contact-us.html` — Contact Us

## `combined-preview-only/diving-journeys-site.html`
A single-file version that merges all nine pages with JS-based hash routing
(`#about`, `#destinations`, etc.) instead of real page loads. This was built
specifically to allow full click-through navigation inside Claude's chat
preview, which can't load separate files. **Not meant for production or as
the real site** — safe to ignore or delete once working in Cursor, since the
nine standalone files above are the real, independent pages.

## Known open items (see chat history for full context)
- Contact form and Tailor-Made Offer form have no backend wired up — they
  show a success message on submit but don't send anywhere yet.
- Eleni's photo on About Us is a placeholder (dashed box).
- Mexico trip on Upcoming Trips still links externally rather than being
  rebuilt natively on-site.
- English content only; a Greek toggle exists on the homepage and Dive in
  Greece page (`data-gr` attributes), but About Us, Destinations, Upcoming
  Trips, Tailor-Made Trips, Booking, Tailor-Made Offer, and Contact Us are
  not yet translated.
- Social links, nav "Book Now" target, and other assumptions made along the
  way are noted in the chat history — worth a skim before final launch.
