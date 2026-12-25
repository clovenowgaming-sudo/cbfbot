# CBFBot
Geode 6.1.0 / GD 2.2091.

## Build with GitHub Actions
    cd cbfbot
    git init && git add . && git commit -m "v1.0.0"
    gh repo create cbfbot --public --source=. --push
    gh run watch
    gh run download -n "Build Output"

Put `zwi.cbfbot.geode` in your `geode/mods` folder. Usage is described in `about.md`.

## Notes
- The "late" counter in the HUD should stay at 0 during playback.
- `libs/include/gdr` is GDReplayFormat (gdr2) with a guard for corrupt files.
- .gdr2 files from other bots play with per-step precision.
