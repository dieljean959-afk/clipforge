# Paste-ready prompt — render 1080×1920 blurred-background clips with THE captions, then auto-share them

Copy everything between the two `=== PROMPT ===` markers into your relocated
project's agent. It is self-contained: exact numbers, exact filter graph, exact
ASS values, the auto-publish queue, and the acceptance checks. Nothing here
references this machine.

=== PROMPT ===

You are working on my ClipForge deployment (FastAPI + ffmpeg pipeline, React
frontend). Change the clip renderer so **every clip is a 1080×1920 vertical
video with a blurred background**, with **exactly** the caption style, title
bar and emoji behaviour specified below. These values are a locked contract:
do not "improve" them, do not add style options, do not round differently.

## 1. Output geometry (all clips, no exceptions)

- Frame: **1080 × 1920**, square pixels (`setsar=1`), **CFR 30 fps**.
- Background: the **same source frame**, scaled to **cover** 1080×1920
  (`force_original_aspect_ratio=increase`), centre-cropped to exactly
  1080×1920, then `gblur=sigma=30`.
- Foreground: the **whole, uncropped source frame** scaled to **1080 wide**
  (`scale=1080:-2:flags=bicubic`), centred both axes over the background.
  A 16:9 source therefore occupies y 656…1264; a 9:16 source fills the frame.
- Do **not** tight-crop to the speaker. The blurred background is the look for
  every shot, including single-speaker shots.

Filter graph, verbatim (`out_w=1080`, `out_h=1920`):

```
[0:v]split=2[bg][fg];
[bg]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,gblur=sigma=30,setsar=1[bgb];
[fg]scale=1080:-2:flags=bicubic,setsar=1[fgs];
[bgb][fgs]overlay=(W-w)/2:(H-h)/2,fps=30[base]
```

Then burn captions (see §3) **after** that graph, then the title PNG (§4), then
any emoji PNGs (§5). Order matters: video → captions → emoji → title, with the
title on the very top for the whole clip.

## 2. Encode and audio

- Video: `libx264`, `-preset veryfast`, `-crf 23`, `-pix_fmt yuv420p`,
  `-threads 0`, `-movflags +faststart` (this is the shipped software path).
- Hardware encoders (`h264_nvenc`, `h264_qsv`, `h264_vaapi`) are optional
  speed-ups. When one is used, it keeps the same quality intent and adds the
  rate ceiling `width × height × fps × 0.06 / 1000` kbps
  (1080×1920@30 ⇒ **3732 kbps**) as `-maxrate`, with `-bufsize` at 2× maxrate.
  The software path does not need the ceiling.
- Audio: `-c:a aac -b:a 128k -ar 44100`, `-af
  asetpts=PTS-STARTPTS,aresample=async=1:first_pts=0`.
- Duration: `-t <clip_seconds>`; `-avoid_negative_ts make_zero`.
- Seek on the INPUT (`-ss` before `-i`), never after: clip-relative timings
  (ASS cues, emoji windows) assume t=0 at the cut.
- Output path: `outputs/<job_id>/clip_<order:03d>.mp4`.

## 3. THE caption style (bold stack) — exact values

Bundled font **Montserrat ExtraBold** (`fonts/Montserrat-ExtraBold.ttf`) passed
to ffmpeg as `subtitles=<clip>.ass:fontsdir=fonts`. ASS header
`PlayResX=1080`, `PlayResY=1920`.

Style line:

- `Fontname: Montserrat ExtraBold`, `Fontsize: 54`, `Bold: -1`, `Shadow: 0`
- `PrimaryColour: &H00FFFFFF` (white), `OutlineColour: &H00000000` (black)
- `Outline: 6`, `BorderStyle: 1` (**no box**, no shadow)
- Style defaults `Alignment: 8`, `MarginL: 60`, `MarginR: 60`,
  `MarginV: <computed>` are irrelevant to the look: **every Dialogue line
  overrides them with `\an2\pos(540,<y>)`**, so the block is placed by
  absolute coordinates, never by margins.

