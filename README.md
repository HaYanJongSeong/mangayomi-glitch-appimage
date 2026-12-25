# Mangayomi Glitch AppImage mirror (unofficial)

Gear Lever auto-update feed for the Linux AppImage of **Mangayomi Glitch**.
Upstream publishes on <https://mangayomi-99c143.espr.page/> (`latest.json`), with no Gear Lever-compatible update source (no GitHub releases, no zsync/static URL).

A GitHub Actions cron polls `latest.json`; when a new Linux AppImage appears it is mirrored into a GitHub Release (tag `v<version>`, asset `MangayomiGlitch-x86_64.AppImage`).

## Gear Lever setup

```sh
flatpak run it.mijorus.gearlever --set-update-source /home/Miriam/AppImages/mangayomi_glitch.appimage \
  --manager GithubUpdater \
  repo=HaYanJongSeong/mangayomi-glitch-appimage \
  repo_filename=MangayomiGlitch-x86_64.AppImage \
  allow_prereleases=false
```

Notes:
- The AppImage is unmodified upstream; verify the source site for authenticity.
- Works around nothing else (IME fix for the bundled Ubuntu GTK immodules is local, see the `appimage-gtk3-ime-immodules` note).
