# PickupMicrophone
`Packages/tlp.udonvoiceutils/Runtime/Examples/Microphone/PickupMicrophone.cs`

*A pickup that adds the holding player to a PlayerAudioOverride while the mic is active.*

## Overview

The UdonSharpBehaviour PickupMicrophone is a component which
- can be added to gameobjects with a **VRC_Pickup** component
- affects the holder of the pickup with the corresponding **PlayerAudioOverride**
- synchronizes adding/removing players to the **PlayerAudioOverride** for all players and late-joiners of the current instance
- manages pickup/drop ownership transfer via `MicModel.UserId`

## Dependencies

| Field | Type | Purpose |
|-------|------|---------|
| `PlayerAudioOverride` | `PlayerAudioOverride` | The override applied to the mic holder |
| `MicModel` | `MicModel` | Shared data model for mic state (UserId, IsOn) |
| `MicActivation` | `MicActivation` | Abstract activation logic (on/off) |

## Behavior

1. Player picks up the object → `OnPickup()` takes ownership, sets `MicModel.UserId`
2. `MicActivation` controls `MicModel.IsOn` (abstract — subclass defines activation condition)
3. When `IsOn` is true and a valid user is set, the player is added to `PlayerAudioOverride`
4. Player drops the object → `OnDrop()` clears `MicModel.UserId`, player is removed from override
5. On disable, the current user is removed from the override

## Architecture

`PickupMicrophone` is part of a larger microphone system using MVC:
- **MicModel** — holds `UserId` and `IsOn` state, notifies listeners on change
- **MicController** — MVC controller (extends `Controller`)
- **MicView** — MVC view for mic UI
- **MicActivation** — abstract base class for activation logic (e.g. push-to-talk, toggle, proximity)

## Related

- [VoiceOverrideTriggerZone](VoiceOverrideTriggerZone) — zone-based override (no pickup needed)
- [PlayerAudioOverride](../PlayerAudioOverride) — the override component
