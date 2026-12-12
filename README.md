# MapLab desktop releases

Public installer storage for MapLab desktop apps. Release tags are
`<app>-desktop-v<version>`. A release contains the platform installers and
update manifests for a single app.

Each application has a feed at `feeds/<app>/`. Its `release.json` points to the
current release and its update manifests link to those specific release assets:
`latest-mac.yml`, `latest-linux.yml` and `latest-linux-arm64.yml` for Electron
apps, `latest.json` for Tauri apps.
Publish the complete release before updating the app's feed.

## Signed RPMs

RPM packages are signed with MAP Lab's Linux packages key,
[`keys/linux-signing-key.asc`](keys/linux-signing-key.asc) (fingerprint
`7752 B543 F59A CA28 F244  CD1A 19C4 CD92 221B 4CA9`). To verify a download:

```sh
sudo rpm --import https://raw.githubusercontent.com/mp-lb/releases/main/keys/linux-signing-key.asc
rpm -K <app>-linux-x86_64.rpm
```
