# Performance (Archived)

> **⚠ ARCHIVED** — This page contains historical data from **v0.7_beta** with **Unity 2018** and **VRChat Build 1102**.
> Current version is **v7.0.0** on **Unity 2022.3.22f1**. Numbers are indicative only and do not reflect current performance.
> This page is kept for historical reference. If you have fresh benchmark data, please contribute.

* Tested with version **v0.7_beta**
* Tested on VRChat based on Unity 2018 
* Configured with the update rate on the PlayerAudioController component set to 1
  - *guarantees that exactly 1 player is updated for each rendered frame*

| Player count | avg. UDON CPU time | CPU | clockspeed |
|:---:|:---:|:---:|:---:|
|1|~0.1 ms| AMD Ryzen R9 3900X|~4.3 Ghz|
|~60|~0.4 ms|AMD Ryzen R9 3900X|~4.3 Ghz|
|~80|~0.5 ms|AMD Ryzen R9 3900X|~4.3 Ghz|
