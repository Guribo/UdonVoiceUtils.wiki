# Uninstall

## Via VCC/ALCOM (Recommended)

1. Remove **TLP UdonUtils** from your project via VCC or [ALCOM](https://vrc-get.anatawa12.com/alcom/)
2. Go to **Edit > Project Settings > Player > Script Compilation**
3. Remove `TLP_UDONVOICEUTILS` from the list
4. You may also remove other `TLP_` symbols if present (debug/test mode)

## Manually via Filesystem

1. Delete the `Packages/tlp.udonvoiceutils` folder from your project
2. Open `Packages/packages-lock.json` and remove:
   ```json
   "tlp.udonvoiceutils": {
     "version": "file:tlp.udonvoiceutils",
     "depth": 0,
     "source": "embedded",
     "dependencies": {}
   },
   ```
3. If present, remove the same entry from `Packages/vpm-manifest.json`
4. Go to **Edit > Project Settings > Player > Script Compilation**
5. Remove `TLP_UDONVOICEUTILS` from the list
6. You may also remove other `TLP_` symbols if present

## After Uninstalling

- Remove any TLP prefabs from your scenes (search for `TLP_` in hierarchy)
- Remove any scripts referencing UVU components
