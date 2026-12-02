# Vantage marketing

[![CI](https://github.com/nebula-vantage/marketing/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nebula-vantage/marketing/actions/workflows/ci.yml?query=branch%3Amain)

Launch material for [Vantage](https://github.com/nebula-vantage/vantage), the
pickleball match-review app: social posts and carousels, a 3D reel and a narrated
explainer, and printable posters.

| Folder | What's in it |
| --- | --- |
| [`social/`](social/README.md) | The social content kit: six posts, two five-slide carousels, three 3D clips and a reel, a 31-second explainer and the scripts that assembled it, with a first week of posts planned. |
| [`print/exports/`](print/exports/README.md) | Letter-size posters with a signup QR code, in color and black and white, ready to print. |

## Brand basics

- **Colors:** ink `#17231d`, paper `#f7f7f2`, orange `#e8590c`, court green `#233b30`.
- **Wordmark:** lowercase `vantage.` in Bricolage Grotesque Bold with an orange period.
  The mark is the orange V used for the app icon and the
  [website's favicon](https://github.com/nebula-vantage/website/blob/main/assets/favicon.svg).
- **Type:** Bricolage Grotesque for headlines, IBM Plex Sans for text and IBM Plex Mono
  for figures, all under the SIL Open Font License.

## Before publishing

- Match every claim to what ships today. The
  [go-to-market plan](https://github.com/nebula-vantage/vantage/blob/main/docs/go-to-market.md)
  ("Honest Product Bridge") says what runs on iPhone and what runs on the desktop app.
- The people, courts and screens in the social kit are AI-generated illustrations.
  Label them as each platform requires, and use real screen recordings before any paid
  ad that claims accuracy.
- Add the signup link from the [poster guide](print/exports/README.md) to each caption or bio.

## Files

Images and PDFs are committed here. MP4 renders are too large for git and are shared
with the team separately; the guides describe each one. Keep any new file under 10 MB
(CI checks this).

This repository was split out of `marketing/` in
[nebula-vantage/vantage](https://github.com/nebula-vantage/vantage) with its history;
commit messages link the original pull requests there.

## License

The marketing material is © 2026 Team Nebula, all rights reserved; you may share it
unmodified to talk about Vantage. The scripts in `social/explainer/tools/` are
MIT-licensed. See [LICENSE.md](LICENSE.md).
