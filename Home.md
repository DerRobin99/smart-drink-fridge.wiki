# Smart Drink Fridge documentation

Smart Drink Fridge is a self-hosted inventory system for drink fridges. It combines barcode scanning, stock and product management, consumption and cost statistics, shopping lists, multiple locations, and optional smart-home and hardware integrations.

The server runs locally with Docker Compose and stores its data in SQLite. The
web interface and native apps connect directly to the server you control.

[Try the browser demo](https://fridge-demo.r-mueller.net/) with shared sample data
that resets hourly. Explore bookings and guided stocktake without installing a
server. Keep personal information and real inventory out of the demo.

## Start here

- [[Installation]] — requirements, Docker installation and first start
- [[Configuration]] — environment settings and optional components
- [[Using the application]] — stocktake, products, barcodes, bookings and statistics
- [[iPhone and Apple Watch app]] — App Store download, connection and app features
- [[Multiple fridges and remote scanners]] — locations, edge devices, pairing and offline queues
- [[Hardware and barcode scanners]] — Raspberry Pi, camera, USB scanner and buzzer
- [[User accounts and NFC]] — accounts, roles, PIN login, card assignment and scan policy
- [[Nextion display]] — display setup, PIN login, wiring and UART configuration
- [[PWA and mobile installation]] — install the web interface as a browser app
- [[Tailscale and HTTPS]] — private HTTPS access for browsers and native apps
- [[Updates]] — release checks and optional one-click Docker updates
- [[Integrations]] — Home Assistant, Pushover and optional usage reports
- [[Backups and data]] — SQLite storage, backups and restore
- [[Security]] — deployment boundaries and secrets
- [[Troubleshooting]] — common setup and runtime problems

## Current versions

This guide covers **server 1.14.0**, including guided stocktake, clearer
location counts, browser request protection and faster statistics. Use
[GitHub Releases](https://github.com/DerRobin99/smart-drink-fridge/releases/latest)
to check which version has been published and [[Updates]] for upgrade steps.

The iPhone and Apple Watch app is available on the
[Apple App Store](https://apps.apple.com/app/smart-drink-fridge/id6799288886).
For the separate Android closed test, see the
[Android test guide](https://github.com/DerRobin99/smart-drink-fridge/blob/main/docs/android-testing.md).

## Main capabilities

- Multiple barcodes and package quantities per product
- Camera and USB barcode scanner support
- Multiple locations, stock transfers, guided stocktake and remote scanner clients
- Current stock, booking history, prices and consumption forecasts
- Optional accounts with personal statistics, PIN/password and NFC identification
- Responsive web interface in 19 languages
- Native iPhone app, widgets, Live Activities and Apple Watch companion
- Optional Nextion display and Raspberry Pi host controls
- Home Assistant shopping-list synchronization and Pushover notifications
- Automatic backups, update checks and optional Tailscale HTTPS access

Additional interface translations were machine-generated. Please report incorrect
or unnatural wording in [Issues](https://github.com/DerRobin99/smart-drink-fridge/issues)
or [Discussions](https://github.com/DerRobin99/smart-drink-fridge/discussions).

> Smart Drink Fridge is intended for a trusted private network. Do not expose the Flask service directly to the public internet.
