<p align="center">
  <a href="https://herogpu.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/readme-banner-night.png" />
      <img src="./assets/readme-banner-day.png" alt="herogpu (formerly ZeroGPU)" width="100%" />
    </picture>
  </a>
</p>

<h1 align="center">Herogpu (formerly ZeroGPU)</h1>

<p align="center">
  <strong>Save on AI inference by day, Earn from idle compute by night</strong><br/>
  Run production workloads with lower cost and lower latency — horizontal scale across edge devices, one familiar API surface.
</p>

<p align="center">
  <a href="https://platform.herogpu.com">
    <img src="https://img.shields.io/badge/Platform-Dashboard-22c55e?style=for-the-badge" alt="Open herogpu platform" />
  </a>
  &nbsp;
  <a href="https://herogpu.com/">
    <img src="https://img.shields.io/badge/Website-herogpu.com-22c55e?style=for-the-badge" alt="Herogpu website" />
  </a>
  &nbsp;
  <a href="https://docs.herogpu.com">
    <img src="https://img.shields.io/badge/Docs-docs.herogpu.com-111827?style=for-the-badge" alt="Herogpu documentation" />
  </a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/zerogpu-api"><img src="https://img.shields.io/npm/v/zerogpu-api?style=flat-square&label=npm" alt="npm version" /></a>
  <a href="https://pypi.org/project/zerogpu-api/"><img src="https://img.shields.io/pypi/v/zerogpu-api?style=flat-square&label=pypi" alt="PyPI version" /></a>
  <a href="https://github.com/zerogpu/zerogpu-router"><img src="https://img.shields.io/github/stars/zerogpu/zerogpu-router?style=flat-square&logo=github" alt="Router repository stars" /></a>
  <a href="https://github.com/zerogpu/SDK"><img src="https://img.shields.io/badge/Related-SDK-111827?style=flat-square" alt="Herogpu SDK monorepo" /></a>
</p>

<p align="center">
  <img src="./assets/herogpu-platform.gif" alt="herogpu platform: dashboard with API key snippets, model catalog, and a first API call run from Getting Started" width="720"/>
</p>

---

## Why herogpu

- **Lower cost** — Inference on idle edge compute instead of always renting centralized GPU capacity.
- **Geo-aware routing** — Requests land on nearby capacity so latency stays predictable for real users.
- **Edge-native models** — Nano language models (NLMs) tuned for edge and cloud, not only downsized cloud stacks.
- **OpenAI-compatible API** — `POST /v1/responses` and `POST /v1/chat/completions` with request shapes you already know.
- **Cloud fallback** — When edge is unavailable, the same API path falls back to cloud without a second integration story.
- **Typed SDKs** — Official clients on [npm](https://www.npmjs.com/package/zerogpu-api) (`zerogpu-api`) and [PyPI](https://pypi.org/project/zerogpu-api/) (`pip install zerogpu-api` → `import zerogpu`), plus Go, Ruby, Java, Rust, C#, PHP, and Swift in the [**SDK**](https://github.com/zerogpu/SDK) monorepo.

---

## API at a glance

| | |
| --- | --- |
| **Base URL** | `https://api.herogpu.com/v1` |
| **Primary paths** | `POST /v1/responses` · `POST /v1/chat/completions` |
| **Headers** | `x-api-key`, `Content-Type: application/json` (optional: `x-project-id`) |
| **Reference** | [Responses API](https://docs.herogpu.com/api-reference/responses) · [Chat completions](https://docs.herogpu.com/api-reference/chat-completions) |

```bash
curl https://api.herogpu.com/v1/responses \
  -H "x-api-key: $HEROGPU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3.1-8b-instruct-fast",
    "input": "Summarize: NASA announced that its Artemis III mission is now scheduled for late 2026 ..."
  }'
```

Set `HEROGPU_API_KEY` the same way you do in the platform dashboard snippets. Full authentication, models, and error semantics live in **[docs.herogpu.com](https://docs.herogpu.com)**.

---

## Highlighted repositories

| Repository | What you’ll find there |
| --- | --- |
| [**zerogpu/SDK**](https://github.com/zerogpu/SDK) | Official Fern-generated API clients, smoke tests, and publishing workflows for npm/PyPI packages. |
| [**zerogpu/docs**](https://github.com/zerogpu/docs) | Documentation source and deep links into [docs.herogpu.com](https://docs.herogpu.com). |
| [**zerogpu/zerogpu-router**](https://github.com/zerogpu/zerogpu-router) | Task router for AI agents — Claude Code and OpenClaw plugins that offload summarization, classification, PII redaction, and extraction to nano models via the `zerogpu` CLI, with per-call cost savings. |
