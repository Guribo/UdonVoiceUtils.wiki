# PlayerAudioConfigurationModel

`Packages/tlp.udonvoiceutils/Runtime/Core/PlayerAudioConfigurationModel.cs`

*Data model holding all audio settings. Part of the MVC pattern.*

## Overview

Stores default audio configuration that applies to all players unless overridden. Two instances exist:
- `LocalConfiguration` — local player's settings
- `SyncedMasterConfiguration` — instance master's settings (synced to all players)

## Settings

### Occlusion

| Field | Default | Description |
|-------|---------|-------------|
| `OcclusionMask` | Environment + UI layers | Layers that block audio |
| `OcclusionFactor` | `0` | Environment occlusion strength (0-1) |
| `PlayerOcclusionFactor` | `0` | Player occlusion strength (0-1) |

### Directionality

| Field | Default | Description |
|-------|---------|-------------|
| `ListenerDirectionality` | `0` | Range reduction when listener faces away (0-1) |
| `PlayerDirectionality` | `0` | Range reduction when speaker faces away (0-1) |

### Voice

| Field | Default | Description |
|-------|---------|-------------|
| `VoiceDistanceFar` | VRChat default | Max voice range |
| `VoiceDistanceNear` | VRChat default | Near voice range |
| `VoiceGain` | VRChat default | Voice volume |
| `VoiceVolumetricRadius` | VRChat default | 3D audio radius |
| `EnableVoiceLowpass` | `true` | Muffle at max range |

### Avatar Audio

| Field | Default | Description |
|-------|---------|-------------|
| `AvatarFarRadius` | VRChat default | Max avatar audio range |
| `AvatarNearRadius` | VRChat default | Near avatar audio range |
| `AvatarGain` | VRChat default | Avatar audio volume |
| `ForceAvatarSpatialAudio` | `false` | Force 3D spatial audio |
| `AllowAvatarCustomAudioCurves` | `true` | Allow custom rolloff curves |

### Networking

| Field | Default | Description |
|-------|---------|-------------|
| `AllowMasterControlLocalValues` | `false` | Master can control all players' settings |

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `EnvironmentLayerMask` | `1 << 11` | Layer 11 — Environment |
| `UILayerMask` | `1 << 5` | Layer 5 — UI (player capsules) |

## See Also

- [PlayerAudioController](PlayerAudioController) — reads this model
- [PlayerAudioView](PlayerAudioView) — writes to this model
- [SyncedPlayerAudioConfigurationModel](SyncedPlayerAudioConfigurationModel) — synced variant
