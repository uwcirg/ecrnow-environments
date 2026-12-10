# Development Configuration

Sets up a development deploy of eCRNow (Postgres + app + UI) behind Traefik.

## Prerequisites

- Docker Compose
- An external Docker network named `external_web` shared with Traefik:

      docker network create external_web

## Setup

Copy the default env files:

    cp default.env .env
    for f in *.default; do
        cp "$f" "${f%.default}"
    done

Modify the `.env` file as necessary. Lines that are not commented-out are required; commented lines are optional.

Set at least:

- `BASE_DOMAIN` — public DNS base (hosts will be `ecrnow.${BASE_DOMAIN}` and `ui.${BASE_DOMAIN}`)
- `ECRNOW_SECURITY_KEY` — change from the placeholder for any shared or persistent deploy

Place eRSD / schematron / schema / keystore files under [`../base/ecrnow`](../base/ecrnow) as described in that README when you need validation or EHR Backend Services.

## Deploy

To pull the latest configured docker images, and re-deploy services as necessary, run the following command:

    docker compose pull && docker compose up --detach

## URLs

After Traefik has certificates:

- UI: `https://ui.${BASE_DOMAIN}`
- API: `https://ecrnow.${BASE_DOMAIN}`
