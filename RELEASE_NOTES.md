# foobar2000 Alienov edition beta 0.4.9

This Windows x64 portable prerelease includes the playlist recovery and Shuffle fixes. Download the [complete player ZIP](https://github.com/hawkedw/foobar2000-alienov-edition/releases/download/v0.4.9/foobar2000-Alienov-edition-beta-0.4.9-win-x64-updater-v2.zip) and [SHA256SUMS.txt](https://github.com/hawkedw/foobar2000-alienov-edition/releases/download/v0.4.9/SHA256SUMS.txt). The GitHub-generated repository archives do not contain the player.

**foobar2000-Alienov-edition-beta-0.4.9-win-x64-updater-v2.zip** (168418767 bytes)
SHA-256 ECD7688546FBFE1923EF93E875FFC3E55D0F1B85E8DBF825CCF6EC4C63D71EEE

## Updating

**If you use 0.4.6 or 0.4.7, accept [0.4.8](https://github.com/hawkedw/foobar2000-alienov-edition/releases/tag/v0.4.8) first.** Restart the player, check for updates again and accept 0.4.9. The 0.4.8 updater verifies the decoder change. Keep the updater-v2 filename. Fresh installations can extract the full 0.4.9 ZIP to a new writable directory.

Before upgrading, exit the player and back up the entire portable folder, including its profile and databases. For an existing installation use the built-in updater. To return to an earlier build after using 0.4.9, restore the matching program and profile backup together. Version 0.4.8 can open the compatible library but cannot reattach a detached track using 0.4.9 recovery evidence.

## What's new since 0.4.8

- Drop music folders on Library Tree, MAIN or a custom playlist. Known folders reuse their library source; a custom playlist adds the indexed tracks without replacing existing entries.
- Right-click a local root to open, refresh, disable, enable or remove it. Preferences uses the Enabled checkbox. Disabling keeps the index and existing track links. Removing a source leaves media files intact.
- Existing playlist entries now show when a source goes missing. Re-add the unchanged files at their original locations to play those entries again. When a match cannot be verified, the old entries stay unavailable.
- Fix a rare case where playback stopped at the end of a constant-bitrate MP3 instead of advancing in Shuffle. Manual Stop still ends playback. Diagnostics now reports the end-of-track decision and what happened to the next selection.
- Open Preferences → Playback → Output → Set up ASIO to configure a local FlexASIO stereo map. The wizard checks the x86 driver, isolated playback, the saved native selection and the same map after restart. Select a verified route explicitly in Output and apply it. Primary Sound Driver remains the default.
- Restore a qualified USB route after a port change with playback stopped. Automatic recovery requires prior consent and a unique physical identity. Otherwise confirm the device in ASIO Setup. Existing driver settings are retained.
- Conditional PPHS remains opt-in. The updated component can handle additional high input rates on the qualified USB route. This is PCM resampling. An older optional component keeps its original capabilities. Existing driver profiles and unknown components are not overwritten.
- ASIO remains experimental. A Realtek shared stereo Float32 48 kHz test requires actual stream evidence. Realtek and Lynx playback remain unverified. A 64-bit driver cannot load in the x86 audio host. Use Help → Diagnostics to review test evidence and export a local report.
- Prepare supported stereo SACD ISO chapters as PCM and display per-chapter Waveform with the replacement FFmpeg decoder. Preparation may take time on a first play. Native DST playback remains available where supported.
- Reclaim verified completed updates and obsolete backups at startup. Interrupted operations, recovery material and unknown files are retained.

## Corresponding source and limitations

[FFmpeg corresponding source and build instructions](https://github.com/hawkedw/foobar2000-alienov-edition/releases/download/v0.4.9/FFmpeg-840e827cc0-alienov-lgpl-corresponding-source.zip) (34843969 bytes)
SHA-256 240FF2531EC46898D6D921FD0DE436D8E1E0DB2959C367045C7F8A9B3B7397E6

This separate archive accompanies the LGPL decoder. It includes FFmpeg and MinGW source, notices, build instructions and the rebuild script. Follow BUILD.txt for the two pinned external build tools. Keep this archive available with the binary. The portable ZIP contains local preparation metadata. The accepted bytes are published unchanged, and the GitHub prerelease records their distribution status.

The Windows beta is unsigned. The local acceptance covered the measured USB route, changes to library roots, missing playlist entries across restart, playback transitions and the 0.4.8 helper upgrade. Other sound cards, every Windows configuration and every possible replacement-file case remain NOT VERIFIED. Subjective listening and bit-perfect output are outside those results. Existing third-party licenses, notices and redistribution restrictions apply. Authorization to publish grants no third-party rights. The GitHub prerelease is a portable build for noncommercial use.

Next planned development version: 0.5.0.
