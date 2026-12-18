# PraShe editing guide

The invitation is a static HTML, CSS and JavaScript site. Edit the files directly and push the changes to `main` to publish them.

## Invitation wording and event information

Edit `index.html`. Search for and update all occurrences of the couple's names, family names, dates, function names, times, venue addresses, map markers, calendar links and hashtag. Repeated details may appear in several sections and should be updated consistently.

## Photos and video

Replace the relevant files under `assets/images/` and `assets/media/` while keeping their filenames, or update the matching references in `index.html` and the CSS. The couple portraits are `groom.webp` and `bride.webp`; the gallery images are `gallery-1.webp` through `gallery-6.png`; the hero media are `hero-poster.webp` and `hero-video.mp4`.

## Styles

- `assets/css/invitation.css` — invitation-specific layout, colours, ornamentation and responsive styles.
- `assets/css/base.css` — shared base styles.
- `assets/css/rsvp.css` — RSVP presentation.
- `assets/css/fonts.css` and `assets/css/poppins.css` — local font declarations.

## Interactions

Scripts under `assets/js/` control the animation, venue map, gallery, event route, scratch-card, fireworks, hero video, music and RSVP presentation. Keep their filenames aligned with the script references in `index.html`.

## RSVP limitation

The RSVP display is retained, but submissions are not stored. A backend service must be connected before guest responses can be collected.

## Deployment

Push commits to `main`. GitHub Pages publishes the repository root automatically.
