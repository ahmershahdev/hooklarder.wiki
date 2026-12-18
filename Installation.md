# Installation

HookLarder is self-hosted. Its public website documents the software, and a local or server installation receives and processes actual webhooks.

## Docker Compose

Install Docker with Compose and Node.js 24.

```sh
git clone https://github.com/ahmershahdev/hooklarder.git
cd hooklarder
cp .env.example .env
```

Generate unique passwords and tokens and configure your webhook source and encryption key. Follow the [installation guide](https://ahmershahdev.github.io/hooklarder/docs/) for the exact environment settings.

```sh
docker compose up -d --build
```

Open the console at `http://localhost:3000/app/`. The intake endpoint listens on port 3001 and the API on port 3002.

## Kubernetes

Use the [Helm chart](https://github.com/ahmershahdev/hooklarder/blob/main/charts/hooklarder/README.md) with authenticated MongoDB and NATS JetStream services. Create scoped Kubernetes Secrets first; enable TLS ingress for public traffic.

The [latest release](https://github.com/ahmershahdev/hooklarder/releases/latest) includes installation artifacts, Sigstore verification information and platform-specific SBOMs.

## Verify your installation

Follow the [kind format-change demo](https://github.com/ahmershahdev/hooklarder/blob/main/docs/demo.md) to send a signed fixture, inspect a structural change and replay its original bytes.
