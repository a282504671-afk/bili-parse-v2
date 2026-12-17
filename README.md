# bili-parse-v2

All-platform video parser foundation ("platform hodgepodge"). This repository is the shared source for the dedicated platform APIs and is separate from the frozen `bili-parse` production deployment.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fa282504671-afk%2Fbili-parse-v2&project-name=bili-parse-v2)

## Dedicated platform repositories

- [douyin-api](https://github.com/a282504671-afk/douyin-api)
- [xhs-api](https://github.com/a282504671-afk/xhs-api)
- [kuaishou-api](https://github.com/a282504671-afk/kuaishou-api)
- [tiktok-api](https://github.com/a282504671-afk/tiktok-api)
- [Instagram-api](https://github.com/a282504671-afk/Instagram-api)
- [Facebook-api](https://github.com/a282504671-afk/Facebook-api)
- [X-Twitter-api](https://github.com/a282504671-afk/X-Twitter-api)
- [bilibili-api](https://github.com/a282504671-afk/bilibili-api)
- [AcFun-api](https://github.com/a282504671-afk/AcFun-api)
- [tiktok-original-api](https://github.com/a282504671-afk/tiktok-original-api) — TikVid original-quality variant

## Endpoint

```text
GET /?url=<encoded platform URL>
GET /api/parse?url=<encoded platform URL>
```

The response keeps the existing `code/msg/platform/platformName/data` envelope and adds a common app-facing shape:

- `type`: `video` / `image` / `live`
- `title`, `desc`
- `author` (`name`, `id`, `avatar`, `secUid`/`sec_uid`, `url`/`home_url`)
- `authorHomeUrl`, `secUid`, `originUrl`
- `cover`, `url`
- `images` and `imageUrls`
- `videoList`
- `livePhoto` and `live_photo` (`{ image, video }` pairs)
- `music` (`{ url, title, author }`), `musicUrl`, `musicTitle`, `musicAuthor`
- `audio_url` / `audioUrl` for separate DASH audio tracks
- `quality`, `width`, `height`, `size`, `source` where available

## Platform coverage

Supported platform parsers: Douyin, TikTok, Kuaishou, Xiaohongshu, Instagram, Facebook, Twitter / X, bilibili, AcFun, Xigua, Toutiao, Weibo. The production foundation accepts all of them; dedicated repositories set `ONLY_PLATFORM` at the top of `api/parse.js` to restrict the entry point to one platform.

Current platform-specific capabilities:

- Douyin: video, image notes, live photos, author homepage, background music.
- TikTok: video, photo sets, live-photo pairing when a real video stream exists, author homepage, secUid, background music. Official App Feed/page path only in v2; TikVid original-quality path is the separate `tiktok-original-api`.
- Kuaishou: H5 INIT_STATE parsing, video, image sets from atlas, author homepage (including userEid), music extraction when exposed.
- Xiaohongshu: mobile SSR page with noteDetailMap/noteData fallback, video, image sets, live photos from image streams/top-level live_photo, author homepage, music when exposed.
- Instagram: media info API, carousel images/video, embed fallback; author homepage.
- Facebook: public video/embed path; author homepage; optional login cookie improves visibility.
- Twitter / X: public syndication endpoint, video variants, images, author homepage, secUid.
- bilibili: view + html5 combined MP4 first, DASH fallback with separate audio, quality metadata; buvid cookie handled automatically.
- AcFun: mobile page videoInfo/playInfo, highest stream by area, author fields.

## Optional cookies

Meta platforms and bilibili sometimes require a logged-in session, especially for higher-quality bilibili streams or private/age-gated Instagram/Facebook content. The API reads optional environment variables:

- `BILI_COOKIE` — bilibili cookie string (`SESSDATA`, etc.)
- `IG_COOKIE` — Instagram cookie string
- `FB_COOKIE` — Facebook cookie string
- `XHS_COOKIE` — Xiaohongshu cookie string (optional; mobile SSR usually works without it)

A caller can also send a per-request cookie with the `x-platform-cookie` header (preferred) or the `cookie` query parameter. The intended app integration is to pass the same platform cookie already used by local parsing. Do not put cookies in URLs if you can use headers or environment variables instead. Cookies are never returned by the API or written to logs by this code.

Known platform limitations: Instagram and Facebook public endpoints may require login/cookies; Facebook photo albums can additionally require a browser session; native live-photo posts only exist on some platforms, so `livePhoto` will be empty where the platform has no such media.

## Notes

- The production `bili-parse` deployment (`api/parse.js` on the old project) is deliberately not modified.
- Rate limits: TikTok App Feed can return 429 under burst traffic; responses are cached in memory for a short time per lambda instance. For high-volume use, add a shared cache and request pacing.
- Dedicated platform repositories should set `const ONLY_PLATFORM = '<platform>';` in the copied `api/parse.js`.
