# KHChat installers

Installers for KHChat on Windows, Mac and Android, one release per version (tags `windows-v<version>`, `mac-v<version>`,
`android-<build>`). The source code is not here.

Each folder is one KHChat site and holds the files its apps read to find a new version:

- `<site>/latest.json`: the desktop app's update file (Tauri's format, signed with KHChat's update key).
- `<site>/android.json`: the newest Android build, `{"build": <n>, "url": "<apk>"}`.

The apps read them from `https://raw.githubusercontent.com/kioskhut/khchat-releases/main/<site>/...`. For apps installed
before this repo existed, the site's `/download/` redirects here.

`chat-staging.kioskhut.com/android.json` still links the APK through `https://chat-staging.kioskhut.com/download/...`:
Android builds up to 398 accept no other address, and `/download/` redirects the file to its release here. Change it to the
release link once every phone has a build that accepts GitHub.
