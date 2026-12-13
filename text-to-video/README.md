# Kling 4.0 / 4.0 Flash / v3 / v2.x video — Kling API batch generation (Node.js)

Batch-generate [Kling 4.0](https://kling.ai/app) (and 4.0 Flash, v3, v3 Turbo, 2.6, 2.5, 2.1) text-to-video through the [Kling API](https://useapi.net/docs/api-kling-v1?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api).

Full walkthrough: [How to Generate AI Video with Kling v3 via the Kling API](https://useapi.net/docs/articles/kling-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)

Videos made with this API, on YouTube: [Christmas is Coming • Kling v2.6](https://www.youtube.com/watch?v=oqVPl9V9jIw) · [No More Tylenol • Kling v2.5](https://www.youtube.com/watch?v=dCSwOizOJKU) · [Disco Twerking • Kling 2.1-master with audio](https://youtube.com/shorts/3S1cvi7uuFg) · [No Smoking! • Kling v2.1](https://youtube.com/shorts/9iqDRfOTmn8) · [KLING 2.1 End Frame](https://youtube.com/shorts/nh333dq0grs)

`kling.mjs` reads prompts from `prompts.json`, submits each job to [`POST /videos/text2video`](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api), polls [`GET /tasks/{task_id}`](https://useapi.net/docs/api-kling-v1/get-kling-tasks-task_id?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) until each task is final, and downloads every finished MP4 — preferring the clean, non-watermarked master via [`GET /assets/download`](https://useapi.net/docs/api-kling-v1/get-kling-assets-download?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) and falling back to the watermarked `works[0].resource.resource` if needed.

## Prerequisites

- [Node.js](https://nodejs.org) v21 or newer (no dependencies to install — uses built-in `fetch`)
- A useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api)
- A connected [Kling account](https://useapi.net/docs/start-here/setup-kling?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) email, on a Kling AI subscription of Standard or higher (the Free plan runs only text-to-speech and face detection)

## Usage

```bash
node ./kling.mjs <API_TOKEN> <EMAIL> [PROMPTS_FILE]
```

`PROMPTS_FILE` defaults to `prompts.json`. The script looks the account up by email before submitting.

## Prompts

`prompts.json` is an array of prompt objects — `prompt` is the only required field; the default model is `kling-v2-6`, with a `16:9` aspect ratio, `std` (720p) mode, and a 5-second duration. Pick another model with `model_name` (`kling-v4-0`, `kling-v4-0-flash`, `kling-v3-0`, `kling-v3-0-turbo`, `kling-v2-6`, `kling-v2-5`, `kling-v2-1-master`, `kling-v1-5`). `kling-v4-0` (Kling 4.0) takes 3 to 30 seconds, `std` (720p) or `pro` (1080p), adds the `21:9` aspect ratio, always generates stereo audio and accepts prompts up to 8000 characters. `kling-v4-0-flash` (Kling 4.0 Flash) is a lower-cost 720p version: 3 to 20 seconds, `std` only, always with sound, the same aspect ratios and 8000-character prompts, and no multi-shot. `negative_prompt` works only on `kling-v2-1-master` and `kling-v1-5`, `cfg_scale` only on `kling-v1-5`. `mode: 4k` is for `kling-v3-0`: `kling-v1-5` runs it as `pro`, and the create response then adds a `warnings` array that says so (it is left out when there is nothing to report). A mode a model never supported returns `400` naming the supported ones. Every supported parameter is documented on [POST /videos/text2video](https://useapi.net/docs/api-kling-v1/post-kling-videos-text2video?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api).

## Image-to-video

This script covers text-to-video. To animate a still image, upload it with [POST /assets](https://useapi.net/docs/api-kling-v1/post-kling-assets?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) and pass the returned URL as `image` (start frame) and optionally `image_tail` (end frame) to [POST /videos/image2video-frames](https://useapi.net/docs/api-kling-v1/post-kling-videos-image2video-frames?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api) — the response is the same task object, polled and downloaded exactly the same way. With an end frame, models 1.x and 2.x always render in `pro` (Kling has no `std` end-frame task), so any other `mode` runs as `pro` and the create response lists that in `warnings`. See the [Image-to-video section](https://useapi.net/docs/articles/kling-bash?utm_source=github.com&utm_medium=referral&utm_campaign=kling-api#image-to-video) of the tutorial.

---

Support: [Discord](https://discord.gg/w28uK3cnmF) · [Telegram](https://t.me/use_api) · [YouTube](https://www.youtube.com/@useapi-net)
