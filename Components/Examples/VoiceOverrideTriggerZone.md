# VoiceOverrideTriggerZone
`Packages/tlp.udonvoiceutils/Runtime/Examples/VoiceOverrideTriggerZone.cs`

*Adds all players currently in contact with the attached trigger to a **PlayerAudioOverride**.*

## Overview

The UdonSharpbehaviour VoiceOverrideTriggerZone is a component which
- can be used to define level areas in which players are affected by a **PlayerAudioOverride**
- is entirely local (no synchronization required)
- most reliable
- requires colliders covering the entire area where the effects of the **PlayerAudioOverride** should be present

## Prefab

`Packages/tlp.udonvoiceutils/Runtime/Prefabs/Examples/VoiceOverrideTriggerZone.prefab`

## Known issues
> Note: the following bug is a special, rare situation!
 - Udon will not detect a player being inside a disabled trigger on the very first time it is enabled.
   - If it was enabled before there is no issue.
   - If the player is not inside it while it is enabled there is also no problem.
   - Should you have a situation like this, the simple solution is to enable, disable and re-enable it for the player to be detected reliably.  
   *Reported by FireTik*

## Related

- [PlayerAudioOverride](../PlayerAudioOverride) — the override this zone controls
