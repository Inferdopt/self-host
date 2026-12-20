# self-host

Run inferdopt apps on your own machine with Docker. No platform code here: the image reference, the configuration
and one example organization. Code: [runtime](https://github.com/Inferdopt/runtime).

```sh
cp .env.example .env
docker compose up -d
```

Then open <http://localhost:8080/>. You get Musterfirma, an example company, with the app Kunden and a few
placeholder customers. Nothing calls home: no account, no key, no service of ours.

## What it does today

| | Today | Coming |
|---|---|---|
| Sign-in | None: everyone who reaches the address acts as one person | Any OIDC provider |
| Mail | Off: a mail an app writes is kept in the database, nothing is sent | SMTP |
| AI | Off until you name an endpoint that speaks the Anthropic Messages API | |
| Web search, connectors, PDF and e-invoices | Not available | With the runtime's own door |
| HTTPS | Plain HTTP on this machine's port 8080 | |

## Without sign-in

`RUNTIME_SIGN_IN=none` means what it says: whoever reaches the address is the person `RUNTIME_ACTS_AS` names, with
all their rights. So `compose.yaml` publishes the port on `127.0.0.1` only, and the runtime starts with one warning
line that says so. `RUNTIME_I_PROTECT_THIS_ADDRESS_MYSELF=yes` is in `.env.example` because a container listens
on its own address, not on your machine's loopback.

To reach it from other machines, put a reverse proxy with TLS and a login of its own in front of port 8080 and
write the address people use into `publicUrl` in `export/spec.yaml`. Do not publish the port as it is.

## AI

Set `MODEL_GATEWAY_URL` and `MODEL_GATEWAY_KEY` in `.env` and name the model as `ai.model` in `export/spec.yaml`.
The runtime calls `POST <url>/v1/messages` in the format of the Anthropic Messages API: Anthropic's own API works,
other models through a proxy that translates (LiteLLM, for example). An OpenAI-compatible endpoint alone does not.

## Your own organization

`export/` is what the runtime runs: `spec.yaml` (the organization, its people and apps), `package/` (the apps'
modules) and `rows.yaml` (records for a new database). Change the spec, raise its `generation`, and the runtime
applies it within seconds; each person needs a new `id` (a UUID). An export from inferdopt's cloud will have this
shape, with a database dump in place of `rows.yaml`; neither the export nor loading a dump exists yet.

## Stop, restart, forget

```sh
docker compose down       # stop; the data stays in the volumes
docker compose up -d      # start again
docker compose down -v    # forget everything
```

There are no backups yet: dump the database yourself (`docker compose exec postgres pg_dump -U inferdopt
org_musterfirma`).
