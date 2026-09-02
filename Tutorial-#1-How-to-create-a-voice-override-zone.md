# Note
> **IMPORTANT: this is an example to show of how to create custom scripts that interact with a `PlayerAudioOverride`.**
>
> **You do not need to recreate it to have override zones. A working prefab you can use is already included in the Unity package!**

**Prerequisites:** VRChat World SDK 3.10.3+ and UdonVoiceUtils 7.0.0+
---

# Overview

This tutorial is an example for creating new, custom behaviours that use UdonVoiceUtils functionality.

In this tutorial you will learn how to 
1. add PlayerAudioController to your world
2. create a trigger for the voice override zone
3. add the PlayerAudioOverride to the zone
4. make the zone affect all players in the zone

# Demo

[Video Demo](https://youtu.be/LwmO3u5kBk0)  
![music](Advanced_Tutorial_1/music.png)

# 1. Add PlayerAudioController to your world

1. First, ensure **TLP_Essentials** is in your scene. Locate it at:  
   `Packages/tlp.udonutils/Runtime/Prefabs/TLP_Essentials.prefab`  
   Drag it into your scene hierarchy if not already present.  
   > *Note: This prefab is required for UdonVoiceUtils to function.*

2. Locate the **TLP_PlayerAudioController** prefab at:  
   `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Core/TLP_PlayerAudioController.prefab`  
   Drag it into your scene hierarchy.  
   > *Note: Alternatively use **TLP_PlayerAudioCompleteWithUi** at `Packages/tlp.udonvoiceutils/Runtime/Prefabs/TLP_PlayerAudioCompleteWithUi.prefab` if you want the settings menu included.*  
   > *It does not matter which gameobject it is attached to, all that matters is that it is in the scene, active and enabled.*

# 2. Create a trigger for the voice override zone
1. Create a new gameobject for the voice override zone, add a collider component and set it to trigger  
   <br>
   ![03](Advanced_Tutorial_1/03.png)
   > *Note: for demonstration purposes I used an example trigger from the VRChat example scene as it is already set up with a visible mesh, usually you would not add a Mesh Renderer as you don't want to see the trigger in the game.*
   
2. Position it close to the ground so that all players walking around can be in contact with it.
   > *Note: The player collider is a small sphere that is close to the ground. This means that when players are jumping it can happen that they jump above the trigger and thus temporarily leave the zone.
   >  The easiest solutions to prevent this are to reduce the jumping height or increase the trigger height.*
   <br>
   
# 3. Add the PlayerAudioOverride to the zone
1. Add an UdonBehaviour component to the trigger gameobject  
   <br>
   ![04](Advanced_Tutorial_1/04.png)  
   
2. Select the program source called `PlayerAudioOverride`     
   <br>
   ![05](Advanced_Tutorial_1/05.png)  
   ![06](Advanced_Tutorial_1/06.png)  
   
3. The UdonBehaviour should look like this now *(or similar depending on which editor you use)*:  
   <br>
   ![07](Advanced_Tutorial_1/07.png)  
   
4. Adjust the settings to your liking (e.g. increase the `Voice Distance Far` to 200 m — note: increasing far range may require reducing voice gain to prevent clipping)  
   <br>
   ![08](Advanced_Tutorial_1/08.png)
   > *Note: Hover with the cursor above the option names to get additional information.*

   > *Note: `PlayerAudioOverride` requires a `PlayerSet` reference. Typically, `PlayerSet` is placed on a child GameObject of the audio override. For the standard setup pattern, refer to the included example prefabs (e.g. `VoiceOverrideTriggerZone` or `VoiceOverrideRoom` in `Packages/tlp.udonvoiceutils/Runtime/Prefabs/Examples/`). When testing with ClientSim, one expected error about `AudioListener` may appear in the console — this is normal and can be ignored.*

# 4. Make the zone affect all players in the zone
1. Create a new UdonSharpBehaviour (call it e.g. `VoiceOverrideZone`)  
   <br>
   ![09](Advanced_Tutorial_1/09.png)  
   ![10](Advanced_Tutorial_1/10.png)  
   ![11](Advanced_Tutorial_1/11.png)  
   
2. Add another UdonBehaviour to your gameobject and assign the VoiceOverrideZone program (see previous steps)  
   <br>
   ![13](Advanced_Tutorial_1/13.png)

   > *Hint: You can also add the VoiceOverrideZone.cs directly and afterwards you can press the button `Convert to UdonBehaviour`*<br><br>
   > ![12](Advanced_Tutorial_1/12.png)
   
3. Open the `VoiceOverrideZone.cs` file in your favorite IDE (or Text editor if you don't have one)
4. (Optional) Add a namespace to keep things organized and delete the start method
   ````c#
   using UdonSharp;
   using UnityEngine;
   using VRC.SDKBase;
   
   namespace MyProject.VoiceOverrideZone
   {
       public class VoiceOverrideZone : UdonSharpBehaviour
       {

       }
   }
   ````
   > *Note: If you are using a custom assembly definition (`.asmdef`) for your project, make sure to reference the UdonVoiceUtils assembly definitions so the `PlayerAudioOverride` type is accessible.*
5. Add the Trigger enter and trigger exit methods to receive these event when any player starts/stops intersecting the trigger of the zone
   <br>
   ````c#
   public class VoiceOverrideZone : UdonSharpBehaviour
   {
       public override void OnPlayerTriggerEnter(VRCPlayerApi player)
       {
       }

       public override void OnPlayerTriggerExit(VRCPlayerApi player)
       {
       }
   }
   ````

6. Add a public variable of type `PlayerAudioOverride` to be able to add/remove players to/from it.
   <br>
   ````c#
   using TLP.UdonVoiceUtils.Runtime.Core.PlayerAudio;
   ...
   
   namespace MyProject.VoiceOverrideZone
   {
      public class VoiceOverrideZone : UdonSharpBehaviour
      {
         public PlayerAudioOverride PlayerAudioOverride;
         ...
   ````
   
7. Now add each entering player to the override
   > *Note: Use Utilities.IsValid(...) to make sure the objects you are dealing with are not null and are not pending destruction by unity during world leaving.
   > Not doing this can lead to unexpected behaviours when objects get disabled or destroyed.*
   ````c#
   public override void OnPlayerTriggerEnter(VRCPlayerApi player)
   {
       if (!Utilities.IsValid(player) // do nothing for invalid players
           || !Utilities.IsValid(PlayerAudioOverride)) // or when the required components are invalid)
       {
           return;
       }
   
       // add the player to the override (returns true if successful)
       PlayerAudioOverride._AddPlayer(player);
   }
   ````

8. Do the opposite for leaving players

   ````c#
   public override void OnPlayerTriggerExit(VRCPlayerApi player)
   {
       if (!Utilities.IsValid(player) // do nothing for invalid players
           || !Utilities.IsValid(PlayerAudioOverride)) // or when the required components are invalid
       {
           return;
       }
   
       // remove player from the override (returns true if successful)
       PlayerAudioOverride._RemovePlayer(player);
   }
   ````
   
9. The final script looks now like this:
   ````c#
   using UdonSharp;
   using UnityEngine;
   using VRC.SDKBase;
   using TLP.UdonVoiceUtils.Runtime.Core.PlayerAudio;
    
   namespace MyProject.VoiceOverrideZone
   {
       public class VoiceOverrideZone : UdonSharpBehaviour
       {
           public PlayerAudioOverride PlayerAudioOverride;
   
           public override void OnPlayerTriggerEnter(VRCPlayerApi player)
           {
               if (!Utilities.IsValid(player) // do nothing for invalid players
                   || !Utilities.IsValid(PlayerAudioOverride)) // or when the required components are invalid)
               {
                   return;
               }
   
               // add the player to the override (returns true if successful)
               PlayerAudioOverride._AddPlayer(player);
           }
   
           public override void OnPlayerTriggerExit(VRCPlayerApi player)
           {
               if (!Utilities.IsValid(player) // do nothing for invalid players
                   || !Utilities.IsValid(PlayerAudioOverride)) // or when the required components are invalid
               {
                   return;
               }
   
               // remove player from the override (returns true if successful)
               PlayerAudioOverride._RemovePlayer(player);
           }
       }
   }
   ````
   
10. Finally assign the `PlayerAudioOverride` field to the PlayerAudioOverride component on your zone  
    <br>
    ![final](Advanced_Tutorial_1/final.gif)
    

   
   
   
