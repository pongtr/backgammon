# Backgammon

A minimalist, ad-free backgammon game for your phone that works offline.

**Play it:** https://pongtr.github.io/backgammon/

## Why this exists

I wanted to learn backgammon, but I couldn't find a good free app on the App Store: the ones I tried were full of ads or locked features behind a paywall. So I asked [Claude](https://claude.ai) to build one for me, and this is the result.

Feel free to play it, share it, fork it, or change it however you like.

## Features

- Play against the computer at four levels (Easy, Medium, Hard, Expert), or two players on one device
- A coach that gives a tip before each move, rates your move afterwards and suggests stronger plays
- A Hint button, pip counts, and a built-in "How to play" guide
- Smooth checker animations and haptic feedback
- Works offline and installs to your home screen
- No ads, no tracking, no account; your games are saved only on your device

## Install on iPhone

1. Open https://pongtr.github.io/backgammon/ in Safari and let it load once.
2. Tap **Share**, then **Add to Home Screen**.
3. Launch it from the new icon. It runs full-screen and works without a connection.

On Android, open the link in Chrome and choose **Install app** or **Add to Home screen**.

## How it's built

Everything is plain HTML, CSS and JavaScript in a single `index.html`, with no libraries, build step or server. `sw.js` is a small service worker that caches the files for offline play; bump its `VERSION` when you change any file so installed copies update.

To run it locally, serve the folder with any static server, for example `python3 -m http.server`, and open http://localhost:8000.

The doubling cube isn't implemented yet. Contributions are welcome.

## License

[MIT](LICENSE). You're free to use, copy, modify and distribute this, including commercially, as long as the license notice is kept.
