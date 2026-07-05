# AudioObstacle Reference

Technical reference for per-obstacle occlusion configuration.

## AudioObstacle Component

Attach to environment colliders to define per-obstacle occlusion.

| Field | Default | Description |
|-------|---------|-------------|
| `ObstacleClarity` | `1.0` | 0 = fully blocks sound, 1 = fully transparent |

File: `Packages/tlp.udonvoiceutils/Runtime/Core/PlayerOcclusion/AudioObstacle.cs`

## Layer Mask Configuration

The `playerOcclusionMask` field on `PlayerAudioController` determines which layers are checked by the raycast:

- If the **UI layer** is in the mask, player capsules are detected (enables player occlusion)
- If UI layer is not in the mask, only environment obstacles are detected

## Occlusion Strategies

| Strategy | Behavior |
|----------|----------|
| [DefaultPlayerOcclusion](DefaultPlayerOcclusion) | Raycast-based, supports `AudioObstacle` per-obstacle clarity |
| [NullPlayerOcclusion](NullPlayerOcclusion) | No occlusion (passthrough) |

## See Also

- [Occlusion](Occlusion) — how occlusion works
- [How to Set Up Occlusion](How-to-Set-Up-Occlusion) — step-by-step setup
