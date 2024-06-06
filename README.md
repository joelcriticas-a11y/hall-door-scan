# Members and faces: camera gate

Watches the live camera at the registration table and reports one decision per member per cooldown window.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

- **SDK:** The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Sync Gradle in Android Studio (JDK 17).
- **Device:** Use a physical device; liveness needs a real camera.
- **Try it:** Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

## Questions

### How do I stop someone voting twice?

Keep a used flag keyed by the record id in your own store. The SDK identifies people, it does not know about votes.

### Why does it sometimes take two seconds?

The frame gap, engine time and the liveness check add up. Raise the gap if the phone gets warm.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use.

## Files

- `App.kt`
- `FaceSdk.kt`
- `GateController.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.
