# Architecture

## Overview

UdonVoiceUtils uses an **MVC (Model-View-Controller)** pattern from `TLP.UdonUtils.Runtime.DesignPatterns.MVC`.

```
PlayerAudioView (View)
       ↕
PlayerAudioController (Controller)
       ↕
PlayerAudioConfigurationModel (Model)
```

## Core Components

### [PlayerAudioController](Components/PlayerAudioController)

The central component. Manages all player audio overrides.

- Processes player updates (time-sliced, configurable rate)
- Applies overrides based on priority
- Handles occlusion, directionality, reverb, and channels
- File: `Packages/tlp.udonvoiceutils/Runtime/Core/PlayerAudioController.cs`

### [PlayerAudioOverride](Components/PlayerAudioOverride)

Per-zone or per-item audio settings. Defines how audio should behave when a player is in a specific area or holding a specific item.

- Voice range, gain, occlusion, reverb, privacy channels
- Priority-based — higher priority overrides lower
- File: `Packages/tlp.udonvoiceutils/Runtime/Core/PlayerAudioOverride.cs`

### [PlayerAudioOverrideList](Components/PlayerAudioOverrideList)

Sorted list of active overrides per player. The controller reads this list each frame to determine which override applies.

- Overrides are sorted by priority
- Add/remove overrides dynamically (e.g., when entering/leaving zones)
- File: `Packages/tlp.udonvoiceutils/Runtime/Core/PlayerAudioOverrideList.cs`

### PlayerAudioConfigurationModel

Data model holding all audio settings (voice range, gain, etc.). Shared between controller and view.

- File: `Packages/tlp.udonvoiceutils/Runtime/Core/PlayerAudioConfigurationModel.cs`

### [PlayerAudioView](Components/PlayerAudioView)

UI view for displaying and modifying audio settings. Part of the MVC triad.

- File: `Packages/tlp.udonvoiceutils/Runtime/Core/PlayerAudioView.cs`

## Subsystems

### Occlusion

Muffles audio behind walls/obstacles.

- `PlayerOcclusionStrategy` — interface for occlusion behavior
- `DefaultPlayerOcclusion` — raycast-based, uses AudioObstacle clarity
- `NullPlayerOcclusion` — no occlusion (passthrough)
- See [Occlusion](Occlusion) for details

### Voice Directionality

Head rotation affects voice range — facing toward/away from a speaker changes volume.

### Privacy Channels

Groups of players who can hear each other but not others. Used for private rooms or competitive games.

- Channel IDs stored per-emitter
- `ChannelNoPrivacy = -1` means audible to all

## Data Flow

```
1. Player enters zone → AddOverride() called on PlayerAudioOverrideList
2. Each frame → PlayerAudioController processes time-sliced player updates
3. For each player → find highest-priority override from list
4. Apply override settings (voice range, gain, occlusion, etc.)
5. Handle occlusion via PlayerOcclusionStrategy
6. Player leaves zone → RemoveOverride() called
```

## Prefab Structure

```
TLP_PlayerAudioController (prefab)
├── PlayerAudioController (script)
├── Configurations/
│   ├── LocalConfiguration (active settings)
│   └── DefaultConfiguration (reset defaults)
└── ...

TLP_Essentials (prefab)
├── TLP_Logger
├── WorldVersionCheck
└── ...
```

## Example Prefabs

| Prefab | Purpose | See Also |
|--------|---------|----------|
| [VoiceOverrideTriggerZone](Components/Examples/VoiceOverrideTriggerZone) | Zone-based override (trigger enter/exit) | [Tutorial #1](Tutorial-#1-How-to-create-a-voice-override-zone) |
| [VoiceOverrideRoom](Components/Examples/VoiceOverrideRoom) | Room with door/button enter/exit | [Private Voice Channels](Private-Voice-Channels) |
| [VoiceOverrideDoor](Components/Examples/VoiceOverrideDoor) | Door-based room enter/exit | [VoiceOverrideRoom](Components/Examples/VoiceOverrideRoom) |
| [VoiceOverrideRoomEnterButton](Components/Examples/VoiceOverrideRoomEnterButton) | Button-based room enter | [VoiceOverrideRoom](Components/Examples/VoiceOverrideRoom) |
| [VoiceOverrideRoomExitButton](Components/Examples/VoiceOverrideRoomExitButton) | Button-based room exit | [VoiceOverrideRoom](Components/Examples/VoiceOverrideRoom) |
| [PickupMicrophone](Components/Examples/PickupMicrophone) | Microphone pickup item (MVC: MicModel/MicController/MicView) | |
