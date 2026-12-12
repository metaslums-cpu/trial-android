# Trial participant check on Android

Confirms a clinical-trial participant at each visit. Written in Kotlin, targeting Android.

A selfie at check-in is matched to the enrolment photo so visits stay tied to one person.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## Going further

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

Lift whatever's useful here into your own project.