Text: **UPPERCASE**, **two stacked lines**, **4 words per chunk (hard cap 5)**,
**max ~16 characters per line**, one line white `#FFFFFF` and the other
coloured. Colour cycles **per chunk** through
`#FFFF00` → `#00FF00` → `#FF0000` (yellow, green, red), or a fixed user
highlight colour for every chunk when one is chosen.

Which line carries the colour **alternates**: chunk 0 colours line 1, chunk 1
colours line 2, chunk 2 colours line 1, and so on (`idx % 2 == 0` ⇒ line 1).
The uncoloured line is always plain white.

Line splitting: split the chunk's words into two lines **nearest to equal
character count**, each ≤ 16 chars (a single longer word may sit alone on its
line; never hyphenate).

Position — anchored to the **sharp video's lower edge, not the blurred band**:

```
fgH            = round(1080 * srcH / srcW / 2) * 2
fgTop          = (1920 - fgH) // 2
captionBottomY = fgTop + fgH - 24          # 16:9 source ⇒ 1264 - 24 = 1240
line2_y        = captionBottomY            # bottom edge of line 2
line1_y        = captionBottomY - 86       # bottom edge of line 1
```

Each line is its own `Dialogue` event with `{\an2\pos(540,<y>)}`. Line pitch
**86 px**. `\an2` anchors the line BOX (baseline + descent + half the outline),
not the visible glyphs, so **push both lines down by
`gap = round(cap_h × 0.63)` ≈ 24 px after placing them**, keeping the pitch:

```
line2_box = captionBottomY + gap     # 1264 for a 16:9 source
line1_box = line2_box - pitch        # 1178
```

If the source already fills the frame (portrait), use the full-frame position
instead: line 1 ≈ y 1340, line 2 ≈ y 1426 (block centre at 72.05 % of frame
height); an explicit user Y% overrides it.

One chunk that is still too wide is shrunk on its own with an inline `\fs`
override (measured against 1080 px), so the rest of the clip keeps the style
size. Replace `{`/`}` in caption text with `(`/`)` so libass cannot read them as
override tags, and close every coloured line with `{\1c&H00FFFFFF&}` so the
colour never leaks into the next event.

Size knob: 80–140 %, and it scales **font, outline and pitch together**
(`size = round(54 × s)`, `outline = round(6 × s)`, `pitch = round(86 × s)`).
Default is 100 % — the numbers above. Cap height is ~0.70 × Fontsize
(54 ⇒ **38 px**).

Burst rules: a burst ends at 4 words (5 max), at a pause ≥ **0.40 s**, or at
the end of the clip. Never split mid-word; word timings come from the
transcript and must be clip-relative.

## 4. Title bar (white plate, whole clip)

- Full-width white bar, `top = 160`, base height **70 px**, drawn with Pillow
  (not libass) as a PNG overlaid for the entire clip, **on top of captions and
  emoji**.
- Text: bold Montserrat ExtraBold, colour `#0A0A0A`, centred, font size starts
  at **40**, shrinks in steps of 2 down to a floor of **22** until the title
  fits.
- Wrap to at most **2 lines** inside **90 % of 1080 px** with 24 px horizontal
  padding; the bar grows in height when a second line is needed
  (line height factor 1.18). **Nothing may overflow an edge**; at the minimum
  size a single over-long word is ellipsised.
- Text = an LLM hook written from that clip's own transcript **in the video's
  language**; retry once on failure, then use the transcript's first sentence
  and label it `fallback: first sentence` in the clip metadata. No placeholders.

## 5. Emoji layer (Twemoji PNGs)

- Bundled PNGs, one overlay pass, density `low | medium | high` = at most
  **15 / 35 / 60 %** of a clip's chunks get an emoji.
- Geometry: size **140 px**, `x = (1080 − 140) / 2` (centred),
  `y = max(1920 × 0.06, caption_top − 24 − 140)`, where
  `caption_top = line1_y − round(54 × 0.70) − 6`.
- Pop-in: slide up 18 px over 0.18 s at the start of its window.
- If selection fails, fall back to keyword tags — emoji must never fail a clip.

