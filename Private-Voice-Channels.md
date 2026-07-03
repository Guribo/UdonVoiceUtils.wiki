# Private Voice Channels

## Features

- players in a channel can not be heard by players outside of that channel
- (optional) players in a channel can hear players that are not in any channel
- *"unlimited"* channels (more than you could ever need)
- channels can be used by multiple, different voice override components (allows creating phones or microphones inside private rooms)
  
## Known Limitations

- Each player can only be in 1 channel at any point in time
- Entering or leaving a channel takes effect delayed depending on the update rate of the `PlayerAudioController` component (more players, longer delay)
- A player being added to a override does not prevent being added to a different override
  > *Note: Walking into a private channel with a microphone that has the **same** priority will replace the microphone effect with the private channel effect, as will picking up a microphone inside of a room (with the **same** priority) override the room effect. 
> To address this make sure that items that can be carried around into other zones have a higher priority so that their effects stays active.*

## Minimum Requirements

| Components | Required active count in scene/world |
|:---:|:---:|
|PlayerAudioController|exactly 1|
|PlayerAudioOverride|at least 1|

Additionally at least one component is required to add/remove players from the `PlayerAudioOverride` component:

| Available example components | Add mechanism | Remove mechanism | Networking |
|:---:|:---:|:---:|:---:|
|[PickupMicrophone](Components/Examples/PickupMicrophone)| item pickup|item drop|manually synchronized|
|[VoiceOverrideTriggerZone](Components/Examples/VoiceOverrideTriggerZone)| player trigger enter| player trigger exit|local|

> *Note: Alternatively you can integrate adding/removing of players to your own custom UdonSharpBehaviours.*  
> *For examples of how to do this please start by looking at the [tutorial that explains the creation of the VoiceOverrideZone](Tutorial-#1-How-to-create-a-voice-override-zone).*

---

## How to: Set Up Private Zones

1. Add the **TLP_PlayerAudioController** prefab to your scene at:  
   `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Core/TLP_PlayerAudioController.prefab`  
   >*Note: Also ensure **TLP_Essentials** from `Packages/tlp.udonutils/Runtime/Prefabs/TLP_Essentials.prefab` is in your scene.*
2. Add the `VoiceOverrideTriggerZone` prefab at `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Examples/VoiceOverrideTriggerZone.prefab`
3. Locate the component `PlayerAudioOverride` on the added gameobject
4. Navigate to the `Privacy Settings` section and change the `Privacy Channel Id` to any number that is not -1 to enable a private channel for this zone
5. (Optional) Duplicate the zone gameobject for additional zones
6. (Optional) Change the privacy channel for each zone
   > *Note: Not doing this will allow players in different zones to talk to other zones with the same ID.*

## How to: Set Up Microphones with Private Channels

1. Add the **TLP_PlayerAudioController** prefab to your scene at:  
   `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Core/TLP_PlayerAudioController.prefab`  
   >*Note: Only if your scene does not contain one yet! Also ensure **TLP_Essentials** from `Packages/tlp.udonutils/Runtime/Prefabs/TLP_Essentials.prefab` is in your scene.*
2. Add the `PickupMicrophone` prefab at `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Examples/PickupMicrophone.prefab`
3. Locate the component `PlayerAudioOverride` on the added gameobject
4. Navigate to the `Privacy Settings` section and change the `Privacy Channel Id` to any number that is not -1 to enable a private channel for this microphone
5. (Optional) Duplicate the microphone gameobject for additional microphones
6. (Optional) Change the privacy channel for each microphone to match either other zones and/or other microphones
