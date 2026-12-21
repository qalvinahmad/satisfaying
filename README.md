<p align="center"><img src="assets/icon.png" width="112" alt="Satisfaying icon"></p>

<h1 align="center">Satisfaying</h1>
<p align="center"><b>Mechanical keyboard sounds for every keystroke on your Mac.</b><br>
A native macOS menu-bar app, plus its landing page.</p>

<p align="center">
  <a href="https://satisfaying-private.vercel.app">Landing page</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#tech-stack">Tech stack</a>
</p>

<p align="center"><img src="assets/promo/promo.gif" width="720" alt="Satisfaying promo"></p>

> This is the public showcase for the project. The source code is in a private repository. A full-quality video is in [`assets/promo/promo.mp4`](assets/promo/promo.mp4).

## About

Satisfaying runs quietly in the macOS menu bar and plays the sound of a real mechanical switch each time you press a key, in any app. You pick a switch, and every keystroke sounds like that keyboard. It is built as a small native app so the sound plays without noticeable delay.

The project has two parts:

- **macOS app**: a native Swift and SwiftUI menu-bar app that listens for key events (with the user's Accessibility permission) and plays the matching key-down and key-up sounds.
- **Landing page**: a Next.js site with the download button, a step-by-step install guide for the unsigned DMG, and a privacy policy.

## Features

- **Menu-bar app**: switch packs and volume live in the menu bar, out of the way.
- **Six switch packs**: CherryMX Black, CherryMX Brown, EG Crystal Purple, EG Oreo, NK Cream and Banana Split.
- **Key-down and key-up sounds**: press and release are played separately, like a real switch.
- **Natural variation**: each keystroke plays at a slightly different volume, so repeated keys don't sound robotic.
- **Adjustable volume** from the menu bar or the settings window.
- **Low latency**: native audio playback, so the sound keeps up with fast typing.
- **Private by design**: keystrokes are only used to trigger sounds; nothing is logged, stored or sent over the network.
- **Universal DMG** for Apple silicon and Intel Macs, with an install guide for the unsigned build.

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshots

These screenshots are of the landing page, taken from a local production build. Screenshots of the macOS app itself will be added later; they have to be captured on a Mac.

**Desktop**

| Home | Features |
|---|---|
| ![](assets/screenshots/d-home.png) | ![](assets/screenshots/d-features.png) |
| **Call to action** | **Install guide** |
| ![](assets/screenshots/d-cta.png) | ![](assets/screenshots/d-install.png) |
| **Privacy policy** | |
| ![](assets/screenshots/d-privacy.png) | |

**Mobile**

| Home | Install guide | Privacy policy |
|---|---|---|
| ![](assets/screenshots/m-home.png) | ![](assets/screenshots/m-install.png) | ![](assets/screenshots/m-privacy.png) |

## Tech stack

| Part | Technology |
|---|---|
| macOS app | Swift, SwiftUI, `MenuBarExtra`, Core Graphics event tap (with an `NSEvent` fallback), `AVAudioEngine` |
| Landing page | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Distribution | Universal DMG (Apple silicon and Intel), Vercel for the landing page |

## Sound packs and credits

The switch sounds are community recordings in the open Mechvibes sound-pack format, not original recordings made for this project. The Banana Split pack is distributed under the GPL-3.0 license, and its license file ships with the pack. Thanks to the people who recorded and shared these packs.

## Source code

The source code is kept in a private repository. This screenshot of it on GitHub shows that it exists and who owns it:

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private source repository on GitHub"></p>

## Author

**Alvin Ahmad** · [github.com/qalvinahmad](https://github.com/qalvinahmad)

All screenshots and previews show the project as it currently is.
