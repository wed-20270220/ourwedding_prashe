# PraShe

Editable static wedding invitation website. The site is served from the repository root through GitHub Pages.

## Source layout

- `index.html` — page structure, invitation wording and media references.
- `assets/css/` — local fonts, base styles, invitation styling and RSVP presentation.
- `assets/js/` — gallery, animation, venue map, event route, scratch-card, fireworks, video, music and RSVP interactions.
- `assets/images/` — couple portraits, gallery, venue photos and decorative artwork.
- `assets/media/` — hero video and background music.
- `assets/fonts/` — local font binaries.
- `assets/maps/` — captured map tiles.
- `EDITING-GUIDE.md` — where to edit the invitation.

## Publish changes

Commit and push changes to `main`. GitHub Pages publishes the repository root automatically. No build step is required.

## Functional note

The RSVP component is currently informational only. A real RSVP submission requires a backend to receive and store guest responses; this static site does not claim to submit or save responses.
