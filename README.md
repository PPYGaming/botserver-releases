# Bot Server releases

Public download host for the Bot Server Android app. **This repo holds no source code.**

Each release has two files:

- `BotServer-<version>.apk` - the app, signed with the Bot Server release key
- `BotServer-<version>.apk.sha256` - SHA-256 checksum of that exact APK

The app reads the newest published release, compares the tag with the installed version, and
only offers an update when the tag is newer. Before it offers Install it downloads the APK and
checks it against the `.sha256` file. If the two do not match, it refuses and deletes the file.

Requirements for a release to be picked up:

1. It must be **published**, not a draft, and not marked as a pre-release.
2. The tag must look like `v<version>`, for example `v0.4.5-beta`.
3. The APK must be signed with the same key as every earlier release. A different key cannot
   install over an existing install; Android rejects it.

Do not edit the `.sha256` file by hand. `tools/release.sh` writes it from the APK.
