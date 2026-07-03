# UdonVoiceUtils

**TLP UdonVoiceUtils** is a collection of scripts and prefabs for VRChat worlds that modify player audio in real time.

## Features

- **Voice range control** — extend or limit how far players can be heard
- **Audio zones** — separate players into private rooms with distinct voice areas
- **Occlusion** — muffle voices behind walls (environment) or other players
- **Voice directionality** — reduce volume when players face away from each other
- **Reverb** — apply reverb to player voices and avatar audio
- **Private channels** — create unlimited private voice channels
- **Microphone pickups** — extend voice range with pickupable microphones
- **Height scaling** — adjust voice range based on avatar height

## Getting Started

1. Install via [VPM](https://guribo.github.io/TLP/) (VRChat Creator Companion or ALCOM)
2. Add **TLP_Essentials** from `Packages/tlp.udonutils/Runtime/Prefabs/TLP_Essentials.prefab`
3. Add **TLP_PlayerAudioController** from `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Core/TLP_PlayerAudioController.prefab`
4. Play in editor with ClientSim enabled

See [Installation](Installation) for detailed steps.

## Documentation

| Topic | Link |
|-------|------|
| Installation & Setup | [Installation](Installation) |
| Minimal Scene Setup | [Minimal Scene Setup](Minimal-Scene-Setup) |
| Architecture Overview | [Architecture](Architecture) |
| Occlusion | [Occlusion](Occlusion) |
| Private Voice Channels | [Private Voice Channels](Private-Voice-Channels) |
| Reverb in VRChat | [Reverb in VRChat](Reverb-in-VRChat) |
| Troubleshooting | [Troubleshooting](Troubleshooting) |
| FAQ | [FAQ](FAQ) |

## Component Reference

| Component | Purpose |
|-----------|---------|
| [PlayerAudioController](Components/PlayerAudioController) | Core controller — manages all player audio |
| [PlayerAudioOverride](Components/PlayerAudioOverride) | Per-zone override settings |
| [PlayerAudioOverrideList](Components/PlayerAudioOverrideList) | Sorted list of overrides per player |
| [PlayerAudioView](Components/PlayerAudioView) | UI view for audio settings |

## Example Prefabs

All prefabs are located at `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Examples/`:

| Prefab | Purpose |
|--------|---------|
| VoiceOverrideTriggerZone | Zone-based voice override |
| VoiceOverrideRoom | Synchronized room with enter/exit |
| PickupMicrophone | Pickup that extends voice range |
| InteractMicrophone | Microphone variants (toggle, hold) |

## Links

- [GitHub Repository](https://github.com/Guribo/UdonVoiceUtils)
- [UdonSharp Documentation](https://udonsharp.docs.vrchat.com/)
- [VRChat Player Audio API](https://docs.vrchat.com/docs/player-audio)
