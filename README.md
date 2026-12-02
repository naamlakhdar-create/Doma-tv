# Doma TV

Doma TV is a personal derivative build based on [Tiviate](https://github.com/Amitk2108/tiviate).

## Source and licence

The upstream project is tracked as the `tiviate-source` Git submodule at a pinned revision. Initialise it with:

```bash
git clone --recurse-submodules https://github.com/naamlakhdar-create/Doma-tv.git
```

Tiviate is licensed under GPL-3.0. The upstream licence and notice are retained in this repository.

## Current Doma TV build changes

The GitHub Actions workflow builds a debug APK from the pinned source and applies these changes during the build:

- Changes the displayed application name to **Doma TV** without changing the application ID.
- Makes adaptive stream quality the default for fresh installs, allowing HLS/DASH playback to select a lower available bitrate when the connection is weak. An already-saved user quality preference is preserved.

The workflow uploads the APK as the `Doma-TV-debug` artifact when GitHub Actions is enabled for this repository.

## Not implemented yet

Picture controls (brightness, contrast, saturation and sharpness) and deeper channel-start/buffering changes still require code changes and device testing. They are not claimed as completed in this build.
