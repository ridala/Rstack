# Agent instructions

## Temporary files on this Mac

For any files you generate outside the repository, use `/Volumes/DiskMac/OR LAB/Dev/TEMP/<repo>/<task>/`.
Use the checkout folder name for `<repo>` and create a separate folder for each task.
This includes build outputs, caches, generated images, screenshots, recordings, test artifacts, logs and scratch files.

Quote paths in shell commands. For each command, point `TMPDIR`, `TMP` and `TEMP` at the task folder.
Use tool-specific output and cache settings to direct files there too. If DiskMac is unavailable
or a tool requires internal storage for these files, ask before using the Mac's internal drive.
While waiting, continue independent work that does not need internal storage.
Keep project files in the repository.
