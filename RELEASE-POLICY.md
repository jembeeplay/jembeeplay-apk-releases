# JEMBEE PLAY APK Releases

Official public release-asset repository for signed JEMBEE PLAY Android APKs.

## Platforms
- Android Mobile: `in.jembeeplay.mobile`
- Android TV / Google TV: `in.jembeeplay.tv`

## Release architecture
- APK binaries are attached to GitHub Releases; they are never committed into Git history.
- Firestore is the source of truth for active release metadata: platform, versionName, versionCode, minimum supported version, SHA-256, file size, public download URL, release notes, and normal/mandatory update policy.
- APK binaries must not be stored in Firebase Storage or Google Drive.
- A GitHub Release alone does not activate an app update. The matching metadata must be verified and activated in Firestore by the authenticated admin workflow.

## Security and release rules
- Publish only production-signed APKs built from the approved `main` branch.
- Verify package ID, production signing certificate, versionName, and monotonically increasing versionCode before publishing.
- Never publish debug builds, keystores, signing keys, passwords, service-account files, or other secrets.
- Test installation and update behavior on physical Android Mobile and Android TV devices before activation.

## Asset naming
- `jembee-play-mobile-<versionName>-<versionCode>.apk`
- `jembee-play-tv-<versionName>-<versionCode>.apk`

## Release checklist
- [ ] Build from approved `main` commit.
- [ ] Verify package ID, version, versionCode, and production signing certificate.
- [ ] Install and smoke-test on a physical device.
- [ ] Calculate SHA-256 from final APK bytes and record file size.
- [ ] Attach APK to a GitHub Release.
- [ ] Verify anonymous public download and checksum.
- [ ] Activate matching release metadata and update policy in Firestore.

No APK has been published yet.
