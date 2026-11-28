# Imitate the ClipForge share-link buttons (per-clip)

Copy everything between the two `=== PROMPT ===` markers into the agent on the
relocated site. The goal is to reproduce exactly what the ClipForge cards show:
a per-clip "Share" button, a public `/s/<token>` page that unfurls in social apps,
and the "Post to..." panel with platform intents. Nothing here refers to this
machine.

=== PROMPT ===

You are working on my video-clip app (FastAPI backend + React frontend). Build
the per-clip share system exactly like ClipForge does. The contract below is the
whole thing: the public link, the button states, the share sheet, the "Post to..."
panel, the copy-link fallback, and the checks.

## 1. The share link (one per clip, public, no login)

- A clip gets a share link automatically when it is **done** (rendered MP4
  exists). Never mint a link for a clip that is not done.
- The link is `<origin>/s/<token>`. It is the URL people paste into X,
  WhatsApp, Facebook, Slack, etc. It MUST open a real HTML page, **not** the MP4
  bytes. Serving the MP4 at that URL is the exact mistake that makes the link look
  like a download and makes social apps show a bare URL — never do it.
- The playable clip is at `<origin>/s/<token>.mp4`, served with:
  - HTTP 200 or 206 + `Content-Range` (Range requests work),
  - CORS allowing any origin to read the bytes (embeds and unfurler fetches),
  - `Cache-Control: public, max-age=300` (short).
