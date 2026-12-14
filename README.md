# Cage Log

Pitch-by-pitch tracker for live at-bats in the batting cage, hosted on GitHub Pages.

- Works offline after it has been opened once (Add to Home Screen on iPad).
- `config.js` holds the Firebase connection settings. When set, coaches sign in with email and password and share one roster and set of sessions (Firestore, with its offline cache). When `null`, data stays on the device.
- `firebase.js` is the Firebase web SDK (v11.10.0) bundled locally so the app loads without internet.
