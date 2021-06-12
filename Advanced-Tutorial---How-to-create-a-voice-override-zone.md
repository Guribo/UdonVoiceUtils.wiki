# Overview

In this tutorial you will learn how to 
1. add BetterPlayerAudio to your world
2. create a trigger for the voice override zone
3. add the BetterPlayerAudioOverride to the zone
4. make the zone affect all players in the zone

# Demo

Try it yourself: https://vrch.at/straw-vimesscruffy-38abc

![Video demo](Advanced_Tutorial_1/zonedemo.mp4)  
![music](Advanced_Tutorial_1/music.png)

# 1. Add BetterPlayerAudio to your world

1. After importing the unity package locate the BetterPlayerAudioController prefab in the content browser  
   <br>
   ![01](Advanced_Tutorial_1/01.png)  
   
2. Drag and drop it into your scene hierarchy  
   <br>
   > *Note: It does not matter which gameobject it is attached to, all that matters is that it is in the scene, active and enabled.*  
   ![02](Advanced_Tutorial_1/02.png)  

# 2. Create a trigger for the voice override zone
1. Create a new gameobject for the voice override zone, add a collider component and set it to trigger  
   <br>
   ![03](Advanced_Tutorial_1/03.png)
   > *Note: for demonstration purposes I used an example trigger from the VRChat example scene as it is already set up with a visible mesh, usually you would not add a Mesh Renderer as you don't want to see the trigger in the game.*
   
2. Position it close to the ground so that all players walking around can be in contact with it.
   > *Note: The player collider is a small sphere that is close to the ground. This means that when players are jumping it can happen that they jump above the trigger and thus temporarily leave the zone.
   >  The easiest solutions to prevent this are to reduce the jumping height or increase the trigger height.*
   <br>
   
# 3. Add the BetterPlayerAudioOverride to the zone
1. Add an UdonBehaviour component to the trigger gameobject  
   <br>
   ![04](Advanced_Tutorial_1/04.png)  
   
2. Select the program source called `BetterPlayerAudioOverride`     
   <br>
   ![05](Advanced_Tutorial_1/05.png)  
   ![06](Advanced_Tutorial_1/06.png)  
   
3. The UdonBehaviour should look like this now *(or similar depending on which editor you use)*:  
   <br>
   ![07](Advanced_Tutorial_1/07.png)  
   
4. Adjust the settings to your liking (e.g. increase the `Voice Distance Far` to 200 m)  
   <br>
   ![08](Advanced_Tutorial_1/08.png)
   > *Note: Hover with the cursor above the option names to get additional information.*

# 4. Make the zone affect all players in the zone
1. Create a new UdonSharpBehaviour (call it e.g. `VoiceOverrideZone`)  
   <br>
   ![09](Advanced_Tutorial_1/09.png)  
   ![10](Advanced_Tutorial_1/10.png)  
   ![11](Advanced_Tutorial_1/11.png)  
   
2. Add another UdonBehaviour to your gameobject and assign the VoiceOverrideZone program (see previous steps)  
   <br>
   ![13](Advanced_Tutorial_1/13.png)

   > *Hint: You can also add the VoiceOverrideZone.cs directly and afterwards you can press the button `Convert to UdonBehaviour`<br><br>
   > ![12](Advanced_Tutorial_1/12.png)
   
