# Developer Setup

## QML module packaging

ProxMon uses a native QML plugin exposed as `org.kde.plasma.proxmox`. `contents/ui/main.qml` imports it by a relative path (`import "../lib/proxmox" as ProxMon`), so the plugin and its `qmldir` must sit side by side in the plasmoid package.

### Install layout

```
contents/lib/proxmox/qmldir
contents/lib/proxmox/libproxmoxclientplugin.so
```

`install.sh` builds the plugin and copies the `.so` into `contents/lib/proxmox/` before `kpackagetool6` installs the package.

### Verification

After install confirm both files exist under:

```
~/.local/share/plasma/plasmoids/org.kde.plasma.proxmox/contents/lib/proxmox/
```

Restart Plasma after changes:

```bash
kquitapp6 plasmashell && kstart plasmashell
```

The Ubuntu package puts the plugin under `/usr/lib/<triplet>/proxmon/` and links it from `/usr/share/plasma/plasmoids/org.kde.plasma.proxmox/contents/lib/proxmox/`, next to the `qmldir`.

## Install script flags

| Flag | Effect |
|------|--------|
| *(none)* | Full install with best-effort dependency detection and the auto-update watcher |
| `--no-deps` | Skip the dependency install |
| `--no-watcher` | Skip the auto-update watcher |
| `--cache` | Keep the build folder in `~/.cache/proxmon` between runs, so a repeat install only recompiles what changed |
| `--install-standalone-qml-module` | Also copy the plugin and `qmldir` to the user-local Qt 6 QML path as a fallback |
| `--ci-build-dir=DIR` | CI only. Install the plugin already built in `DIR` and skip dependencies, submodules, the build and the watcher |
| `--rebuild` | Used by the update watcher. Rebuild the plugin only |

`install.sh` refuses to run while the `proxmon` apt package is installed, because a copy in the home folder would shadow the package.

## Build policy

Build output is not committed to the repository. `install.sh` builds the native plugin in a temporary folder and stages the `.so` into the plasmoid package. The folder is removed afterwards unless `--cache` is passed. No standalone QML module is installed unless `--install-standalone-qml-module` is passed.

## Manual installation

```bash
git clone --recurse-submodules https://github.com/realstuffie/ProxMon.git
cd ProxMon
cmake -S contents/lib -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cp build/libproxmoxclientplugin.so contents/lib/proxmox/
kpackagetool6 -t Plasma/Applet -i .
mkdir -p ~/.local/share/icons/hicolor/scalable/apps/
cp contents/icons/*.svg ~/.local/share/icons/hicolor/scalable/apps/
gtk-update-icon-cache ~/.local/share/icons/hicolor/ 2>/dev/null || true
```

## Manual uninstall

`./uninstall.sh` does all of this. By hand:

```bash
kpackagetool6 -t Plasma/Applet -r org.kde.plasma.proxmox
rm -f ~/.local/share/icons/hicolor/scalable/apps/{clock,lxc-14,lxc,proxmox-monitor,vm}.svg
rm -rf ~/.config/proxmox-plasmoid/
```

## Running the unit tests

Build and run the native Qt tests separately from the production plugin build:

```bash
cmake -S contents/lib -B build-tests -DPROXMON_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build-tests --parallel
ctest --test-dir build-tests --output-on-failure
```

## Packaging and CI

- `make-dist.sh` builds `dist/proxmon-<version>.tar.gz` and its `.sha256`. The tarball includes the QtKeychain sources, because `git archive` leaves submodules out.
- `debian/` builds the Ubuntu package. The package links the bundled QtKeychain unless `PROXMON_SYSTEM_QTKEYCHAIN` is set.
- CI builds and tests on Ubuntu, Fedora, Manjaro and openSUSE Tumbleweed. On each image it also runs `install.sh --ci-build-dir=build` and `uninstall.sh`. A separate job test-builds the Ubuntu package and runs Lintian. Nothing is signed or uploaded in CI.
