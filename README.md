# REMED Releases

Official Android APK releases for **REMED**.

> [!NOTE]
> Releases in this repository are built, signed, and published automatically by the upstream REMED Android repository's CI pipeline.

## Download & Install

1. Go to the [Latest Release](https://github.com/bayt-me/remed-releases/releases/latest) (or browse [all releases](https://github.com/bayt-me/remed-releases/releases)).
2. Download the `.apk` file (and optionally `SHA256SUMS.txt`) from the **Assets** section.
3. Transfer the APK to your Android device (or download it directly on the device) and open it to install.
   - If prompted, allow your browser or file manager to **Install unknown apps** in Android settings.

## Verify Checksum (Optional)

Before installing, you can verify the integrity of the downloaded APK using `SHA256SUMS.txt` from the release assets.

### Linux

```bash
sha256sum -c SHA256SUMS.txt
```

### macOS

```bash
shasum -a 256 -c SHA256SUMS.txt
```

### Windows (PowerShell)

```powershell
Get-FileHash .\<apk-filename>.apk -Algorithm SHA256
```

Compare the output hash against the corresponding entry in `SHA256SUMS.txt`.

## Reporting Issues & Feedback

Found a bug or have feedback? Please [open an issue](https://github.com/bayt-me/remed-releases/issues/new/choose) and include the release version you are running.
