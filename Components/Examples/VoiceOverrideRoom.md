# VoiceOverrideRoom
`Packages/tlp.udonvoiceutils/Runtime/Examples/VoiceOverrideRoom.cs`

*Synchronizes which players are affected by a given **PlayerAudioOverride**.*

## Overview

The UdonSharpBehaviour VoiceOverrideRoom is a component which
- keeps track of players being added/removed from a given **PlayerAudioOverride** component
- sends the updated player list to all other players when it changes
- adds/removes the local player to/from the list of affected players when it receives an out-of-date player list and sends it again to other players
  - *this happens every time more than one player exits or enters at the roughly the same time due to ownership transfer races*
- (optionally) removes and teleports the player from the **PlayerAudioOverride** on respawn
- can have all entries/exits covered with either
  - **VoiceOverrideRoomEnter-/-ExitButton** 
  - **VoiceOverrideDoors**
  - a mix of both
  - None 
    - **Important: Use this option only when the room is designed to be entered by teleportation without "physical" exit.**  
      *Otherwise it may be possible to "physically" leave the room but still being affected by the PlayerAudioOverride*.

## Prefab

`Packages/tlp.udonvoiceutils/Runtime/Prefabs/Examples/VoiceOverrideRoom.prefab`

The prefab includes a `PlayerAudioOverride` on the root GameObject — adjust its settings directly, no need to add one separately.

## Related

- [VoiceOverrideDoor](VoiceOverrideDoor) — door-based enter/exit
- [VoiceOverrideRoomEnterButton](VoiceOverrideRoomEnterButton) — button-based enter
- [VoiceOverrideRoomExitButton](VoiceOverrideRoomExitButton) — button-based exit
- [PlayerAudioOverride](../PlayerAudioOverride) — the override this room controls
- [Tutorial #1](../Tutorial-#1-How-to-create-a-voice-override-zone) — how to create a voice override zone
