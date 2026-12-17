# anotacai-site

The home page and the privacy policy of [Anotaçaí](https://github.com/HigorAz/anotacai), a menu bar app that
records and transcribes your meetings on your own computer.

Live at **https://higoraz.github.io/anotacai-site/**

This repository holds the web pages only. The app, its manual and its downloads are in
[HigorAz/anotacai](https://github.com/HigorAz/anotacai).

## Looking for the app?

- **Download it:** [for Mac](https://github.com/HigorAz/anotacai/releases/latest/download/Anotacai-mac-arm64.dmg)
  (Apple silicon, macOS 14.2 or newer) or
  [for Windows](https://github.com/HigorAz/anotacai/releases/latest/download/Anotacai-Setup-win-x64.exe)
  (Windows 11, 64 bit, experimental).
- **Install it:** the [install guide](https://github.com/HigorAz/anotacai/blob/main/docs/install.md), also
  [em português](https://github.com/HigorAz/anotacai/blob/main/docs/pt-BR/instalar.md).
- **Use it:** [getting started](https://github.com/HigorAz/anotacai/blob/main/docs/getting-started.md)
  ([primeiros passos](https://github.com/HigorAz/anotacai/blob/main/docs/pt-BR/primeiros-passos.md)), then
  the [full manual](https://github.com/HigorAz/anotacai/blob/main/docs/guide.md).
- **Something wrong?** The app's [issues page](https://github.com/HigorAz/anotacai/issues).

## What is here

| File | What it is |
|---|---|
| `index.html` | The home page, in English: what the app does, the download buttons, how to install |
| `pt/index.html` | The same page in Portuguese |
| `privacy.html` | The privacy policy |
| `style.css` | One stylesheet for every page, in the app's own colours |
| `icon.png` | The app's icon |

There is no build step, no script and no tracker: plain HTML and CSS.

## How it is published

GitHub Pages serves the `main` branch from its root. A change is live a minute or so after it is merged to
`main`; nothing else has to be done.

## Changing a page

1. Edit the file and open it in a browser straight from the folder (`open index.html`) to see it.
2. If you change `index.html`, make the same change in `pt/index.html`, and the other way round.
3. Open a pull request. Merging it publishes it.

Three things to keep in mind:

- **The download buttons** link to `releases/latest/download/<file>` in the app's repository, so they always
  give the newest version. They depend on the file names `Anotacai-mac-arm64.dmg` and
  `Anotacai-Setup-win-x64.exe`, which the app's release workflow sets. Change a name there and the button
  here breaks.
- **Do not move or rename `index.html` or `privacy.html`.** The app's sign-in registrations at Google and
  Microsoft can name a home page and a privacy policy, and people have these addresses saved. If a page must
  move, change the address at Google and Microsoft too.
- **The privacy policy is a promise.** Change it only when what the app reads or keeps has changed, and put
  the date of the change at its top.
