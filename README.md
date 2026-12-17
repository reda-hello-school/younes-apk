# يونس — Android APK

Thin signed wrapper around the live web app: https://reda-hello-school.github.io/younes/

Trusted Web Activity (androidbrowserhelper), package `com.reda.younes`, label «يونس`,
mascot icon, and one permission: `android.permission.INTERNET`.

## Building

The GitHub Actions workflow that builds and signs this lives in `ci/build.yml.txt`
because the automation token used to create this repository could not push files
under `.github/workflows/`. Two manual steps finish the setup:

1. Copy `ci/build.yml.txt` to `.github/workflows/build.yml`.
2. Add a repository secret named `KEYSTORE_PASS` holding the password of the
   signing keystore `signing/keystore.jks.enc` (the same keystore and password
   used for the Hello School APK).

After that, pushing to `main` (or running the workflow by hand) builds
`Younes-1.0.apk`, verifies the signature and permissions, and uploads it as a
build artifact.

## Signing identity

Same keystore as the other Reda apps, so the digital asset link already published at
https://reda-hello-school.github.io/.well-known/assetlinks.json authorises
`com.reda.younes` with the same certificate fingerprint. The wrapper therefore opens
full screen, without a browser address bar.
