# PraShe editing guide

This is a static HTML, CSS and JavaScript invitation. No WordPress runtime or build step is required.

## Change invitation details

Edit `index.html`. Search for all occurrences of the groom and bride names, parents' names, event dates, event times, venue names and addresses, calendar links and closing message. Update repeated occurrences consistently.

## Replace photos and video

Replace files under `assets/images/` and `assets/media/` while retaining their filenames, or update the matching references in `index.html`.

## Change the design

- `assets/css/invitation.css` — core invitation design and section styling.
- `assets/css/laptop.css` — laptop and desktop widths, spacing, typography and layout breakpoints.
- `assets/css/fonts.css` and `assets/css/poppins.css` — local font declarations.
- `assets/css/base.css` — small global reset.

The RSVP section, RSVP JavaScript, RSVP stylesheet and venue map used only by that section have been removed.

## Publish changes

Commit and push changes to the `main` branch. GitHub Pages publishes the root directory automatically.
