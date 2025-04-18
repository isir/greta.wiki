(Last update: 18 Apr, 2025)

List of techinical challenges (limitations) of Greta platform.

## Camera is not sharable

Since OpenFace binary executable grabs a camera for the process, we cannot create sharable camera like [[Microphone]] module. If we achieve it, probably we need to edit C++ source code of [OpenFace with ZeroMQ](https://github.com/isir/OpenFace/tree/feature/streaming-AU-ZeroMQ).

## No Mac and Linux support

There are the following limitations:
- .bat files
- OgrePlayer (.dll files)

## Relying on Java 8 (upgrade issue)

There are the following limitations:
- external .dll files (for example, dll files used in OgrePlayer)