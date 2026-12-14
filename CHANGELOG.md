# Changelog

Every change to the Pixel Peak Tools home page is listed here, newest first.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
version numbers follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.7.1] - 2026-12-14

### Added
- MIT License ([LICENSE](LICENSE)), the same license Fore Less uses. Anyone may
  reuse the site's code as long as they keep the copyright and license notice.

## [1.7.0] - 2026-12-13

### Added
- Painting tools scattered among the paint spills: house-painter brushes,
  artist's brushes, a palette, paint tubes, paint rollers, paint cans and a
  pencil, all in the site's colors. They sit in the open space beside the text
  and behind everything else. On phones and other narrow screens they show
  smaller and lighter so they never get in the way of the words.

## [1.6.2] - 2026-12-13

### Added
- More spilled paint: 18 new spills in the same gold, coral, teal, blue and
  lavender, for 40 in all. Most of the new ones sit in the open space beside
  the text, so every word still reads clearly.

## [1.6.1] - 2026-12-13

### Changed
- Bolder paint spills. The spills along the edges of the page are now nearly
  full strength, and the ones in the middle are brighter while still letting
  every word read clearly. One blue spill moved off the "Open" promise so the
  two blues don't run together.

## [1.6.0] - 2026-12-13

### Added
- Spilled paint across the page background: 22 splashes with flung droplets in
  the brand's gold, coral, teal, blue and lavender, mostly near the edges of
  the page. They sit behind all text and buttons, are see-through enough to
  keep every word easy to read, and are hidden from screen readers.

## [1.5.1] - 2026-12-13

### Fixed
- PictoHarbor's picture went missing for visitors whose browser still had the
  1.5.0 page saved, because that page pointed to a picture file that 1.5.0
  removed. The framed PictoHarbor picture is back on the card and in the link
  near the top of the page.

### Changed
- PictoHarbor uses its framed app picture again in place of the snow globe.
  The snow globe file stays on the site for now so that saved copies of the
  last version still show a picture.

## [1.5.0] - 2026-12-13

### Added
- pictoharbor@pixelpeaktools.com in the contact list. Mail to it forwards to
  the brand inbox through Cloudflare Email Routing.

### Changed
- The small paint dots around each app's picture are now hand-painted doodles:
  ink splats, a smiling buddy, stars, a triangle, planets, a rocket, a race car,
  a van, a paper plane, a golf flag, a sailboat, a snowflake and a heart. Each
  app has its own set.
- PictoHarbor's picture is now a snow globe with three little photos inside,
  in place of the mountain picture.

### Removed
- The old PictoHarbor picture file, which the page no longer uses.

## [1.4.0] - 2026-12-13

### Added
- PictoHarbor, the Snow family's private photo library, as the sixth app, with
  its own card, icon and "Open PictoHarbor" button, and a chip in the top
  section. Its card says that sign-in is by invitation only.
- PictoHarbor in the README's app list.

## [1.3.2] - 2026-12-12

### Changed
- Redrew the paintbrush cursor so it no longer looks like a pen: a wooden handle
  that tapers to a point, a silver crimped ferrule, and wider cream bristles
  dipped in coral paint. It is larger (48 pixels), with the bristles pointing
  up-left to where you click and the handle down.

### Security
- Turned on Enforce HTTPS in GitHub Pages now that GitHub has issued the
  certificate. Visits to http:// and www now move to https://pixelpeaktools.com.

## [1.3.1] - 2026-12-12

### Changed
- The code of conduct now asks people to report conduct concerns to
  conduct@pixelpeaktools.com instead of the security address. Security problems
  still go to security@pixelpeaktools.com.

## [1.3.0] - 2026-12-12

### Changed
- The cursor is a round artist's paintbrush again, now held the right way: bristles
  up and pointing to where you click, handle down.
- The paint stroke under a link button sits a little closer to the button, so it
  no longer touches the row below when buttons wrap onto two lines.
- Treasure Trail's description now says you can search by ZIP code or city and
  state, matching the app.

### Added
- A "What's new" link in the footer that opens this change log.
- `CODE_OF_CONDUCT.md`, based on the Contributor Covenant 2.0.
- `.github/dependabot.yml`, so Dependabot checks GitHub Actions for updates each week.
- `CHANGELOG.md` (this file).

### Fixed
- Added the missing space after "Found a security problem?" so screen readers and
  copied text no longer run the two sentences together.

## [1.2.0] - 2026-12-12

### Added
- A flat wall-painting brush as the mouse cursor.
- Pointing at a link button (menu links, the two top buttons, the app chips, and
  each app's "Open" and "See the code" buttons) paints a colored brush stroke
  under it. Each app's buttons use that app's color. The stroke also shows when
  moving through the page with the keyboard.

### Removed
- The old background color change when pointing at those buttons.
- The 1.1.0 cursor and text-selection effect.

## [1.1.0] - 2026-12-12

### Added
- A round paintbrush cursor, and a painted stroke under selected text in place of
  the usual highlight. Both were removed in 1.2.0 at the owner's request.

## [1.0.0] - 2026-12-12

### Added
- First release of the home page: an acrylic-paint-on-canvas design listing
  Buck Watch, Pit Wall, Pressroom PDF, Treasure Trail and Fore Less, each with
  an "Open" button and a "See the code" link.
- "Fun, friendly and safe" promises, a contact section with each app's email
  address, and a private security contact.
- A back-to-top button.
- Custom domain pixelpeaktools.com on GitHub Pages.

[1.7.1]: https://github.com/KabobSaget/pixelpeaktools-site/compare/52d3533...main
[1.7.0]: https://github.com/KabobSaget/pixelpeaktools-site/compare/1976147...52d3533
[1.6.2]: https://github.com/KabobSaget/pixelpeaktools-site/compare/3268eec...1976147
[1.6.1]: https://github.com/KabobSaget/pixelpeaktools-site/compare/e44445d...3268eec
[1.6.0]: https://github.com/KabobSaget/pixelpeaktools-site/compare/ba59f06...e44445d
[1.5.1]: https://github.com/KabobSaget/pixelpeaktools-site/compare/98df132...ba59f06
[1.5.0]: https://github.com/KabobSaget/pixelpeaktools-site/compare/c287f95...98df132
[1.4.0]: https://github.com/KabobSaget/pixelpeaktools-site/compare/86bab5b...c287f95
[1.3.2]: https://github.com/KabobSaget/pixelpeaktools-site/compare/3cc79a5...86bab5b
[1.3.1]: https://github.com/KabobSaget/pixelpeaktools-site/compare/742f204...3cc79a5
[1.3.0]: https://github.com/KabobSaget/pixelpeaktools-site/compare/989ef7f...742f204
[1.2.0]: https://github.com/KabobSaget/pixelpeaktools-site/commit/989ef7f
[1.1.0]: https://github.com/KabobSaget/pixelpeaktools-site/commit/5364f0b
[1.0.0]: https://github.com/KabobSaget/pixelpeaktools-site/commit/5224cda
