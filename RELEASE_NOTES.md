# foobar2000 Alienov edition beta 0.4.6

- **Telegram:** Sign in by QR or phone with delivery details, resend when the server permits it, and two-step or supported email verification. Existing sessions are preserved. Progressive playback and Retry handle interrupted downloads, and Waveform becomes available after verified completion.
- **Telegram Music and Save to Library:** The portable folder uses readable filenames and migrates eligible owned downloads. Save to Library requires a permanent Music destination and can prompt for one when no root is configured.
- **Local library and Search:** Local folders reconcile in the background, including when a root returns. Track identities and analysis caches stay intact. Search preserves selection and scroll position across refreshes and keeps long rows within the viewport.
- **Biography:** Improved identity matching and recovery of verified cached text, country, photos and discography. Availability depends on a verifiable artist identity and the external providers. Last.fm availability remains provider-dependent.
- **Desktop:** The first-run dialog and File menu offer Local Music and Telegram. Ctrl+O adds a Music folder and Ctrl+P opens Preferences. Docked panels resize freely. The centered file-drop picker can create a playlist or insert at the start of an existing one. External drops require eligible files inside configured Music roots.
- **Audio and CUE:** Dither is off for fresh installs and is turned off once on a verified upgrade from 0.4.5. Stop playback before changing it. The player continues deferred CUE cleanup after its audio backend closes on ordinary exit, and regenerates needed descriptors in the hidden cache inside the Music root.

Back up the closed portable installation before updating. An upgrade directly from 0.4.4 starts stopped on its first launch. If the native playlist points at an old generated CUE, open the track from MAIN to rebuild the descriptor. The build is unsigned. A transient native MilkDrop/Shpeck caption can appear during startup. Existing third-party terms apply. The included QRCoder encoder is distributed under its MIT license.

Automatic cleanup at a physical volume root and clean-Windows coverage remain NOT VERIFIED. Existing third-party redistribution, corresponding-source and notice obligations remain in force.
