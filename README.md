# Nestra Go for Android: releases

This repository holds **signed release files only**. It contains no source code.

Each GitHub release has two files:

- the signed APK of the Nestra Go Android app;
- `update.json`, which the app's built-in updater reads.

The updater installs an APK only if all of these match:

- the checksum in `update.json`;
- the app's package name and a newer version number;
- the signing certificate already on the phone.

Android still asks the user to confirm every update.

Release signing certificate (SHA-256):
`897d731ceb6fe2a607091f7ed4267cb283340c20560fd239405895bb731cd8f1`

Install only the APKs from this repository's releases page, and only if you were asked to.
