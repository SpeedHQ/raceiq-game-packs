# RaceIQ game packs

Track maps, car images, birds-eye track pictures, and car and track data for [RaceIQ](https://github.com/SpeedHQ/RaceIQ). RaceIQ downloads the pack of each game you play from this repository's releases.

## Change a track, image or data

1. Edit or add files in the folder of the game, for example `ac-evo/tracks/monza.track.svg`, or `ac-evo/cars.csv` for car names.
2. Open a pull request. A check opens every changed file, follows every link between data and files, and names what is wrong. Its summary links to the changed pictures before and after.
3. After it is merged, a maintainer publishes a new release. RaceIQ then downloads the packs that changed. New pictures and maps show at once, new names and corners after a restart.

Rules that the check enforces:

- Every file belongs to a car or track, and every file that a car or track names exists. Add a new car or track to the lists in `<game>/` together with its files.
- A car or track keeps its ID forever, because stored laps use it. Do not remove an entry and do not give its ID to something else. Changing the name is fine, except in `ac-evo/tracks.csv`, where the name and variant are the ID.
- A missing car image, track map or birds-eye picture is only a warning. `known-gaps.json` lists the few other exceptions with their reason.

|File|Largest size|
|---|---|
|Track maps (`.svg`)|2 MB|
|Birds-eye pictures and car images (`.webp`)|3 MB, 4096 pixels per side|
|Car images (`.png`, `.jpg`)|1 MB, 4096 pixels per side|
|Lists (`.csv`)|2 MB|
|Other data (`.json`)|10 MB|

To see your files in RaceIQ before you open a pull request, start its development version with `RACEIQ_GAME_PACKS_DIR` set to your copy of this repository: `RACEIQ_GAME_PACKS_DIR=../raceiq-game-packs bun run dev`.

## Publish a release

Run the **Release packs** workflow on `main` with the new version. A game without changes gets the same zip as before, and nobody downloads it again. Running the workflow again with a version that exists changes nothing.

`raceiq-commit` is the RaceIQ commit whose tools check and build the packs. Update it when those tools change.

## Layout

Each folder is one game: `ac-evo`, `acc`, `ams2`, `f1-2025`, `fm-2023`, `gt7`, `iracing`, `lmu`, `raceroom`. A game with pictures or track maps gets a pack; the data of the others is part of RaceIQ itself. Every game uses the same folders, and its pack has them too.

|Path|Content|
|---|---|
|`<game>/`|Car and track lists such as `cars.csv` and `tracks.csv`, and other data about them|
|`<game>/tracks/<layout>-segments.json`|Where each corner starts and ends in this game|
|`<game>/tracks/<layout>.track.svg`|Track map with both track edges|
|`<game>/images/cars/`|Car images|
|`<game>/images/tracks/`|Birds-eye track pictures, and `index.json` with the ground each picture covers|
|`iracing/tracks/source/`|Official iRacing maps, from which the maps in `iracing/tracks/` are made|
|`shared/tracks/meta/<layout>.json`|Corner names and numbers, for every game with this layout|
|`shared/tracks/guides/<layout>.json`|Driving guide of a layout|

`<layout>` is the `commonTrackName` in the track list.

## Rights

The images show content of the games, which belongs to its owners. RaceIQ is not affiliated with them. To ask for a file to be removed, [open an issue](https://github.com/SpeedHQ/raceiq-game-packs/issues).
