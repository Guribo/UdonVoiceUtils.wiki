# Private Voice Channels

*How privacy channels work and why they exist.*

## What Are Privacy Channels?

Privacy channels let you create isolated voice areas within a world. Players in a channel can only hear each other — players outside the channel cannot hear them.

This is useful for:
- Private rooms (VIP areas, meeting rooms)
- Team-based games (separate team voice channels)
- Competitive scenarios (preventing eavesdropping)

## How It Works

Each `PlayerAudioOverride` can have a **Privacy Channel ID** — an integer that identifies which channel the override belongs to.

- Players whose override shares the same channel ID can hear each other
- Players with different channel IDs cannot hear each other
- Channel ID `-1` means **no privacy** — audible to everyone

Multiple overrides can share the same channel ID, allowing different components (rooms, microphones, doors) to participate in the same privacy channel.

## Channel Behavior

| Scenario | Result |
|----------|--------|
| Both players in same channel | Audible |
| Player A in channel, Player B in no channel | Audible (unless A's override mutes outsiders) |
| Player A in channel X, Player B in channel Y | Not audible |
| Player A in no channel, Player B in channel | Not audible (unless B's override mutes outsiders) |

## Priority Interactions

Privacy channels interact with override priority:

- A higher-priority override replaces a lower-priority one
- If you walk into a private room (priority N) while holding a microphone (priority N), the room effect replaces the microphone effect
- To keep microphone effects active inside rooms, give microphones **higher priority** than room overrides

## Design Considerations

- Each player can only be in **one channel** at a time
- Channel changes take effect based on the `PlayerAudioController` update rate — more players means longer delay
- A player can be added to multiple overrides simultaneously (e.g., room + microphone), but only the highest-priority override applies

## See Also

- [Privacy Channel Reference](Components/Privacy-Channel-Reference) — limitations, requirements, channel ID behavior
- [How to Set Up Voice Channels](How-to-Set-Up-Voice-Channels) — step-by-step setup guides
- [Architecture](Architecture) — how channels fit into the audio system
