<div align="center">

<h1>time</h1>

<p><strong>A full-screen clock at time.zyx.tw, in 24-hour Taiwan time.</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx-tw/time/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx-tw/time/actions)
[![Live](https://img.shields.io/badge/live-time.zyx.tw-000000?style=flat-square)](https://time.zyx.tw)
[![License](https://img.shields.io/github/license/zyx-tw/time?style=flat-square)](LICENSE)

**English** | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

</div>

Open it on a spare screen to see the time from across the room. The tab title shows the time too.

## Features

- **Show the time**: hours, minutes and seconds in large digits, updated every second.
- **Title the tab**: the tab title shows hours and minutes.
- **Use the local zone**: the browser's own time zone, in the zh-TW 24-hour format.

## Quick start

Open [time.zyx.tw](https://time.zyx.tw).

To run it locally:

```sh
bun install
cp .env.example .env.local
bun run dev
```

The page opens at `http://localhost:3000`.

## Configuration

| Key | Sets | Default |
|-----|------|---------|
| `TIME_BIND` | Address and port that the web container binds to | `127.0.0.1:3000` |
| `TIME_VERSION` | Image tag that `compose.yaml` runs | `latest` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP endpoint for traces and logs. Empty sends nothing | empty |

## How it works

One Next.js page renders the clock in the browser. There is no database and no secret.

## For AI agents

Facts for coding agents and LLM tools. The rules for changing the code are in [AGENTS.md](AGENTS.md).

- **Summary**: Next.js page that shows a full-screen 24-hour clock.
- **Type**: web
- **Interfaces**: HTTP `https://time.zyx.tw`
- **Install**: `bun install`
- **Run**: `bun run dev`
- **Verify**: `curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/` prints `200`
- **Config**: `TIME_BIND`, `TIME_VERSION`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_SERVICE_NAME`
- **Secrets**: the OTLP headers, in `.env` on the host
- **Limits**: the time comes from the device clock.

## Development

```sh
git clone https://github.com/zyx-tw/time && cd time
bun install
bun run typecheck && bun run lint && bun run format:check
```

CI runs the typecheck, lint and Prettier, builds the image and smoke-tests it. A merge to main deploys the image.

## License

[MIT](LICENSE)
