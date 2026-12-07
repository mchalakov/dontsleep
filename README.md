# Don’t Sleep

[**Open Don't Sleep**](https://mchalakov.github.io/dontsleep/) · [About the project](https://mchalakov.github.io/dontsleep/about.html)

I sometimes leave Codex or Claude Code running while I get on with something else. Having the computer go to sleep in the middle of a task is a bit annoying. Leaving the same thing on the screen for hours isn't great either, especially with an OLED.

Don't Sleep is a browser-only PWA that holds a screen wake lock while a visible, animated fullscreen display runs. It can prevent display sleep and automatic inactivity-based screen locking where supported, including on some managed work computers. Compatibility depends on the operating system, browser and company security policies; check with your IT team before use on a managed device.

## Getting started

Open the app, select Clock, Pictures or Text, and press **Start**. Keep the display visible and check that the wake lock is active. To install it as a PWA, use **Install app** when offered, or the browser's install option. Installation is optional.

## What it does

- Requests the standards-based `screen` wake lock only while the display session is visible.
- Provides Picture, Clock, and Text plugins with burn-in-conscious motion.
- Stores personal pictures and custom messages only in IndexedDB on the current browser profile.
- Reopens offline with your pictures, messages, and settings.
- Coordinates varied plugin content across display windows through `BroadcastChannel`.
- Uses Chromium Window Management for enhanced multi-display placement and offers a manual fallback elsewhere.

## Burn-in protection

The clock changes position, pictures use motion, and text rotates through different display zones. This reduces static-pixel exposure but cannot guarantee prevention of LCD image retention or OLED burn-in. Let the display rest when you no longer need it awake. It is also not an OS-level background sleep inhibitor: closing or hiding every display window removes the browser’s protection.

## Offline use

Open the production app once while online and wait for **Ready for offline use** beside **Start**. You can then disconnect, close the tab, and reopen the same address in the same browser profile. Installing the app is optional. You can start a display session, open another display, and add pictures or messages while offline.

Clearing site data removes the offline copy and your saved content. Open the app online again to cache a fresh copy.

## Local development

```powershell
npm install
npm run dev
```

Open `http://localhost:5173`. HTTPS is required in production; localhost is treated as a secure development context.

Validation:

```powershell
npm run check
npm run test:e2e
```

## Multi-display use

In Chrome or Edge, choose **Detect connected displays**, approve window-management access, select the displays, and press **Start**. Secondary windows request their own wake lock and ask for a click if fullscreen activation is still required.

In browsers without Window Management, start normally, reveal the controls by moving the pointer, choose **Open another display**, move that window to the other monitor, and activate fullscreen there.

Press **Space** or **Enter** on the display to leave fullscreen and keep the session running. When a button has keyboard focus, either key activates it. Choose **Stop** to end the session across all displays.

## Privacy and deployment

There is no backend, authentication, analytics, upload, company branding, or external runtime API. The static build is deployed to GitHub Pages without environment variables. Clearing browser site data also removes personal pictures, text messages, and saved settings.

The production site is available at `https://mchalakov.github.io/dontsleep/`. Pushes to `main` are validated, built with the `/dontsleep/` base path, and deployed by GitHub Actions.

Made by Manol Chalakov.
