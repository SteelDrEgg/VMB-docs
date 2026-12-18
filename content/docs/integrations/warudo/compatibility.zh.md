---
title: "面捕兼容性"
description: "查询 Warudo 中实测的 VRChat 面捕方案、激活参数和视线设置。"
weight: 20
---

| 作者 | 原生 | VRCFT | 动画参数 |
|---|:---:|:---:|---|
| [Hash](https://hashedits.booth.pm) | ✅ | ⚪ | `EyeTrackingActive = 1`、`LipTrackingActive = 1` |
| [Fermata](https://fermat.booth.pm) | ✅ | ✅ | 视线不动时设置 `FermataNative/GazeStrength = 1` |
| [Mustar](https://mustarlabs.booth.pm) | ✅ | ✅ | — |
| [Triturbo](https://triturbo.booth.pm) | ⚪ | ✅ | — |
| [Smoke-y](https://smoke-y.booth.pm) | ⚪ | ⚪ | — |

✅ 通过　❌ 未通过　⚪ 未测试

需要设置动画参数时，可参考 [蓝图示例]({{< relref "/tutorials/vrchat-face-warudo#animator-parameters" >}})。

Mustar 需要在 [Face Tracking]({{< relref "/docs/integrations/warudo/face-tracking" >}}) 中开启 **Eye Bone Tracking**。