## 6. Data model, filenames, sharing

- Per clip document: `order`, `start`, `end`, `title`, `captionCues` (the exact
  cues burned in, so SRT/VTT export matches the pixels), `renderState`
  (`pending` → `rendering` → `done`/`failed`), `videoPath`, `mediaBytes`,
  `mediaWidth`, `mediaHeight`, `mediaDurationSec`.
- Sidecars next to the MP4: `clip_<order:03d>.srt`, `.vtt`, plus per-language
  `.srt`/`.vtt` when translations exist.
- Sharing: a stable short id per clip → page `/s/<id>` (Open Graph +
  Twitter Card tags) and bytes `/s/<id>.mp4` (Range, CORS, no login). Also
  serve a small share copy (720×1280, H.264 High, ≤ 3 MB, AAC 96k,
  `+faststart`) rather than the master. Readiness = the file exists, is
  non-empty and starts with an `ftyp` box; never badge a link "ready" on an
  assumption.

## 7. Auto-share to social media (publish each clip by itself)

Goal: when a clip finishes rendering, it is **published automatically** to the
platforms the user picked — no per-clip clicking. Four platforms: **YouTube
Shorts, TikTok, Instagram Reels, X**. Build it as a durable queue that can
never double-post and can never fail a render.

### 7.1 What "auto" means

Per batch (job) and per user, one of three modes:

- `off` — nothing is posted; the manual "Post to…" button still works.
- `review` (default) — clips are queued as `awaiting_review`; the dashboard
  shows them with one "Publish all" / per-clip "Publish".
- `auto` — each clip is published as soon as its render is `done` and its share
  copy exists.

Settings: platform list (any subset), privacy per platform, and a drip interval
(`0` = immediately, else post clips N minutes apart, default `0`). These live on
the job document (`autoShare`), so a batch carries its own policy and a retry
does not lose it.

### 7.2 Trigger, queue, state machine

The render stage emits an event the moment ONE clip is finished — do not poll
the filesystem and do not wait for the whole batch. A clip is eligible only when
`renderState == "done"`, `videoPath` exists and the share copy exists.

One row per `(clipId, platform)` in a durable table:

```
queued → uploading → posted
   ↘ awaiting_review        (review mode: waiting for the user's Publish)
        ↘ failed            (terminal, with the platform's own reason)
        ↘ needs_reconnect   (terminal until the account is reconnected)
        ↘ skipped           (not connected / not approved / no app)
```

Rules:

- **Idempotent.** The primary key is `(clipId, platform)`. A job restart, a
  re-render, a double tap or a retry re-reads the row and does nothing when it
  is already `posted`. Never post a clip that is not `done`.
- **One worker.** A single queue worker drains rows; at most one in-flight
  upload per platform and 2 globally. Email/push are not needed — the clip card
  is the status surface.
- **Crash-safe.** Rows left in `uploading` at boot go back to `queued` with
  `attempts += 1`. Rows already `posted` are never re-sent.
- **Isolation.** A failure on one platform marks only that row; the render, the
  other platforms and the rest of the batch are untouched.

### 7.3 Text per post (the same copy everywhere, trimmed per platform)

One line of copy + a blank line + the hashtag block, produced by ONE function
used by "Copy caption", the manual post and auto-share:

- copy line: single line, newlines collapsed to spaces, trimmed on a word
  boundary at **150 chars**;
- hashtags: **5–7** deduped tags, relevance first (`#shorts`, `#fyp`, `#viral`
  only as filler when the model produced too few content tags);
- YouTube: title = the clip's hook (≤ **100 chars**), description = copy +
  hashtag block, plus `#Shorts` appended if absent;
- X: total ≤ **280 chars** counting a link as **23**; trim the hashtag block
  from the end first, never the copy line;
- TikTok and Instagram: the same caption, ≤ **2200 chars**; hashtags belong in
  the caption on both.

Never post a placeholder. If the LLM produced no hook, use the transcript's
first sentence.

### 7.4 Media sent to each platform

