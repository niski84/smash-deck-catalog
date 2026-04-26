# Smash Deck

A family of self-hosted dashboards for the homelab. Each one is a single-binary Go service that gives you a clean web UI for a specific piece of home or lab infrastructure.

## Philosophy

- Single-binary Go deployments. No runtime, no container needed.
- One dashboard per service. Each piece of hardware or platform gets its own focused interface.
- Self-hosted. Your data stays on your network.
- Clarity over cleverness.

## The Decks

| Deck | What It Controls | Link |
|------|------------------|------|
| UniFi | UniFi controllers, VLANs, cameras | [unifi-smash-deck](https://github.com/niski84/unifi-smash-deck) |
| Wyze | Wyze cameras and home devices | [wyze-smash-deck](https://github.com/niski84/wyze-smash-deck) |
| LG webOS | LG smart TV control | [lg-webos-smash-deck](https://github.com/niski84/lg-webos-smash-deck) |
| Plex | Plex media server | [plex-smash-deck](https://github.com/niski84/plex-smash-deck) |
| PiKVM | PiKVM with WebRTC and OCR | [picavium-smash-deck](https://github.com/niski84/picavium-smash-deck) |

## Architecture

Each deck is independent and runs on its own port. Common patterns across all decks:

- Go backend with a small embedded HTML/CSS/JS frontend
- Configuration via environment variables
- Local persistence (typically SQLite or flat files)
- HTMX or vanilla JS for the UI, no heavy framework

## Deck Hub

deck-hub is a separate supervisor that ties the decks together. It discovers running decks on the local workspace, tracks their health, and provides a single front door to all of them. Use it when you want one entry point to many local dashboards.

## License

MIT
