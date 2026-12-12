# Updates

Update information appears only under **Settings → Software update**. Other application pages do not contact GitHub.

## Check manually

Select **Check for updates now** to bypass the six-hour result cache and request the latest GitHub release immediately.

## Standard Docker update

The safest update method is:

```bash
docker compose pull
docker compose up -d
```

Review the [release notes](https://github.com/DerRobin99/smart-drink-fridge/releases) first.

## Upgrade to 1.14.0

- Create and verify a database backup. Complete or discard any open stocktake
  drafts before updating the central server. Older drafts may need to be
  restarted because the conflict check now includes transfers.
- Check [GitHub Releases](https://github.com/DerRobin99/smart-drink-fridge/releases)
  for 1.14.0 before pulling. If you pin image tags, set the relevant server
  Compose images and, for edge devices, `SMART_FRIDGE_IMAGE` to
  `ghcr.io/derrobin99/smart-drink-fridge:v1.14.0` once the tag is available.
- Upgrade the central server first, then its edge scanner, NFC and Nextion
  services. The server creates the booking-time index at startup.
- Check the server version under **Settings → System** or at `/api/status`.
  Reload browser tabs before submitting forms. Verify a normal booking and
  check scanner diagnostics if you use hardware.
- If you have an integration that exchanges a browser session for a mobile
  API token, see [[Security]] for the required request token.

When upgrading from a version older than 1.12.0, startup also reconciles older
product totals with per-location counts. Differences are recorded in
`inventory_migration_discrepancies`. Check the affected quantities and use a
count correction if needed. See [[Using the application]].

## Optional one-click Docker update

One-click updates are disabled in the normal Compose configuration. Enable the security-sensitive override explicitly:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.updates.yml \
  up -d
```

The install button appears only when:

- A newer GitHub release exists
- The app is running in Docker
- `DOCKER_UPDATE_ENABLED=true`
- `/var/run/docker.sock` is mounted
- The container uses `ghcr.io/derrobin99/smart-drink-fridge`

The updater starts Watchtower for one run and only considers services belonging to the same Compose project. Tagged installations must be updated through Compose. Docker configuration and volumes are preserved.

The application identifies the managed web container by its stable Compose
container name. This remains valid after Watchtower replaces the container;
Docker's changing internal hostname is not used as the primary identifier.

> Docker socket access is effectively root access to the Docker host. Use it only on a trusted private network. Never expose this application directly to the public internet.

The same override also makes the optional Raspberry Pi reboot and power-off
controls technically possible. Those buttons remain disabled until separately
enabled under **Settings** and always require password confirmation.

To disable one-click updates, recreate the service using only:

```bash
docker compose up -d
```
