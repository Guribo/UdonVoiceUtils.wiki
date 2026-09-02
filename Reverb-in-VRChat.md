# Reverb In VRChat (Archived)

> **⚠ ARCHIVED** — These test results were performed on **VRChat Build 1102** (circa 2019).
> Reverb behavior may have changed in newer SDK/VRChat versions. Current package version: **v7.0.0** on **Unity 2022.3.22f1**.
> This page is kept for historical reference. If you have updated test results, please contribute.

## Test Results

*In case these results are outdated/wrong at some point please let me know so that I can update them accordingly.*

> - All tests were performed in-game on the same PC with multiple instances
> - VRChat Build 1102

| Case | Reverb own voice | Reverb other voices | Reverb Audio Source |Reverb Menu audio| Reverb AVPro Audio | **No**tes |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Additional Camera in the scene with AudioListener and AudioReverbFilter|**No**|**Yes**|**Yes**|**Yes**|**Yes**|Camera is not used as reference camera. The AudioReverbFilter prevents VRChat from removing the AudioListener as the AudioReverbFilter depends on it ;)<br><br>Reverb is applied independent of which gameobject the camera gameobject is attached to.<br><br>Non-Spatialized Audio Source ignores settings `Bypass Effects`, `Bypass Listener Effects` and `Bypass Reverb Zones` on the Audio Sources (combinations with spatialization untested).|
|ReverbZone| **No** | **No** | Spatialized: **Yes**<br> Non-Spatialized: **No**<br> Spatialized + VRCSpatialAudioSource: **No** |**Yes**|Spatialized: **No**<br> Non-Spatialized: **Yes** (Sounds 100% 2D !?)<br> Spatialized + VRCSpatialAudioSource: **No**|Non-Spatialized Audio Source respects one or all of`Bypass Effects`, `Bypass Listener Effects` and `Bypass Reverb Zones` (individual options or combinations with spatialization untested)|
|ReverbFilter on Audio Source|-|-| **Yes** |-|**No** (Audio turns 2D without falloff !?)| Camera in the scene with AudioListener and AudioReverbFilter can be added on top of that.<br><br>Adding ReverbZone on top seems to have no effect.|