- There is also `<origin>/s/<token>/download` (explicit attachment) and
  `<origin>/s/<token>/embed` (an iframe player for Twitter's player card).
- The link is **revocable and expiring**: 7 days by default, a revoked link
  returns a clear "link gone" page, not a bare 404 that looks like the clip was
  deleted.
- Token resolution: mint a 7-day token for new clips; a 10-character legacy share
  id (older clips) still resolves to the same page. Both routes resolve to public
  bytes, and the token branch still enforces revocation/expiry.

## 2. The `/s/<token>` page (what a social app fetches)

The page MUST include **filled, absolute** Open Graph + Twitter Card tags. Every
URL in the tags must be absolute (`https://<origin>/s/<token>...`); a relative
`og:video` is ignored by most unfurlers.

```
<meta property="og:type" content="video.other">
<meta property="og:site_name" content="ClipForge">
<meta property="og:title" content="<clip title, fallback "ClipForge clip">">
<meta property="og:description" content="<hook line, fallback "Made with ClipForge">">
<meta property="og:url" content="<page URL>">
<meta property="og:video" content="<mp4 URL>">
<meta property="og:video:url" content="<mp4 URL>">
<meta property="og:video:type" content="video/mp4">
<meta property="og:video:width" content="<1080>">
<meta property="og:video:height" content="<1920>">
<meta name="twitter:card" content="player">
<meta name="twitter:title" content="<clip title>">
<meta name="twitter:description" content="<hook line>">
<meta name="twitter:player" content="<embed URL>">
<meta name="twitter:player:width" content="<1080>">
<meta name="twitter:player:height" content="<1920>">
<meta name="twitter:player:stream" content="<mp4 URL>">
<meta name="twitter:player:stream:content_type" content="video/mp4">
<meta property="og:image" content="<poster URL, if clip has one>">
<meta name="twitter:image" content="<poster URL, if clip has one>">
```

If the clip has a poster/thumbnail, also add `og:image` / `twitter:image` with
that poster's public URL.

The page itself is a small playable page: a `<video controls playsinline
preload="metadata">` (max-width 420px, rounded, black background), the clip title
in bold, the hook line in muted text, a **Download MP4** button, and "Made with
ClipForge" in small text. The `<video>` poster attribute uses the poster URL when
the clip has one.

## 3. The per-clip "Share" button (the states you see on the card)

The Share button on each clip card has exactly these states, reproduced:

- **Before the clip is done:** disabled, title says "No rendered MP4 yet".
- **After done, link not yet confirmed:** the button shows a small spinner or
  ring while the backend confirms the public link is real. Caption in title:
  "Copy the public share link for this clip".
- **Once the backend confirms the link works:** the button label changes to
  **"Share link"** (the exact words). A tiny **"Ready"** chip appears to the right.
  The icon becomes a small check (the same check shown in screenshots).
- **When the user taps "Copy link":** the 7-day public link is minted/confirmed,
  copied to clipboard, and the button briefly shows **"Copied ✓"** then reverts
  to "Share link" + "Ready".
- **When the user taps the button (sharer):** the button label is **"Share link"**
  or **"Share"** (see below), the icon is the check, and the "Ready" chip stays.

Two different labels, deliberately:

- **"Share link"** — the public `/s/<token>` page exists and is confirmed real,
  but the share-sized MP4 is not (yet) cached on this phone. The tap opens the
  share sheet with the **public link** (text + link), so the user sends the link
  to the OS share sheet.
- **"Share"** — the share-sized MP4 (the small ~3 MB copy) IS cached on this phone,
  so the tap opens the share sheet with the **real file** (plus caption + title).
  This is the instant path: one tap, real clip file, the recipient gets the clip.

Only the **public-link readiness** earns the green "Ready" chip. A local cache
reset on the phone must not turn a green "Ready" into "Preparing…", because the
link is still real for anyone else. The readiness is re-checked with backoff while
the link is being confirmed.

Button title text by state (exact):
- done, file ready → "Share the rendered MP4"
- done, link ready but no file → "Copy the public share link for this clip"
- not done → "No rendered MP4 yet"

Icon by state:
- copied → green check (✓)
- file ready (Share state) → green check (✓)
- link ready, no file (Share link state), in-flight → a small spinning ring
- cold, not yet confirmed → the share icon (Share2, a share/node-like icon)

Button label by state:
- copied → "Copied ✓"
- file ready → "Share"
- link ready, no file → "Share link"

(The code already shipped: ShareButton.tsx on the card, PostMenu.tsx for the
"Post to..." sheet, share-intents.ts for the platform intent URLs, the
clip-share-cache.ts prefetch + canShareFile logic, and the backend endpoints in
app/main.py / app/sharelink.py / app/share_video.py.)

## 4. What happens when the user taps Share

The tap must be instant: no network wait inside the click. The code does this:

1. If the OS supports `navigator.share` AND the share-sized MP4 is already cached
   on the phone (prefetched/fetched during card render), call
   `navigator.share({files: [theFile], text: caption, title: clipTitle})`.
   This is the BEST path: a real file goes to the OS share sheet.

2. If the file is not cached yet but the public link exists, call
   `navigator.share({text: caption, url: <public link>, title: clipTitle})`.
   Text + link, no file, instant.

3. If `navigator.share` is not available at all (desktop browser, some WebView),
   copy the caption + link to the clipboard and show a toast: "Caption and clip
   link copied — paste it anywhere." with the link in the toast description.

4. If `navigator.share` exists but the file/link share is rejected, fall back to
   copying the caption (last resort, with a clear toast). Never silently download a
   multi-MB file during the tap and then fail to share it.

The caption passed to the share sheet is the same one-liner used by "Copy caption"
(one line of copy + blank line + hashtag block). The link passed is the public
`/s/<token>` page URL, not the `.mp4` URL.

## 5. The "Post to..." panel (platform intents + OAuth)

Next to or under Share on each card, a small panel offers two things:

### 5a. Share via... (OS share sheet, no account)

- "Share via..." opens the same share sheet the Share button uses (file when ready,
  link when not).
- This is a SEPARATE path from "Post to...". It needs no account, no approval, no
  OAuth. It just hands the clip (file or link) to the OS.

### 5b. Post to... (platform intents, no account)

A short list of platform rows that open the platform's composer with the caption
(and link where the platform accepts one). Each row opens one of these URLs, with
the caption (and link where supported) already filled in:

- **X/Twitter:** `https://twitter.com/intent/tweet?text=<caption>`
- **Facebook:** `https://www.facebook.com/sharer/sharer.php?u=<link>&quote=<caption>`
- **Threads:** `https://www.threads.net/intent/post?text=<caption>`
- **Reddit:** `https://www.reddit.com/submit?url=<link>&title=<caption>` when a
  link exists, otherwise `https://www.reddit.com/submit?text=<caption>`
- **WhatsApp:** `https://wa.me/?text=<caption>+link>`
- **Telegram:** `https://t.me/share/url?url=<link>&text=<caption>`
- **Email:** `mailto:?subject=Clipped for you&body=<caption>+link>`
- **Pinterest:** only when a link exists (it pins a URL, not a caption alone):
  `https://pinterest.com/pin/create/button/?url=<link>`
- **LinkedIn:** opens the feed composer (no public share intent).

Rules:
- The link passed to a platform is the public `/s/<token>` page URL, not the
  `.mp4` URL.
- Pinterest is the ONLY row that requires a link; hide it when there is none.
- These rows are the no-account path. They are deliberately separate from the OAuth
  "Post to..." connectors below.

### 5c. Post to... (OAuth connectors, with a real account)

The same panel also lists the OAuth connectors — YouTube Shorts, TikTok, Instagram
Reels, X — but ONLY for platforms the user has connected. A platform that is not
configured or not approved must show exactly what it needs and a docs link, and must
NOT block the other platforms or the share sheet.

Real readiness per platform:
- **YouTube Shorts:** works now once a Google Cloud OAuth client is configured
  (Data API v3 enabled). No App Review for a personal content app. Default daily
  quota 10,000 units; one Short upload costs 1,600.
- **X:** needs a billing-enabled developer account (X moved to pay-per-use).
- **TikTok:** works unaudited but every post is PRIVATE and capped at 5 users per
  24h until the Direct Post audit passes. Unaudited → forced `SELF_ONLY`.
- **Instagram Reels:** needs Meta App Review for `instagram_content_publish` —
  days to weeks. Until then only app-role accounts work. Needs a public URL for the
  container upload.

One-tap publish uploads the clip to the platform with the same caption text used by
"Copy caption." On success, show the platform's own post URL. On failure, say
something true:
- "reconnect account" for a stale/revoked token (401),
- "needs an app / needs review" for not-configured or not-approved (409),
- "the platform refused this clip" for content rejection (422),
- "rate limited" for a 429, with a retry-later message.

Tokens are server-side only: never in the browser, never in logs, never in a share
URL.

## 6. Copy caption (the text every action shares)

One caption builder used by "Copy caption", the share sheet, every platform intent
URL, and the OAuth publish. It produces:

- one line of copy (single line, no newlines, trimmed on a word boundary),
- a blank line,
- a block of **5–7 hashtags**, relevance-first (a few discovery tags like #fyp
  #foryou #viral only as filler, the rest naming what THIS clip is actually about).

Never invent placeholder text. If there is no hook, fall back to a real line from
the clip's own transcript.

## 7. Prefetch (so Share is instant, not a network wait on tap)

The share-sized MP4 for each done clip is prefetched in the background as soon as
the clip card exists, so the "Share" (file) path is genuinely instant when tapped.
Rules:

- Cap concurrent prefetches (a small number, e.g. 3–5).
- De-duplicate: a card that already has bytes must not re-fetch.
- Back off and retry on transient failures (3 attempts, e.g. 1s → 3s → 10s).
- Stop prefetching when the browser reports `navigator.connection.saveData ===
  true` or `effectiveType` is `slow-2g` / `2g`. Prefetching still works for the
  link path, which transfers nothing until the user actually shares.
- A prefetch failure must never break the button; it only means the instant-file
  path is unavailable (fall back to the link path).
- Show a spinner only while a prefetch is genuinely in flight; never stuck forever
  (cap the wait, then fall back to the link path).

## 8. Check the share flow actually works (run these before claiming it's done)

1. Open a clip card, tap **Share**, and confirm the OS share sheet appears with
   either a file (when the share-sized MP4 is cached) or a link (text + link), and
   the caption is filled.
2. On a desktop browser where `navigator.share` may not exist, confirm the button
   copies the caption + link and shows a toast with the link.
3. Paste the public link into X (or another app) and confirm it **unfurls** with the
   title, description, and a playable preview — not a bare URL.
4. Fetch `<origin>/s/<token>` directly and confirm it returns **HTML** with filled
   `og:title`, `og:description`, `og:video`, `og:image` (when a poster exists),
   `twitter:card="player"`, and the real dimensions.
5. Fetch `<origin>/s/<token>.mp4` with a Range header and confirm **206 + Content-
   Range + CORS** headers.
6. Confirm a revoked/expired link returns a clear "link gone" state, not a bare 404
   that looks like the clip was deleted.
7. Confirm a clip that is still rendering does **NOT** expose a share link, and the
   button says "Share link" only after the clip is actually done.
8. Confirm the "Post to..." platform intent rows open the correct composer URL with
   the caption (and link where supported) pre-filled.
9. Confirm the OAuth connectors show real readiness per platform (YouTube now,
   X billing, TikTok private-until-audited, Instagram App Review) and the docs
   links, and that a not-connected platform does NOT block the others.

(The code already shipped: ShareButton.tsx on the card, PostMenu.tsx for the
"Post to..." sheet, share-intents.ts for the platform intent URLs, the
clip-share-cache.ts prefetch + canShareFile logic, and the backend endpoints in
app/main.py / app/sharelink.py / app/share_video.py. The test suite that nails
the contract is tools/share_public_test.py and tools/share_intents_test.py.)

## 9. Do not

- Do not serve the MP4 at the `/s/<token>` page URL.
- Do not make the user wait on a network download inside the Share tap.
- Do not make the green "Ready" chip depend on a local cache that another device
  would not see — readiness must come from probing the real public link.
- Do not block sharing, downloading, or linking because a platform account is not
  connected. The share-sheet / link path must always work.
- Do not hide the platform intent rows because one platform has no link; only
  Pinterest needs a link, and it is the only one to drop when there is none.
- Do not invent placeholder captions or hashtags.

=== END PROMPT ===
