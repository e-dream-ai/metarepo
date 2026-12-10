# System Security Review: client, backend, web apps, job pipeline

**Date:** 2026-12-04
**Status:** updated 2026-12-10. The critical finding and the high-severity server findings
are fixed and deployed to production; see [Status as of 2026-12-08](#status-as-of-2026-12-08)
and [Update 2026-12-10](#update-2026-12-10) below. The rest of this document is the review as written on 2026-12-04 and describes the
code before the fixes.

**Scope:**

| Repo | Branch and commit read |
|------|------------------------|
| `client` | `master` `3f9d7d09` |
| `backend` | `main` `102732e` (production) and `stage` `4a60672` |
| `frontend` | `main` `a0ecd57` (production) and `stage` (the post-split main app) |
| `studio` | `main` `9797dcf` |
| `shared` | `main` `1bf0876` |
| `worker` | `main` `761431c` |
| `video`, `cf-image-worker`, `presign-service`, `python-api`, `engines`, `electric-sheep-engine`, `landing-page`, `homebrew-tap`, `video-decoder` | `main` HEAD |
| `gpu-container-comfy`, `-uprez`, `-ltx`, `-wan22`, `-deforum`, `-nvidia-vsr` | `main` HEAD |

**Previous review:** `metarepo/doc/2026-12-04-client-security-review.md`. Findings fixed there
are not repeated. Its open items are carried forward in section 6.

**Verdict:** The client is in reasonable shape after this week's fixes. The serious problems
are on the server. One critical and five high-severity findings let any signed-in user, or
any creator, read other users' private media, take over an account through one link, or reach
the worker's secrets. None needs a compromised server. No malicious code or backdoor was
found, and no live credential is committed at HEAD of any repo.

**Method:** Code reading only. Nothing was built, run or sent to any infinidream host, and
nothing was exploited. Five audit passes read the code in parallel. Findings marked
*confirmed* were then re-read by hand against the source; *read once* means only the audit
pass read them, and they should be re-checked before work starts. Behaviour of third-party
software (TypeORM, Joi, React, OpenSSL, ImageMagick, Windows) is from knowledge of it, not
from a test.

**Not covered:** git history (the clones are depth 1, so no secret scan of history), the live
configuration of Cloudflare, R2, WorkOS, Heroku and RunPod, GitHub org settings, the live
database schema, `deforum-studio`, and the Disco Diffusion container.

---

## Status as of 2026-12-08

Fixes went to staging on 2026-12-06 and to production on 2026-12-07. A follow-up for the
gaps found while testing (backend #542) reached production later the same day.

On 2026-12-08 a looping Windows 0.17.3 client (client
[#1047](https://github.com/e-dream-ai/client/issues/1047)) sent 40 to 100 socket pings a
second and took production down for about 40 minutes: each ping wrote the same user row and
held a database connection. Socket rate limits (S14) and a ping-write throttle reached
production the same day, along with Deforum's source-video input (P4). Client fixes for the
C3 remainder on the Mac, N8, N14, N18 and C9 were merged to `master`. These were *read* in
the pull requests and on the merged branches; none was re-tested for this update.

| Repo | Pull requests |
|------|---------------|
| `backend` | [#539](https://github.com/e-dream-ai/backend/pull/539), [#540](https://github.com/e-dream-ai/backend/pull/540) to `stage`; [#541](https://github.com/e-dream-ai/backend/pull/541) to `main`. Follow-up [#542](https://github.com/e-dream-ai/backend/pull/542) to `stage`, then [#543](https://github.com/e-dream-ai/backend/pull/543) to `main`, both on 2026-12-07. On 2026-12-08: [#545](https://github.com/e-dream-ai/backend/pull/545) (Deforum source, P4), [#546](https://github.com/e-dream-ai/backend/pull/546) (ping-write throttle) and [#548](https://github.com/e-dream-ai/backend/pull/548) (socket rate limit, S14) to `stage`, then [#547](https://github.com/e-dream-ai/backend/pull/547) and [#549](https://github.com/e-dream-ai/backend/pull/549) to `main`. |
| `worker` | [#86](https://github.com/e-dream-ai/worker/pull/86) to `stage`; [#87](https://github.com/e-dream-ai/worker/pull/87) to `main`. On 2026-12-08: Deforum source video [#88](https://github.com/e-dream-ai/worker/pull/88) to [#91](https://github.com/e-dream-ai/worker/pull/91) to `stage`, then [#92](https://github.com/e-dream-ai/worker/pull/92) to `main` |
| `frontend` | [#844](https://github.com/e-dream-ai/frontend/pull/844) to `stage`; [#845](https://github.com/e-dream-ai/frontend/pull/845) to `main`, which also ships the post-split app to production |
| `shared` | [#8](https://github.com/e-dream-ai/shared/pull/8), published as 0.2.2 and taken by both web apps |
| `cf-image-worker` | [#5](https://github.com/e-dream-ai/cf-image-worker/pull/5) |
| `video` | [#67](https://github.com/e-dream-ai/video/pull/67) |
| `client` | To `master`, not yet in a release: [#1004](https://github.com/e-dream-ai/client/pull/1004) (C1); [#1009](https://github.com/e-dream-ai/client/pull/1009) and commit `2a49de8e` (C2); [#1011](https://github.com/e-dream-ai/client/pull/1011) (C3); [#1026](https://github.com/e-dream-ai/client/pull/1026) and [#1046](https://github.com/e-dream-ai/client/pull/1046) (C3 on the Mac); [#988](https://github.com/e-dream-ai/client/pull/988) (N18); [#994](https://github.com/e-dream-ai/client/pull/994) (N14, in part); [#1002](https://github.com/e-dream-ai/client/pull/1002) (C9, in part). Released in 0.17.5 (2026-12-06): the earlier client review's fixes, Sparkle 2.10.1 (#14) and the removal of the proxy settings (N8) |

### Update 2026-12-10

No server-side security change since 2026-12-08. What did change, *read* in the pull requests:

- **Backend:** `POST /v1/client/hello` (backend [#551](https://github.com/e-dream-ai/backend/pull/551)
  to `stage`, [#553](https://github.com/e-dream-ai/backend/pull/553) to `main`, both 2026-12-10),
  beside the unchanged GET. Same authentication and roles; it returns the caller's own quota,
  NSFW setting and the time of their last vote change. New clients send it at sign-in and then
  once an hour.
- **Worker:** Deforum hybrid motion ([#94](https://github.com/e-dream-ai/worker/pull/94)) and
  AnimateDiff over a source video ([#95](https://github.com/e-dream-ai/worker/pull/95)), on
  `stage` only. The backend's AnimateDiff job schema does not accept `source_dream_uuid` or
  `denoise` yet, so the API strips them and an AnimateDiff source render cannot be requested
  through the backend. When the schema gains them, `source_dream_uuid` is already in
  `SOURCE_DREAM_FIELDS`, so the P4 visibility check will cover it.
- **Client, C8:** fixed in `master` (client [#1079](https://github.com/e-dream-ai/client/pull/1079),
  issue [#1078](https://github.com/e-dream-ai/client/issues/1078)). It happened for real: the 0.17.5
  release notes had a bare `&`, the production appcast stopped parsing, and no Mac could see
  updates until the feed was fixed by hand (landing-page `4f872fe`). `release.py` now escapes the
  notes and refuses to publish a feed that does not parse. Tested on sample feeds, not in a
  release.
- **Client, N8:** sign-out now forgets the account: the session, API key, NSFW setting, dislikes,
  playlist and resume point (client [#1086](https://github.com/e-dream-ai/client/pull/1086),
  [#1089](https://github.com/e-dream-ai/client/pull/1089)), and a session rejected at launch does
  the same. While signed in, the session is still plaintext in `settings.json`. API-key sign-in
  is documented as unsupported ([#1013](https://github.com/e-dream-ai/client/pull/1013)); removing
  it is still [#1012](https://github.com/e-dream-ai/client/issues/1012), open.
- **Client, sign-out and the socket:** sign-out now closes the websocket before logout and blocks
  reconnects until the next sign-in ([#1074](https://github.com/e-dream-ai/client/pull/1074)).
  Before, only the app restart on an account change kept the old account's socket from being
  reused (code review X7); that restart is gone, since accounts now switch in place.
- **Client, the 2026-12-08 outage:** the client side of #1047 is fixed
  ([#1048](https://github.com/e-dream-ai/client/pull/1048)): a preload stuck at sign-in made the
  player pause and unpause every frame, each time with a ping. `SendStateUpdate` now pings at most
  once a second. Clients up to 0.17.5 still have the bug; the server throttle (#546) and rate
  limit (#548) cover them.
- **Client, other:** the Linux console sign-in, which could wait on stdin with the window open, is
  removed ([#1094](https://github.com/e-dream-ai/client/pull/1094)), and Linux paste no longer runs
  `wl-paste`, `xclip` or `xsel` through a shell ([#1065](https://github.com/e-dream-ai/client/pull/1065)).
  The client code review's own status section lists the correctness fixes.
- **Still not released.** No client release since 0.17.5; `master` is 80 commits past it. Client
  issues [#1006](https://github.com/e-dream-ai/client/issues/1006) (C1's Mac cleanup) and
  [#1008](https://github.com/e-dream-ai/client/issues/1008) (curl's other protocols on Windows),
  frontend [#44](https://github.com/e-dream-ai/frontend/issues/44) and gpu-container-comfy
  [#2](https://github.com/e-dream-ai/gpu-container-comfy/issues/2) (P9) are open.

**How this was checked.** Every fix was re-read on the merged branch. The backend, worker and
image-worker fixes were then tested on staging with a non-admin creator account and an admin
account: hostile uploads, hostile objects placed in the staging bucket and fetched through
the image worker, extra fields on update requests, list and read endpoints against hidden
and NSFW content, job prompts with local paths, internal URLs and hidden source dreams, CORS
and report links. On production, the branches were confirmed to contain the fix commits, and
the live API, image worker and web app were checked for the new headers and removed routes.
Rows marked *read* below were not exercised. The follow-up was tested the same way on
staging. On production it was then checked read-only with an ordinary user account beside
an admin account: list scoping, other users' votes and API keys, user fields, NSFW
filtering, and the original video in playlist items and dream reads. The hidden-content
checks were run on staging only, since they need content to be hidden for the test.

### The "fix first" list

| Order | Finding | Status |
|-------|---------|--------|
| 1 | S1: uploads served as active content | **Fixed, tested.** Uploads are checked by content and SVG is dropped. The image worker serves only image, video and audio types inline, everything else as an attachment, with `nosniff` and a sandbox CSP on every response. CORS is an exact-origin list. |
| 2 | S2: validator discards its result | **Fixed, tested.** The stripped body is used, and each update handler takes an explicit field list. Not done: `signKey` still signs any key, and the worker still writes `status` and `original_video` through the update route as an admin. |
| 3 | P1: worker reads local files | **Fixed, tested** at the backend, *read* in the worker. The local-path and base64 branches are gone and the job is built from a per-algorithm schema, not the raw prompt. |
| 4 | S3, S4: visibility on reads | **Mostly fixed, tested** for S3; S4 *read*. One visibility rule now covers the lists, the client endpoints, add-item and the current dream and playlist. Testing found three gaps, closed by backend #542 and re-tested: a dream's original video was returned with playlist items to users who do not own it, a hidden playlist was readable through the desktop-client endpoint, and a playlist owner's email appeared in the single-dream read. |
| 5 | W1, W2: script sinks in the web app | **Fixed.** W1 by shipping the stage app. W2 because the backend accepts only http(s) report links (tested), production now runs React 19, which does not follow script-scheme links, and no stored report on staging or production has a non-http link (all checked on 2026-12-07). The admin page still renders the stored link as given, which is now an ordinary web link. |
| 6 | P2: ImageMagick on uploads | **Fixed**, *read*. Pillow with a fixed format list and a pixel cap, as a non-root user. The production RunPod endpoint runs the fixed image (`video:20261206160251`, checked in the console on 2026-12-07); the staging endpoint was not checked. |
| 7 | C1: Windows screensaver hotkeys | **Fixed in `master`, tested; not yet released** (client [#1004](https://github.com/e-dream-ai/client/pull/1004), issue [#1005](https://github.com/e-dream-ai/client/issues/1005)). Rated: not a lock-screen bypass on the machine tried. See [C1 on a locked machine](#c1-on-a-locked-machine). |

Secret rotation (section 1): not done, by decision. Section 1 asks for it only if a creator
account outside the team ever existed in production; only a few trusted people had creator
access before the fixes.

### C1 on a locked machine

Tried on 2026-12-07 on Windows 11 with the installed 0.17.5, Chrome as the default browser
and already running. The saver was started by Windows after its timeout, and Ctrl+R was
pressed at the keyboard while process starts were recorded:

```
12:46:41.908  INFINI~1.SCR /s                      (started by winlogon.exe)
12:46:51.491  chrome.exe --single-argument https://alpha.infinidream.ai/rc
```

- **The finding is confirmed:** the saver starts the browser from the keyboard and stays up.
- **No bypass was seen.** No tab appeared and the launched process exited, with "On resume,
  display logon screen" set and without it. With it set, nothing was visible or usable
  before signing in. This stays Medium, not High.
- **It depends on the browser.** The same build started with `/s` from the desktop session
  did open the page in Chrome. A different default browser, or one not already running, was
  not tried.

**The fix** blocks only what opens a web page, by decision: the playback keys (next,
previous, like, dislike, report, speed) keep working in the saver, so the review's
"run no client commands" recommendation was not taken. The dream's web page command (V and
the remote `web`, which closes N12) is refused in screensaver mode on every platform, and on
Windows nothing opens a URL in that mode, which covers Ctrl+R and Ctrl+B. A new Windows-only
test, `saver_keys_test.py`, starts the client with `/s` and checks all three.

Not done: exiting when the saver loses focus, and a run of the fixed build installed as the
system screensaver (it was tested started with `/s`). The Mac saver's key handling, which
macOS should never reach, is to be removed in client
[#1006](https://github.com/e-dream-ai/client/issues/1006).

### Other findings

| Status | Findings |
|--------|----------|
| Fixed | S5 (feature removed), S6, S7, S8, S10, S11 and S15 (see the notes below), S17, S18, S19, S23 (Swagger and Dockerfile), W3, W4, W6, W13, P11, N18 and C8 (in `master`) |
| Partly fixed | S12, S13, S14, S20, S22, P4, P5, P6, P7, P8, P14, C2, C3, C9, N8, N9, N14, #14 |
| Open | S9, S16, S21, S25 (new, below), W5, W7 to W12, W14, P3, P9, P10, P12, P13, P15 to P17, and all client findings (section 5 and section 6) except C1, C2, C3, C8, C9, N8, N9, N12, N14, N18 and #14 |
| Closed by shipping stage | S24 |

Notes on the rows above:

- **S11:** fixed; what remains is as intended. Generated codes are now 10 characters from a
  secure generator, the decrement is atomic, a code is consumed only after the account
  exists, and signup is rate limited. The codes in use are short words chosen by an admin
  and shared on purpose. Signup needs no code, so a user-role code grants nothing extra, and
  the creator-role code is handed out deliberately.
- **S12:** email search is admin-only and sign-in and signup are rate limited. The signup
  and magic-code endpoints still answer differently for a known account.
- **S14:** helmet, `trust proxy`, a cap on multipart `parts` and limiters on sign-in, signup
  and reports. Since 2026-12-08 every socket is limited to 10 events a second with a burst of
  30, and the excess is dropped and logged (backend #548); a ping writes the user row at most
  once a minute per user and is rebroadcast at most once a second per socket (#546). There
  is still no general REST limiter, and `state_sync` is still stored in Redis unvalidated;
  Socket.IO's default 1 MB message cap is its only size limit.
- **S25 (new, Low):** the socket's per-packet account check lets the packet through when it
  cannot reach the database (`socket.use` in `remoteControlConnectionListener`, noted in
  backend #546). In the 2026-12-08 outage this is why soft-deleting the flooding account did
  not disconnect its socket until the dyno restarted. Failing closed would disconnect every
  user during a database hiccup; with the rate limits in place it was left as is, to be
  decided.
- **S8:** not a problem as it stands. A sweep of 30 read endpoints on staging as a non-admin
  found no internal field on any other user: they come back as id, uuid, name, description
  and avatar, plus role on a profile. The queries still load the internal columns and a
  filter removes them when the response is built, so selecting only public columns in the
  queries is left as hardening.
- **S10:** fixed, tested on staging and production. REST accepts only the exact app origins.
  The review was wrong that the socket handshake has no Origin check: the socket server runs
  the same origin rule on the websocket upgrade and refuses a handshake from any origin that
  is not listed, including other `infinidream.ai` subdomains. A handshake with no Origin
  header (the desktop client) is accepted. Before the fix this rule was the wildcard list, so
  the exact-origin change closed both halves.
- **S15:** not a problem as it stands. The preview endpoint and the progress room now refuse
  hidden dreams, and NSFW dreams for viewers with NSFW off (tested for the endpoint, *read*
  for the socket). Render progress and preview frames of any other dream are open to all
  signed-in users on purpose: ordinary renders are not secret. The check runs when a socket
  joins the room, so a viewer already watching stays if the dream is hidden afterwards.
- **P4:** a hidden or NSFW-blocked dream is refused as a source. Any other dream is treated
  as visible to all signed-in users, which is the intended rule for content; the worker
  still reads another user's original master when their visible dream is used as a source.
  Since 2026-12-08 Deforum also takes a `source_dream_uuid` (a dream UUID, or an https URL
  on the worker's allowed hosts) and renders over that video (backend #545, worker #88 to
  #91). The backend's source-visibility check covers it, and it uses the source dream's
  original upload, by decision. #545 also settles the drafts question: any dream the user
  can see may be a source.
- **P9:** open, low priority
  ([gpu-container-comfy#2](https://github.com/e-dream-ai/gpu-container-comfy/issues/2)).
  The Hugging Face token is read-only and is not from an account the project controls, so
  it cannot be rotated as recommendation 7 says. The fix is to replace it with a token
  from a project account and pass it as a build secret.
- **P5 to P8:** the worker accepts media URLs only from a host allow-list with size and time
  limits, validates Deforum and Disco settings, and Bull Board is read-only and needs a
  password of 16 characters or more. The GPU containers themselves are unchanged.
- **C2:** fixed in `master`, not yet released (client [#1009](https://github.com/e-dream-ai/client/pull/1009), issue
  [#1007](https://github.com/e-dream-ai/client/issues/1007)). OpenSSL is now built with `no-autoload-config` on Windows (a
  vcpkg overlay triplet) and in the AppImage, so it never reads `openssl.cnf` by itself.
  *Tested* on Windows: the build defines `OPENSSL_NO_AUTOLOAD_CONFIG`, and the rebuilt app
  connects its websocket to alpha and verifies the server certificate. Not tested: a
  configuration file actually present at the path, and the AppImage build, which was not
  run. Still open: the build machine's path is still baked into the library and is still
  what OpenSSL's default certificate-path fallback uses. #1007 was closed with the PR, so
  no issue tracks that remainder.
- **C3:** fixed in `master` except the curl build, not yet released (client
  [#1011](https://github.com/e-dream-ai/client/pull/1011), issue [#1008](https://github.com/e-dream-ai/client/issues/1008), still open). A dream's link is
  accepted only if it is https, where it arrives and again before it is fetched; the
  decoder never opens a server link as a local file; and every curl handle and its
  redirects are limited to https, which is the part of **N9** this covers. *Tested* on
  Windows with a new mock-server test (a local path and a `file:` URL as the link are
  refused) and against alpha (a real signed link streams as before). When re-checked, the
  old Windows build opened and read a `file:` URL but kept nothing, because a file has no
  HTTP status; a network share and a redirect were not tried. Not tested: Mac, Linux, the
  screensaver, and the decoder and redirect changes on their own. The Mac part is closed:
  the app linked the system libcurl but compiled against vcpkg's curl headers; vcpkg's curl
  is now removed from the Mac build, so the headers match the library it links (client
  [#1026](https://github.com/e-dream-ai/client/pull/1026), [#1046](https://github.com/e-dream-ai/client/pull/1046), issue [#1010](https://github.com/e-dream-ai/client/issues/1010) closed). The system libcurl (8.7.1)
  honours the per-handle https limit. Still open: curl is still built with the other
  protocols on Windows (#1008).
- **Other client items**, from the client code review and the 0.17.5 release:
  - **N8:** the proxy settings, and with them the stored proxy password, are gone in favour
    of the system proxy (client #972, released in 0.17.5). The session and API key are still
    plaintext in `settings.json`; removing API-key sign-in is client
    [#1012](https://github.com/e-dream-ai/client/issues/1012), open.
  - **N18:** fixed in `master` (client #988). A `settings.json` that cannot be parsed is
    renamed to `settings.json.corrupt` before anything is written, and only its path, size
    and the parser's error are logged; before, the whole file, session included, was logged
    and then overwritten.
  - **N14:** in part (client #994): a proxy's `user:pass@` is no longer logged by the
    socket. Signed links and raw server replies are still logged.
  - **C9:** in part (client #1002): `release.py` stops when it cannot read the release, and
    passes `--clobber` only for a prerelease or draft, so a final release's exe can no
    longer be replaced by accident. Windows and Linux users are still not told about updates.
  - **#14:** official Sparkle 2.10.1 replaces 2.9.0-beta.1 (client #968, released in
    0.17.5). The unused `MacBuild/Package/Scripts` (`preinstall`, `RemoveElectricSheep2`)
    and 42 vendored `.a` files remain.

### Next

1. The next client release (recommendation 8): C1 (client#1004), C2 (client#1009), C3 (client#1011, #1026, #1046), C8 (#1079), N18 (#988) and the partial N14 and C9 fixes are merged to `master`, which is 80 commits past 0.17.5 on 2026-12-10, and need releasing, with #1006 as C1's Mac cleanup. Left over: the AppImage build with the C2 change has not been run, and curl's extra protocols on Windows (client#1008) are open.
2. The container keys and supply chain (P3, P9, P10), then expiring signed URLs (S9), the S2 remainder (`signKey` and the worker's admin writes) and API-key storage (S16).
3. Decide S25 (fail open or closed on the socket account check) and validate `state_sync` (S14).
4. Housekeeping: frontend [#44](https://github.com/e-dream-ai/frontend/issues/44) (clickjacking, still open on 2026-12-10) can be closed, since `frame-ancestors 'none'` ships on `main` (W3). General credential rotation and an access review are tracked as hygiene in metarepo [#8](https://github.com/e-dream-ai/metarepo/issues/8).

---

## 1. What to fix first

| Order | Finding | Why first |
|-------|---------|-----------|
| 1 | S1: uploads served as active content on a trusted host | Any signed-in user, one click by the victim, full account takeover including a permanent API key. |
| 2 | S2: validator discards its result (mass assignment) | One small fix closes the signing oracle, the credit refill and the admin-field writes, and removes the read-back path for P1 and S5. |
| 3 | P1: worker reads local files named in a prompt | A creator can copy the worker's environment (every production secret) to the bucket and to a third party. |
| 4 | S3, S4: list and "current dream" endpoints with no visibility check | Any signed-in user reads everyone's drafts, hidden dreams and email addresses. |
| 5 | W1, W2: two stored script sinks in the production web app | Both are already fixed or weakened on `stage`; shipping the stage frontend closes them. |
| 6 | P2: ImageMagick on user uploads beside an admin key | Likely code execution in the video container. |
| 7 | C1: Windows screensaver runs hotkeys | Needs a test at a locked machine to rate; cheap to fix. |

After P1 is fixed, **rotate the worker's secrets** if a creator account outside the team has
ever existed in production: `RUNPOD_API_KEY`, the R2 key pair, `BACKEND_API_KEY`,
`INTERNAL_API_KEY`, `FAL_KEY`, the Redis URL, `ADMIN_PASS`, `MARKETING_EMAIL_SECRET`. After S1
and S2, rotate `IMAGE_WORKER_SIGNING_SECRET`, since every media URL signed so far is permanent.

---

## 2. Backend API

Paths are relative to `backend/src/`. Every finding applies to `main` and `stage` unless
noted: only three source files differ between them.

### CRITICAL

**S1. User uploads can be served as HTML or SVG from an `*.infinidream.ai` host that the API
trusts with credentials.** *Confirmed.* Attacker: any signed-in user; the victim opens one
link.

The chain, each link read in the source:

- The upload filter checks only the file-name extension (`middlewares/multer.middleware.ts:16-24`).
- For a file that is not a decodable image, the stored content type is the one the client
  sent (`utils/image.util.ts:77-83`), and the avatar, dream-thumbnail and playlist-thumbnail
  handlers store the object with it (`controllers/user.controller.ts:617-626`,
  `dream.controller.ts:1568`, `playlist.controller.ts:988`).
- The normalize job keeps a file it cannot decode (`worker/src/workers/image-normalize.handler.ts:52-55`).
- `cf-image-worker` serves the object with the stored type and no `nosniff`, CSP or
  `Content-Disposition` (`cf-image-worker/src/worker.js:57-61`, `:131-153`).
- That host is a subdomain of `infinidream.ai`. The API's CORS allow-list accepts any
  `*.infinidream.ai` origin with credentials (`constants/api.constants.ts:53-57`), and the
  session cookie is `SameSite=Lax` (`constants/cookie.constants.ts:8-13`), so a page there is
  same-site and can call the API as the visitor.
- `GET /v1/user/:uuid/apikey` returns the user's API key in plaintext
  (`routes/v1/user.routes.ts:840-848`), so the takeover outlasts the session.
- The media URL's signature covers only the key and never expires (S9).

`svg` is also an allowed upload extension (`constants/file.constants.ts:42`, `:87`), which is
script-capable with a correct content type.

Not checked: the production worker host name, and whether a Cloudflare rule adds headers.

Recommendation:

1. In `cf-image-worker`, serve only an allow-list of raster image and video types. Send
   everything else as `application/octet-stream` with `Content-Disposition: attachment`. Add
   `X-Content-Type-Options: nosniff` and `Content-Security-Policy: default-src 'none'; sandbox`
   to every response. This one change breaks the chain.
2. In the backend, set the content type from the file's bytes, reject what `inspectImage`
   cannot parse, drop `svg`, and delete the object when normalization fails.
3. Replace the wildcard CORS patterns with exact origins (S10).
4. Longer term, serve user content from a separate registrable domain.

### HIGH

**S2. The request validator throws away the stripped value, so update endpoints accept any
column.** *Confirmed.* Attacker: any signed-in user who owns a playlist; a creator for dreams
and keyframes.

`validatorMiddleware` validates with `stripUnknown: true` but reads only `error`; `req.body`
keeps the unknown keys (`middlewares/validator.middleware.ts:29-42`). The update handlers then
spread `req.body` into the repository update (`controllers/dream.controller.ts:1359-1372`,
`:1465`; `playlist.controller.ts:797-809`, `:857-867`; `keyframe.controller.ts:382-402`). The
worker depends on this today: it writes `original_video` and `status` through the same route.

Consequences:

- **Signing oracle.** An owner can set `video`, `original_video`, `thumbnail` or a keyframe's
  `image` to any object key, and the response signs it (`utils/transform.util.ts:12-17`). Keys
  are predictable from ids that the API already returns (S8). This reads any user's originals
  and hidden media, and anything else in the bucket (S5, P1).
- **Credit refill.** `reservedCostUsd` and `status` are writable, and the orphaned-job branch
  of cancel refunds the reserved amount up to the daily quota
  (`dream.controller.ts:1833-1856`, `services/provider-credit.service.ts:44-55`), so the daily
  provider-credit cap can be refilled at will.
- **Admin-only fields.** `featureRank` has no admin condition in the schema
  (`schemas/dream.schema.ts:91`), and the handler deletes it from the wrong object
  (`dream.controller.ts:1354-1356`). `userId`, `upvotes`, `downvotes`, `md5`, `uuid` and
  `deleted_at` are writable too.

Recommendation: assign Joi's `value` back to `req.body`, `req.query` and `req.params` in the
middleware, then build each handler's update from an explicit allow-list. Move the worker's
`original_video` and `status` writes to an admin-only route. Make `signKey` refuse a key that
is not under the entity owner's prefix.

**S3. List and read endpoints return other users' drafts and hidden dreams with signed
media.** *Dream list confirmed; the others read once.* Attacker: any signed-in user.

| Endpoint | Gap | Location |
|----------|-----|----------|
| `GET /v1/dream` | No owner, hidden or NSFW filter; `userUUID` is optional, and omitted means all users. `status=none` lists every user's drafts and prompts. | `controllers/dream.controller.ts:123-150` |
| `GET /v1/keyframe` | Lists all users' keyframes; joined dreams and users are loaded with every column, email included. | `controllers/keyframe.controller.ts:99-138`, `utils/keyframe.util.ts:12-47` |
| `GET /v1/playlist` | Lists hidden and NSFW playlists of all users, up to 5000 a page. | `controllers/playlist.controller.ts:628-685` |
| `GET /v1/user/:uuid/votes` | No owner check, no hidden filter. | `controllers/user.controller.ts:292-318` |
| `GET /v1/client/dream/:uuid/url` | Signed video URL for any dream, hidden or not. | `controllers/client.controller.ts:218-250` |
| `PUT /v1/playlist/:uuid/add-item`, then `GET .../playback-items` | Any dream UUID can be added to one's own playlist with no access check, and the playback list returns its media. `stage` returns signed URLs; `main` returns raw keys. | `utils/playlist-items.util.ts:47-58`, `utils/playlist.util.ts:611-677` |
| `POST /v1/dream/create-multipart-upload` with another dream's `uuid` | Returns that dream's row with no owner check. | `controllers/dream.controller.ts:318-347` |
| `GET /v1/dream/:uuid` with `User-Agent: EdreamSDK` | Returns `original_video` for any non-hidden dream; the public Python SDK sends that header. | `controllers/dream.controller.ts:944-947` |

`hidden` can only be set by admins, so it is a moderation flag; drafts, prompts and original
masters are the user-private data.

Recommendation: one shared visibility rule (not hidden, or owner, or admin, plus the viewer's
NSFW setting) applied in every list and read path. Require `userUUID` or scope to the caller.
Select explicit columns on every joined relation. Gate `original_video` on ownership or role,
never on a header.

**S4. Remote-control "play" sets any dream or playlist as current, and the user endpoints then
return its owner's full record.** *Confirmed.* Attacker: any signed-in user who knows a dream
or playlist UUID.

`setUserCurrentDream` and `setUserCurrentPlaylist` look the item up by UUID with no visibility
check (`utils/socket.util.ts:10-41`). `GET /v2/auth/dream/current`, `GET /v2/auth/user` and
`GET /v1/user/me` load `currentDream.user` and `displayedOwner` with every column
(`utils/user.util.ts:142-151`, `:186-193`), which includes email, last name, WorkOS id and
credit balance, and the full dream row for a hidden dream.

Recommendation: apply the S3 visibility rule before setting the current item, and load related
users with a public-profile column list.

**S5. Heap snapshots are written to the media bucket under a guessable name.** *Key and gating
confirmed; reachability likely.* High if production sets `HEAP_SNAPSHOT_API_KEY`, which turns
on an hourly snapshot; otherwise informational.

The key is `heapsnapshots/heapsnapshot-<UTC second>-pid<n>-AUTOMATIC.heapsnapshot` in
`R2_BUCKET_NAME` (`utils/heap-snapshot.util.ts:10-24`, `:44-51`, `:62-68`). A heap snapshot
holds every secret the process has in memory. With S2, a user can have such a key signed and
fetch it through the image worker.

Recommendation: remove the feature, or write to a separate private bucket that the image
worker cannot reach, with random names and a lifecycle expiry.

### MEDIUM

| # | Issue | Location | Recommendation |
|---|-------|----------|----------------|
| S6 | **Report `link` is any string** and is shown to admins as a link, and the report email interpolates `comments`, `link`, the dream name and the reporter's name as raw HTML. No length cap, dedupe or rate limit: one email per report. The web side is W2. *Confirmed.* | `schemas/report.schema.ts:26-33`, `utils/report.util.ts:91-139` | Validate as an http(s) URI with a length cap, HTML-escape every value in the email, and limit reports per user and dream. |
| S7 | **Enhance run and cancel act on every dream in a playlist, whoever owns it.** With the unchecked add-item in S3, a creator can cancel another user's job, or requeue a failed one at that user's cost. *Read once.* | `utils/enhance-playlist.util.ts:90-166`, `:309-335`, `:452-485` | Limit the planner, cancel and relink to dreams owned by the playlist's owner. |
| S8 | **The user serializer exposes internal ids and activity of other users**: `cognitoId` (the storage key prefix), `workOSId`, quota, last login, last client ping and version, marketing opt-in. *Read once.* | `utils/user.util.ts:85-114` | A public projection (uuid, name, description, avatar) for anyone but the owner and admins. |
| S9 | **Signed media URLs never expire** and cover only the key. The comparison is not constant-time, resize parameters are unsigned and unbounded, and nothing deletes objects, so a URL for a hidden or deleted dream works forever. *Confirmed.* | `utils/transform.util.ts:12-17`, `cf-image-worker/src/worker.js:27-35`, `:64-69` | Sign the key with an expiry and the transform parameters, verify with `crypto.subtle.verify`, clamp sizes to presets, and delete objects on dream and account deletion. |
| S10 | **CORS allows `*.netlify.app`, `*.e-dream.ai` and `*.infinidream.ai` with credentials, and the Socket.IO handshake has no Origin check.** Anyone can register a `netlify.app` site, which matters for callers that send a key as a header. Socket.IO's `cors` option does not cover the websocket transport, so only `SameSite=Lax` keeps other sites off the remote-control socket. *Confirmed.* | `constants/api.constants.ts:53-57`, `server.ts:52-64`, `middlewares/socket.middleware.ts:91-121` | Exact-origin allow-list for REST, and an `allowRequest` Origin check on the socket. Leave stage's new `STUDIO_URL` unset in production. |
| S11 | **Invite codes are 4 characters from `Math.random`**, consumed before the email check, with no rate limit and an unlocked decrement. Signup answers differently for a valid code, so codes can be guessed, and a found code grants its role. *Read once.* | `utils/invite.util.ts:14-32`, `:105-143`, `controllers/auth.controller.ts:1257-1284` | Longer codes from `crypto.randomInt`, an atomic decrement, consume only after the account exists, and rate-limit signup. |
| S12 | **Account and email enumeration.** The magic-code and signup endpoints say whether an account exists, and `GET /v1/user?search=` matches a substring of the email for any role. *Read once.* | `controllers/auth.controller.ts:1039-1047`, `:1276-1284`, `controllers/user.controller.ts:183-194` | Uniform responses, and email search for admins only. |
| S13 | **`pino-http` logs `Cookie`, `Authorization` and `Set-Cookie`** with its default serializers, so sessions valid for a year and API keys reach the logs. It ignores `LOGGING=false`. *Line confirmed; serializer behaviour from knowledge.* | `middlewares/middleware.ts:99` | Redact those headers and strip query strings. |
| S14 | **No rate limiting, no helmet, no `trust proxy`.** Login-code guessing is limited only by WorkOS. `parts` in multipart upload has no maximum and one URL is signed per part, so a single request can exhaust memory. `GET /playlist` takes 5000; the socket's `state_sync` stores an unvalidated payload of any size. *Read once.* | `middlewares/middleware.ts:60-109`, `controllers/dream.controller.ts:336-342` | A rate limiter keyed on user and proxy-aware IP, `.max()` on `parts` and arrays, helmet, a schema for `state_sync`. |
| S15 | **`join_dream_room` and `GET /v1/dream/:uuid/preview` have no ownership check**, so any user can follow another user's render progress and preview frames. *Confirmed.* | `socket/remote-control.ts:191-209`, `controllers/dream.controller.ts:1928-1953` | Check owner or visibility. |

### LOW

| # | Issue | Location |
|---|-------|----------|
| S16 | API keys are stored reversibly (AES-CBC with a static key) and can be read again; `expires_at` is never checked; owners cannot revoke; admins can read any user's key. Show a key once and keep only its hash. | `entities/ApiKey.entity.ts:62-72`, `utils/crypto.util.ts:36-42`, `controllers/user.controller.ts:709-763` |
| S17 | Sockets stay connected after logout or session expiry; only the user row's existence is rechecked. | `socket/remote-control.ts:59-76` |
| S18 | The legacy Cognito routes are still mounted under `/api/v1/auth`; unauthenticated signup there creates a local user row and consumes invites. Remove them. | `routes/v1/auth.routes.ts:52-446` |
| S19 | `syncWorkOSUser` links a WorkOS identity to an existing local row by email. Safe only while WorkOS verifies email before issuing a session. | `utils/user.util.ts:195-217` |
| S20 | Three secret comparisons use `!==`; the simulate-failure endpoints ship in production. | `routes/v1/heap-snapshot.routes.ts:22`, `simulate-auth-failure.routes.ts:22`, `simulate-hello.routes.ts:18` |
| S21 | Editor projects with no playlist are readable by any creator by UUID. Confirm this is the intended read-only sharing. | `utils/editor-project-access.util.ts:10-20` |
| S22 | Logout and marketing unsubscribe are state-changing GETs. Vote counts are updated without a transaction. | `routes/v2/auth.routes.ts`, `utils/dream.util.ts:389-434` |
| S23 | Swagger UI is public at `/api/v1/api-docs`. The `Dockerfile` runs `npm install` in a pnpm project, ignoring the lockfile. `docker-compose.yml` has a local-only database password. | `middlewares/middleware.ts:108`, `Dockerfile:7` |
| S24 | Dependencies: `stage` bumps axios, multer, joi, typeorm, body-parser, socket.io and resend, and removes the end-of-life AWS SDK v2. `main` is behind on all of them. Run `pnpm audit` on `main` for the advisory list. | `package.json` |

---

## 3. Web apps: frontend, studio, shared, landing page

### HIGH (production only)

**W1. The production web player writes dream, artist and playlist names into the page as
HTML.** *Confirmed.* Attacker: any signed-in user who can name a dream, playlist or profile;
it runs for anyone who plays the item in the web player. The sink is
`frontend/src/hooks/useVideoJSOverlay.ts:117`; the template that feeds it is
`frontend/src/context/web-client.context.tsx:211-217`. Fixed on `stage`, which uses
`textContent`. Studio and shared have no player.

**W2. The admin Reports list renders the report's link as an `href`.** *Confirmed.* Attacker:
any signed-in user files the report; an admin has to click the link.
`frontend/src/components/shared/reports-list/reports-list.tsx:177-181`, with the backend
accepting any string (S6). Production runs React 18, which does not block script-scheme links.
`stage` has the same code but React 19 neutralises such links, which leaves an arbitrary
off-site link shown to admins.

Recommendation for both: ship the `stage` frontend. Until then, patch `main`: build the
overlay with `textContent`, and render a report link only when it parses as http(s).

### MEDIUM

| # | Issue | Location | Recommendation |
|---|-------|----------|----------------|
| W3 | **The production main app ships no security headers**: no `_headers` file, so no frame-ancestors, nosniff, Referrer-Policy, CSP or HSTS from the repo. It can be framed by any site. Headers set in the Cloudflare dashboard are not visible here. | `frontend` `main`: `public/` has only `_redirects` | Copy stage's `public/_headers` to `main` now, apart from the rest of the stage merge. |
| W4 | **Sign-in codes, invite codes, emails and unsubscribe tokens in URLs are sent to Google Analytics**, since the page view includes the query string. Bugsnag's default breadcrumbs likely carry them too. | `shared/src/telemetry/telemetry.ts:74-79`, `frontend/src/routes/router.tsx:67-72` | Send only the path, strip the parameters with `history.replaceState` once read, and redact query strings in Bugsnag. |
| W5 | **Tag Manager runs inside the signed-in apps.** Anyone who can publish in the GTM container can run script with a user's session on the main app and studio. Bugsnag also receives each user's email and name. | `shared/src/telemetry/telemetry.ts:60-71`, `frontend/src/App.tsx:25` | Remove GTM from the signed-in apps and call GA4 directly, or require two-person approval to publish. Send only the uuid to Bugsnag. |
| W6 | **Production frontend CI and dependencies.** `pnpm install` runs without `--frozen-lockfile`, pnpm's version floats, Node 20 is end-of-life, eleven overrides are open-ended (`>=`), there are no pull-request checks, and the major versions trail stage (React 18, Vite 5, React Query 4). Stage and studio have all of this right. | `frontend` `main`: `.github/workflows/lint.yml`, `sanity.yml`, `package.json:133-146` | Closed by shipping stage. |

### LOW

| # | Issue | Location |
|---|-------|----------|
| W7 | Stage and studio enforce only `frame-ancestors`; the script policy is report-only, allows `'unsafe-inline'`, has no report endpoint, and `connect-src` allows any https host. No HSTS. | `frontend` `stage` and `studio`: `public/_headers` |
| W8 | The landing page has no header configuration at all, and no CI or Dependabot. | `landing-page`: `next.config.ts`, no `public/_headers`, no `.github/` |
| W9 | The landing page's A/B switch proxies half of visitors to whatever origin one environment variable names, forwarding their whole request, with no check that it is a project deployment. Off by default; the appcast paths bypass it. | `landing-page/functions/_middleware.js:10-38` |
| W10 | The stage appcast offers 0.14.5 with no EdDSA signature, so Sparkle should refuse it: stage auto-update is broken, not unsafe. The feed itself is unsigned on both channels, so whoever controls the landing site can withhold updates but not forge one. | `landing-page/public/stage/appcast.xml` |
| W11 | `shared` publishes to npm on every merge to `main`, with no environment approval, and both apps exempt it from the one-day release delay. The publish job installs a floating `npm@11`. The exact version pin in the apps is the only brake. | `shared/.github/workflows/publish.yml`, the apps' `pnpm-workspace.yaml` |
| W12 | The support address is `support@e-dream.ai`; if that domain lapses, user mail goes to its next owner. A leftover component hardcodes URLs in an old staging S3 bucket. | `landing-page/src/sections/SocialSection/SocialSection.tsx:19`, `frontend/src/components/shared/video-js/VideoPlayer.tsx:55-57` |
| W13 | Production loads Font Awesome from cdnjs without `integrity`; stage adds it. | `frontend/index.html:119-122` |
| W14 | `returnTo` is captured on every main-app page, so a crafted link can queue a redirect to any path on the studio host. Harmless unless studio gains an action that fires on page load. | `frontend` `stage`: `src/utils/return-to.util.ts` |

---

## 4. Job pipeline: worker, video service, GPU containers

The root cause behind P1, P4, P5, P6 and P7 is one line: the backend copies the creator's whole
prompt JSON into the job (`backend/src/utils/dream.util.ts:148-156`), and the prompt is
validated only as "an object" (`backend/src/schemas/dream.schema.ts:47-49`). A creator
controls every job field except the handful set after the spread. `POST /v1/dream` needs the
creator or admin role.

### HIGH

**P1. The worker reads a local file named in the prompt and uploads it.** *Confirmed.*
Attacker: any creator.

`processImageForEndpoint` treats an image value that is not a UUID or URL as a local path. If
the file exists it is uploaded to R2 under `image-inputs/` and a 24-hour presigned URL goes to
RunPod or fal; if the upload fails the file is sent inline as base64
(`worker/src/workers/job-handlers.ts:701-733`, `worker/src/services/r2-upload.service.ts:314-358`).
Five job handlers reach it. On the worker host, the process environment is such a file, and it
holds every worker secret. The copy sits in the bucket, where S2 can sign it, and in a third
party's request logs.

Recommendation: delete the local-path and base64 branches from the queue handlers (the CLI
uploads before queueing and can keep its own). Accept only a dream UUID the user may see, or
an https URL on an allow-listed host. In the backend, build the job from a per-algorithm schema
and never spread the prompt. Then rotate the secrets (section 1).

**P2. The video service runs ImageMagick `convert` on user uploads, in a container that holds
an admin API key.** *Likely; read once.* Attacker: any creator.

`video/utils/process_image.py:19-31` calls `convert` with no policy hardening and no explicit
input format, and `video/handler.py:32-46` allows `svg`, `ico`, `bmp`, `heic` and `tiff`.
ImageMagick 6 from Ubuntu 22.04 chooses its decoder from the file's content, and several of its
decoders read local files, write files or fetch URLs. A creator can force an upload down this
path by choosing its extension (`worker/src/workers/job-handlers.ts:149-156`). The image's
`policy.xml` was not inspected.

Recommendation: drop ImageMagick, since sharp and Pillow already cover these formats.
Otherwise remove `svg`, decode with an explicit format chosen by a magic-byte check, ship a
deny-by-default `policy.xml`, and run as a non-root user.

### MEDIUM

| # | Issue | Location | Recommendation |
|---|-------|----------|----------------|
| P3 | **One admin backend key and one bucket-wide R2 key are in the worker and in every container.** `BACKEND_API_KEY` must be an admin's because the status routes require admin. One container compromise gives full backend admin and, probably, read, write and delete on all media. Whether the R2 tokens are scoped was not checked. | `worker/src/shared/env.ts:46`, `video/clients/edream.py:8`, `gpu-container-uprez/src/handler.py:23-27`, each container's handler | A non-admin ingest role limited to the job's dream, ideally a short-lived token per job. Pass a presigned PUT URL in the job and take the R2 keys out of the containers. |
| P4 | **Source dreams are resolved with the admin key and no ownership check**, so a creator can derive output from another user's hidden dream or original master. | `worker/src/workers/job-handlers.ts:622-699`, `:1163-1166`, `gpu-container-uprez/src/handler.py:110-117` | Resolve and authorize source UUIDs in the backend when queueing. |
| P5 | **Server-side requests to user-supplied URLs, with no size or time limit.** The worker fetches any URL for `ltx-i2v`, buffers the whole body, and returns the status code to the user. One large response can crash the dyno that serves every queue. Several containers download user URLs the same way. | `worker/src/workers/job-handlers.ts:790-804`, `worker/src/utils/image-geometry.ts:103-118`, `gpu-container-nvidia-vsr/src/rp_handler.py:148-154`, `gpu-container-uprez/src/handler.py:32-47`, `gpu-container-deforum/src/handler.py:22-32` | Accept only dream UUIDs or the project's own CDN host. Failing that: https only, no private ranges, no redirects, byte caps and timeouts. |
| P6 | **Deforum settings pass from the prompt to the pipeline unchecked**, including path-like keys, and the spread lets the user override `batch_name`, the output folder. Warm containers keep earlier users' frames. The effect inside `deforum-studio` was not read. | `worker/src/workers/job-handlers.ts:327-361`, `gpu-container-deforum/src/predict.py:86-205` | Allow-list keys with types and ranges, set `batch_name` after the spread, and wipe the output folder per job. |
| P7 | **Enhance forwards `video_path` (any path in the container) and a user-chosen file extension to FFmpeg 4.4** with no format or protocol restriction. | `worker/src/workers/job-handlers.ts:383`, `:424-425`, `gpu-container-uprez/src/handler.py:35-37`, `:101-105` | Drop `video_path`, force the extension from an allow-list, and pass `-protocol_whitelist file`. |
| P8 | **Bull Board is internet-facing behind one static password, and fails open.** `ADMIN_PASS` defaults to the empty string, so an unset variable means `admin` with no password. No rate limit, not read-only, and the public README lists both hostnames. Access shows every job's data and lets jobs be edited and retried. | `worker/src/index.ts:228-236`, `worker/src/shared/env.ts:53`, `worker/README.md:74-76` | Fail startup without a long password, set `readOnlyMode`, put it behind SSO or an IP allow-list, and take the hostnames out of the README. |
| P9 | **A Hugging Face token is passed as a Docker build argument** and used in `RUN`, which records it in the image history. Package visibility on GHCR was not checked. | `gpu-container-comfy/Dockerfile:79`, `:98-130`, `.github/workflows/build-and-push.yml:38-59` | Use a build secret mount, rotate the token, and re-push affected tags. |
| P10 | **Unpinned code is pulled into images that hold production credentials.** Custom nodes cloned at HEAD (ltx, wan22), a base image from a personal Docker Hub account, `python-api@main` installed into the two images with the admin key, model files with no checksum (some are pickles), unpinned pip, actions pinned by tag or branch (one at `@main` in a job that can push packages), and no Dependabot in any of these repos. | `gpu-container-ltx/Dockerfile:46-65`, `gpu-container-wan22/Dockerfile:2-57`, `video/requirements.txt:12`, `gpu-container-uprez/requirements.txt:13`, `gpu-container-deforum/.github/workflows/build-and-push.yml:33` | Pin clones to commits, base images by digest, actions by SHA and `python-api` to a tag; checksum model files; add `permissions:` blocks and Dependabot; run as non-root. |

### LOW

| # | Issue | Location |
|---|-------|----------|
| P11 | `runpod_id` in a prompt makes the worker adopt an existing RunPod job and attach its output. Ids are not guessable. | `worker/src/services/runpod-job.service.ts:69-76` |
| P12 | With `DEBUG`, the Redis URL and its password are logged. Full job JSON is logged. Raw provider errors, up to 10,000 characters, go into `dream.error`. Nothing requires `rediss://`. | `worker/src/shared/redis.ts:19-25`, `worker/src/index.ts:195`, `worker/src/workers/worker.factory.ts:33-45` |
| P13 | `electric-sheep-engine` posts the sheepserver password over plain http. | `electric-sheep-engine/engine.py:74`, `:853-857` |
| P14 | Committed identifiers: an expired presigned URL showing the Cloudflare account id, an R2 access key id and a bucket name; a RunPod endpoint id; the two Heroku hostnames. No secret key is present. | `worker/prompt/enhance-example.json:3`, `worker/README.md:72-76` |
| P15 | `gpu-container-wan22` looks unused. If it is revived: ComfyUI listens on all interfaces with ComfyUI-Manager installed, `image_path` is a local path from the job, and a URL starting with `-` is read by `wget` as an option. Its workflow puts `${{ }}` values straight into `run:`. | `gpu-container-wan22/entrypoint.sh:8`, `src/handler.py:53-55`, `:190-191`, `.github/workflows/build-and-push.yml:41-43` |
| P16 | `presign-service` signs a GET for any key its caller names and does not require a non-empty `API_KEY` at startup. Nothing in the backend calls it. | `presign-service/handlers/sign.go:33-40`, `config/config.go` |
| P17 | All build workflows use `runs-on: container-builder` on public repos. If that is a self-hosted runner, check that fork pull requests cannot reach it. | every `build-and-push.yml` |

---

## 5. Client: new findings

Paths are relative to `client/client_generic/`. The earlier fixes were re-checked and hold: no
bypass was found for the URL check (N1), the UUID check (N4), the format strings (N3), the Mac
data-folder check (N2), the installer changes (N5, N10) or the AppImage pins (N6).

### MEDIUM

**C1. The Windows screensaver runs hotkeys, and can open a browser, without dismissing.**
*Code confirmed; effect at a locked machine untested.* Attacker: someone at the keyboard.
This widens the old N12, which needed the server.

The window procedure handles Ctrl+R and Ctrl+B with no check for screensaver mode and returns
without queueing a key event, so the saver stays up while `ShellExecuteA` opens a web page
(`DisplayOutput/D3D11/DisplayDX11.cpp:1019-1050`, `:266-283`). For other keys, the saver's
handler returns "close", but the event loop offers the key to the shared handler first
(`Client/client_win32.h:828-840`, `:909-925`), which maps V (open the dream's page), B
(report), Up and Down (like, and dislike which deletes the cached dream), and the playback
keys (`Client/client.h:2653-2726`). The saver has no focus-loss handling.

At the least, a passer-by can report and dislike dreams on the owner's account. If Windows
runs a password-protected saver where a launched browser can take keyboard focus, this is a
lock-screen bypass and should be rated High. The Mac saver has the same key map
(`MacBuild/ESScreensaverView.mm:1167-1258`); whether keys reach it once the lock is up was not
checked.

Recommendation: in screensaver and preview mode, run no client commands and open no URLs on
any platform. Gate the Ctrl block on the mode, return "close" for every key without calling the
shared handler, ignore the `web` command in screensaver mode (which also closes N12), and exit
on `WM_ACTIVATEAPP(FALSE)`. Then test Ctrl+R at a locked Windows machine on 0.17.3.

**C2. The shipped OpenSSL reads its configuration from the build machine's path (Windows and
the AppImage).** *Path confirmed in the local DLL and the build script.* Attacker: a local
user who can create that path on the victim's machine.

vcpkg configures OpenSSL on Windows with its own package folder as `OPENSSLDIR`. The DLL built
here contains `C:\Users\scott\e-dream-ai\client\vcpkg\packages\openssl_x64-windows`. The
AppImage build passes `--openssldir=<checkout>/client_generic/LinuxBuild/openssl-minimal/etc/ssl`
(`LinuxBuild/build_appimage.py:348-349`). Nothing in the client turns off config loading, and
an `openssl.cnf` can load a provider library, which is code execution in the app and the
screensaver of every user on the machine. Today the attacker needs a profile folder with the
builder's name. If a release is ever built from a path any user can create (`C:\src`, `/tmp`,
a CI runner), it becomes a general local privilege problem. The Mac is fine: its `OPENSSLDIR`
is `/etc/ssl`. Not checked: that the shipped 0.17.x binaries carry the same path.

Recommendation: call `OPENSSL_init_crypto(OPENSSL_INIT_NO_LOAD_CONFIG, nullptr)` before
anything touches OpenSSL. The static socket client builds a TLS context at load time
(`Networking/EDreamClient.cpp:39`), so it must become lazy, or OpenSSL must be built with
`no-autoload-config`. Also build with an admin-only `--openssldir` on both platforms, and add a
release check that searches the packed libcrypto for the build path.

**C3. The media link from the server is used with no scheme or path check.** *Confirmed.*
Attacker: must control the API's reply.

`GetDreamDownloadLink` returns `data.url` as any string (`Networking/EDreamClient.cpp:2391-2392`).
The decoder treats anything that does not start with `http://` or `https://` as a local file
name and gives it to FFmpeg (`ContentDecoder/ContentDecoder.cpp:320-323`, `:661`); the
prefetch path gives it to curl whatever its scheme (`ContentDownloader/DreamDownloader.cpp:368-417`,
`Networking/ProgressiveHttpStream.cpp:472`). No call sets `CURLOPT_PROTOCOLS_STR`. Windows curl
comes from vcpkg with its default features, which per the audit include the non-http protocols
(file, ftp, gopher, smb and others). So a hostile reply can make every client open a network
share (on Windows that sends the user's NTLM credentials), make requests to localhost and LAN
services, or copy a local file into the cache and report its MD5. Plain `http://` is also
accepted.

This is the same class as the `frontendUrl` and UUID fixes: a server value used without a
check.

Recommendation: accept the link only if it is `https://` (or `http://` in test mode), where it
arrives and again in `ProgressiveHttpStream::Start`. Never pass a server string to
`avformat_open_input`. Set `CURLOPT_PROTOCOLS_STR` and `CURLOPT_REDIR_PROTOCOLS_STR` to https
on every handle, which also closes most of N9. Build curl without the non-http protocols.

### LOW

| # | Issue | Location |
|---|-------|----------|
| C4 | **Malformed server or cached JSON can crash the client on every launch.** `loadJsonFile` reads `success` and `data.dreams` outside any try, for every file in the cache at startup, and `FetchDreamMetadata` saves the raw reply unchecked. `boost::property_tree::read_json` has no depth limit and parses the link reply and playlist body. A session cookie over about 64 KB would throw on the socket thread, which has no catch. N18 is the same class. | `ContentDownloader/CacheManager.cpp:115-116`, `Networking/EDreamClient.cpp:2269-2270`, `:2389`, `:2598`, `Networking/sio/sio_beast.cpp:325`, `:704-706` |
| C5 | **The software scaler is rebuilt on a size change but not on a pixel-format change.** A stream that switches format at the same size makes `sws_scale` read past the smaller planes. It needs hostile media and the software decode path. Media plays before its MD5 is checked, so the hash does not guard this. | `ContentDecoder/ContentDecoder.cpp:1356-1377`, `:1414` |
| C6 | **No size limits on server data.** API replies are held in memory with no cap, and a download writes for as long as bytes arrive: free space is checked only before the start. | `Networking/Download.cpp:44`, `Networking/ProgressiveHttpStream.cpp:83-95`, `ContentDownloader/DreamDownloader.cpp:128-142` |
| C7 | **The prefetch path keeps a file with no md5 unverified**, where the streaming path discards it. Adds to the old #9. | `ContentDownloader/DreamDownloader.cpp:519-522` |
| C8 | **Release notes go into the Sparkle appcast unescaped.** A merged pull request titled with `&` or `<` makes the feed invalid XML, and Mac clients stop seeing updates. A crafted title can add feed elements, but cannot forge an update. | `MacBuild/release.py:212-214`, `:257-286` |
| C9 | **Windows and Linux users are never told about updates.** The update check is a stub off the Mac, and nothing reacts to a "too old" answer from the server. This lengthens exposure to every other bug: the Linux command injection was live from 0.17.1 to 0.17.3. The AppImage is unsigned, has no published checksum, and is uploaded with `--clobber` with no final-release guard. | `Client/client.h:138`, `DisplayOutput/D3D11/DisplayDX11.cpp:256-257`, `LinuxBuild/build_appimage.py:859-861` |
| C10 | **The winget manifest pins whatever exe is on the GitHub release at promotion**; nothing compares it with the build or checks its signer. Homebrew is compared with the local DMG. | `MacBuild/release.py:456-499` |
| C11 | **Another Windows user can force a victim's client into offline "busy mode"** by creating the single-instance mutex, whose name is derived from the victim's SID. | `Client/client_win32.h:195-220`, `Client/MonoInstance.h:91-135` |
| C12 | **Build inputs not pinned by content.** Swift packages by version only, with `Package.resolved` untracked; `generate_appcast`, which uses the Sparkle private key, is taken from `PATH`; the Windows release signs every unsigned DLL found in `MSVC\Release`; NSIS is unpinned. | `MacBuild/infinidream.xcodeproj/project.pbxproj:3095-3110`, `MacBuild/release.py:88-105`, `WinBuild/release.py:326-340` |
| C13 | **Custom install folder (adds to N11).** The elevated uninstaller deletes `$INSTDIR` recursively whenever the folder is named `Infinidream`, and a silent install with `/D=` skips the rule that forces a subfolder. | `InstallerMSVC/nsis_installer.nsi:190-200`, `:328-330` |
| C14 | **Data races not timed by an attacker**: `Dream::streamingUrl` is read and written from several threads with no lock; `diskCached` is iterated unlocked in four places. | `ContentDownloader/Dream.h:33`, `:74-80`, `ContentDownloader/CacheManager.cpp:900` |

Worth a test before any work: whether the installer's first launch runs as the administrator
whose password was typed for a standard user (`nsis_installer.nsi:260-261`), and whether
Windows starts the unquoted `SCRNSAVE.EXE` path safely
(`Client/ScreensaverInstallerWin32.cpp:57-85`).

---

## 6. Still open from the previous review

All were re-read at `3f9d7d09` and are accurate, with these changes.

| # | Issue | Change since the review |
|---|-------|-------------------------|
| N7 | Content-folder move can delete unrelated files in the destination. Medium. | None. |
| #9 | MD5 for content integrity. | Weaker than stated: see C5 and C7. |
| #14 | 44 vendored `.a` files and Sparkle 2.9.0-beta.1. | The archives embed a developer's path. Unused `.pkg` scripts in `MacBuild/Package/Scripts/` run `rm -rf` as root; delete them. |
| N8 | Session, API key and proxy password in plaintext `settings.json`. | On Linux the file is recreated with default permissions on every save. |
| N9 | curl follows redirects with default protocols. | Wider: see C3, whose fix covers most of it. |
| N11 | Custom install directory keeps inherited ACLs. | See C13. |
| N12 | The `.scr` honours the remote `web` command. | Understated: see C1. |
| N13 | No CFG, SDL checks or CET on Windows; no hardening flags on Linux. | The vcpkg DLLs, where media is parsed, also use default flags. Run `checksec` on a released AppImage. |
| N14 | Signed URLs and the user object in the log. | Wider: six more places log the signed link, and raw server replies are logged. |
| N15 | `long` offsets in `fseek`; `Content-Range` unchecked. | None. |
| N16 | Unqualified `powershell.exe` in the relaunch helper. | PowerShell also ends a single-quoted string at the curly quotes, which the quoting does not handle. |
| N17 | Data race on websocket listeners. | None. |
| N18 | Malformed `settings.json` throws at startup. | Same class as C4. |
| N19 | PFX password on the signtool command line. | None. |
| N20 | CI interpolates `${{ github.ref }}`; actions pinned by tag. | The scheme it builds no longer exists, so the job probably fails. |
| N21 | ATS exceptions for dead domains. | In both screensaver plists. |
| N22 | vcpkg baseline from 2026-03-14. | None. |

*Update 2026-12-08: the earlier review's fixes, the Linux command-injection fix (#961)
included, shipped in 0.17.4 (prerelease, 2026-12-05) and 0.17.5 (released 2026-12-06), so the
first point below no longer holds.*

Not finished from the fixes: no fix is in a tagged release, so 0.17.1 to 0.17.3 still carry
the Linux command injection; the Linux run of the test suite was in progress when this was
written; the installer change was never run; the aarch64 AppImage is untested, and its OpenSSL
target is hardcoded to x86_64 (`LinuxBuild/build_appimage.py:351`); the UUID check has not
been tried against the real server.

---

## 7. Checked and fine

- **Sign-in between the two web hosts.** `returnTo` is accepted only when its origin equals
  the build-time studio origin, is re-checked when read back, and expires in 15 minutes. No
  token is passed in a URL or kept in browser storage.
- **Backend authentication.** Every router has `requireAuth` and a role check except the
  intended public routes. Sealed sessions are verified through the WorkOS SDK, deleted accounts
  are rejected on every request, and the WorkOS webhook verifies its signature.
- **Remote control.** Events are relayed only into the sender's own per-user room, and none
  carries a URL: dreams and playlists travel as UUIDs. One user cannot drive another user's
  desktop client through the socket.
- **Ownership on writes.** Dream update, delete, thumbnail, process and cancel, and the
  multipart complete, refresh and abort calls, check owner or admin. Object keys are built on
  the server. A non-admin cannot set role, quota or credits on a user record.
- **Injection in the backend.** No SQL injection found: raw queries are parameterized and
  order columns are constants. The backend itself makes no request to a user-supplied URL.
- **Job isolation.** `dream_uuid`, `user_id` and `use_global_key` are set after the prompt
  spread, so a creator cannot send output to another dream or use another user's provider key.
  There is no path to submit a raw ComfyUI workflow. Every `subprocess` call in the Python
  repos uses an argument list.
- **Client TLS.** No verification override anywhere; the websocket verifies peer and host
  name; plaintext mode needs the test-only data-folder variable, and then stored credentials
  are not read.
- **Client FFmpeg.** Shipped builds on all three platforms have only the mov demuxer,
  H.264 and HEVC, and the `file` protocol, so playlist-format tricks do not apply.
- **Socket.IO parser in the client.** Depth-limited JSON, a 16 MiB message cap, binary frames
  dropped, parse errors caught.
- **Mac updates and signing.** Sparkle key set, https feeds, hardened runtime on, no URL
  scheme handler or XPC service. The production appcast entry is signed.
- **`shared` publishing.** The job that publishes only downloads a tarball built by a
  read-only job, uses npm trusted publishing, and cannot be influenced by a fork pull request.
- **Secrets.** No API key, token, password or private key at HEAD of any repo read.
- **Homebrew tap.** https URL and a pinned sha256.

---

## 8. Recommendations, in order

1. **Image worker headers and type allow-list** (S1). A small change in `cf-image-worker`
   that removes the account-takeover path at once.
2. **Fix the validator and allow-list the update handlers** (S2). Add an admin-only route for
   the worker's status writes first, or the worker's own updates will be stripped.
3. **Remove the worker's local-file and base64 branches and stop spreading the prompt into
   the job** (P1), then rotate the worker's secrets. A per-algorithm job schema also closes
   P4 to P7 and P11.
4. **One visibility rule for every dream, playlist and keyframe read**, and a public
   projection for other users' records (S3, S4, S8, S15).
5. **Ship the stage frontend to production**, or patch the two sinks and add `_headers` on
   `main` (W1, W2, W3, W6). Validate the report link in the backend (S6).
6. **Replace ImageMagick in the video service and narrow the keys the containers hold** (P2,
   P3).
7. **Turn off the heap-snapshot upload, lock down Bull Board, rotate the Hugging Face token**
   (S5, P8, P9).
8. **Client 0.17.4:** no commands in screensaver mode (C1), no OpenSSL config loading (C2),
   https-only media links and curl protocols (C3), and a try around the cache loader (C4).
   Test C1 at a locked machine first; if it is a bypass, treat the release as urgent.
9. **Expiring signed URLs, exact CORS origins, a socket Origin check, rate limiting, log
   redaction** (S9, S10, S13, S14).
10. **Supply chain:** pin what the GPU images pull (P10), add an approval step to the `shared`
    publish (W11), and run a secret scan over the full history of every public repo.
11. **Tell Windows and Linux users about updates** (C9), so the next fix reaches them.
12. The rest can be tracked as tech debt.
