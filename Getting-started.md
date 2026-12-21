# Getting started with FrameTwins

[Home](Home) · [Reviewing matches](Reviewing-matches) · [Troubleshooting](Troubleshooting)

## Install the portable app

1. On the [Releases page](https://github.com/Katzine/frametwins/releases/latest), choose the Windows x64 ZIP. The two archives labeled **Source code** are for building the app yourself.
2. Extract the entire ZIP into a folder. Keep all the application files together. FrameTwins needs 64-bit Windows and .NET Framework 4.8.
3. For picture matching, follow the FFmpeg steps below. Exact copies can be found without FFmpeg.
4. Open **FrameTwins.exe**. Add or drag in one or more folders, check **Include subfolders** and select **Find duplicate videos**.

The app is unsigned. Check the published SHA-256 or [inspect and build the source](https://github.com/Katzine/frametwins#build-from-source). Leave Windows security protections in place.

## Enable visual matches and previews

If `ffmpeg.exe` and `ffprobe.exe` are already on PATH, restart FrameTwins. Otherwise, get a Windows build from the [FFmpeg download page](https://ffmpeg.org/download.html#build-windows). Create a folder named `tools` next to the app, then copy the contents of the FFmpeg build’s `bin` folder into it, including any DLLs.

```text
FrameTwins/
  FrameTwins.exe
  FrameTwins.exe.config
  FrameTwins.Match.dll
  FrameTwins.Metadata.exe
  FrameTwins.Simd.dll
  tools/
    ffmpeg.exe
    ffprobe.exe
```

## Upgrading from an earlier version

Close the old app and extract the new release into its own folder. Launch **FrameTwins.exe**. FrameTwins migrates earlier settings and cached comparisons to `%LOCALAPPDATA%\FrameTwins` when that directory is available. Your saved choices and ignored pairs carry over. A scan may refresh cached results when the program version changes. Update any custom shortcuts to the new executable.

**Check the deletion settings after upgrading.** Earlier profiles keep permanent deletion selected. Turn on **Use Recycle Bin** to change the destination. Both **Use Recycle Bin** and **Confirm deletions** are on for new installations.

Continue to [Reviewing matches](Reviewing-matches).
