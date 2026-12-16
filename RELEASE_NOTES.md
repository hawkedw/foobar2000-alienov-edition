# foobar2000 Alienov edition beta 0.4.8

- Improve Biography recovery when a provider is unavailable. Reuse verified artist information and recover matching album context where evidence is sufficient.
- Improve Telegram playback, seeking and Save to Library. Keep cached audio in use until playback has safely released it.
- Improve natural advances at the end of local MP3 tracks and keep Shuffle moving when an ALAC successor cannot be prepared. Repair playback of supported ALAC files with a short final packet.
- Improve DirectSound compatibility for the verified DSD256 case using a PCM representation. The conversion is not bit-perfect DSD.
- Recover supported SACD metadata and protect startup when Windows is waiting for a native security confirmation. Already supported native DST playback remains available.
- Open the integrated Diagnostics Center from Help or ASIO Setup. Review and copy the compact report, or save the full TXT report with structured JSON included. Review the export before sharing it.
- Keep existing qualified ASIO routes, conditional PPHS and the optional component and driver installers. ASIO remains experimental. New route enrollment is unavailable in this release.
- Output Preferences highlights when playback must stop before an Apply or OK, and keeps pending changes. Right-click empty Library Tree space to add a local folder or Telegram source.
- Show preparation status during DSD256 conversion for Primary Sound Driver. A verified ASIO route with an unsupported 352.8 kHz request now reports the problem in the player before dispatching it to the native backend.
- Keep verified Biography results across supported album edition names. Diagnostics includes structured provider, identity, playback and preparation evidence with report-local operation labels.
- Install this intermediate update before the later 0.4.9 FFmpeg update. The existing updater selects the appropriate version and asks before each installation.

Waveform and compatibility playback for raw SACD ISO chapters need the decoder planned for 0.4.9. Beta 0.4.8 rejects affected raw tracks safely. This build remains unsigned. General ASIO qualification, universal clean-Windows coverage, and hardware-specific stream formats remain NOT VERIFIED. Existing third-party redistribution and source/notice obligations, and the transient native MilkDrop caption, remain disclosed.

## Required update step for 0.4.6 and 0.4.7

Keep this release available as the mandatory intermediate version. Its asset is `foobar2000-Alienov-edition-beta-0.4.8-win-x64.zip`. From 0.4.9 onwards the updater requires the `-updater-v2.zip` suffix. Older compatible clients select 0.4.8 automatically and retain the normal consent step. The FFmpeg replacement is planned for 0.4.9.