| Platform | File | Notes |
|---|---|---|
| YouTube | master `clip_<order>.mp4` (1080×1920) | `videos.insert` with `part=snippet,status`, `selfDeclaredMadeForKids=false`; Shorts if vertical and ≤ 3 min. Quota cost **1600 units**/upload (default 10 000/day ⇒ ~6/day). |
| TikTok | share copy (720×1280) | Direct Post, `chunk_size = 4 MiB` appended in order, then poll the publish status. Unaudited clients are forced to **`SELF_ONLY`**; audited ones may use `PUBLIC_TO_FOLLOWERS`. |
| Instagram | share copy, fetched from its **public HTTPS URL** | Reels container: create → upload/publish → poll `status_code` until `FINISHED` → publish the container id. Needs a public URL and App Review. |
| X | share copy | `media/upload` (INIT/APPEND/FINALIZE, 4 MiB chunks) → create the post with `media_ids`; scopes `tweet.write media.write offline.access`. |

Send the **share copy** wherever a platform accepts it: it is ≤ 3 MB, so it
uploads in seconds on a phone-hotspot connection; YouTube gets the master because
quality is what that platform rewards.

### 7.5 Accounts, tokens, approvals

- OAuth 2.0 authorization-code, **PKCE** for X and TikTok, `access_type=offline`
  + `prompt=consent` for Google (otherwise no refresh token). Retain the PKCE
  verifier and the CSRF state until the callback.
- Refresh when the token expires within **120 s** of now, before the upload.
  A `401`/revoked token ⇒ `needs_reconnect`, stop retrying that row, and the UI
  says "Reconnect account" — never "try again" on something that cannot work.
- Tokens live server-side per platform (`data/social/<platform>.json`, mode
  `0600`), never in the browser, never in logs, never in a share URL.
- Approval reality is part of the product, not an error message:
  - YouTube: works now (API enabled in a Google Cloud project);
  - X: needs a billing-enabled developer account;
  - TikTok: works unaudited, but posts are private and capped at 5 users/24 h;
  - Instagram: needs Meta App Review (`instagram_content_publish`), days–weeks.
  A platform that is not ready is `skipped` with that exact reason and a docs
  link; it never blocks the others.

### 7.6 Retries, quotas, failure text

- Retry only transport errors, timeouts and 5xx: **3 attempts**, 30 s → 2 min →
  10 min backoff. A 4xx is final — surface the platform's own message.
- Quota/rate-limit responses (YouTube quota exhausted, TikTok 5-user cap, a
  429) park the row as `queued` with `holdsUntil`, and the card says "waiting
  for platform quota until HH:MM" instead of failing.
- Every stored row keeps: `platform`, `state`, `attempts`, `postedAt`,
  `postId`, `postUrl`, `httpStatus`, `error` (≤ 300 chars, secrets redacted).

### 7.7 API and environment

```
GET  /api/social/accounts                 → per-platform readiness + reason
POST /api/social/{slug}/connect           → OAuth authorize URL
GET  /api/social/{slug}/callback          → code exchange + redirect
POST /api/social/{slug}/disconnect
POST /api/clips/{clipId}/post             → {platform, caption?, title?, privacy?}
POST /api/jobs/{jobId}/autoshare          → {mode, platforms[], privacy, dripMinutes}
GET  /api/clips/{clipId}/posts            → rows above, for the clip card
```

Environment variables (presence only; the app must boot without them and simply
report `needs_app`):

```
CLIPFORGE_PUBLIC_URL   # must be the real https origin: OAuth callbacks and the
                       # Instagram container fetch both depend on it
YOUTUBE_CLIENT_ID / YOUTUBE_CLIENT_SECRET
X_CLIENT_ID / X_CLIENT_SECRET
TIKTOK_CLIENT_KEY / TIKTOK_CLIENT_SECRET
META_APP_ID / META_APP_SECRET
TIKTOK_APP_AUDITED=1   # set only after TikTok's Direct Post audit passes
```

Status codes the UI relies on: **409** not configured / needs review, **401**
needs reconnect, **422** platform rejected the content, **429** rate limited,
**200** posted (with the post URL).