3. Open the `VoiceOverrideZone.cs` file in your favorite IDE (or Text editor if you don't have one)
4. (Optional) Add a namespace to keep things organized and delete the start method
   ````c#
   using UdonSharp;
   using UnityEngine;
   using VRC.SDKBase;
   using VRC.Udon;
   
   namespace Guribo.UdonBetterAudio.Tutorials.VoiceOverrideZone
   {
       public class VoiceOverrideZone : UdonSharpBehaviour
       {

       }
   }
   ````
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

6. Add a public variable of type `BetterPlayerAudioOverride` to be able to add/remove players to/from it as well as a reference to the `BetterPlayerAudio` controller
   <br>
   ````c#
   using Guribo.UdonBetterAudio.Scripts;
   ...
   
   namespace Guribo.UdonBetterAudio.Tutorials.VoiceOverrideZone
   {
      public class VoiceOverrideZone : UdonSharpBehaviour
      {
         public BetterPlayerAudioOverride playerAudioOverride;
         public BetterPlayerAudio playerAudio;
         ...
   ````
   
7. Now add each entering player to the override and refresh it on the `BetterPlayerAudio` controller
   > *Note: Use Utilities.IsValid(...) to make sure the objects you are dealing with are not null and are not pending destruction by unity during world leaving.
   > Not doing this can lead to unexpected behaviours when objects get disabled or destroyed.*
   ````c#
   public override void OnPlayerTriggerEnter(VRCPlayerApi player)
   {
       if (!Utilities.IsValid(playerAudioOverride) // do nothing for invalid players
           || Networking.LocalPlayer == player // or when the player was the local player
           || !Utilities.IsValid(playerAudioOverride) // or when the required components are invalid
           || !Utilities.IsValid(playerAudio))
       {
           return;
       }

       // add the player to the override
       playerAudioOverride.AffectPlayer(player);
       
       // have the controller affect all players that are currently added to the override
       playerAudio.OverridePlayerSettings(playerAudioOverride);
   }
   ````

8. Do the opposite for leaving players

   ````c#
   public override void OnPlayerTriggerExit(VRCPlayerApi player)
   {
       if (!Utilities.IsValid(playerAudioOverride) // do nothing for invalid players
           || Networking.LocalPlayer == player // or when the player was the local player
           || !Utilities.IsValid(playerAudioOverride) // or when the required components are invalid
           || !Utilities.IsValid(playerAudio))
       {
           return;
       }

       // remove player from the override
       playerAudioOverride.RemoveAffectedPlayer(player);
       
       // make the controller apply default settings to the player again
       playerAudio.ClearPlayerOverride(player.playerId);
   }
   ````
   
9. The final script looks now like this:
   ````c#
   using Guribo.UdonBetterAudio.Scripts;
   using UdonSharp;
   using UnityEngine;
   using VRC.SDKBase;
   using VRC.Udon;
   
   namespace Guribo.UdonBetterAudio.Tutorials.VoiceOverrideZone
   {
       public class VoiceOverrideZone : UdonSharpBehaviour
       {
           public BetterPlayerAudioOverride playerAudioOverride;
           public BetterPlayerAudio playerAudio;
   
           public override void OnPlayerTriggerEnter(VRCPlayerApi player)
           {
               if (!Utilities.IsValid(playerAudioOverride) // do nothing for invalid players
                   || Networking.LocalPlayer == player // or when the player was the local player
                   || !Utilities.IsValid(playerAudioOverride) // or when the required components are invalid
                   || !Utilities.IsValid(playerAudio))
               {
                   return;
               }
   
               // add the player to the override
               playerAudioOverride.AffectPlayer(player);
               
               // have the controller affect all players that are currently added to the override
               playerAudio.OverridePlayerSettings(playerAudioOverride);
           }
   
           public override void OnPlayerTriggerExit(VRCPlayerApi player)
           {
               if (!Utilities.IsValid(playerAudioOverride) // do nothing for invalid players
                   || Networking.LocalPlayer == player // or when the player was the local player
                   || !Utilities.IsValid(playerAudioOverride) // or when the required components are invalid
                   || !Utilities.IsValid(playerAudio))
               {
                   return;
               }
   
               // remove player from the override
               playerAudioOverride.RemoveAffectedPlayer(player);
               
               // make the controller apply default settings to the player again
               playerAudio.ClearPlayerOverride(player.playerId);
           }
       }
   }
   ````
   
10. Finally assign both the `playerAudioOverride` and the `playerAudio` field  
    <br>
    ![final](Advanced_Tutorial_1/final.gif)
    

   
   
   
