# Tellnova

Tellnova runs background coding agents in isolated Git worktrees so you can delegate work without disrupting your active workspace.

> [!IMPORTANT]
> Tellnova is proprietary software and is **not open source**. This repository is the public distribution, documentation, and issue-tracking hub; it does not contain the Tellnova application source code.

## Download

Download the latest desktop release from [GitHub Releases](https://github.com/MannJadwani/tellnova.app/releases/latest).

Tellnova is available for:

- Linux x64 and ARM64
- Windows x64
- macOS Intel and Apple Silicon

Release checksums are provided in `SHA256SUMS.txt` with every release.

> [!NOTE]
> GitHub automatically adds “Source code” archives to every release. Those archives contain only the files in this public distribution repository—not Tellnova's private application source.

## Installing

### Linux

Download the `.AppImage`, make it executable, and run it:

```bash
chmod +x Tellnova-*.AppImage
./Tellnova-*.AppImage
```

### Windows

Run the NSIS installer (`.exe`). SmartScreen may warn about an unrecognized app — choose **More info → Run anyway**.

### macOS — read this first

Tellnova for macOS is **not yet notarized by Apple** (notarization requires a paid Apple Developer account; it's on the roadmap). Because of that, the first launch triggers Gatekeeper with a misleading message:

> **“Tellnova” is damaged and can’t be opened. You should move it to the Trash.**

The download is **not** damaged — this is the standard macOS warning for any app that hasn't been through Apple's notarization service. To open it:

1. Open the DMG and drag **Tellnova** into **Applications** as usual.
2. Open **Terminal** (Spotlight → type “Terminal”) and run:

   ```bash
   xattr -cr /Applications/Tellnova.app
   ```

   This removes the *quarantine* flag macOS attaches to internet downloads — the flag that triggers the Gatekeeper check. It does not modify the app.

3. If it **still** says “damaged” (common on Apple Silicon, which refuses to run unsigned binaries), add a local ad-hoc signature:

   ```bash
   codesign --force --deep --sign - /Applications/Tellnova.app
   ```

4. Launch Tellnova normally. This is a one-time step per fresh install — updates delivered through Tellnova's built-in updater don't re-trigger it.

**No Terminal?** Try to open Tellnova once (it will be blocked), then go to **System Settings → Privacy & Security**, scroll down to *“Tellnova” was blocked…*, and click **Open Anyway**. Note that on recent macOS (Sequoia and later) the old right-click → Open trick no longer bypasses the check.

**Verify your download (optional):**

```bash
shasum -a 256 ~/Downloads/Tellnova-*.dmg
```

Compare the output against `SHA256SUMS.txt` on the release page.

## Feedback and support

- [Report a bug](https://github.com/MannJadwani/tellnova.app/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/MannJadwani/tellnova.app/issues/new?template=feature_request.yml)
- For security issues, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## License

Tellnova is proprietary software. See [LICENSE.md](LICENSE.md).
