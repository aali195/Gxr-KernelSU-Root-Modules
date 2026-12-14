# GXR KernelSU Root Modules

KernelSU GXR modules for the Samsung Galaxy XR (SM-I610).

## Install

Add this repository as a source in KernelSU GXR:

```text
https://github.com/chronocrow/Gxr-KernelSU-Root-Modules
```

In the Manager: **Modules -> Sources -> Add source**. Sources installation
requires KernelSU GXR 1.0.6 or later. You can also install the ZIP from a
module's GitHub release.

Installed modules are disabled. Enable a module, then use the Manager's
documented soft restart to fully enable it.

### Updates

Each module carries its own `updateJson` feed, so the Manager offers updates per
module; you do not need to download a ZIP for every release.

The 0.2.6 / 0.2.0 ZIPs were published before the feed existed. Install
`0.2.7` / `0.2.1` once after they are released, then later versions arrive
through the Manager. The source catalogue is generated from the release feeds,
so a module appears in Sources after its first tagged release.

## Modules

Module notes: [Galaxy XR black floor](modules/blackfloor/README.md) and
[Galaxy XR eye tracking at 60 Hz](modules/eye60/README.md). Both restart a
system service during activation; read the module notes first.

Released versions are generated from the update feeds:

<!-- modules:start -->
No modules published yet.
<!-- modules:end -->

## Safety

- Packages install disabled; activation is a separate action.
- Packages are strict GXR packages with checksums and verified rollback
  reporting.
- Firmware-specific offsets and checks are the module's responsibility.
- No original system files, partitions, firmware or boot images are modified.
- Read each module's README before enabling it.

## Development

Requires Python 3.11+.

```sh
python -m pip install -e ".[dev]"
```

Build and validate:

```sh
python -m tools.build <slug>   # or --all for every module
python -m tools.check
```

See `modules/README.md` for the module layout, new-module steps and the strict
package contract. New modules use the `gxr_<slug>` ID convention; existing
`gxr-<slug>` IDs are accepted so module identity stays stable across this
repository's migration.

### Release and updates

The Manager reads `modules.json` / `modules-experimental.json`, then each
module's `updateJson` (`version`, `versionCode`, `zipUrl`, `sha256`). A higher
`versionCode` is offered as an update.

Tagging a module runs the release workflow, which builds and verifies the ZIP,
publishes the GitHub release, writes `updates/<slug>.json`, and regenerates the
catalogues:

```sh
git tag <slug>/v<version>
git push origin <slug>/v<version>
```

Release tags only identify GitHub releases; the Manager uses the feed.

## Repository layout

```text
modules/<slug>/module/     installable files
modules/<slug>/README.md   module notes and recovery
changelogs/<slug>.md       release notes per version
updates/<slug>.json        generated update feeds
modules.json               generated stable catalogue
modules-experimental.json  generated experimental catalogue
tools/                     build, check, catalogue and feed tools
```

## Acknowledgements

The release tooling and module layout are adapted from
[4uva4ek/galaxyxr-modules](https://github.com/4uva4ek/galaxyxr-modules) and
[aali195/gxr-root-modules](https://github.com/aali195/gxr-root-modules).

The root stack and Manager reference:

- [4uva4ek/KernelSU-GXR](https://github.com/4uva4ek/KernelSU-GXR)
