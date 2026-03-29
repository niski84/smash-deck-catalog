# Smash Deck catalog

This repository is a **public index** for the “Smash Deck” family of homelab tools: small **Go** services that ship as a **single binary**, serve a **vanilla web UI** (no SPA framework), and talk to one appliance or domain (UniFi, Plex, LG TV, Wyze, etc.).

It does **not** replace those projects; it explains how they fit together and points to each repo.

## What a Smash Deck is

- **One binary** — API + static UI from the same process.
- **stdlib-first Go** — `net/http`, `encoding/json`; no heavy web framework.
- **Operator-focused** — dashboards, toggles, and logs for gear you run at home.

## Deck Hub (meta)

[**deck-hub**](https://github.com/niski84/deck-hub) is a separate supervisor: it discovers apps under `GOPROJECTS`, tracks health, optional **embed** routes, and can start/stop configured binaries. Use it when you want **one front door** to many local dashboards, not as a replacement for any single Smash Deck.

## Related repositories

| Project | Role | Default dev port (see each repo) |
|--------|------|-----------------------------------|
| [unifi-smash-deck](https://github.com/niski84/unifi-smash-deck) | UniFi / Protect dashboards, automations | `8099` |
| [plex-smash-deck](https://github.com/niski84/plex-smash-deck) | Plex-oriented dashboard | `8081` |
| [lg-webos-smash-deck](https://github.com/niski84/lg-webos-smash-deck) | LG webOS TV control | `8088` |
| [wyze-smash-deck](https://github.com/niski84/wyze-smash-deck) | Wyze / camera tooling | `8082` |
| [deck-hub](https://github.com/niski84/deck-hub) | Multi-app hub, discovery, embed | `9110` |

Other **goprojects** tooling (e.g. **ebay-watch**, **ha-wyze-control-analyzer**) may show up in Deck Hub when configured, but they are separate repos with their own READMEs.

## Compared to Scruff

[**git-scruff** (Scruff)](https://github.com/scruff/git-scruff) is **not** a Smash Deck. It is a **destructive Git CLI** for squashing history into a fresh root commit (with backups and safety prompts). It lives in the same workspace as a polished example of how to document a small Go tool; the architecture and audience are different from the dashboards above.

## License

MIT — see [LICENSE](LICENSE).
