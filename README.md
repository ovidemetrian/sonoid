# Sonoid

An auditory assembloid in a browser dish. Play a sound and watch it travel cochlea → brainstem → thalamus → auditory cortex.

**Live app: https://ovidemetrian.github.io/sonoid/**
Open it on a phone, tap **Live microphone** and allow it, then whistle or speak. Use **Add to Home Screen** to install it.

- **Cochlea**: tonotopic spiral of hair cells (high pitch at the base, low at the apex), driven by real Web Audio frequency analysis.
- **Brainstem**: fires on onsets and changes.
- **Thalamus**: relays and gates.
- **Auditory cortex**: low-to-high tonotopic map with stimulus-specific adaptation (repeat a tone, the response fades).

Activity is a model in arbitrary units, not recorded neural data.

## Run / install
Static files, no build. Serve the folder over HTTPS (GitHub Pages, Netlify, your own host), open it on a phone and choose **Add to Home Screen**. `sw.js` caches it for offline use. After changing files, bump the cache name in `sw.js` (e.g. `sonoid-v3` → `sonoid-v4`).

## Files
`index.html` app · `manifest.webmanifest` install metadata · `sw.js` offline cache · `icon.svg`, `icon-192.png`, `icon-512.png` icons.

Concept: Ovidiu Demetrian (Ovi), part of the GGI / Synthiosis work. Inspired by assembloid research (Pașca lab, Stanford) and inner-ear organoids (Koehler lab).

## License
© 2026 Ovidiu Demetrian (Ovi). All rights reserved. See [LICENSE](LICENSE). No reuse, redistribution or AI training without written permission.
