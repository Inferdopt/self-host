# Self-host inferdopt apps

This repository runs inferdopt apps on your own machine, VM or cluster: a Windows server with Docker, a VMware VM or Kubernetes.

It holds no code, only references to released images and the configuration around them. The code is in [runtime](https://github.com/inferdopt/runtime).

> **Status:** not runnable yet. Images are published once the runtime's standalone mode lands (see the [roadmap](https://github.com/inferdopt/runtime/blob/main/ROADMAP.md)). Until then, `compose.yaml` shows the intended shape.

## Run

```sh
cp .env.example .env    # fill in mail, AI and login
docker compose up -d
```

## What you need

| | Example |
|---|---|
| Mail | any SMTP server |
| AI | any OpenAI-compatible endpoint: Azure OpenAI or a local model |
| Login | any OIDC provider: Microsoft Entra ID, Keycloak |
| Web search (optional) | SearXNG, included as a profile |

## Coming from inferdopt's cloud

Put your export next to `compose.yaml` and start. The export includes the apps, the data, the people and their roles, and a list of the connections you have to set up again.
