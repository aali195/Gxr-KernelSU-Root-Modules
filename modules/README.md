# Modules

Each module lives in `modules/<slug>/`, with the installable files under
`modules/<slug>/module/`.

To add a module, copy the existing module and rename it:

```sh
cp -r modules/blackfloor modules/my-feature
```

Then update `module.prop` (`id`, `name`, `updateJson`), `README.md`,
`changelogs/my-feature.md`, and any module-specific build validation in
`build.py`, if present.

Keep the strict package contract: `module.prop` at the ZIP root, empty
`disable` and `skip_mount`, and `action.sh off` printing `GXR_UPDATE_STATE=STOCK`
only after restoring stock.
