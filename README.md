# eKYC Customer Onboarding sample for Android Kotlin

Verify new customers during digital onboarding by matching a live selfie against the ID document photo.

eKYC Customer Onboarding is a common need for teams building with Android (Kotlin). This project gives you a working base that uses the FaceOnLive SDK.

## About this use case

Digital onboarding has to prove that the person on camera is the person on the document. The live selfie is the capture and the document photo is the reference, so the match step can be added once your backend is in place.

## Highlights

- Remote account opening with a live selfie check
- Matching the selfie against the ID card or passport photo
- Blocking printed photos, screen replays and masks
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), written in Kotlin
- Includes starter Kotlin source files for the app

## Requirements

- Android Studio, current stable release
- An Android phone with a front camera
- The FaceOnLive Android AAR from its release page

## Quick start

1. Download the SDK files from [Face-Recognition-SDK-Android releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Android/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
4. Open the project in Android Studio and run it on a test device.

Tip: Keep the AAR in the `libs/` folder so the SDK stays separate from your own code.

## Project layout

```
ekyc-onboarding-android/
├── README.md
├── .gitignore
├── app/build.gradle.kts
├── app/src/main/AndroidManifest.xml
└── app/src/main/java/com/example/app/MainActivity.kt
```

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Reference: [Face-Recognition-SDK-Android on GitHub](https://github.com/FaceOnLive/Face-Recognition-SDK-Android) for the engine, and the [FaceOnLive organization](https://github.com/FaceOnLive) for other SDKs.
