# VoiceOverrideDoor
`Packages/tlp.udonvoiceutils/Runtime/Examples/VoiceOverrideDoor.cs`

*Adds/Removes players that pass through its collider to/from a **VoiceOverrideRoom**.*

## Overview

The UdonSharpbehaviour VoiceOverrideDoor is a component which
- can be used to transition in and out of areas that are affected by **VoiceOverrideRoom**
- has a configurable enter/exit direction
- can be used as e.g.:
  - door
  - water surface
  - invisible wall
  - gate to a larger/smaller reverb area
  - ...
- can be configured to automatically leave the **VoiceOverrideRoom** as soon as the player touches its collider
  - *useful for e.g. water surfaces*

## Related

- [VoiceOverrideRoom](VoiceOverrideRoom) — the room this door connects to
