# KidPilot Learning Public

KidPilot Learning Public is a standalone offline Flutter Android app for children to practise English, Hindi, Gujarati, maths, and animal-science lessons.

The public app lives in `apps/mobile_flutter` and uses bundled lesson JSON only. The private family/admin materials from the original clone were moved to `E:\KidPilotPublic_private_archive` so this folder can stay focused on the public app.

## Download

The Android APK can be published from the GitHub Releases page of this repository.

Parents and schools should download only from the official GitHub release link shared by the publisher. Android may show an "unknown app" warning for APKs installed outside Google Play; this is normal for direct APK distribution.

## Features

- Offline lessons for English, Hindi, Gujarati, maths, and animal science
- Grade-wise learning flow for Grades 1 to 4
- Speech prompts with Indian language support where voice data is available on the device
- Optional speaking practice through Android speech recognition
- No login, ads, subscriptions, Firebase, or server sync in the public build
- Built-in lesson library only

## Copyright

© 2026 Amrutlal Patel. All rights reserved.
This app was developed with assistance from OpenAI Codex.
Unauthorized commercial resale is prohibited.

## Public Release Files

- `GITHUB_RELEASE_GUIDE.md`: how to publish the APK on GitHub
- `INSTALL_ANDROID_APK.md`: parent/school installation guide
- `RELEASE_NOTES_v1.0.0.md`: release description for GitHub
- `PRIVACY_POLICY.md`: privacy policy text
- `LICENSE.txt`: copyright and resale terms
- `release/github/v1.0.0/`: local release package after preparation

## Check the App

```powershell
cd E:\KidPilotPublic\apps\mobile_flutter
C:\src\flutter\bin\flutter.bat pub get
C:\src\flutter\bin\flutter.bat analyze
C:\src\flutter\bin\flutter.bat test
```
