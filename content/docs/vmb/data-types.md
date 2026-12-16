---
title: Data types
linkTitle: Data types
description: "Entries, values, and coordinate systems for the four types: trackers, pose, face, and VMC (raw)."
weight: 30
---

The type determines what the data means, which entries it has, and its units and coordinates. Only inputs and outputs of the same type can be connected. See [Core concepts]({{< relref "/docs/vmb/concepts" >}}).

| Type | What one frame contains | Entries | Entry set |
|---|---|---|---|
| [Trackers](#trackers) | Device poses, optionally with velocity; device class and display name | One device | Open (as many entries as there are devices) |
| [Pose](#pose) | Root node pose and the local pose of each bone | `Root` and 55 bones | Fixed |
| [Face](#face) | Facial expressions, eyes, and optionally a head pose | One value, or `Head` | Fixed |
| [VMC (raw)](#vmc-raw) | The latest raw VMC message | One message | Open |

Two general rules:

- **Missing is not zero.** An input provides only the entries it actually has. Outputs skip entries that don't exist and never send them as 0.
- **Entry timeout.** An entry that has not been updated for 1 second is no longer sent. See [Routing]({{< relref "/docs/vmb/routing#timeout" >}}).

## Trackers

The tracker type represents tracked devices in space: headsets, controllers, and trackers. Each device is one entry, and the entry name is the device's serial number.

Each entry contains:

| Content | Description |
|---|---|
| Position and rotation | Absolute pose, Unity left-handed coordinates, in meters |
| Velocity and angular velocity | Optional. If the input has no velocity, VMB does not estimate it from adjacent frames |
| Tracking state | `Ok`, `Lost`, or `Invalid` |
| Device class | `Unknown`, `Hmd`, `Controller`, `Tracker`, or `TrackingReference` |
| Display name | Optional. Shown in the UI as "serial - display name [class]" |

Key points:

- One input supports at most 256 devices. Devices beyond that are dropped.
- Devices with the same serial number in two inputs show the same name in the UI. Routing tells the inputs apart.
- VMC trackers do not carry velocity or display name. Use the VMB protocol if you need them.
- The SteamVR output (virtual trackers) does not report velocity.

## Pose

The pose type represents the motion of a humanoid model: one root node and a set of bones.

- **`Root`**: the model's root node, with an absolute pose. It determines where the model stands in space.
- **Bones**: each bone's pose is its **local pose relative to the parent bone** (mainly local rotation). The names match Unity's `HumanBodyBones`, which are also the names used by VMC.

There are 56 entries in total. The UI groups them by body part (group names are shown in English in the UI):

| Group | Bones |
|---|---|
| Torso and head | `Hips`, `Spine`, `Chest`, `UpperChest`, `Neck`, `Head`, `LeftEye`, `RightEye`, `Jaw` |
| `LeftArm` / `RightArm` | `LeftShoulder`, `LeftUpperArm`, `LeftLowerArm`, `LeftHand` (same for the right side) |
| `LeftArm` → `Fingers` → finger name | Each finger has three segments: `LeftThumbProximal`, `LeftThumbIntermediate`, `LeftThumbDistal`. `Index`, `Middle`, `Ring`, and `Little` follow the same pattern (same for the right side) |
| `LeftLeg` / `RightLeg` | `LeftUpperLeg`, `LeftLowerLeg`, `LeftFoot`, `LeftToes` (same for the right side) |

In total: `Root` is 1, the torso and head have 9 bones, and each side has 4 arm bones, 15 finger bones, and 4 leg bones.

> [!NOTE]
> When merging multiple pose inputs, the merge assumes they all use VRM-normalized bones, meaning the local rotation is the identity rotation in the T-pose. Otherwise, the merged pose will be wrong.

On a pose output, `Root` and `Hips` should preferably come from the same input. Otherwise, the body will jitter. See [Routing]({{< relref "/docs/vmb/routing" >}}).

## Face

The face type represents the expressions, eyes, and head of a face. It is based on the Unified Expressions (UE) of VRCFaceTracking. Expression entries keep the UE names (PascalCase, such as `JawOpen`), and the eyes and head are stored according to the conventions below. Each face input converts its own format into the face type, and each face output converts from the face type into its target format.

### Entries

Entries fall into three kinds: expressions, eye values, and an optional head pose. In the UI, entries are grouped by region (group names are shown in English in the UI).

**Expressions (88)**: values from 0 to 1, where 0 is the neutral state. The names match the UE enumeration. They are grouped by region; click to expand:

<details>
<summary>Brows (8)</summary>

- `BrowPinchRight`
- `BrowPinchLeft`
- `BrowLowererRight`
- `BrowLowererLeft`
- `BrowInnerUpRight`
- `BrowInnerUpLeft`
- `BrowOuterUpRight`
- `BrowOuterUpLeft`

</details>

<details>
<summary>Eyes (expressions) (4)</summary>

- `EyeSquintRight`
- `EyeSquintLeft`
- `EyeWideRight`
- `EyeWideLeft`

</details>

<details>
<summary>Nose (6)</summary>

- `NasalDilationRight`
- `NasalDilationLeft`
- `NasalConstrictRight`
- `NasalConstrictLeft`
- `NoseSneerRight`
- `NoseSneerLeft`

</details>

<details>
<summary>Cheeks (6)</summary>

- `CheekSquintRight`
- `CheekSquintLeft`
- `CheekPuffRight`
- `CheekPuffLeft`
- `CheekSuckRight`
- `CheekSuckLeft`

</details>

<details>
<summary>Jaw (7)</summary>

- `JawOpen`
- `JawRight`
- `JawLeft`
- `JawForward`
- `JawBackward`
- `JawClench`
- `JawMandibleRaise`

</details>

<details>
<summary>Mouth (41)</summary>

- `MouthClosed`
- `LipSuckUpperRight`
- `LipSuckUpperLeft`
- `LipSuckLowerRight`
- `LipSuckLowerLeft`
- `LipSuckCornerRight`
- `LipSuckCornerLeft`
- `LipFunnelUpperRight`
- `LipFunnelUpperLeft`
- `LipFunnelLowerRight`
- `LipFunnelLowerLeft`
- `LipPuckerUpperRight`
- `LipPuckerUpperLeft`
- `LipPuckerLowerRight`
- `LipPuckerLowerLeft`
- `MouthUpperUpRight`
- `MouthUpperUpLeft`
- `MouthUpperDeepenRight`
- `MouthUpperDeepenLeft`
- `MouthLowerDownRight`
- `MouthLowerDownLeft`
- `MouthUpperRight`
- `MouthUpperLeft`
- `MouthLowerRight`
- `MouthLowerLeft`
- `MouthCornerPullRight`
- `MouthCornerPullLeft`
- `MouthCornerSlantRight`
- `MouthCornerSlantLeft`
- `MouthFrownRight`
- `MouthFrownLeft`
- `MouthStretchRight`
- `MouthStretchLeft`
- `MouthDimpleRight`
- `MouthDimpleLeft`
- `MouthRaiserUpper`
- `MouthRaiserLower`
- `MouthPressRight`
- `MouthPressLeft`
- `MouthTightenerRight`
- `MouthTightenerLeft`

</details>

<details>
<summary>Tongue (12)</summary>

- `TongueOut`
- `TongueUp`
- `TongueDown`
- `TongueRight`
- `TongueLeft`
- `TongueRoll`
- `TongueBendDown`
- `TongueCurlUp`
- `TongueSquish`
- `TongueFlat`
- `TongueTwistRight`
- `TongueTwistLeft`

</details>

<details>
<summary>Throat (2)</summary>

- `SoftPalateClose`
- `ThroatSwallow`

</details>

<details>
<summary>Neck (2)</summary>

- `NeckFlexRight`
- `NeckFlexLeft`

</details>

**Eye values** (in the Eyes group):

| Entry | Value | Description |
|---|---|---|
| `EyeLeftX`, `EyeLeftY`, `EyeRightX`, `EyeRightY` | Tangent of an angle, not limited to ±1 | Gaze direction. See below |
| `EyeClosedLeft`, `EyeClosedRight` | 0 to 1, where 0 is open | Degree of eye closure |
| `PupilLeft`, `PupilRight` | −1 to 1, where 0 is normal size | Normalized pupil size; positive means dilated |
| `PupilDiameterLeft`, `PupilDiameterRight` | Millimeters | Optional. Absent when the input provides only normalized values |

**Head** (`Head` group):

| Entry | Value | Description |
|---|---|---|
| `Head` | Pose (position and rotation) | Optional. Offset of the head from the tracking neutral position. Unity left-handed coordinates, in meters |

### Eye gaze: tan convention

`EyeLeftX/Y` and `EyeRightX/Y` store the **tangent** of the gaze angles (consistent with VRCFT's `Gaze`):

- `X = tan(yaw)`, positive to the right.
- `Y = tan(pitch)`, positive upward.
- ±1 corresponds to ±45°. Values are not limited to ±1. For example, `X = 0.5` is about 26.6° to the right.

### EyeClosed

`EyeClosedLeft/Right` equals 1 − VRCFT's `Openness`, so 0 is always the natural state (open).

### Pupil

`PupilLeft/Right` is the normalized pupil size, where 0 is normal and the range is −1 to 1. `PupilDiameterLeft/Right` is in millimeters and is present only when the input actually provides a diameter.

### Head

`Head` is the head pose given by camera-based face tracking. It comes from the same tracking as the expressions, so it belongs to the face type. It is the offset of the head from the tracking neutral position. This is different from the absolute headset pose in the room (tracker type), so do not mix them up.

Not every face output accepts `Head`. For example, VMC face does not: in VMC, the head is the `Head` bone of the pose. On the Routing page, the cell for an entry that an output does not accept is disabled.

### Values not stored

The following values can be derived from existing entries, so VMB does not store them. Outputs that need them calculate them: the one-directional `EyeLook*` weights, `EyeDilation*`, `EyeConstrict*`, and the simplified expressions of `UnifiedSimpleExpressions`.

When an output combines several UE expressions into one target value, it uses only the ones that exist. If all of them are missing, that value is not output.

## VMC (raw)

The VMC (raw) type stores **raw VMC messages**. It is used for pass-through between VMC endpoints. Even messages that VMB does not understand (such as camera messages) can be forwarded unchanged.

- The entry name is `address|first string argument`, for example `/VMC/Ext/Bone/Pos|Hips`. If the first parameter is not a string, only the address is used.
- In the UI, entries are grouped by address, with the `/VMC/Ext/` prefix removed.
- Each key stores only its latest message, up to 2048 keys.
- Control messages that appear in every frame (`OK`, `T`, `Blend/Apply`) are not stored. The transmitter generates them.

This type can be attached to the same transmitter as a VMC pose output to implement "pass-through and replace a few bones." See [Routing]({{< relref "/docs/vmb/routing#example-pass-through-and-replace-a-few-bones" >}}).

## Coordinate systems

| System | Handedness | Up | Forward | Unit |
|---|---|---|---|---|
| OpenVR / SteamVR | Right-handed | +Y | −Z | Meters |
| VMC / VMB (Unity) | Left-handed | +Y | +Z | Meters |

- VMB uses **Unity left-handed coordinates** internally, because most of its data comes from VMC.
- Conversion happens only at the input and output boundaries. For example, the SteamVR input converts OpenVR positions, rotations, and velocities into Unity left-handed coordinates.
- Rotations are quaternions. In the VMB protocol, the parameter order is `x y z w`.
- In the UI, the current values are shown as follows: poses show bone Euler angles (in degrees), and trackers and `Root` show position (in meters).
- The protocol has no concept of "space." There is currently no calibration feature for aligning trackers from multiple sources into one space.
