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

## Upgrade to 1.12.0

- Create and verify a database backup before updating the central server. Upgrade the server first, then its edge scanner, NFC and Nextion services.
- If you pin image tags, change the relevant Compose image or `SMART_FRIDGE_IMAGE` to `ghcr.io/derrobin99/smart-drink-fridge:v1.12.0` before pulling and recreating the services.
- Check the version on the system dashboard or at `/api/status`. Check the scanner diagnostics and confirm PIN/NFC access and a normal scan.
- On the first startup, totals are recalculated from existing per-location counts. If the two disagree, the old total and the location total are recorded in `inventory_migration_discrepancies`. Verify affected counts and use [[Using the application#correct-a-forgotten-scan]] if needed.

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
