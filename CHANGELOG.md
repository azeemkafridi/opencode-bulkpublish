# Changelog

## 0.2.7 — 2026-12-28

- WordPress, WordPress.com, Ghost, DEV, Blogger and Lemmy channels are named and counted against their limits: 100,000 characters, and 10,000 on Lemmy. The first line of the caption is the title. An image is optional, and a video skips all of them except WordPress, with the reason shown. All six are opening in stages.
- Website channels, which show the post in a block on your own site (Google Sites, Weebly, Jimdo Creator or any site that takes HTML), are counted against their 100,000 character limit. An image is optional, and a video skips them, with the reason shown.
- TikTok channels take an image, posted as a TikTok photo post. They used to be skipped unless a video was attached.

## 0.2.6 — 2026-12-28

- Dribbble channels are counted against their 5,000 character limit, and skipped, with the reason shown, when there's no image or a video is attached. The first line of the caption is the shot's title. The image must be a JPG, PNG or GIF of exactly 400×300, 800×600 or 1600×1200 pixels, up to 8 MB. Other people see a shot only when it comes from a Dribbble Designer Account. Opening in stages.

## 0.2.5 — 2026-12-25

- Shopify Blog and Webflow CMS channels are named and counted against their 100,000 character limit. The caption becomes an article: its first line is the title. An image is optional, and a video skips them, with the reason shown. Both are opening in stages.

## 0.2.4 — 2026-12-25

- An address written without `https://` counts as 23 characters on X, like any other link, and a mention tag counts as the name it shows. Such a caption was called too long.

## 0.2.3 — 2026-12-08

- Telegram captions are counted the way Telegram counts them: BulkPublish sends `**bold**`, `[text](https://…)` and the other Markdown marks to Telegram as formatting, so the marks and link addresses no longer count toward its 4,096 characters. A post with long links used to show as over the limit when it was not.

## 0.2.2 — 2026-12-03

- YouTube (5,000), Facebook (63,206) and Tumblr (32,768) captions are counted against their limits before sending.
- A video sent to Threads goes out as a Threads video post; it used to be refused, since a text post takes no media.
- When a "publish now" request gets a gateway error (502, 503 or 504), the post is kept rather than deleted, as it already was when the request got no answer: it may already be going out. Check Recent posts before trying again.

## 0.2.1 — 2026-11-28

- X subscription names are matched loosely: case, spaces, `_` and `+` no longer matter, so `premium`, `Premium+` or `premium_plus` counts as a paid subscription like `Premium`. X lists its tier names only as examples, so an unexpected spelling must not hold a paying account at 280.

## 0.2.0 — 2026-11-28

- X accounts with a paid X subscription (Basic, Premium or Premium+) count to
  25,000 characters instead of 280. With several X accounts chosen, the
  smallest limit applies, so one standard account holds the caption at 280.
- An account connected before this needs reconnecting once in BulkPublish to
  get the longer limit; a caption held at 280 on X now says so.

## 0.1.0 — 2026-10-28

- First release: connect an API key, list channels, compose with per-network
  character counts, attach an image or video, publish now, schedule or save a
  draft, see recent posts with their status, and retry failed ones.
- `/bulkpublish` slash command, palette commands, a side panel tab and a
  settings page.
- Your API key is only ever sent to the address it was connected on.
