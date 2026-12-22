# Welcome to the homelab-dashboard-community wiki!

# Homelab Command — Documentation

The full documentation for Homelab Command lives in the repository,
versioned alongside the code, so it never drifts out of date:

**📚 [Browse the docs →](https://github.com/ChristilawD/homelab-dashboard-community/tree/main/docs/wiki)**

## What's in there

- **[Deployment Guide](https://github.com/ChristilawD/homelab-dashboard-community/blob/main/docs/wiki/Deployment-Guide.md)** — Docker Compose, plain nginx, Caddy, any static host; updating without losing your config.
- **[Configuration Guide](https://github.com/ChristilawD/homelab-dashboard-community/blob/main/docs/wiki/Configuration-Guide.md)** — every field in `config/dashboard-config.json`, explained with examples.
- **[Admin Page](https://github.com/ChristilawD/homelab-dashboard-community/blob/main/docs/wiki/Admin-Page.md)** — the built-in configurator: what it edits, what it generates, preview mode, the deploy pack.
- **[Uptime Kuma Integration](https://github.com/ChristilawD/homelab-dashboard-community/blob/main/docs/wiki/Uptime-Kuma-Integration.md)** — status page setup, the `/kuma/` proxy, monitor naming, the heartbeat strip.
- **[Customization Cookbook](https://github.com/ChristilawD/homelab-dashboard-community/blob/main/docs/wiki/Customization-Cookbook.md)** — themes, per-theme tile copy, Crawler quotes, branding, adding your own theme.
- **[Reverse Proxy & Remote Access](https://github.com/ChristilawD/homelab-dashboard-community/blob/main/docs/wiki/Reverse-Proxy-and-Remote-Access.md)** — basic auth, Authelia/Authentik, Tailscale, and why you never expose the bare dashboard.
- **[Troubleshooting & FAQ](https://github.com/ChristilawD/homelab-dashboard-community/blob/main/docs/wiki/Troubleshooting-and-FAQ.md)** — blank page, stale config, tiles showing DOWN, empty Kuma strip, and the rest of the 11pm problems.

> ⚠️ **Internal LAN use only — there is no authentication.** Neither the
> dashboard nor the Admin page has a login. Keep it on your home network
> and do not port-forward it to the internet.

New here? Start with the [README](https://github.com/ChristilawD/homelab-dashboard-community#readme) for the five-minute quick start.