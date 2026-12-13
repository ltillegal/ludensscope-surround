# Changelog

## 2.2.7

- Ported the reference persistence fixes from stereo 1.3.29-1.3.30: a loaded reference is no longer dropped when the editor restores persisted UI state, or when an older/empty project state arrives without a reference.
- A reference file that is temporarily unavailable keeps its slot path and curve instead of unloading the reference; the audio is re-read when the file comes back.
- A sample-rate change drops the audio cache of every reference slot, not just the active one. The first real host rate also reloads a reference prepared with the 48 kHz fallback.
- No changes to discrete 5.1 routing, BS.1770 weighting, LFE handling or the surround element layout.

## 2.2.6

- Ported the reference transport behavior from stereo 1.3.24-1.3.28: `PLAY` is play/pause, `STOP` keeps position, `LOOP` selects a region (whole file loops when no region is selected), and reference playback runs continuously until `STOP`.
- Selecting `REF` no longer auto-starts reference playback; it arms monitoring and shows `REF READY - PRESS PLAY` (or `MIRROR - START DAW`) until the reference is actually running.
- `ORIG` now mutes the reference without stopping its transport; switching back to `REF` makes it audible again.
- `MIRROR` is the only automatic transport and is restored as audible when loading a project saved with MIRROR enabled.
- `RESET` in `REF` mode clears the loaded reference and its active slot (persisted in standalone UI state); in `ORIG` the reference stays loaded. Stale MATCH gain is cleared when a reference is missing/invalid.
- No changes to discrete 5.1 routing, BS.1770 weighting, LFE handling, or the surround element layout.

## 2.2.5

- The spectrum's right edge behaves. The plot was painted with a 30 px right inset while the hit area used 24, so hovering, the frequency readout and Shift/Alt solo were 6 px off near 20 kHz; both now use 24 px, the width of the dB gutter.
- Loading a project with MATCH off no longer keeps the reference gain the previous session left on the processor: the level match is cleared when the state is restored.
- `release.yml` serialises runs per tag, so a tag push and a manual run cannot publish two releases for the same version.

## 2.2.4

- Panels now paint their own corner pixels with the matching editor-background shade, so rounded corners stay clean instead of keeping stale buffer chips. Same fix across the loudness panel, scope, spectrum, waterfall, VU and reference strip.
- Dropped the per-panel image cache so the views repaint directly; the waterfall drops its title and colour legend, so the whole panel is data.
- The reference waveform is drawn as a smoothed, peak-normalised min/max envelope with a filled body, and the transport pills use the same smaller corner radius as the rest of the interface.
- The oscilloscope only shows a labelled `WINDOW` badge while hovered, and its trigger now keeps the newest samples at the right edge instead of discarding up to half the window.
- Spectrum axis labels are drawn in the gutter after the rounded-corner clip is released, so the dB and frequency scales are visible again; the cursor readout scales with the UI.
- The stored reference curve follows the REF accent colour.
- No changes to the discrete 5.1 routing, BS.1770 weighting, LFE handling or the element layout.

## 2.2.3

- The 5.1 room panel is now 1.5x the square scope width; the oscilloscope gives up the difference and the VU keeps its previous size. Narrow windows keep a usable scope strip.
- Loudness follows the 5.1 selector just like the VU: ALL uses the balanced monitor sum, while L+R, C, LFE and Ls+Rs are measured directly. Changing the selection resets the measurement, and level match uses the same selection.
- True peak and correlation stay on the fixed ITU stereo sum; the processor's BS.1770 decoder is unchanged.

## 2.2.2

- The reference strip now ends with the same gutter as every other panel: it ran straight into the ORIG/REF column while the scope row above kept its gap. Same layout code, one missing `removeFromRight (gap)`.
- No changes to the discrete 5.1 routing, BS.1770 weighting or LFE handling.

## 2.2.1

- Rounded popup menus, submenus and tooltips with a pill highlight, matching the rest of the interface.
- Clipped the correlation-bar fill to its rounded track and rounded the spectrum/spectrogram corners.
- No changes to the discrete 5.1 routing, BS.1770 weighting or LFE handling.

## 2.2.0

- Added the same transparent fullscreen FFT toggle in the spectrum corner: FFT fills the window while the right rail stays available, and the same corner or `Escape` restores the normal layout.
- Raised the LFE meter trim only for real signal, so silence stays at the `-60 dB` floor.

## 2.1.4

- Reduced the PRO surround selector to exactly `ALL`, `L+R`, `C`, `LFE` and `Ls+Rs`; clicking a meter strip selects its group.
- VU needles now follow the selector and use the shared 5.1 channel palette; loudness and true peak stay on the fixed ITU downmix with LFE excluded.
- Fixed ALSA/PipeWire 5.1 channel order in the Linux standalone (`L R Ls Rs C LFE` -> SMPTE `L R C LFE Ls Rs`); the DAW/VST3 path is unchanged.
- Raised the view snapshot to version 20 and migrated older selector states; updated both READMEs.
