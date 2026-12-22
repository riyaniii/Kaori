Thanks for your interest in contributing to Kaori!

## Code contributions

Pull requests are welcome!

If you're interested in taking on [an open issue](https://github.com/riyaniii/Kaori/issues), please comment on it so others are aware.
You do not need to ask for permission nor an assignment.

Your name will be added to the list of contributors in the app's about dialog.

## Local development

[pixi](https://pixi.sh) installs the build and runtime dependencies inside the project.
Git LFS is needed for the Suwayomi server jar.

On Linux, install Git LFS with your distribution's package manager, then pixi with its
[installer](https://pixi.sh/latest/installation/):

```sh
curl -fsSL https://pixi.sh/install.sh | sh
```

On macOS:

```sh
brew install pixi git-lfs
```

Restart your shell so `pixi` is on your `PATH`. Then, on either system:

```sh
git lfs install --local
git lfs pull
pixi run start
```

`pixi run start` builds, installs into the pixi environment and launches Kaori.
Use `pixi run build` to build without launching.

The local build uses port 4567 and, in local mode, the same data folder as a non-sandboxed Suwayomi install:
`~/Library/Application Support/Tachidesk` on macOS and `~/.local/share/Tachidesk` on Linux.
Close any installed Kaori and back up that folder first. On Linux, if the Flatpak is still running,
`pixi run start` may just bring up its window instead of your build.

### Linux limitations

- Saving passwords needs a Secret Service provider, such as GNOME Keyring or KWallet.
- Preferences are stored in `~/.config/glib-2.0/settings/keyfile`, separately from an installed Kaori.

pixi is only used for local development. The `.dmg` workflow (`.github/workflows/macos.yml`)
and the Flatpak manifests keep their own dependency lists, so update them together with `pixi.toml`.
