# Updating

## How to Update

1. Open **VRChat Creator Companion** or **ALCOM**
2. Find **TLP UdonVoiceUtils** in your installed packages
3. Update to the latest version
4. Wait for Unity to recompile

## What to Check After Updating

- **MAJOR** version bump: API changes occurred — backup first, then check and update your scenes/scripts
- **MINOR** version bump: new features added, backward compatible — check and update usages if needed
- **PATCH** version bump: bug fixes only — remove any workarounds you added

## Versioning Scheme

This package uses [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`

| Version | Meaning | Action After Update |
|---------|---------|---------------------|
| MAJOR | Incompatible API changes | Backup, then update scenes/scripts |
| MINOR | New features, backward compatible | Check usages, update if needed |
| PATCH | Bug fixes, backward compatible | Remove workarounds |

## Troubleshooting Updates

If errors appear after updating:

1. Remove **both** UdonVoiceUtils and UdonUtils from your project
2. Add **only** UdonVoiceUtils again — this installs the latest compatible UdonUtils
3. See [Troubleshooting](Troubleshooting) for more
