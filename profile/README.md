<div align="center">

# Bangkyt

**bangkit** (Indonesian): to rise.

A camera-based home exercise companion for people recovering from a stroke, and for the family members who help them.

![Status](https://img.shields.io/badge/Status-prototype-F2A33A)
![Platform](<https://img.shields.io/badge/Android-9%2B%20(API%2028)-3DDC84?logo=android&logoColor=white>)
![Processing](https://img.shields.io/badge/Processing-on--device-0F5C63)

</div>

> Bangkyt is an exercise companion ("pendamping latihan"). It does not diagnose, assess severity or give treatment advice, and every threshold and target in it is a placeholder until a clinician reviews it.

## What we are building

A patient or caregiver props a phone up in front of the person, picks an exercise and follows large on-screen cues in Indonesian. The app reads body or hand landmarks from the camera on the phone itself, counts repetitions, and shows whether each movement is below, inside or above its target range. It also notices when the body compensates, for example a raised shoulder or a leaning trunk.

The idea we are working towards is **"Cermin"** (mirror): the person is compared with a personal reference, either their own healthy side for two-sided exercises or their own previous session, instead of a generic norm. Cermin is planned and not built yet.

Bangkyt is a prototype made for the Innovation in AIction competition.

## Repositories

| Repository                                                           | What it is                                                                                                                  |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [bangkyt-mobile](https://github.com/BangkytEcosystem/bangkyt-mobile) | The Android app, written in Flutter. Body and hand exercises, a hidden Test Mode for collecting study data, and its own CI. |
| [.github](https://github.com/BangkytEcosystem/.github)               | This organization profile.                                                                                                  |

Planned: a web dashboard where a physiotherapist can read session summaries. It has no repository yet.

## How the app works

1. The front camera streams frames to a landmark model that runs on the phone: ML Kit Pose Detection for the body (33 landmarks) or MediaPipe Hand Landmarker for a hand (21 landmarks). Only one of them runs at a time.
2. The app turns the landmarks into a joint angle or a finger measurement, counts reps against thresholds and checks for compensation.
3. The person sees large cues in Indonesian with colour and icons, so the screen is usable without sound. Voice feedback is planned.

Built with Flutter and Dart, `flutter_bloc` for state and Hive for local storage.

## Principles

- **On the device.** Camera frames are processed in memory and dropped. None are saved or sent anywhere. Only aggregated session numbers may be stored.
- **No real patient data.** The prototype is tested with healthy volunteers and synthetic data. People appear only as pseudonymous codes, never names.
- **Companion, not clinician.** No diagnosis, no severity rating, no treatment claims.
- **Made for the sofa, not the lab.** Indonesian text, large type, high contrast and big touch targets, for someone seated and often assisted by a caregiver.
