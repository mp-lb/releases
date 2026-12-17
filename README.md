# MapLab desktop releases

Public installer storage for MapLab desktop apps. Release tags are
`<app>-desktop-v<version>`. A release contains the platform installers and
update manifests for a single app.

Each application has a feed at `feeds/<app>/`. Its `release.json` points to the
current release and its update manifests link to those specific release assets:
`latest-mac.yml`, `latest-linux.yml` and `latest-linux-arm64.yml` for Electron
apps, `latest.json` for Tauri apps.
Publish the complete release before updating the app's feed.

## Install on Linux

Follow the [Linux installation and verification guide](https://mplb.dev/linux.html)
for RPM, DEB and AppImage on x64 and ARM64.

MAP Lab signs RPMs with [this public key](keys/linux-signing-key.asc).
Compare its full fingerprint before importing it.

```text
7752 B543 F59A CA28 F244 CD1A 19C4 CD92 221B 4CA9
```

Importing the key grants system-wide trust to packages signed by MAP Lab.
Only import it if you accept that. If an update reports `NOKEY`, cancel the
prompt and follow the guide. Stop if the signature or digest check fails.