### 7.8 UI surface

On each clip card: one badge per target platform — `queued`, `uploading`,
`posted` (the badge links to the post), `failed` (hover: the platform's reason),
`skipped` (the approval gate), `needs_reconnect`. On the batch header: the
auto-share mode, the platform toggles, and `posted x/y`. No modal, no blocking
dialog, and nothing that hides the download/share-sheet path.

### 7.9 Tests for this part

Mock every platform's HTTP; assert:

1. a `done` clip with `auto` mode creates exactly one row per platform, and a
   second trigger creates none (idempotency);
2. a `failed` render never produces a row;
3. a 500 retries 3× with backoff, a 422 does not retry;
4. a 401 refreshes once, then goes `needs_reconnect`;
5. X text is ≤ 280 with the link counted as 23 and hashtags trimmed first;
6. TikTok is forced to `SELF_ONLY` when `TIKTOK_APP_AUDITED` is unset;
7. Instagram polls until `FINISHED` and posts the container id;
8. killing and restarting the worker resumes `uploading` rows without a
   duplicate post;
9. a missing client id yields `skipped` + docs link, not an exception.

## 8. Verification — run these before saying it is done

1. **Golden frame test** (mirror `tests/test_locked_render.py`): render a 20 s
   16:9 sample clip, extract frames at 3 s / 10 s / 17 s, and assert
   - resolution exactly 1080×1920, fps 30, yuv420p;
   - the sharp foreground band spans y 656…1264 (±2) and the top/bottom bands
     are the same frame blurred (high local variance difference, no black
     bars);
   - caption cap height 38 px ±4, line pitch 86 px ±6, line-2 **visible glyph**
     bottom at y 1240 ±10 (its dialogue box sits ~24 px lower — see §3);
   - the white title bar is present with its top at y 160 ±2 and no glyph
     touching an edge;
   - exactly one coloured line per chunk, cycling yellow → green → red;
   - an emoji PNG is present when the selection has one.
2. `ffprobe` the output: `1080x1920`, `30/1`, `yuv420p`, `h264`, `aac`,
   `faststart` present, duration within 0.1 s of the cut length.
3. Render one clip end-to-end from a real source URL and open `/s/<id>` — the
   page must unfurl with the video and `/s/<id>.mp4` must serve ranged bytes.

Report the actual command output for each check. If a frame check fails, fix
the graph rather than loosening the assertion.

## 9. Absolutely do not

- Do not add more caption styles, presets, karaoke, pop, boxes or lower-thirds.
- Do not crop the speaker to fill the frame on this look.
- Do not letterbox with black bars — the pad is the blurred copy, always.
- Do not place captions in the blur band below the video.
- Do not change the font, outline, pitch, colour cycle or word counts.
- Do not claim it renders correctly without the frame checks above.
- Do not auto-post from a clip that is not `done`, and never post twice.
- Do not let a social failure change a job's status or delete a clip.

=== END PROMPT ===

---

## Note for you (not part of the prompt)

**Auto-share is specified, not described.** This checkout has manual
"Post to…" connectors only (`app/social/`: OAuth + upload adapters for
YouTube/X/TikTok/Instagram, tokens in `data/social/`, approval gates in
`APPROVAL_NOTES`) and no queue, scheduler or per-clip post record. So §7 tells
the destination to build the missing half — durable rows, the state machine,
auto mode, retries and the UI badges — on top of those adapters.

Two things in the render section differ from **this** checkout on purpose:

1. **Blur for every clip.** This app chooses per shot: `FIT` (whole frame over
   a blurred copy) when no face is detected, `FILL` (tight 9:16 crop) when one
   speaker's face fits. Ask for FIT-always only if you want the blurred look on
   talking-head shots too — that is what the prompt specifies.
2. **4-word bursts / 0.40 s pause** are the resolved `bold_stack` values
   (`app/caption_presets.py`). `config.toml`'s `[subtitle]` block still carries
   older values (Arial Black 68, green outline, 3–4 words); the resolved preset
   wins at render time, so the prompt follows the preset, not the config file.
