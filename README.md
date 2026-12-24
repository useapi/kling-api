# Kling API examples: Kling 4.0, 4.0 Flash, v3, Omni and 4.5 Preview (useapi.net)

Runnable Node.js examples for the [Kling API](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), a third-party REST API for [Kling AI](https://kling.ai/app) by [Kuaishou Technology](https://www.kuaishou.com/en). It uses your [Kling AI subscription](https://kling.ai/app/membership/membership-plan): Free, Standard $8.80, Pro $32.56, Premier from $80.96 or Ultra+ $544.99 a month (as of December 2026). The Free plan has no monthly credits. With credits you buy it makes 720p videos, and 1080p and 4K need Standard or higher.

The examples make Kling 4.0, 4.0 Flash, 3.0, 3.0 Turbo and 2.6 video, Kling Omni video from references, talking lip-sync avatars, Kling Image 4.0 images up to 8K and KOLORS 3.0 images. The API does more: Kling 4.5 Preview, videos of up to 2 minutes, HDR and Dolby Vision. The [table below](#models-and-features) has every model and feature. A hosted MCP server adds 46 tools for AI assistants. You don't need a Kling developer account.

[![A hummingbird hovering at a red hibiscus flower, a frame of a 5-second 4K video made with Kling 4.0 through the useapi.net Kling API](https://media.useapi.net/kling/2026-11-19-kling-4-4k-hdr/kling-4-0-hummingbird-4k-5s-poster.jpg)](https://useapi.net/docs/articles/kling-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#examples)

*A frame of a 5-second Kling 4.0 video in 4K, from one prompt. The video and its prompt are in [the Kling 4.0 tutorial](https://useapi.net/docs/articles/kling-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#examples).*

## New in December 2026

- December 14: [Kling 4.5 Preview](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), 3 to 45 seconds with sound. Make a cheap 480p draft, then turn the one you like into [the same video in 1080p](https://useapi.net/docs/api-kling-v1/post-kling-videos-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)
- December 12: [long videos](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), up to 120 seconds with sound in one request, with Kling Omni 4.0
- December 12: [extend](https://useapi.net/docs/api-kling-v1/post-kling-videos-extend?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) works on newer Kling videos and on your own videos, and adds up to 60 seconds at the end or inside the video
- December 12: [edit a video with Kling 4.0](https://useapi.net/blog/261212?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) by prompt, and make [Dolby Vision](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) video in 4K

## Models and features

| Model or feature | What it does | Docs |
|---|---|---|
| Kling 4.5 Preview (`kling-v4-5-preview`) | Text to video, and image to video with a start and an end frame. 3 to 45 seconds, always with sound, as a 480p draft or in 1080p | [text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [image2video-frames](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Kling 4.5 draft to 1080p | Makes a finished 1080p video from a 480p draft, with the same shots, motion, length and shape, up to 14 days after the draft | [videos/upscale](https://useapi.net/docs/api-kling-v1/post-kling-videos-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Kling 4.0 (`kling-v4-0`) | Text to video, image to video, keyframes and multi-shot. 3 to 30 seconds in 720p, 1080p or 4K, with stereo sound | [text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [image2video-frames](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Kling 4.0 Flash (`kling-v4-0-flash`) | The lower-cost Kling 4.0: 720p, 3 to 20 seconds, with sound | [text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| HDR and Dolby Vision | `hdr` makes HDR video with Kling 4.0 in 1080p or 4K. `dolby_vision` makes Dolby Vision video in 4K, on Premier and higher plans and Team plans | [text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Long video (`long_video`) | One Kling Omni 4.0 video of up to 120 seconds with sound, in 720p or 1080p | [videos/omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Extend a video | Adds 3 to 60 seconds to a Kling video or to your own video of up to 60 seconds, at the end or at the second you choose | [videos/extend](https://useapi.net/docs/api-kling-v1/post-kling-videos-extend?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Edit a video by prompt | Changes the season, light, place or outfit and keeps the motion, with Kling Omni 4.0, 3.0 or O1 (`video_mode: transform`) | [videos/omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Kling Omni 4.0, 4.0 Flash, 3.0 (O3) and O1 | Video from reference images, videos and saved elements, such as the same person or product in every shot | [videos/omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Kling 3.0 and 3.0 Turbo | 3 to 15 seconds with sound. Kling 3.0 also makes multi-shot video | [text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Kling 2.6, 2.5, 2.1 and 2.1 Master | The older models, 5 or 10 seconds. 2.1 and 2.1 Master start from an image only | [image2video-frames](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Motion control | Moves the person in your picture like the person in a video, with Kling 3.0 or 2.6 | [motion-create](https://useapi.net/docs/api-kling-v1/post-kling-videos-motion-create?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Avatar 2.0 | A talking video from one picture, with your audio or a text that Kling speaks | [avatars/video](https://useapi.net/docs/api-kling-v1/post-kling-avatars-video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Lip-sync, sound and speech | Fits the lips in a video to new speech, adds sound to a silent video, and turns text into speech | [lipsync](https://useapi.net/docs/api-kling-v1/post-kling-videos-lipsync?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [add-sound](https://useapi.net/docs/api-kling-v1/post-kling-videos-add-sound?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [tts](https://useapi.net/docs/api-kling-v1/post-kling-tts-create?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Video effects | Ready-made effects for one or more pictures | [image2video-effects](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-effects?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [effects list](https://useapi.net/docs/api-kling-v1/get-kling-videos-effects?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Kling Image 4.0 | Images in 2K, 4K and 8K, series of up to 10 matching images, product detail pages and web designs | [images/omni](https://useapi.net/docs/api-kling-v1/post-kling-images-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| KOLORS 3.0 and KOLORS 2.1, Kling Omni 3.0 and O1 images | Images from text and reference images, up to 9 per request | [images/kolors](https://useapi.net/docs/api-kling-v1/post-kling-images-kolors?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [images/omni](https://useapi.net/docs/api-kling-v1/post-kling-images-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |
| Image upscale and enhance | Makes a finished image larger or sharper | [images/upscale](https://useapi.net/docs/api-kling-v1/post-kling-images-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [images/enhance](https://useapi.net/docs/api-kling-v1/post-kling-images-enhance?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) |

Kling switches on long videos and extend for newer or own videos account by account. Where they are off, the request answers `403` and nothing is charged.

## Examples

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

Swap the person or the product in a video you filmed, or restyle it with a prompt: [How to Swap a Person or Product in Your Own Video with AI](https://useapi.net/docs/articles/swap-person-or-product-in-video-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) runs the same clip through Google Flow, HappyWan, Kling and PixVerse, with the price of an 8-second edit and curl for each. [Edit a Video with Kling 4.0](https://useapi.net/blog/261212?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) shows one clip turned from summer to winter and from golden hour to neon night, with the prompts and code.

The article in other languages: [中文](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-zh?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) · [日本語](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-ja?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) · [Português](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-pt?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) · [Español](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-es?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) · [Tiếng Việt](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-vi?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) · [Bahasa Indonesia](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-id?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) · [ไทย](https://useapi.net/docs/articles/swap-person-or-product-in-video-api-th?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api).

## Quick start

You need [Node.js](https://nodejs.org) v21 or newer (no dependencies to install), a useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), and a connected [Kling account](https://useapi.net/docs/start-here/setup-kling?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) (one [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) covers every useapi.net API and 3 Kling accounts):

```bash
git clone https://github.com/useapi/kling-api.git
cd kling-api/text-to-video
node ./kling.mjs <API_TOKEN> <EMAIL>
```

`API_TOKEN` is your useapi.net token and `EMAIL` is your connected Kling account email — every script looks the account up by email automatically. Edit `prompts.json` in each folder to queue your own prompts. The preview MP4 a task returns is watermarked, so the video examples save the clean master through [GET /assets/download](https://useapi.net/docs/api-kling-v1/get-kling-assets-download?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), which needs a paid Kling AI subscription. Every supported parameter is documented on the [POST /videos/text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [POST /videos/omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [POST /avatars/video](https://useapi.net/docs/api-kling-v1/post-kling-avatars-video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [POST /videos/motion-create](https://useapi.net/docs/api-kling-v1/post-kling-videos-motion-create?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), and [POST /images/kolors](https://useapi.net/docs/api-kling-v1/post-kling-images-kolors?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) endpoint pages.

### Long videos, extend and 1080p from a draft with curl

These calls need no script. Each one answers with a task, and [GET /tasks/`task_id`](https://useapi.net/docs/api-kling-v1/get-kling-tasks-task_id?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) gives you the finished video.

```bash
# one video of 60 seconds with sound (Kling Omni 4.0)
curl -X POST "https://api.useapi.net/v1/kling/videos/omni" \
  -H "Authorization: Bearer <API_TOKEN>" -H "Content-Type: application/json" \
  -d '{"omni_version": "v4", "long_video": true, "duration": 60, "aspect_ratio": "16:9", "prompt": "<PROMPT>"}'

# 20 more seconds for a finished video
curl -X POST "https://api.useapi.net/v1/kling/videos/extend" \
  -H "Authorization: Bearer <API_TOKEN>" -H "Content-Type: application/json" \
  -d '{"task_id": "<TASK_ID>", "duration": 20, "prompt": "<PROMPT>"}'

# the 1080p version of a Kling 4.5 Preview draft
curl -X POST "https://api.useapi.net/v1/kling/videos/upscale" \
  -H "Authorization: Bearer <API_TOKEN>" -H "Content-Type: application/json" \
  -d '{"task_id": "<DRAFT_TASK_ID>"}'
```

A long video and an extend cost 38 Kling credits a second at 720p and 42 at 1080p, more than a normal Kling 4.0 video.

## MCP server

[![Kling MCP connector](https://glama.ai/mcp/connectors/net.useapi/kling/badges/score.svg)](https://glama.ai/mcp/connectors/net.useapi/kling)

useapi.net also runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server for Kling, so an AI assistant such as the Claude app, ChatGPT, Claude Code, Cursor or VS Code Copilot can use it with your Kling AI subscription. It has 46 tools: Kling 4.5 Preview, 4.0, 4.0 Flash, v3 and Omni video from text, images, keyframes or references, motion control, talking avatars, lip-sync, sound and extend, Omni and Kolors images, image upscale, 1080p from a Kling 4.5 draft, long videos and edits with Kling Omni 4.0, plus elements, voices, avatars, uploads and tasks. Nothing to install or run locally.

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

<!-- Official API figures in these answers: https://kling.ai/dev/pricing, verified 2026-11-05 (docs/articles/kling-4-api-pricing.md): Kling 4.0 and 4.0 Flash "fully launched" (Kling 4.0 was "coming soon" until at least 2026-10-25 and live on 2026-10-28), sold only in the 4.0 packs from $500 for 3,250 units ($0.153846 a unit, 180 days): 4.0 1 unit/s at 720p and 1.5 at 1080p = $0.154 / $0.231 a second ($0.77 / $1.15 per 5 s), 4.0 Flash 0.6 unit/s at 720p = $0.092 a second ($0.46 per 5 s). Other video packs from $700, Kling 3.0 1080p with sound ~$0.168/s = $0.84 per 5 s (verified 2026-10-18). Plan figures: the price table on useapi.net/docs/api-kling-v1, regular renewal price (Standard $8.80 / 660, Pro $32.56 / 3,000, Premier 8K $80.96 / 8,000 credits a month, read 2026-10-21), at the full price verified 2026-11-05 (Kling's limited-time 10% subscriber discount on Kling 4.0 has ended): 4.0 10 credits/s at 720p and 15 at 1080p on every paid plan (1080p and 4K need Standard or higher, 720p also runs on a Free account with bought credits, per Kling's create page, read 2026-12-23), 4.0 Flash 6 credits/s at 720p (kling-v4-0-flash and omni v4-flash, live through useapi.net since 2026-11-05). Pro 5 s: 4.0 720p 50 cr = $0.54, 1080p 75 cr = $0.81, Flash 30 cr = $0.33; Premier 1080p $80.96 / 8,000 x 15 = $0.152 a second. The useapi.net subscription is not part of the per-video math. Read again 2026-12-23 on the live page useapi.net/docs/api-kling-v1 (its Official API column is "as of December 2026"): 4.0 1080p 5 s $1.15 official, $0.76 Premier; 3.0 1080p with sound $0.84 / $0.65 Pro; 4.5 Preview 480p $0.22 and 1080p $0.81 on Pro (launch price ended 2026-12-21), no official price listed. Long video and extend 38 / 42 credits a second: changelog 2026-12-12. -->

### Is there a Kling 4.5 API?

Yes, through useapi.net. Kling 4.5 Preview (`kling-v4-5-preview`) runs on your Kling AI subscription (1080p needs Standard or higher) in [text-to-video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) and [image-to-video](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) with a start and an end frame. It makes videos of 3 to 45 seconds, always with sound. Make a 480p draft first, then [POST /videos/upscale](https://useapi.net/docs/api-kling-v1/post-kling-videos-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) turns the one you like into the same video in 1080p.

On Kling Pro, a 5-second draft costs $0.22 and a 5-second 1080p video $0.81. The upscale costs as much as a 1080p video of the same length, on top of the draft. Kling's own [developer API](https://kling.ai/dev/pricing) lists no price for this model yet (as of December 2026).

### Is there a Kling 4.0 API?

Yes, through useapi.net. Kling 4.0 (`kling-v4-0`) runs on your Kling AI subscription (1080p and 4K need Standard or higher) in [text-to-video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), [image-to-video with keyframes](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) and [Omni](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): 3 to 30 second clips with stereo sound, 720p, 1080p or 4K, HDR at 1080p and 4K, and 21:9, plus the lower-cost 720p Kling 4.0 Flash (`kling-v4-0-flash`). A 5-second 1080p video costs $0.76 on Kling Premier, against $1.15 on Kling's own [developer API](https://kling.ai/dev/pricing), which sells Kling 4.0 in prepaid packs from $500 (as of December 2026). [Every route compared](https://useapi.net/docs/articles/kling-4-api-pricing?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api).

### How long can a Kling API video be?

Through useapi.net, up to 120 seconds in one request: [long video](https://useapi.net/docs/api-kling-v1/post-kling-videos-omni?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) on Kling Omni 4.0 makes 3 to 120 seconds with sound, in 720p or 1080p. Kling 4.5 Preview makes up to 45 seconds and Kling 4.0 up to 30, or up to 20 with Kling 4.0 Flash. [Extend](https://useapi.net/docs/api-kling-v1/post-kling-videos-extend?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) adds up to 60 seconds to a video you have. Kling turns on long video and extend account by account.

### How much does the Kling API cost?

Through useapi.net, a 5-second Kling 3.0 video at 1080p with sound costs $0.65 on Kling's Pro subscription, against $0.84 on Kling's developer API, where you buy a prepaid pack first (as of December 2026). On Pro, a 5-second Kling 4.0 video costs $0.54 at 720p and $0.81 at 1080p, and Kling 4.0 Flash $0.33. Text-to-speech and face detection are free. The [price table](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#pricing) covers every model and subscription. The [price calculator](https://useapi.net/prices?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#calculator) works out the cost of your own request.

### Do I need a Kling API key?

Through useapi.net, you use our [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), not a Kling developer key, and connect your Kling account once with its email and password through [Setup Kling](https://useapi.net/docs/start-here/setup-kling?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api). A free Kling AI account runs text-to-speech and face detection for no credits, and 720p videos with credits you buy. 1080p and 4K need Standard or higher. Sign up for Kling with an email address, since Gmail and Apple sign-in accounts aren't supported.

### Is there a Kling MCP server?

Yes, through useapi.net: a hosted [Kling MCP server](https://useapi.net/docs/api-kling-v1/mcp?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) with 46 tools for Claude Code, Cursor, VS Code and other MCP clients, running on your Kling AI subscription with nothing to install. This repo also adds it in one step as a [Claude Code plugin](#use-with-claude-code) or a [Gemini CLI extension](#use-with-gemini-cli).

### How many Kling accounts can I connect?

Through useapi.net, each $15/month subscription covers 3 Kling accounts, and each extra $10/month subscription adds 3 more (as of December 2026). A request without an `email` goes to one of your accounts that has a free job slot, [GET scheduler/available](https://useapi.net/docs/api-kling-v1/get-kling-scheduler-available?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) shows those slots, and the [n8n queue](./n8n) spreads a Google Sheet of Kling 4.0 jobs across them.

More answers: [Kling API questions](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#questions) and the [Kling v3 tutorial FAQ](https://useapi.net/docs/articles/kling-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#frequently-asked-questions).

## Tutorials and videos

- [How to Swap a Person or Product in Your Own Video with AI](https://useapi.net/docs/articles/swap-person-or-product-in-video-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): one clip edited by Google Flow, HappyWan, Kling and PixVerse, with the price of each edit
- [Edit a Video with Kling 4.0](https://useapi.net/blog/261212?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): one motorcycle clip becomes a winter morning and a neon night in HDR, with the prompts and code
- [How to Generate Kling Image 4.0 Images via the Kling API](https://useapi.net/docs/articles/kling-image-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): Kling Image 4.0 at 8K, Series Mode, style, tone and font presets, product detail pages and web designs, with real runs and costs. Video: [real 8K, Series Mode, product pages and web designs](https://youtube.com/shorts/w6fuGeWJlNE)
- [How to Generate Kling 4.0 Video via the Kling API](https://useapi.net/docs/articles/kling-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): Kling 4.0 text-to-video, image-to-video and start/end keyframes, with real outputs and credit costs, plus the lower-cost Kling 4.0 Flash. Videos: [four real Kling 4.0 clips with sound](https://youtube.com/shorts/Xr73upGKG2c), [a 10-second Kling 4.0 Flash clip](https://www.youtube.com/watch?v=EGWY2mJ5yOk)
- [Kling 4.0 API Pricing: Every Route, Compared](https://useapi.net/docs/articles/kling-4-api-pricing?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): Kling 4.0 and 4.0 Flash price per second on each Kling plan, on Kling's developer API and at resellers
- [How to Generate AI Video with Kling v3 via the Kling API](https://useapi.net/docs/articles/kling-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): text-to-video and start/end-frame image-to-video, the model lineup, and pricing
- [How to Generate Multi-Reference & Multi-Shot Video with Kling Omni via the Kling API](https://useapi.net/docs/articles/kling-omni-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): blend image references, reuse saved Video Elements, and storyboard a multi-shot sequence
- [Kling Lip-Sync Avatars, Motion Control & Image Generation via the Kling API](https://useapi.net/docs/articles/kling-features-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): talking avatars with text-to-speech, motion transfer, and KOLORS images
- [Sora 2 API Alternatives Compared, With Code: Seedance 2.5, Omni Flash, MiniMax H3, Kling v3](https://useapi.net/docs/articles/sora-2-api-alternatives?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api): the same brief on four models, Kling v3 among them
- [Kling Multi-Shot](https://useapi.net/blog/260216?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), with a video: [a kitchen scene in several Kling v3 shots](https://www.youtube.com/watch?v=Ti8oHAvg7Cw)
- More videos: [Kling Avatar 2.0](https://www.youtube.com/shorts/nKw61pdzFmw), [motion control with Kling 3.0](https://www.youtube.com/shorts/VztjBYqqQ1A), [Kling Video O1](https://www.youtube.com/watch?v=rUcVpqwcNVY)

Other services on the same API token: [pixverse-api](https://github.com/useapi/pixverse-api) (Kling 4.5 Preview and 4.0 on a PixVerse plan), [dreamina-api](https://github.com/useapi/dreamina-api), [runway-api](https://github.com/useapi/runway-api) and [google-flow-api](https://github.com/useapi/google-flow-api).

## 中文说明

这是 [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) 托管的可灵 API（Kling API）示例代码（Node.js）。通过 REST API 调用可灵 4.5 预览版（Kling 4.5 Preview）、可灵 4.0（Kling 4.0）、可灵 4.0 Flash、v3 和 v2.x 视频：文生视频、带首尾帧的图生视频、Omni 多图参考与多镜头、动作控制、对口型数字人（TTS 配音），以及可灵图像 4.0（最高 8K）和 Kolors 图片生成。

- 使用你的可灵 AI（Kling AI）网站订阅：免费版、Standard 8.80 美元、Pro 32.56 美元、Premier 80.96 美元起或 Ultra+ 544.99 美元/月（截至 2026 年 12 月），无需可灵开发者账号或开发者 API Key。免费版没有每月积分：文字转语音和人脸检测免费，另购积分后可生成 720p 视频，1080p 和 4K 需要 Standard 或更高套餐。
- 可灵 4.5 预览版（`kling-v4-5-preview`）：文生视频和带首尾帧的图生视频，3–45 秒，始终自带声音。先用 480p 生成低价草稿，满意后再用 [POST /videos/upscale](https://useapi.net/docs/api-kling-v1/post-kling-videos-upscale?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) 生成同一视频的 1080p 版本（草稿生成后 14 天内有效）。以可灵 Pro 订阅计，5 秒草稿 0.22 美元，5 秒 1080p 视频 0.81 美元，升级到 1080p 的费用与同长度的 1080p 视频相同，草稿另计。可灵官方开发者 API 尚未列出该模型的价格（截至 2026 年 12 月）。
- 可灵 4.0：3–30 秒视频，720p、1080p 或 4K，自带立体声音频，1080p 和 4K 支持 HDR，4K 支持杜比视界（Dolby Vision，需要 Premier 或更高套餐，或团队套餐）。
- 可灵 4.0 Flash（`kling-v4-0-flash`，Omni 中为 `omni_version: v4-flash`）：更低价的 720p 版本，3–20 秒，自带音频，图生视频只用首帧。
- 长视频：可灵 Omni 4.0 的 `long_video` 一次请求可生成最长 120 秒的有声视频（720p 或 1080p）。[视频延长](https://useapi.net/docs/api-kling-v1/post-kling-videos-extend?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)可为可灵视频或你自己的视频（最长 60 秒）增加 3–60 秒，加在结尾或中间。两者均为 720p 每秒 38 积分、1080p 每秒 42 积分，由可灵按账号逐步开放，未开放时返回 `403`，不扣费。
- 视频编辑：用提示词改变视频的季节、光线、地点或服装并保留动作，见[可灵 4.0 视频编辑示例](https://useapi.net/blog/261212?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)。
- 价格：通过 useapi.net，以可灵 Pro 订阅（每月 32.56 美元，3,000 积分）计，5 秒可灵 4.0 视频 720p 0.54 美元、1080p 0.81 美元，5 秒可灵 4.0 Flash 视频 0.33 美元，可灵官方[开发者 API](https://kling.ai/dev/pricing) 分别为 0.77、1.15 和 0.46 美元，并且只通过 500 美元起的预付资源包销售。5 秒 1080p 带声音的可灵 3.0 视频 0.65 美元，可灵官方开发者 API 为 0.84 美元，同样需要先购买预付资源包（截至 2026 年 12 月）。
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
