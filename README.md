# Long Winter (pack index)

This repo is the update feed for a private modpack. It holds only small index files that point at
Modrinth and CurseForge downloads, plus configs. Each launch, Prism runs
[packwiz-installer](https://github.com/packwiz/packwiz-installer), which compares this index with
your instance and downloads only what changed.

## Friends: one-time setup

1. Get `Long-Winter-starter.zip` from Insin.
2. Prism: **Add Instance > Import**, pick the zip, OK.
3. Launch it. The first launch downloads everything (about 600 MB) before the game starts. Later launches take a few seconds.
4. Optional: copy `options.txt` (keybinds, video settings) from your old Long Winter instance's `minecraft` folder into the new one, then delete the old instance.

From then on, just launch. Updates install themselves.

If a launch says the pack can't be reached (no internet, GitHub down), you can still play the version you have.
