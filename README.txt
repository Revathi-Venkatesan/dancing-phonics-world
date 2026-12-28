DANCING PHONICS WORLD — iPad/iPhone setup

IMPORTANT: iOS does not install Android APK files. This package is an iOS-installable PWA website bundle.

To install it on iPad/iPhone:
1. Upload the CONTENTS of this folder to a static HTTPS host (GitHub Pages is a free option).
2. Open the resulting HTTPS website in Safari on the iPad/iPhone.
3. Tap Share -> Add to Home Screen. If shown, enable "Open as Web App", then tap Add.
4. Open the new Dancing Phonics icon once while online. The service worker caches the app.
5. After that first successful load, the app shell and learning content work offline.

No Mac is required. The first secure hosting/setup step is required by iOS Safari for offline service workers.
For GitHub Pages from iPad: create a repository on github.com, upload these five files and the two PNG icons, then Settings -> Pages -> Deploy from branch -> main / root. Wait for the Pages URL, then open it in Safari.

Features:
- A–Z alphabet tiles, letter-name and beginner sound prompts
- Three picture words per letter; tap each picture card to animate and hear it
- Find-the-letter mini-game
- Offline app shell after initial HTTPS visit
- Uses built-in device speech synthesis; voice availability and pronunciation depend on iOS settings

Note: The picture characters use built-in emoji artwork with CSS dance animation, so no remote images or libraries are needed. This is a lightweight first version, not a native App Store IPA.
