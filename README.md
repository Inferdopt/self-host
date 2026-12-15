# self-host

Run inferdopt apps on your own server, VM or Kubernetes. No code here, only image references and configuration. Code: [runtime](https://github.com/Inferdopt/runtime).

> **Status:** not runnable yet. Images come with [roadmap step 7](https://github.com/Inferdopt/runtime/issues/7).

```sh
cp .env.example .env    # mail, AI, login
docker compose up -d
```

| You need | For example |
|---|---|
| Mail | any SMTP server |
| AI | any OpenAI-compatible endpoint |
| Login | any OIDC provider |
| Web search (optional) | SearXNG, included |

Coming from inferdopt's cloud: put your export next to `compose.yaml` and start.
