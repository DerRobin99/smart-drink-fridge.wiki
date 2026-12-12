# Multiple fridges and remote scanners

One server can manage multiple locations and physical scanner devices. Each booking retains its scanner and location, stock can be transferred, and minimum and target stock can be maintained separately.

## Default location and moving stock

Choose the default location under **Settings → Locations and scanners**. The
management dashboard shows the total across locations and the count affected by
its quick booking buttons. A scanner uses its assigned location for its own
bookings.

When you move drinks from reserve to a fridge, choose the product, the source,
the destination and the quantity under **Transfer stock**. The source count
falls and the destination count rises by the same quantity. The combined total
stays the same.

For a count correction, use the product's **Correct counted stock** form, the
location's stock form, or the guided stocktake in [[Using the application]].
Manual changes to quantities are recorded in history.

## Local scanner discovery

Scanner containers sharing `fridge-data` are discovered automatically. Give each scanner a stable `SCANNER_ID` and optional `SCANNER_NAME`. Administrators can rename, assign or disable it under **Settings → Locations and scanners**.

## Remote scanner configuration

Create the scanner in the web interface and copy its one-time token:

```env
SCANNER_SERVER_URL=https://fridge.example.net
SCANNER_ID=kitchen-1
SCANNER_NAME=Kitchen scanner
SCANNER_TOKEN=copy-the-one-time-token-here
```

Run hardware clients without a second server or database:

```bash
docker compose -f docker-compose.edge.yml up -d
```

## Automatic LAN pairing

Set `SCANNER_AUTO_DISCOVERY=true` and leave `SCANNER_SERVER_URL` and `SCANNER_TOKEN` empty. The scanner discovers the server with mDNS and appears as pending. It cannot book until an administrator approves it and assigns a location. UDP 5353 multicast must work; routed VLANs usually need an mDNS reflector.

## Offline operation

When the server is temporarily unreachable, scanner events are queued in the
persistent edge data volume and retried after reconnection. Scanner
diagnostics shows how many events need review. Details are kept on the edge
device in its `offline-*.review.jsonl` file. Keep the queue volume during
outages and updates.

## Security

- Give every scanner its own token.
- Treat tokens like passwords and never commit them.
- Use HTTPS outside a trusted LAN.
- Revoke lost or replaced scanners in the web interface.
