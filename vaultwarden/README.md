# Vaultwarden

Vaultwarden is published through the existing Traefik `proxy` network only;
this Compose file does not publish a host port. The configured hostname must
resolve to Traefik from your LAN and be covered by the `cloudflare` certificate
resolver. The Traefik router also restricts requests to the configured LAN
subnet.

## Setup

1. Copy `.env.example` to `.env` and replace the example hostname and
   `VAULTWARDEN_LAN_CIDR` with your LAN values. Use split DNS (or a local hosts
   entry) so the hostname resolves directly to Traefik on your LAN; requests
   routed through Cloudflare's proxy will not match the LAN allowlist.
2. Confirm Traefik is running, the external Docker network `proxy` exists, and
   its `https` entrypoint and `cloudflare` certificate resolver are configured.
3. Start Vaultwarden:

   ```sh
   docker compose config
   docker compose up -d
   ```

4. Since new registrations are disabled by default, temporarily set
   `SIGNUPS_ALLOWED` to `"true"` in the Compose file, restart Vaultwarden,
   create your account, then set it back to `"false"` and restart again.

The browser vault requires HTTPS with a certificate trusted by your devices.
Keep the `/data` directory in the backup set; it contains the Vaultwarden
database and attachments. Do not expose the admin interface or enable open
registrations.
