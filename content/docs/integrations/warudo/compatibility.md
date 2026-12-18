---
title: "Face tracking compatibility"
description: "Tested VRChat face tracking setups, activation parameters and gaze settings for Warudo."
weight: 20
---

| Creator | Native | VRCFT | Animator parameters |
|---|:---:|:---:|---|
| [Hash](https://hashedits.booth.pm) | ✅ | ⚪ | `EyeTrackingActive = 1`, `LipTrackingActive = 1` |
| [Fermata](https://fermat.booth.pm) | ✅ | ✅ | If gaze stays fixed, set `FermataNative/GazeStrength = 1` |
| [Mustar](https://mustarlabs.booth.pm) | ✅ | ✅ | — |
| [Triturbo](https://triturbo.booth.pm) | ⚪ | ✅ | — |
| [Smoke-y](https://smoke-y.booth.pm) | ⚪ | ⚪ | — |

✅ Passed · ❌ Failed · ⚪ Untested

For an example of setting Animator parameters, see the [blueprint walkthrough]({{< relref "/tutorials/vrchat-face-warudo#animator-parameters" >}}).

For Mustar, enable **Eye Bone Tracking** in [Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}}).
