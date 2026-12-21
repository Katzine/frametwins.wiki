# Troubleshooting

[Home](Home) · [Getting started](Getting-started) · [Reviewing matches](Reviewing-matches)

## I only see exact copies

Open **Scan notes**. If the media tools are missing, [install both FFmpeg and ffprobe](Getting-started) and restart FrameTwins. Verify that the executables are directly inside `tools`, with any required DLLs.

## A sample contained no complete video frame

The decoder did not return a full picture at the requested time. A damaged stream or a seek near the end of a video can cause this. Try playing the file at that point. Keep the original until you have verified the footage. Exact-copy checks can still work even if a video cannot be decoded.

## These videos share only an intro or outro

Check the reported match range and play the corresponding section in each video. Choose **Ignore this pair** if the main footage differs. For a reproducible case, report the two durations, length of the opening or ending, and the time range the app matched. You do not need to post your videos.

## I changed folders and cannot delete anything

Existing results belong to the previous scan selection. Scan the new selection or restore the original folders and subfolder setting. If a file changed or was locked, close any player using it and scan again.

## Windows could not recycle a video or folder

Check Recycle Bin properties for the drive containing the item. FrameTwins checks that recycling is enabled, the drive is local and fixed, and Windows reports enough available capacity. Network paths, links, read-only items and drives without a verifiable limit may be skipped. FrameTwins never retries a failed recycle request as a permanent deletion. For skipped folders, open **Notes** in the empty-folder window.

## Where can I get help?

Ask a question in [Discussions](https://github.com/Katzine/frametwins/discussions/categories/q-a) or [report a reproducible bug](https://github.com/Katzine/frametwins/issues/new/choose). Include your app version, Windows version and any relevant error text. Remove personal paths, names and previews first. Never repeat a destructive action on important files just to submit a report.
