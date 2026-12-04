# 🎸 Bass Mode Lab v8
### Find your notes. Unlock your sound. Build your next bassline.

**What if your fretboard could teach you music theory while you play?**

Bass Mode Lab turns your bass into an interactive musical map. Explore scales, discover the notes behind your favorite grooves, build progressions, and turn your ideas into playable tablature, right from your phone, tablet, or desktop.

No complicated setup. No account required. Just your bass, your ideas, and a smarter way to explore music.

## ✨ What can Bass Mode Lab do?

### 🔎 NEW: Reverse Scale Finder
Don't know what scale you're playing? Start with the notes you already know.

- Tap **as many notes as you like** on a fully chromatic, four-string bass fretboard. There is no five-note limit.
- Choose **standard tuning (E–A–D–G)** or **half-step down (D#–G#–C#–F#)**.
- Instantly compare your selected pitch classes against **all 12 roots and every supported scale/mode**.
- Watch impossible combinations fade away while compatible keys and modes stay active.
- Select a matching result to highlight its full scale on the fretboard. Your selected notes remain orange.
- Tap a note again to remove it, or reset the selection and start fresh.
- Multiple positions of the same pitch class count as one pitch class for scale matching, but each selected fret position remains highlighted.

**A note on theory:** Reverse Finder identifies compatible scales, not a guaranteed song key. Chords, bass movement, phrasing, and tonal center are what make a key feel like home. If your notes span more pitch classes than a supported scale contains, no exact match will be shown. Enharmonic spellings share the same pitch class.

### 🎼 Explore scales and modes
- Interactive **Circle of Fifths**, including relative major/minor keys.
- Major / Ionian, natural Minor / Aeolian, Dorian, Phrygian, Lydian, Mixolydian, and six-note Blues.
- View **note names, intervals, or both**.
- Highlight roots, chord tones, characteristic mode tones, and safe landing notes.
- Switch between standard and half-step-down tuning.

### 🎯 Improvise with intention
- See diatonic chord options for the chosen mode.
- Build chord progressions and inspect chord tones on the fretboard.
- Practice aiming for strong notes, then add color and movement.
- Switch to a simplified **Rehearsal Mode** when it's time to play.

### ✍️ Compose basslines and write tabs
- Tap fretboard positions to enter notes in sequence.
- Preserve the **exact string and fret** you played.
- Assign eighth, quarter, half, and whole-note durations.
- Edit note lengths after entering them.
- Generate tablature with automatic measure grouping for **4/4, 3/4, and 6/8**.
- Name songs, save multiple independent tabs, reopen, duplicate, and delete them in your library.
- Get a visible save confirmation, with a warning when starting a new tab with unsaved changes.
- Export your work as a readable text file.

### 📱 Built for the practice room
- Installable **Progressive Web App** for iPhone/iPad and other compatible devices.
- Responsive touch-friendly interface, with a large fretboard and quick key switching.
- Offline-ready after successful first installation and caching.
- Song library stored locally on the device, with no cloud account required.

> **For bass players, guitarists, songwriters, teachers, and curious musicians:** stop guessing which notes work together. See the patterns, hear the possibilities, and make them your own.

## 🚀 Install with GitHub Pages

1. Create or open a **public GitHub repository**.
2. Upload the **contents of this ZIP** to the repository root, replacing older files with the same names. Do not upload the ZIP as a single file.
3. In **Settings → Pages**, select **Deploy from a branch → main → / (root)**.
4. Open your published GitHub Pages URL in Safari on iPhone/iPad.
5. Choose **Share → Add to Home Screen**.
6. Launch the app online once, then test offline mode after caching completes.

### Updating from v7
This package uses a new service-worker cache version. After deploying, reload the website and restart the installed app. Existing locally saved songs use the same `bml-songs-v1` storage key. **Do not clear site data** if you want to keep them.

**Important:** Local browser/PWA storage is device- and origin-specific and can be removed by the operating system or browser. Export important tabs as a backup. Bass Mode Lab is a practice and composition aid, not a replacement for listening to harmonic context.

## 📁 Package contents

- `index.html` — the complete interactive app
- `manifest.json` — installation settings
- `service-worker.js` — offline caching
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` — app icons
- `README.md` — this guide

**Bass Mode Lab. From first note to your next great groove.**
