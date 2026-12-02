# Ayush Jaipuriyar

Full stack engineer in Bangalore, India. I build multi-tenant, AI-powered products: Express and PostgreSQL services, React Native
clients, and Cloudflare Workers at the edge. Currently a Full Stack Software Developer at Seabuddy.

- Website: https://ayushjaipuriyar.com
- LinkedIn: https://linkedin.com/in/ayushjaipuriyar
- Email: ayushjaipuriyar21@gmail.com

## What I've built

### ConvoDeck — self-hosted WhatsApp + AI platform

A license-based WhatsApp Business + AI platform that deploys into the customer's own Cloudflare
account with one command (`npx convodeck init`). Meta webhook signature verification, a two-way
inbox, queue-driven AI replies with fan-out, cron health and license checks, and a React 19 dashboard
served as Worker static assets. Meta bills the customer directly, so the platform takes 0% markup.

Stack: TypeScript, Cloudflare Workers, Hono, D1, Queues, R2, React 19, Vite, WhatsApp Cloud API.
Site: https://convodeck.ayushjaipuriyar.com

### Seabuddy — maritime crew wellbeing and ship management

A multi-tenant, AI-powered crew wellbeing and ship-management platform serving 3,000 seafarers across
33 shipping companies. I rebuilt the notification pipeline after write amplification on a 9.4M-row,
9.5GB table pushed the database to its limits, rebuilt chat for ship-scoped communities, added feed
ranking, and built the AI layer on top — including DocuChat, a RAG assistant on Cloudflare AutoRAG,
Workers and Hono. Tenant isolation runs across PostgreSQL, R2 and KV; PDF processing runs on Queues.

The mobile client is Expo/React Native.

### Open source

- [leetcode-mcpserver](https://github.com/ayushjaipuriyar/leetcode-mcpserver) — MCP server with 15+
  tools; median response under 150ms.
- [semantic-release-posthog](https://github.com/ayushjaipuriyar/semantic-release-posthog) —
  semantic-release plugin that mirrors your commit-analyzer decisions into PostHog release
  annotations.

## Stack

TypeScript, Node.js, Python, Go · Cloudflare Workers, D1, Queues, R2 · Postgres, Redis · React,
React Native, Expo, Next.js · Docker, Kubernetes, GitHub Actions

Earlier: cut API latency 45% and automated deployments from roughly two hours to about ten minutes
at Healthtrip.
