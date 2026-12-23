# Kling API examples: Kling 4.0, 4.0 Flash, v3 and Omni (useapi.net)

Runnable Node.js examples for the [Kling API](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), a third-party REST API for [Kling AI](https://kling.ai/app) by [Kuaishou Technology](https://www.kuaishou.com/en). It uses your [Kling AI subscription](https://kling.ai/app/membership/membership-plan): Free, Standard $8.80, Pro $32.56, Premier from $80.96 or Ultra+ $544.99 a month (as of November 2026). The Free plan runs only text-to-speech and face detection, so videos need Standard or higher.

The examples make Kling 4.0, 4.0 Flash, 3.0, 3.0 Turbo and 2.6 video (text-to-video, image-to-video with keyframes, multi-shot, motion control, native sound), Omni O1, 3.0, 4.0 and 4.0 Flash video from references, talking lip-sync avatars with text-to-speech, Kling Image 4.0 images up to 8K with product pages and web designs, and KOLORS 3.0 images, with curl calls for lip-sync and upscale. The API also runs Kling 4.5 Preview, 3 to 45 seconds with sound, as a 480p draft or in 1080p ([how it works](#is-there-a-kling-45-api)). A hosted MCP server adds 46 tools for AI assistants. You don't need a Kling developer account.

Each example reads a list of prompts from `prompts.json`, submits them through the useapi.net Kling API, polls each task until it is final, and downloads every result — preferring the clean, non-watermarked master — so you can queue a batch and come back to the winners.

| Example | What it does | Tutorial |
|---|---|---|
| [`image-4/`](./image-4) | Batch-generate Kling Image 4.0 images (`omni_version: v4`): 2K, 4K and 8K, Series Mode stories, style, tone and font presets, product detail pages and web designs | [How to Generate Kling Image 4.0 Images via the Kling API](https://useapi.net/docs/articles/kling-image-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| [`kling-4/`](./kling-4) | Batch-generate Kling 4.0 (`kling-v4-0`) video: 3–30 s, 720p, 1080p or 4K, HDR at 1080p and 4K, stereo audio, `21:9`, directed multi-shot, and image-to-video from a start frame, keyframes and an end frame, up to 10 images in total. Kling 4.0 Flash (`kling-v4-0-flash`): 720p, 3–20 s, from a prompt or a start frame | [How to Generate Kling 4.0 Video via the Kling API](https://useapi.net/docs/articles/kling-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| [`text-to-video/`](./text-to-video) | Batch-generate Kling 4.0 / 4.0 Flash / v3 / v2.x video from text prompts (with notes on adapting it to the image-to-video frames endpoint) | [How to Generate AI Video with Kling v3 via the Kling API](https://useapi.net/docs/articles/kling-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| [`omni/`](./omni) | Batch-generate Kling Omni video (`o1`, `v3`, `v4` or `v4-flash`) — multi-image reference, saved Video Elements, v3 multi-shot sequences, and edits of your own video (`video_mode: transform`) | [Multi-Reference & Multi-Shot Video with Kling Omni](https://useapi.net/docs/articles/kling-omni-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| [`lip-sync/`](./lip-sync) | Batch-generate talking lip-sync avatars from an image + TTS text or an audio file | [Kling Lip-Sync Avatars, Motion Control & Image Generation](https://useapi.net/docs/articles/kling-features-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| [`motion-control/`](./motion-control) | Batch-transfer motion from a reference video onto a still image | [Kling Lip-Sync Avatars, Motion Control & Image Generation](https://useapi.net/docs/articles/kling-features-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| [`image-generation/`](./image-generation) | Batch-generate images with Kolors (`kling-v3-0` text-to-image + `@image_N` references) | [Kling Lip-Sync Avatars, Motion Control & Image Generation](https://useapi.net/docs/articles/kling-features-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| [`n8n/`](./n8n) | An n8n workflow: a Google Sheet queue (plus a form) that makes Kling 4.0 / 4.0 Flash / v3 videos and spreads them across several Kling accounts, writes each task id at once, and optionally saves the results to Google Drive | [Run several Kling accounts](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#run-several-kling-accounts) |

Swap the person or the product in a video you filmed, or restyle it with a prompt: [How to Swap a Person or Product in Your Own Video with AI](https://useapi.net/docs/articles/swap-person-or-product-in-video-api) runs the same clip through Google Flow, HappyWan, Kling and PixVerse, with the price of an 8-second edit and curl for each. [Edit a Video with Kling 4.0](https://useapi.net/blog/261212?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) shows one clip turned from summer to winter and from golden hour to neon night, with the prompts and code.

The article in other languages: [中文](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-zh) · [日本語](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-ja) · [Português](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-pt) · [Español](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-es) · [Tiếng Việt](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-vi) · [Bahasa Indonesia](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-id) · [ไทย](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-th).

## Quick start

You need [Node.js](https://nodejs.org) v21 or newer (no dependencies to install), a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), and a connected [Kling account](https://useapi.net/docs/start-here/setup-kling?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) (one [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) covers every useapi.net API and 3 Kling accounts):

```bash
git clone https://github.com/useapi/kling-api.git
cd kling-api/text-to-video
node ./kling.mjs <API_TOKEN> <EMAIL>
```

`API_TOKEN` is your useapi.net token and `EMAIL` is your connected Kling account email — every script looks the account up by email automatically. Edit `prompts.json` in each folder to queue your own prompts. The preview MP4 a task returns is watermarked, so the video examples save the clean master through [GET /assets/download](https://useapi.net/docs/api-kling-v1/get-kling-assets-download?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), which needs a paid Kling AI subscription. Every supported parameter is documented on the [POST /videos/text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [POST /videos/omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [POST /avatars/video](https://useapi.net/docs/api-kling-v1/post-kling-avatars-video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [POST /videos/motion-create](https://useapi.net/docs/api-kling-v1/post-kling-videos-motion-create?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), and [POST /images/kolors](https://useapi.net/docs/api-kling-v1/post-kling-images-kolors?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) endpoint pages.

## MCP server

[![Kling MCP connector](https://glama.ai/mcp/connectors/net.useapi/kling/badges/score.svg)](https://glama.ai/mcp/connectors/net.useapi/kling)

useapi.net also runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for Kling, so an AI assistant such as Claude Code, Cursor or VS Code Copilot can use it with your Kling AI subscription. It has 46 tools: Kling 4.5 Preview, 4.0, 4.0 Flash, v3 and Omni video from text, images, keyframes or references, motion control, talking avatars, lip-sync, sound and extend, Omni and Kolors images, image upscale, 1080p from a Kling 4.5 draft, plus elements, voices, avatars, uploads and tasks. Nothing to install or run locally.

- Endpoint: `https://api.useapi.net/v1/kling/mcp`
- Transport: Streamable HTTP
- Authorization: your useapi.net API token in the `Authorization: Bearer …` header, and an account connected with the [Kling setup](https://useapi.net/docs/start-here/setup-kling?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)
- Listed in the official MCP Registry as `net.useapi/kling`

Claude Code:

```bash
claude mcp add --transport http useapi-kling https://api.useapi.net/v1/kling/mcp --header "Authorization: Bearer YOUR_API_TOKEN"
```

Cursor, VS Code, Windsurf and the full tool list: [Kling MCP server docs](https://useapi.net/docs/api-kling-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api). useapi.net is a third-party API, not affiliated with Kuaishou Technology or Kling AI.

## Use with Claude Code

This repo is also a Claude Code plugin marketplace. The plugin adds the hosted Kling MCP server, and reads your token from the `USEAPI_TOKEN` environment variable, so set it before you start Claude Code:

```bash
export USEAPI_TOKEN=user:12345-...      # your useapi.net API token
```

Then, inside Claude Code:

```
/plugin marketplace add useapi/kling-api
/plugin install kling@useapi-kling
```

On Claude Code 2.1.275 or later, `/plugin install kling --marketplace useapi/kling-api` does both in one step. Run `/mcp` to check that `useapi-kling` is connected.

## Use with Gemini CLI

This repo is also a Gemini CLI extension with the same MCP server:

```bash
gemini extensions install https://github.com/useapi/kling-api
```

The install asks for your useapi.net API token and keeps it in the system keychain. Change it later with `gemini extensions config useapi-kling`, and check the connection with `gemini mcp list`.

## Common questions

<!-- Official API figures in these answers: https://kling.ai/dev/pricing, verified 2026-11-05 (docs/articles/kling-4-api-pricing.md): Kling 4.0 and 4.0 Flash "fully launched" (Kling 4.0 was "coming soon" until at least 2026-10-25 and live on 2026-10-28), sold only in the 4.0 packs from $500 for 3,250 units ($0.153846 a unit, 180 days): 4.0 1 unit/s at 720p and 1.5 at 1080p = $0.154 / $0.231 a second ($0.77 / $1.15 per 5 s), 4.0 Flash 0.6 unit/s at 720p = $0.092 a second ($0.46 per 5 s). Other video packs from $700, Kling 3.0 1080p with sound ~$0.168/s = $0.84 per 5 s (verified 2026-10-18). Plan figures: the price table on useapi.net/docs/api-kling-v1, regular renewal price (Standard $8.80 / 660, Pro $32.56 / 3,000, Premier 8K $80.96 / 8,000 credits a month, read 2026-10-21), at the full price verified 2026-11-05 (Kling's limited-time 10% subscriber discount on Kling 4.0 has ended): 4.0 10 credits/s at 720p and 15 at 1080p on every plan, 4.0 Flash 6 credits/s at 720p (kling-v4-0-flash and omni v4-flash, live through useapi.net since 2026-11-05). Pro 5 s: 4.0 720p 50 cr = $0.54, 1080p 75 cr = $0.81, Flash 30 cr = $0.33; Premier 1080p $80.96 / 8,000 x 15 = $0.152 a second. The useapi.net subscription is not part of the per-video math. -->

### Is there a Kling 4.5 API?

Yes, through useapi.net. Kling 4.5 Preview (`kling-v4-5-preview`) runs on your Kling AI subscription, Standard or higher, in [text-to-video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) and [image-to-video](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) with a start and an end frame. It makes videos of 3 to 45 seconds, always with sound. Make a 480p draft first, then [POST /videos/upscale](https://useapi.net/docs/api-kling-v1/post-kling-videos-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) turns the one you like into the same video in 1080p.

On Kling Pro, a 5-second draft costs $0.11 and a 5-second 1080p video $0.54. That is Kling's launch price until December 21, 2026. After that they cost $0.22 and $0.81. The upscale costs as much as a 1080p video of the same length, on top of the draft. Kling's own [developer API](https://kling.ai/dev/pricing) lists no price for this model yet (as of December 14, 2026).

### Is there a Kling 4.0 API?

Yes, through useapi.net. Kling 4.0 (`kling-v4-0`) runs on your Kling AI subscription in [text-to-video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [image-to-video with keyframes](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) and [Omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): 3 to 30 second clips with stereo sound, 720p, 1080p or 4K, HDR at 1080p and 4K, and 21:9, plus the lower-cost 720p Kling 4.0 Flash (`kling-v4-0-flash`). On Kling Premier that is $0.152 a second at 1080p, against $0.231 on Kling's own [developer API](https://kling.ai/dev/pricing), which sells Kling 4.0 in prepaid packs from $500 (as of November 5, 2026). [Every route compared](https://useapi.net/docs/articles/kling-4-api-pricing?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api).

### How much does the Kling API cost?

Through useapi.net, a 5-second Kling 3.0 video at 1080p with sound costs $0.65 on Kling's Pro subscription, against about $0.84 on Kling's developer API, which also needs a prepaid video pack from $700 (as of October 2026). On Pro, a 5-second Kling 4.0 video costs $0.54 at 720p and $0.81 at 1080p, and Kling 4.0 Flash $0.33 (as of November 5, 2026). Text-to-speech and face detection are free. The [price table](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#pricing) covers every model and subscription.

### Do I need a Kling API key?

Through useapi.net, you use our [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), not a Kling developer key, and connect your Kling account once with its email and password through [Setup Kling](https://useapi.net/docs/start-here/setup-kling?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api). A free Kling AI account runs text-to-speech and face detection, and videos need Standard or higher. Sign up for Kling with an email address, since Gmail and Apple sign-in accounts aren't supported.

### Is there a Kling MCP server?

Yes, through useapi.net: a hosted [Kling MCP server](https://useapi.net/docs/api-kling-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) with 46 tools for Claude Code, Cursor, VS Code and other MCP clients, running on your Kling AI subscription with nothing to install. This repo also adds it in one step as a [Claude Code plugin](#use-with-claude-code) or a [Gemini CLI extension](#use-with-gemini-cli).

### How many Kling accounts can I connect?

Through useapi.net, each $15/month subscription covers 3 Kling accounts, and each extra $10/month subscription adds 3 more (as of October 2026). A request without an `email` goes to one of your accounts that has a free job slot, [GET scheduler/available](https://useapi.net/docs/api-kling-v1/get-kling-scheduler-available?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) shows those slots, and the [n8n queue](./n8n) spreads a Google Sheet of Kling 4.0 jobs across them.

More answers: [Kling API questions](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#questions) and the [Kling v3 tutorial FAQ](https://useapi.net/docs/articles/kling-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#frequently-asked-questions).

## Tutorials

- [How to Generate Kling Image 4.0 Images via the Kling API](https://useapi.net/docs/articles/kling-image-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): Kling Image 4.0 at 8K, Series Mode, style, tone and font presets, product detail pages and web designs, with real runs and costs. Video: [real 8K, Series Mode, product pages and web designs](https://youtube.com/shorts/w6fuGeWJlNE)
- [How to Generate Kling 4.0 Video via the Kling API](https://useapi.net/docs/articles/kling-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): Kling 4.0 text-to-video, image-to-video and start/end keyframes, with real outputs and credit costs, plus the lower-cost Kling 4.0 Flash. Videos: [four real Kling 4.0 clips with sound](https://youtube.com/shorts/Xr73upGKG2c), [a 10-second Kling 4.0 Flash clip](https://www.youtube.com/watch?v=EGWY2mJ5yOk)
- [Kling 4.0 API Pricing: Every Route, Compared](https://useapi.net/docs/articles/kling-4-api-pricing?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): Kling 4.0 and 4.0 Flash price per second on each Kling plan, on Kling's developer API and at resellers
- [How to Generate AI Video with Kling v3 via the Kling API](https://useapi.net/docs/articles/kling-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): text-to-video and start/end-frame image-to-video, the model lineup, and pricing
- [How to Generate Multi-Reference & Multi-Shot Video with Kling Omni via the Kling API](https://useapi.net/docs/articles/kling-omni-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): blend image references, reuse saved Video Elements, and storyboard a multi-shot sequence
- [Kling Lip-Sync Avatars, Motion Control & Image Generation via the Kling API](https://useapi.net/docs/articles/kling-features-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): talking avatars with text-to-speech, motion transfer, and KOLORS images
- [Sora 2 API Alternatives Compared, With Code: Seedance 2.5, Omni Flash, MiniMax H3, Kling v3](https://useapi.net/docs/articles/sora-2-api-alternatives?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): the same brief on four models, Kling v3 among them

## 中文说明

这是 [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) 托管的可灵 API（Kling API）示例代码（Node.js）。通过 REST API 调用 可灵 4.0（Kling 4.0）、可灵 4.0 Flash、v3 和 v2.x 视频：文生视频、带首尾帧的图生视频、Omni 多图参考与多镜头、动作控制、对口型数字人（TTS 配音），以及 Kolors 图片生成。

- 使用你的可灵 AI（Kling AI）网站订阅：免费版、Standard 8.80 美元、Pro 32.56 美元、Premier 80.96 美元起或 Ultra+ 544.99 美元/月（截至 2026 年 11 月），无需可灵开发者账号或开发者 API Key。免费版只能使用文字转语音和人脸检测，生成视频需要 Standard 或更高套餐。
- 可灵 4.0：3–30 秒视频，720p 或 1080p，自带立体声音频。可灵 4.0 Flash（`kling-v4-0-flash`，Omni 中为 `omni_version: v4-flash`）：自 2026 年 11 月 5 日起可通过 useapi.net 使用，是更低价的 720p 版本，3–20 秒，自带音频，图生视频只用首帧。可灵官方 [开发者 API](https://kling.ai/dev/pricing) 已正式上线可灵 4.0 和 4.0 Flash，但只通过 4.0 专用预付资源包销售，起价 500 美元（3,250 单位，有效期 180 天）（截至 2026 年 11 月 5 日）。
- 价格：通过 useapi.net，以可灵 Pro 订阅（每月 32.56 美元，3,000 积分）计，5 秒可灵 4.0 视频 720p 约 0.54 美元、1080p 约 0.81 美元，5 秒可灵 4.0 Flash 视频约 0.33 美元（可灵对会员的 4.0 限时 9 折已结束，截至 2026 年 11 月 5 日），可灵官方开发者 API 分别约 0.77、1.15 和 0.46 美元。5 秒 1080p 带声音的可灵 3.0 视频约 0.65 美元，而可灵官方开发者 API 约 0.84 美元，且视频资源包起价 700 美元（截至 2026 年 10 月）。
- 另有托管的 MCP 服务器（46 个工具，支持可灵 4.5 Preview、4.0 和 4.0 Flash），可在 Claude Code、Cursor、VS Code 中直接使用。

主要示例：[`kling-4/`](./kling-4)（可灵 4.0 和 4.0 Flash）、[`image-4/`](./image-4)（可灵图像 4.0：8K、系列模式、商品详情页和网页设计）、[`text-to-video/`](./text-to-video)、[`omni/`](./omni)、[`lip-sync/`](./lip-sync)、[`motion-control/`](./motion-control)、[`image-generation/`](./image-generation)。快速开始见上方 [Quick start](#quick-start)；教程：[How to Generate Kling 4.0 Video via the Kling API](https://useapi.net/docs/articles/kling-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)；完整文档：[Kling API](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)，账号绑定：[Kling setup](https://useapi.net/docs/start-here/setup-kling?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)。

useapi.net 是第三方 API，与快手科技及可灵 AI 无关联。

可灵现在能用吗？查看[状态页面](https://useapi.net/status?api=kling&utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)。

## About useapi.net

[useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) is a third-party REST API for AI services. The Kling API runs on your [Kling AI subscription](https://kling.ai/app/membership/membership-plan), so each video costs its share of the subscription's credits instead of a prepaid developer pack. See the models and prices on the [Kling API overview](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) and every service in the [model matrix](https://useapi.net/model-matrix?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api).

Is Kling working right now? See the [status page](https://useapi.net/status?api=kling&utm_source=github.com&utm_medium=referral&utm_campaign=kling-api).

Visit our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api) for any support questions and concerns.

We regularly post guides and tutorials on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.
