<!-- 翻译自 README.md(2026-12-11 版)。只翻 "For AI agents" 以上的章节，英文版更新时一起改。 -->

<div align="center">

<h1>time</h1>

<p><strong>time.zyx.tw 的全屏幕时钟，24 小时制。</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx-tw/time/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx-tw/time/actions)
[![Live](https://img.shields.io/badge/live-time.zyx.tw-000000?style=flat-square)](https://time.zyx.tw)
[![License](https://img.shields.io/github/license/zyx-tw/time?style=flat-square)](LICENSE)

[English](README.md) | [繁體中文](README.zh-TW.md) | **简体中文**

</div>

在多的屏幕上打开，隔着房间也看得到时间。分页标题也会显示时间。

## 功能

- **显示时间**：大字显示时、分、秒，每秒更新。
- **显示在分页标题**：分页标题显示时与分。
- **用本地时区**：用浏览器的时区，zh-TW 24 小时格式。

## 快速开始

打开 [time.zyx.tw](https://time.zyx.tw)。

在本机运行：

```sh
bun install
cp .env.example .env.local
bun run dev
```

页面开在 `http://localhost:3000`。

## 设置

| 参数 | 作用 | 预设 |
|------|------|------|
| `TIME_BIND` | web 容器绑定的地址与 port | `127.0.0.1:3000` |
| `TIME_VERSION` | `compose.yaml` 运行的映像 tag | `latest` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | traces 与 logs 的 OTLP 端点，留空就不送 | 空 |

## 运作方式

一个 Next.js 页面在浏览器里画时钟。没有数据库，也没有机密。

## 其他

给 AI agent 的结构化信息与开发说明在[英文版](README.md#for-ai-agents)。

## 授权

[MIT](LICENSE)
