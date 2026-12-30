# RaceIQ game packs

Track maps, car images and birds-eye track pictures for [RaceIQ](https://github.com/SpeedHQ/RaceIQ). RaceIQ downloads the pack of each game you play from this repository's releases.

## Change a track or image

1. Edit or add files in the folder of the game, for example `ac-evo/tracks/monza.track.svg`.
2. Open a pull request.
3. After it is merged, a maintainer publishes a new release. RaceIQ then downloads the packs that changed.

A new car or track also needs its name and corner data in RaceIQ.

## Layout

Each folder is one game: `ac-evo`, `acc`, `ams2`, `f1-2025`, `fm-2023`, `iracing`, `lmu`.

|Path|Content|
|---|---|
|`<game>/tracks/`|Track edges and racing lines|
|`<game>/public/`|Images that RaceIQ shows, such as car images|
|`<game>/public/track-birds-eye/<game>/`|Tracks from above, and `index.json` with the ground each picture covers in metres|

## Rights

The images show content of the games, which belongs to its owners. RaceIQ is not affiliated with them. To ask for a file to be removed, [open an issue](https://github.com/SpeedHQ/raceiq-game-packs/issues).
