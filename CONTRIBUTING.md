Thanks for your interest in contributing to Kaori!

## Code contributions

Pull requests are welcome!

If you're interested in taking on [an open issue](https://github.com/riyaniii/Kaori/issues), please comment on it so others are aware.
You do not need to ask for permission nor an assignment.

Your name will be added to the list of contributors in the app's about dialog.

## Building on macOS with pixi

[pixi](https://pixi.sh) installs the build and runtime dependencies into `.pixi/` inside the project.
Git LFS is needed for the Suwayomi server jar:

```sh
brew install pixi git-lfs
git lfs install --local
git lfs pull
pixi run start
```

`pixi run start` builds, installs into the pixi environment and launches Kaori.
Use `pixi run build` to build without launching. If you move the project folder, delete `build/` and `.pixi/`.

The local build shares `~/Library/Application Support/Tachidesk` and port 4567 with an installed Kaori,
so close the installed app and back up that folder first.

pixi is only used for local development. The `.dmg` workflow (`.github/workflows/macos.yml`)
and the Flatpak manifests keep their own dependency lists, so update them together with `pixi.toml`.
