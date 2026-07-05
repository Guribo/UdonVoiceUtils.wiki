# PartitionState

> **Advanced** — Internal component. World builders typically do not need this page.

`Packages/tlp.udonvoiceutils/Runtime/Core/WorldAudio/PartitionState.cs`

*Holds partition configuration for the time-sliced emitter update system.*

## Overview

`PartitionState` stores partition settings that control how emitters are distributed across update buckets. Partitions divide emitters into priority groups so distant/low-priority sources are updated less frequently.

Part of the WorldAudio subsystem. Used internally by `WorldAudioController` — world creators do not interact with this component directly.

## Configuration

| Field | Default | Range | Description |
|-------|---------|-------|-------------|
| `Partitions` | `3` | 1–10 | Number of priority partitions. Earlier = high priority, later = low priority |
| `PartitionGrowthFactor` | `4` | 2–6 | Each partition is this many times larger than the previous. Higher = more skewed toward distant sources |

### Partition Size Example

With `Partitions = 3` and `PartitionGrowthFactor = 4`:
- Partition 0: 1 emitter
- Partition 1: 4 emitters
- Partition 2: 16 emitters

## Important Limitation

**Do not directly control this component.** It is managed by the WorldAudio system.

## Related

- [PartitionCursor](PartitionCursor) — the cursor this component initializes
- [WorldAudioController](WorldAudioController) — uses this configuration during emitter updates
- [EmitterRegistry](EmitterRegistry) — triggers rebuild when emitters change
