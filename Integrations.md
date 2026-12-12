# Integrations

## Home Assistant

Configure the Home Assistant URL and long-lived access token under
**Settings**. A drink appears on the shopping list when its stock is at or
below the minimum and below the target. The suggested quantity is the
difference between target and current stock.

Under **Settings → Locations and scanners**, choose a shared list based on
total stock or location-specific entries marked with the location name. Both
modes use the configured Home Assistant list. Manual stock changes and
transfers refresh the list. When switching modes, the next sync removes
entries managed under the previous mode.

Keep the access token private.

## Optional usage statistics

Weekly usage reporting is disabled by default. An administrator can opt in
under **Settings → Optional usage statistics** and disable it at any time.
The report contains a random installation identifier, the server version, the
completed week and whether a booking was made that week. See the
[data and retention policy](https://github.com/DerRobin99/smart-drink-fridge/blob/main/docs/usage-statistics.md).

## Pushover

Set the optional keys in `.env`:

```env
PUSHOVER_USER=your_user_key
PUSHOVER_TOKEN=your_application_token
```

Leave both values empty when Pushover is unused.

## Camera scanner

Start the scanner profile:

```bash
docker compose --profile scanner up -d
```

The default device is `/dev/video0`. A 1080p USB camera is recommended for reliable barcode recognition.

## GPIO buzzer

The optional buzzer uses GPIO 17 by default:

| Raspberry Pi pin | Connection |
|---|---|
| Physical pin 11 / GPIO 17 | Positive |
| Physical pin 9 / GND | Negative |

The GPIO pin can be adjusted in `scanner.py`.

## NFC / RFID

The optional `nfc` Compose profile supports PC/SC USB readers such as the ACS
ACR122U. The tested reader is linked on
[Amazon](https://amzn.eu/d/0dwa8kFC). NFC identifies the user; the camera still scans the drink barcode.
Setup and privacy details are documented under [[User accounts and NFC]].

## Open Food Facts

The barcode form can query Open Food Facts for known product metadata. When lookup fails or the service is unavailable, enter the product details manually.
## Native Apple push notifications

The server can notify registered Apple devices about low stock, failed backups and completed updates. Keep the Apple signing key out of Git and Docker images. Place it at `secrets/apns-auth-key.p8` with file mode `600`, set `APNS_KEY_ID`, `APNS_TEAM_ID`, and optionally `APNS_BUNDLE_ID` in `.env`, and include the `docker-compose.apns.yml` override when recreating the web service. Include any other Compose files already in use.

The server cannot send alerts while it is offline. Use the native app or an independent monitor for outage notifications.
