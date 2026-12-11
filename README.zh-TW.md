<!-- 翻譯自 README.md(2026-12-11 版)。只翻 "For AI agents" 以上的章節，英文版更新時一起改。 -->

<div align="center">

<h1>time</h1>

<p><strong>time.zyx.tw 的全螢幕時鐘，24 小時制。</strong></p>

[![CI](https://img.shields.io/github/actions/workflow/status/zyx-tw/time/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zyx-tw/time/actions)
[![Live](https://img.shields.io/badge/live-time.zyx.tw-000000?style=flat-square)](https://time.zyx.tw)
[![License](https://img.shields.io/github/license/zyx-tw/time?style=flat-square)](LICENSE)

[English](README.md) | **繁體中文** | [简体中文](README.zh-CN.md)

</div>

在多的螢幕上打開，隔著房間也看得到時間。分頁標題也會顯示時間。

## 功能

- **顯示時間**：大字顯示時、分、秒，每秒更新。
- **顯示在分頁標題**：分頁標題顯示時與分。
- **用本地時區**：用瀏覽器的時區，zh-TW 24 小時格式。

## 快速開始

打開 [time.zyx.tw](https://time.zyx.tw)。

在本機執行：

```sh
bun install
cp .env.example .env.local
bun run dev
```

頁面開在 `http://localhost:3000`。

## 設定

| 參數 | 作用 | 預設 |
|------|------|------|
| `TIME_BIND` | web 容器綁定的位址與 port | `127.0.0.1:3000` |
| `TIME_VERSION` | `compose.yaml` 執行的映像 tag | `latest` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | traces 與 logs 的 OTLP 端點，留空就不送 | 空 |

## 運作方式

一個 Next.js 頁面在瀏覽器裡畫時鐘。沒有資料庫，也沒有機密。

## 其他

給 AI agent 的結構化資訊與開發說明在[英文版](README.md#for-ai-agents)。

## 授權

[MIT](LICENSE)
