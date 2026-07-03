# Occlusion

Occlusion muffles audio when obstacles (walls, buildings, other players) are between the listener and the speaker.

## How It Works

The system uses **raycasting** from the listener's head toward the emitter's head. Hits along the ray determine how much audio is muffled.

### Raycast Logic (DefaultPlayerOcclusion)

| Hits | Meaning | Result |
|------|---------|--------|
| 0 | Clear line of sight | Full clarity (1.0) |
| 1 | One obstacle hit | Check distance — if > 1m from emitter, full clarity; otherwise apply obstacle/player clarity |
| 2 | Two obstacles hit | If both are players → player clarity; otherwise → environment hit clarity |

### Environment vs Player Occlusion

- **Environment occlusion**: walls, buildings, floors — uses `AudioObstacle` clarity or global `environmentClarity` fallback
- **Player occlusion**: other players standing between listener and emitter — uses `playerClarity` setting
- **Environment dominates**: when any environment hit exists, player occlusion is ignored

## AudioObstacle Component

Attach to environment colliders to define per-obstacle occlusion.

| Field | Default | Description |
|-------|---------|-------------|
| `ObstacleClarity` | `1.0` | 0 = fully blocks sound, 1 = fully transparent |

See [AudioObstacle](Components/AudioObstacle) for full details.

File: `Packages/tlp.udonvoiceutils/Runtime/Core/PlayerOcclusion/AudioObstacle.cs`

### Setup

1. Add `AudioObstacle` component to a collider
2. Set `ObstacleClarity` (0-1)
3. Ensure collider is on the **Environment** layer

## Layer Mask

The `playerOcclusionMask` determines which layers are checked by the raycast:

- If the **UI layer** is in the mask, player capsules are detected (enables player occlusion)
- If UI layer is not in the mask, only environment obstacles are detected

## Strategies

| Strategy | Behavior |
|----------|----------|
| [DefaultPlayerOcclusion](Components/DefaultPlayerOcclusion) | Raycast-based, AudioObstacle support |
| NullPlayerOcclusion | No occlusion (passthrough) |

## Requirements

- Colliders on **Environment** layer
- Walls need collision surface on **both sides** (works in both directions)
- MeshColliders supported

## Troubleshooting

See [Troubleshooting](Troubleshooting#occlusion-not-working) for common issues.
