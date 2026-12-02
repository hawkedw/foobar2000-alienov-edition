# foobar2000 Alienov edition beta 0.4.7

- Codec and bitrate stay in place when the update indicator appears. Background library checks display one stable status while work remains pending.
- Select an output device in Preferences. Primary Sound Driver remains the factory default.
- Experimental ASIO Setup shows installed drivers, verifies optional dependencies and runs a read-only check of an already qualified route. Optional dependencies are downloaded on demand from pinned official sources. The portable package does not include third-party ASIO binaries or installers.
- Previously qualified ASIO routes can use conditional PPHS for the verified rates. Enable **Resample unsupported sample rates** and apply while stopped. The verified built-in component installs before the next qualified owned start. A saved opt-in can restore a missing copy. An unrecognized file is preserved and needs manual review with the backend stopped. General route qualification and automatic switching between outputs are deferred.

## ASIO tester guide

1. Stop playback and open **Preferences → Playback → Output → Set up ASIO…**. The driver list shows registrations and whether the corresponding image is x86 or x64. The legacy backend needs x86.
2. Use **Check existing route** for a read-only preflight. A driver or component can be installed without having a qualified route. Qualification requires the exact native component, driver, mapping and hardware format checks. New hardware routes cannot yet be qualified for playback. Unqualified routes remain unavailable. Primary Sound Driver is the normal fallback and requires explicit Apply when changing an existing selection.
3. Turn on **Enable detailed ASIO logging**, then reproduce the issue. Use **Export diagnostics** and **Open logs folder**. The portable `logs` folder contains the ASIO logs and a timestamped `ASIO-diagnostics-…zip`. Review the ZIP before sharing it. It contains a summary and filtered evidence. The player never sends it automatically. Existing general application logs remain in the portable profile.

The software is unsigned. Clean-Windows coverage, general ASIO hardware qualification and measured negotiated ASIO formats remain NOT VERIFIED. The transient native MilkDrop caption and existing third-party redistribution obligations still apply.
