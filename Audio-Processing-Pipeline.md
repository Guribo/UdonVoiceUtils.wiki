# Audio Processing Pipeline

What happens each frame to process player audio.

## Frame Loop

```
PostLateUpdate (every frame)
  └─ For each remote player (time-sliced):
       ├─ 1. Get head positions
       ├─ 2. Find highest-priority override
       ├─ 3. Channel check (privacy)
       ├─ 4. Apply audio settings
       │    ├─ Occlusion (raycast)
       │    ├─ Directionality (dot products)
       │    ├─ Voice range reduction
       │    ├─ Avatar audio range reduction
       │    └─ Reverb
       └─ 5. Update AudioSources
```

## Step-by-Step

### 1. Get Head Positions

- **Listener**: local player's camera position/rotation
- **Emitter**: remote player's head tracking data

### 2. Find Highest-Priority Override

- Check the player's `PlayerAudioOverrideList`
- `GetMaxPriority()` returns the override with highest priority
- If no override → use global configuration

### 3. Channel Check (Privacy)

- If emitter has a private channel and listener doesn't share it → mute
- If listener has `DisallowListeningToChannel` and emitter is outsider → mute
- See [Private Voice Channels](Private-Voice-Channels) for details

### 4. Apply Audio Settings

#### Occlusion

- Raycast from listener head toward emitter head
- 0 hits → full clarity (1.0)
- 1 hit → check distance, apply obstacle/player clarity
- 2 hits → environment dominates over player
- See [Occlusion](Occlusion) for details

#### Directionality

- Dot product of head forward vectors
- Listener facing away → reduced range
- Speaker facing away → reduced range
- Both multiplied for final multiplier
- See [Voice Directionality](Voice-Directionality) for details

#### Combined Multiplier

```
relativeAudioRange = occlusionClarity × directionalityMultiplier
```

#### Voice Range Reduction

```
voiceDistanceFar × heightMultiplier × relativeAudioRange
voiceDistanceNear × heightMultiplier × relativeAudioRange
```

Applied via `VRCPlayerApi.SetVoiceDistanceFar()` and `SetVoiceDistanceNear()`.

#### Avatar Audio Range Reduction

Same calculation for avatar audio sources (footsteps, animations, etc.).

### 5. Update AudioSources

- `SetVoiceGain()`, `SetVoiceVolumetricRadius()`
- Avatar audio: `SetAvatarAudioGain()`, `SetAvatarAudioDistanceFar()`, etc.
- Reverb filter applied if configured

## Time-Sliced Processing

Not all players are updated every frame. `PlayerUpdateRate` controls how many:

| Rate | 80 players, 20fps | Full update time |
|------|-------------------|------------------|
| 0 | All every frame | 0.05s |
| 1 | 1 per frame | 4s |
| 4 | 4 per frame | 1s |
| 80 | All per frame | 0.05s |

Lower rate = better performance, less responsive. Higher rate = more responsive, more CPU.

## See Also

- [Architecture](Architecture) — component overview
- [PlayerAudioController](Components/PlayerAudioController) — full API reference
