# Mangayomi Glitch AppImage mirror (unofficial)

Gear Lever auto-update feed for the Linux AppImage of **Mangayomi Glitch**.
Upstream publishes on <https://mangayomi-99c143.espr.page/> (`latest.json`), with no Gear Lever-compatible update source (no GitHub releases, no zsync/static URL).

A GitHub Actions cron polls `latest.json`; when a new Linux AppImage appears it is mirrored into a GitHub Release (tag `v<version>`, asset `MangayomiGlitch-x86_64.AppImage`).

## Gear Lever setup

```sh
# Static URL update manager: no GitHub API calls (no unauthenticated rate limit),
# compares content-length of the redirecting latest/download URL with the local file.
flatpak run it.mijorus.gearlever --set-update-source /home/Miriam/AppImages/mangayomi_glitch.appimage \
  --manager StaticFileUpdater \
  "url=https://github.com/HaYanJongSeong/mangayomi-glitch-appimage/releases/latest/download/MangayomiGlitch-x86_64.AppImage"
```

After a Gear Lever update the desktop file is rewritten (`env … file file`, version key dropped, conf name randomized). Repair: `tools/mangayomi-gtk3-immodules/fix-after-gearlever-update.sh`.

Notes:
- The AppImage is unmodified upstream; verify the source site for authenticity.
- Works around nothing else (IME fix for the bundled Ubuntu GTK immodules is local, see the `appimage-gtk3-ime-immodules` note).
