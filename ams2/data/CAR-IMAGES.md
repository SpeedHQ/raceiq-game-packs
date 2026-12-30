# AMS2 car thumbnails

RaceIQ includes one WebP thumbnail per AMS2 car at `ams2/images/cars/<catalogue-car-id>.webp`. The numeric ID comes from `ams2/data/cars.json`.

The 264 committed thumbnails cover the 260 cars of the AMS2 1.6 catalogue and these four AMS2 1.7 cars:

- `347681398` — McLaren MP4/16
- `683675063` — McLaren MP4/20
- `700452682` — McLaren MP4/23
- `1735450360` — McLaren MP4/5

A thumbnail without a catalogue entry is not shown.

`1734174854` (Formula Classic Gen3 Model3, a Williams FW13) and `1011880433` (Formula Classic Gen4 Model3, a Williams FW13B) are the same picture on purpose. AMS2 1.7 moved the 1990 cars from Gen3 to Gen4 and the 1991 cars from Gen4 to Gen5, so older sources show the Benetton B191 as Gen4 Model3.

The car catalogue shows a car's thumbnail when its file exists and falls back to the text-only card while it is missing. Images are served from `/game-images/ams2/cars/`.

Development reads the images from RaceIQ's copy of this repository. Local and Docker builds copy them to `dist/public/game-images/ams2/cars/`. Release builds put them in the AMS2 asset pack instead of the installers; RaceIQ downloads that pack when AMS2 is shown, and again after each app update. See [ADR 0034](https://github.com/SpeedHQ/RaceIQ/blob/main/docs/adr/0034-game-asset-packs-in-the-data-directory.md). Keep the original game files untouched.

## Licensing

The thumbnails are extracted from official Automobilista 2 game files and remain the property of Reiza Studios and their respective rights holders. They are included in RaceIQ with maintainer approval and are not covered by RaceIQ's AGPL-3.0 license.
