# geofed aggregate node

Run a node of [geofed](https://github.com/geofed-nl/geofed), the federated local search engine.

An **aggregate node** holds no index of its own. Every search on it asks the nodes below it, live, and merges their results. Crawl nodes and other aggregate nodes can hang under it, as deep as needed: Nederland → Noord-Brabant → Vught.

This repository holds only what you need to run one: Docker Compose, Caddy for HTTPS, and a settings file. The software comes from the [geofed](https://github.com/geofed-nl/geofed) image. Click **Use this template** to make your own copy.

## Start

You need a server with Docker, ports 80 and 443 open, and a DNS name pointing at the server.

```bash
git clone https://github.com/geofed-nl/aggregate-node.git && cd aggregate-node
cp .env.example .env      # fill in GEOFED_HOST and GEOFED_ADMIN_PASSWORD
docker compose up -d
```

Open `https://<GEOFED_HOST>`. You don't need a region file: the node starts empty and waits to be set up.

## Set it up

Click **Inloggen** with the password from `.env`, then go to **Instellingen**:

1. **Gebied:** upload the outline of the area as GeoJSON (for example from PDOK), or draw it on the map. Until this is done, the node stays out of the federation.
2. **Naam** and **Beheerder:** the name of the node and who runs it. The contact details also go into the crawler's User-Agent.
3. **Federatie:** the address of the aggregate node directly above this one. Its operator then sees the request and adds this node. Under a domain, the parent follows from the name (noord-brabant.geofed.nl hangs under geofed.nl) and the parent adds the node by itself.

On **Status**, nodes that chose this one as their parent appear under **Aanmeldingen**. Click **Toevoegen** to include them (under a domain this happens automatically).

## Day to day

Logged in, you see what visitors don't:

- **Status:** every node below this one, checked live: online, offline or slow, with its answer time and who runs it.
- **Status → Gemist:** searches on this node of the last 30 days that found nothing or little, with what people searched next. Only counted per day: no IP addresses, nothing about who searched. The **Contact** page tells visitors this.
- **Instellingen → Systeem:** the geofed version and the commit it was built from, memory, searches and answer times since the start, and the usual answer time of each node below.

## Settings

`.env.example` lists every setting; the optional ones are commented out with their defaults. A setting only reaches the node if `docker-compose.yml` lists it under `environment`, so add a line there for anything new.

The page's language is `GEOFED_LANG` (default `nl`). To serve it in more than one, list them in `GEOFED_LANGS`, e.g. `nl,en`: visitors then get their browser's language and can switch. Each language needs texts in geofed ([Languages](https://github.com/geofed-nl/geofed#languages)); so far there is Dutch.

## Under a domain

If the federation runs under one domain (e.g. `geofed.nl`), its DNS owner gives this node its name, for example `noord-brabant.geofed.nl`. Set `GEOFED_HOST` to that name and `GEOFED_DOMAIN` to the domain. See [docs/DEPLOY.md](https://github.com/geofed-nl/geofed/blob/main/docs/DEPLOY.md).

## Keep it running

| | |
|---|---|
| Update | `docker compose pull && docker compose up -d`. **Instellingen → Systeem** shows the commit you run |
| Logs | `docker compose logs -f geofed` |
| Back up | the `data` volume: settings, region, the nodes below it (`children.json`) and the admin password |
| Change a setting or the password | edit `.env`, then `docker compose up -d` |

## License

[EUPL-1.2](LICENSE), like geofed itself.
