# PWA and mobile installation

Smart Drink Fridge is an installable Progressive Web App for Android, iPhone, iPad, Windows, macOS, Linux, and ChromeOS.

Start by opening your fridge server’s address on the same network or through Tailscale. Sign in if accounts are enabled. You can use the web interface directly, install it from the browser, or enter the same server address in the [[iPhone and Apple Watch app]]. The native Android app has separate [closed-test instructions](https://github.com/DerRobin99/smart-drink-fridge/blob/main/docs/android-testing.md).

## Requirement: HTTPS

Service workers and installation require a secure browser context. A plain LAN URL such as `http://192.168.x.x:5000` is not sufficient on a phone. The recommended solution is [[Tailscale and HTTPS]].

## Android and desktop

1. Open the HTTPS address in Chrome or Edge.
2. Open the browser menu.
3. Select **Install app** or **Add to Home screen**.
4. Confirm the installation.

## iPhone and iPad

1. Open the HTTPS address in Safari.
2. Tap **Share**.
3. Select **Add to Home Screen**.
4. Confirm with **Add**.

## Caching behavior

Since server version 1.12.0, the service worker caches public app assets only. Inventory pages require the server and show an offline message if it cannot be reached.

If an old layout remains visible, fully close and reopen the installed app. If necessary, remove and reinstall it after confirming that the HTTPS page shows the current version.
