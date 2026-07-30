# Tailscale and HTTPS

Tailscale provides private remote access and a trusted `.ts.net` HTTPS address without opening router ports.

## Configuration

```env
TAILSCALE_ENABLED=true
TAILSCALE_AUTHKEY=your-tailscale-auth-key
TAILSCALE_HOSTNAME=smart-drink-fridge
TAILSCALE_HTTPS=true
```

Then run:

```bash
./start.sh
```

The script:

1. Uses an existing host Tailscale installation when available
2. Otherwise starts the bundled Tailscale Compose profile
3. Waits for the connection
4. Enables Tailscale Serve on HTTPS port 443
5. Prints the private `https://...ts.net` address

Your phone must be signed in to the same tailnet.

## Host permission error

If Tailscale reports `Access denied`, allow the current host user once:

```bash
sudo tailscale set --operator="$USER"
./start.sh
```

## First HTTPS approval

Tailscale may print a one-time approval URL. Open it, approve HTTPS for the tailnet, and run `./start.sh` again.

## Verify

```bash
tailscale status
tailscale serve status
```

Once HTTPS works, follow [[PWA and mobile installation]].
