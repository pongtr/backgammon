# Backgammon

A minimalist, ad-free backgammon game for your phone that works offline.

**Play it:** https://pongtr.github.io/backgammon/

## Why this exists

I wanted to learn backgammon, but I couldn't find a good free, ad-free app on the App Store. So I asked [Claude](https://claude.ai) to build one for me, and this is the result.

Feel free to play it, share it, fork it, or change it however you like.

## Features

- Play against the computer at four levels (Easy, Medium, Hard, Expert), or two players on one device
- A coach that gives a tip before each move, rates your move afterwards and suggests stronger plays
- A Hint button, pip counts, and a built-in "How to play" guide
- Smooth checker animations and haptic feedback
- Once the checkers have passed each other, an **Auto-finish race** button plays out the rest of the game quickly
- Works offline and installs to your home screen
- No ads, no tracking, no account; your games are saved only on your device

## Installation

There's nothing to download from an app store. The game is a web app: you open it once in your browser, add it to your home screen, and from then on it behaves like a normal app, works offline, and keeps your games and score on your device.

### iPhone and iPad

1. Open **https://pongtr.github.io/backgammon/** in **Safari**. Other browsers on iOS can't install web apps on every iOS version, so Safari is the safe choice.
2. Wait a few seconds for the board to appear. This first visit saves the game for offline use.
3. Tap the **Share** button (the square with an arrow pointing up). On iPhone it's at the bottom of the screen; on iPad it's at the top right.
4. Scroll down and tap **Add to Home Screen**. If you don't see it, tap **Edit Actions…** at the bottom of the list and add it.
5. Keep the name "Backgammon" (or change it) and tap **Add**.
6. Open the game from the new icon on your home screen. It runs full-screen, without Safari's address bar, and works in airplane mode.

Haptic feedback needs iOS 18 or later and **System Haptics** turned on (Settings → Sounds & Haptics).

### Android

1. Open **https://pongtr.github.io/backgammon/** in **Chrome**.
2. Wait for the board to appear.
3. Tap the **⋮** menu, then **Install app** (on some phones it's called **Add to Home screen**).
4. Confirm, then open it from your home screen or app drawer.

### Computer (Chrome, Edge, Safari)

- **Chrome or Edge:** open the link and click the install icon at the right end of the address bar, or use the browser menu → **Install Backgammon**.
- **Safari on Mac (macOS Sonoma or later):** open the link, then **File → Add to Dock**.
- Or just bookmark the page; it works the same in a normal browser tab.

### Updating

Updates install themselves. When a new version is published, your installed app downloads it in the background the next time you open it with an internet connection, and uses it from the following launch. If you want it right away, close the app completely and open it again.

### Uninstalling

Remove it like any app: press and hold the icon, then choose **Remove App** (iPhone) or **Uninstall** (Android). This also deletes your saved game and score.

### Troubleshooting

- **It doesn't open offline.** Open it once while online and let the board appear, then try again. On iPhone, make sure you launch it from the home-screen icon rather than a Safari tab.
- **No "Add to Home Screen" option.** You're probably not in Safari (iPhone) or Chrome (Android). Copy the link and open it there.
- **I don't feel any vibration.** On iPhone, check System Haptics and your iOS version (see above), and that **Haptics** is on in the game's menu.
- **My score disappeared.** Saved games live in the browser's storage on that one device. Removing the app or clearing website data for the site erases them. They don't sync between devices.

## Host your own copy

Fork this repository, then in your fork go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**. After a minute your copy is live at `https://<your-username>.github.io/backgammon/`. GitHub Pages works on public repositories with a free account.

Any other static host works too (Netlify, Cloudflare Pages, your own server), as long as it serves the files over **https**. Offline mode needs https, or `localhost` when testing.

## How it's built

Everything is plain HTML, CSS and JavaScript in a single `index.html`, with no libraries, build step or server. `sw.js` is a small service worker that caches the files for offline play; bump its `VERSION` when you change any file so installed copies update.

To run it locally, serve the folder with any static server, for example `python3 -m http.server`, and open http://localhost:8000.

The doubling cube isn't implemented yet. Contributions are welcome.

## License

[MIT](LICENSE). You're free to use, copy, modify and distribute this, including commercially, as long as the license notice is kept.
