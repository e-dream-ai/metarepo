# Client Security Review: follow-up to the April 2026 scan

**Date:** 2026-12-04
**Scope:** `e-dream-ai/client` at `master` (`538c41a9`), all three platforms.
**Previous scan:** [2026-04-10-windows-client-security-scan.md](2026-04-10-windows-client-security-scan.md)

**Status, 2026-12-10:** every fix listed under "Fixed since" below shipped in 0.17.4
(prerelease, 2026-12-05) and 0.17.5 (2026-12-06), so the Linux command injection (N1) is closed
for anyone who updates. The open items here are tracked in the
[system security review](2026-12-04-system-security-review.md#status-as-of-2026-12-08) from
then on: there, N8 is partly fixed (the proxy settings and their password are gone in 0.17.5,
and sign-out forgets the session and API key in `master`), N9 mostly by C3, N12 by C1, N14 in
part and N18 fully, all in `master` and not yet released. April's #14 is partly fixed: 0.17.5
ships the official Sparkle 2.10.1.

**Verdict:** Of the 14 findings from April, 6 are fixed, 3 are still open, 4 are open but
unreachable, and 1 is partly addressed. The two critical findings (TLS validation, OpenSSL
1.0.2k) are both fixed. Code written since April adds two high-severity problems and several
medium ones. No malicious code, backdoors or committed secrets were found.

**Method:** Code reading only. Nothing was built, run or exploited. Findings marked
*confirmed* were checked twice against the source, by the audit pass and again by hand; the
others were read once and should be re-checked before work starts on them.

A second read of the source the same day (at `7d72b60e`) checked every HIGH and MEDIUM finding
and most of the LOW ones. It confirmed them, and changed four things here: April's #5 and #6
are unreachable, N4 and N9 are narrower than first written, the Mac is also exposed to #3, and
recommendations 1, 2 and 4 say more about where the fix goes.

**Fixed since**, the same day, all released in 0.17.4 and 0.17.5:

- N2 in `550a9128` (client#958, issue client#957).
- N1, with April's #3 and #10, in `59503cd9` (client#961, issue client#959).
- N4 in `3280fafd` (client#963).
- N3 in `bacb60e4` (client#962).
- April's #4, #5, #6 and #13 in `0ac38987` (client#964): the dead code they were in is deleted.
- N5 and N10 in `adbc88df` (client#965).
- N6 in `3f9d7d09` (client#967, issue client#966).

The whole mock-server suite was then run on the Mac at `adbc88df`, a Debug build with every
client fix above in it except the AppImage one, which changes only the Linux build script.
All 26 tests passed, among them the four that cover these fixes: `web_url_test.py`,
`data_root_test.py`, `format_string_test.py` and `uuid_path_test.py`. That is also the first
Mac build and test of the dead-code removal, which was built and tested on Windows before.

It was run on Windows too, at `adbc88df`, a Release | x64 build: 23 of the 25 tests that run
there passed (`data_root_test.py` is Mac only), among them `web_url_test.py`,
`format_string_test.py` and `uuid_path_test.py`, so N3 and N4 are now tested on Windows. The two
that failed are the random ones, `chaos_test.py` and `navigation_chaos_test.py`, and neither
failure is in code these fixes touch. The first run's scenario streamed 2 plays where its own
coverage check wants 3, and every check of the client passed. In the second, a burst of
navigation commands kept changing the target of a crossfade for 6 s while the picture held the
outgoing dream's last frame, which the harness counts as a hang; the client kept drawing and
went on by itself. Both repeat with their seeds (561493 and 465141). They were not tried on a
build from before the fixes.

N3 and N4 are still untested on Linux, and the dead-code removal has not been built there.
The installer change compiles, but the installer was not run. The AppImage build was run on
x86_64 only; its aarch64 checksums are untested.

The verdict above counts the findings as they stood at the review.

---

## Status of the April findings

| # | Finding | Status | Evidence |
|---|---------|--------|----------|
| 1 | TLS certificate validation disabled | **Fixed** | `18c98e42` (client#546). No `CURLOPT_SSL_VERIFY*` overrides remain. The websocket uses `verify_peer` plus hostname verification (`Networking/sio/sio_beast.cpp:324`, `:585`). |
| 2 | OpenSSL 1.0.2k | **Fixed** | `2433d8c9` (client#551). Windows and Mac get OpenSSL 3.6.1, curl 8.19.0, FFmpeg 8.0.1 and Boost 1.90 through vcpkg. |
| 3 | Server-controlled `frontendUrl` passed to `ShellExecuteA` | **Fixed since** (was open, and worse) | Fixed in `59503cd9` (client#961): the web command opens `frontendUrl` only if it is a plain `https://` URL (`IsSafeWebUrl`, checked where the URL is used), and the Windows and Mac openers refuse anything but http(s). *As found:* `Client/client.h:2594` and `MSVC/PlatformUtils_win.cpp:342` are unchanged, with no scheme check. The Mac has the same gap: `MacBuild/PlatformUtils_Mac.mm:152` gives the URL to `NSWorkspace openURL` whatever its scheme, so a `file:` or custom-scheme URL opens there too. The Linux port added a shell-injection variant (N1). |
| 4 | `strcpy` overflow, `MSVC/RendererDD.cpp:87` | **Fixed since** (was open, unreachable) | Deleted in `0ac38987` (client#964), with the rest of the DirectDraw renderer in `MSVC/`, none of which was built. *As found:* code unchanged, but the file is no longer in any project file. |
| 5 | `realloc()` on `_aligned_malloc()` memory | **Fixed since** (was open, unreachable) | Deleted in `0ac38987` (client#964): both `Reallocate` functions are gone, and so is mipmap generation in `CImage`. `CImage::Load` no longer has a mipmap parameter. *As found:* `Common/AlignedBuffer.cpp:148`. Reached only through `CImage::createMipMaps` (`DisplayOutput/Image.cpp:586`), which runs only when `CImage::Load` is asked for mipmaps. Both callers (`Client/StartupScreen.h:28`, `DisplayOutput/Vulkan/RendererVulkan.cpp:1821`) pass `false`. The parameter defaults to `true`, so a new caller would reach it. |
| 6 | Pointer truncated to `unsigned long` on Win64 | **Fixed since** (was half fixed, the rest unreachable) | `Reallocate` was deleted in `0ac38987` (client#964), see #5. *As found:* `Allocate` is now correct on Windows. `Reallocate` (`Common/AlignedBuffer.cpp:220-222`) still truncates, on the same mipmap path, which nothing reaches (see #5). |
| 7 | No null checks on WebSocket message casts | **Fixed** | Every incoming handler checks its casts (`Networking/EDreamClient.cpp:2622-2650`, `:2868-2875`). |
| 8 | Session token sent as a query parameter | **Fixed** | The session goes in a `Cookie` header and the API key in an `Api-Key` header (`Networking/EDreamClient.cpp:3026-3029`). |
| 9 | MD5 used for content integrity | Open, lower risk | Still MD5. With TLS on it is a corruption check, no longer the only defence. |
| 10 | `string_view::data()` passed to a Win32 API | **Fixed since** (was open) | Fixed in `59503cd9` (client#961): the opener copies the URL into a `std::string` first. *As found:* same line as #3. |
| 11 | Debug `.exe` committed | **Fixed** | No `.exe`, `.dll` or `.scr` is tracked. An 18 MB Mach-O test binary and its 43 MB dSYM remain in `tests/ffmpeg-test/`. |
| 12 | NSIS installer writes DLLs to `$WINDIR` | **Fixed** | Everything installs to `$PROGRAMFILES64\Infinidream`. |
| 13 | `usleep()` sleeps 1000x too long | **Fixed since** (was open, unreachable) | Deleted in `0ac38987` (client#964): `msvc_fix.cpp` is gone, since nothing called any of its shims. *As found:* `MSVC/msvc_fix.cpp:27` unchanged, but nothing on Windows calls it. |
| 14 | 115 vendored binaries | Partly | Windows and Linux libraries are gone. 44 `.a` files in `cache/univ-osx/` are still tracked and linked by the Xcode project, and Sparkle 2.9.0-beta.1 (a prerelease) is vendored. Nothing ties the archives to the vcpkg baseline. |

Paths are relative to `client_generic/` unless they start with `cache/`.

---

## New findings

### HIGH

| # | Issue | Location | Introduced |
|---|-------|----------|------------|
| N1 | **Fixed in `59503cd9` (client#961).** Linux starts `xdg-open` with `posix_spawnp` and the URL as its one argument, so no shell reads it, and the web command opens only a plain `https://` URL on every platform, a cached one included. `web_url_test.py` serves a hostile URL and checks nothing runs: it passes on Windows and the Mac, and fails there with the checks removed. It has not been run on Linux, where the spawn was tried separately with a stand-in `xdg-open`. 0.17.1 to 0.17.3 are still exposed until the next release. *As found:* **Linux command injection through `frontendUrl`.** `OpenURLExternally` runs `system("xdg-open '" + url + "' &")` with no escaping. The URL comes from server dream metadata, and the server can trigger the open itself with the websocket `web` event, so a compromised server gets a shell on every Linux client with no user action. The URL is also read back from the cached dream JSON (`ContentDownloader/CacheManager.cpp:148`), so a bad one survives a restart. Shipped in 0.17.1 to 0.17.3. *Confirmed.* | `LinuxBuild/PlatformUtils_Linux.cpp:252-257`, `Client/client.h:2594`, `Networking/EDreamClient.cpp:2777` | `aa6d73ff`, 2026-05-11 |
| N2 | **Fixed in `550a9128` (client#958).** The client now checks that it owns its data folder, and the link standing for it, after creating it. Otherwise the app names the folder and its owner and quits, and the screensaver reads no settings and stays black. Another user can still stop the app from starting this way. Covered by the `planted` case of `data_root_test.py`; the alert and the screensaver path were not run by hand. *As found:* **Mac data folder can be planted by another local user.** `ChooseDataRoot` uses `/Users/Shared/infinidream.ai-<username>/` if it exists, without checking who owns it, and `MakeDataRootPrivate` skips folders the user doesn't own. Any local user can pre-create that folder, then read the victim's session, or plant a `settings.json` that points the client at their own server. This works against the first user too, since `<base>-<me>/` is tried before `<base>/`. Not in any tagged release yet (latest is 0.17.3). *Confirmed.* | `Client/client_mac.h:243-276` | `a5e52542`, 2026-12-02 (client#902) |

### MEDIUM

| # | Issue | Location | Introduced |
|---|-------|----------|------------|
| N3 | **Fixed in `bacb60e4` (client#962).** Eight log calls now pass `"%s"` and the text as its argument: the four listed here, plus a dream's md5 from the server (`ContentDownloader/DreamDownloader.cpp`) and the working folder's path logged at startup on each platform, which this review missed. Two more in `MSVC/DisplayDD.cpp` were left, since the file was in no project; client#964 has since deleted it. `format_string_test.py` serves a reply full of `%s` and `%n`; the unfixed Mac build aborts on it. Its test passes on the Mac and Windows; not run on Linux. *As found:* **Format-string bugs on untrusted data.** A string containing the raw server response, or the raw settings file, is passed as the printf format. A `%` in a malformed response can crash the client or leak stack contents into the log. A cached bad playlist would crash on every start. *Confirmed.* | `Common/JSONUtil.h:36`, `:48`; `TupleStorage/JSONStorage.cpp:49`; also `Networking/Networking.cpp:351` | Rewritten in `64b35219`, 2026-04-15; the flaw is older |
| N4 | **Fixed in `3280fafd` (client#963).** Only a UUID is taken as a dream or playlist id (`ClientIdentity::IsSafeId`), checked where ids arrive (server replies, cached records, the cache index, the `play_dream` and `play_playlist` events) and where they become a file name or a request URL. The ids also went into request URLs unchecked, which this review missed: `uuid_path_test.py` serves the id `../../../x`, and the unfixed client wrote `x.json` outside the content folder and asked for `/api/x/url`. This assumes every real id is a UUID; it has not been tried against the real server. Its test passes on the Mac and Windows; not run on Linux. *As found:* **Server uuids used in file paths without validation.** A uuid containing `../`, or an absolute path, writes or deletes `.json`, `.mp4` or `.tmp` files outside the cache. Missed by the April scan. At `:2176` the `playlist_` prefix rules out an absolute path, and on Mac and Linux `../` works only if a matching directory exists; Windows collapses `..` without looking, so it should work there. `:2302` has no such limit. *Confirmed: no location validates the uuid.* | `Networking/EDreamClient.cpp:2176`, `:2302`; `ContentDownloader/DreamDownloader.cpp:408-409`; `ContentDownloader/CacheManager.cpp:74`; `ContentDecoder/ContentDecoder.cpp:1947-1953` | Pre-dates April 2026 |
| N5 | **Fixed in `adbc88df` (client#965).** Both deletes are removed, so the installer and uninstaller no longer touch `%ProgramData%\Infinidream`. Only 0.14.9 to 0.14.11 kept data there; a folder left from those now stays. The script compiles; the installer was not run. Whether NSIS followed the junction was never tested. *As found:* **Elevated recursive delete of a user-creatable path.** The installer and uninstaller run `RMDir /r` on `%ProgramData%\Infinidream` as admin. A standard user can pre-create that path as a junction to get an elevated delete elsewhere. Whether NSIS follows the junction is untested. *Lines confirmed.* | `InstallerMSVC/nsis_installer.nsi:217`, `:318` | April 2026 |
| N6 | **Fixed in `3f9d7d09` (client#967).** linuxdeploy, appimagetool and the AppImage runtime come from tagged releases (`1-alpha-20251107-1`, `1.9.1`, `20251108`), and each download has a SHA-256 in the script, checked on download and on every later run, so a cached file is checked too. OpenSSL is 3.5.10. This review missed a sixth download: appimagetool fetched the runtime, the executable front of every AppImage, from `type2-runtime`'s `continuous` tag each time it packed; the script now fetches it and passes `--runtime-file`. The OpenSSL cache was keyed on the glibc target only, so the bump alone would have kept 3.5.0; it is now keyed on the version. Checksums were taken from GitHub's asset digests (tools), upstream's `.sha256` file (OpenSSL) and PGP signatures (curl, FFmpeg). A full build passed on x86_64 and the AppImage ran; aarch64 was not built. Released AppImages up to 0.17.3 carry OpenSSL 3.5.0. *As found:* **AppImage build downloads are unverified.** linuxdeploy and appimagetool come from mutable `continuous` release tags and are executed; the OpenSSL, curl and FFmpeg tarballs have no checksum. The pinned OpenSSL is 3.5.0, behind on patch releases. | `LinuxBuild/build_appimage.py:88-113`, `:164-200` | `3c93286e`, 2026-05-22 |
| N7 | **Content-folder move can delete unrelated files.** `moveContent` removes `mp4/`, `json/` and three JSON files in the destination. The only guard looks for a lowercase `.mp4` directly in `<dest>/mp4`. A data-loss risk from the user's own choice of folder, not an attack. | `ContentDownloader/PathManager.cpp:286-295`, `:352-355` | `97d70cb4`, 2026-12-03 |

### LOW / HYGIENE

| # | Issue | Location |
|---|-------|----------|
| N8 | Session, API key and proxy password are stored in plaintext in `settings.json` on every platform (no Keychain, DPAPI or libsecret). On Linux the folder and file are created with the default umask. | `Networking/EDreamClient.cpp:538-551`, `Client/client_linux.h:112-114` |
| N9 | curl follows redirects with libcurl's defaults: http, https, ftp and ftps are allowed, so https can be downgraded to http, and the custom `Api-Key` header is not stripped on cross-host redirects (libcurl does strip `Cookie`). The server-supplied video URL is fetched with any compiled-in scheme. | `Networking/Networking.cpp:318`, `Networking/ProgressiveHttpStream.cpp:473`, `Networking/EDreamClient.cpp:696` |
| N10 | **Fixed in `adbc88df` (client#965):** both calls run `$SYSDIR\taskkill.exe`. Not run: an upgrade over a running app should be tried before the next release, to check the app is still closed. *As found:* `taskkill` is called without a full path while elevated; a copy planted beside the installer would run as admin. | `InstallerMSVC/nsis_installer.nsi:108`, `:112` |
| N11 | A custom install directory keeps inherited ACLs, allowing DLL planting where other users can write. | `InstallerMSVC/nsis_installer.nsi:41` |
| N12 | The Windows `.scr` honours the remote `web` command, so a browser may open while the machine is locked (untested). | `Client/client.h:2591` |
| N13 | Windows build has no Control Flow Guard, SDL checks or CET; the Linux build sets no PIE, stack-protector, FORTIFY or RELRO flags. The app parses network media through FFmpeg. | `MSVC/electricsheep.vcxproj:457-524`, `LinuxBuild/CMakeLists.txt` |
| N14 | Signed download URLs and the full user object at sign-in are written to the log. No cookie, API key or login code is logged. | `ContentDownloader/DreamDownloader.cpp:373`, `Networking/EDreamClient.cpp:1554` |
| N15 | `long` offsets in `fseek` truncate past 2 GB on Windows; the `Content-Range` start is not checked against the request. | `Networking/ProgressiveHttpStream.cpp:83`, `:695` |
| N16 | Unqualified `powershell.exe` in the Windows relaunch helper; quoting handles only the ASCII apostrophe. | `Client/ContentFolderChange.h:375-395` |
| N17 | Data race on websocket listeners: `DidSignIn` resets them while the network thread invokes them. | `Networking/sio/sio_beast.cpp:349-366` |
| N18 | Malformed `settings.json` with a non-object intermediate node throws outside the try block at startup. | `TupleStorage/JSONStorage.cpp:157` |
| N19 | The legacy PFX signing path passes the password on the signtool command line. The default Azure Artifact Signing path is unaffected. | `WinBuild/release.py:250-252` |
| N20 | CI workflow interpolates `${{ github.ref }}` into a `run:` step and pins actions by tag, not SHA. Needs push access; the workflow uses no secrets. | `.github/workflows/macOS.yml:17` |
| N21 | The screensaver plist allows insecure HTTP for the dead `electricsheep.org` and `sheepserver.net` domains. | `MacBuild/Screensaver-Info.plist:27-46` |
| N22 | The vcpkg baseline is from 2026-03-14, about nine months old. | `vcpkg.json` |

## Checked and fine

- **Sparkle:** `SUPublicEDKey` is set in all four plists, feeds are https, and the private key lives in the release Mac's Keychain.
- **macOS entitlements:** hardened runtime on; no `disable-library-validation`, `allow-dyld-environment-variables` or `get-task-allow`.
- **Windows signing:** no secrets in `artifact-signing.json`, authentication is `az login`, signatures are verified after signing.
- **Build and release scripts:** no `shell=True` or `os.system`; subprocess calls use argument lists.
- **Secrets:** none committed. The Bugsnag key in the plists is a public client key.
- **Auth refresh (client#901):** one mutex, locked settings storage; no memory-safety problem found.
- **Test hooks:** plain `http://` and the server-driven quit work only with `INFINIDREAM_DATA_DIR` set, and then the stored session is never read. Nothing can turn off TLS verification. The mock server binds 127.0.0.1 only.
- **Relaunch helpers on Linux and Mac:** arguments are passed as argv, no injection.
- **Other `OpenURLExternally` callers:** all compile-time literals.
- **Windows data root:** `%LOCALAPPDATA%`, per-user ACL; screensaver registration writes HKCU only.

## Recommendations

1. ~~Validate `frontendUrl` (https only) in one place and replace `system()` on Linux with an argv-based spawn. Check it where it is used (`Client/client.h:2594`), not where it is parsed: it also comes from the cached JSON. This closes April's #3 and #10 and N1 together, on all three platforms.~~ Done in client#961. Links are not limited to infinidream hosts, which client#959 listed as optional.
2. ~~Add an ownership check to `ChooseDataRoot` before client#902 ships in a release (N2).~~ Done in client#958, before any release with client#902: the client refuses a folder it doesn't own, since no other name under `/Users/Shared` is safe either.
3. ~~Fix the format strings by changing those calls to `g_Log->Error("%s", ...)` (N3).~~ Done in client#962, which found four more such calls.
4. ~~Validate uuids from the server and from the cached JSON, which is read back at startup (N4). `ClientIdentity::IsUuid` (`Common/ClientIdentity.h:74`) already does the check.~~ Done in client#963, at both the points of arrival and of use.
5. ~~Drop or guard the `%ProgramData%` delete and qualify `taskkill` with `$SYSDIR` in the installer (N5, N10).~~ Done in client#965: the delete is dropped, not guarded.
6. ~~Pin and checksum the AppImage downloads, and move OpenSSL to the current 3.5.x (N6).~~ Done in client#967, which also pins the AppImage runtime that appimagetool was downloading itself.
7. ~~Delete dead code that still carries April findings: `RendererDD.cpp`, the `usleep` shim, `ProcessForker.h`. Fix or remove `CAlignedBuffer::Reallocate` and the mipmap path that is its only caller.~~ Done in client#964, which removed `Reallocate` and mipmap generation, and also the rest of the unbuilt DirectDraw renderer and the other unused shims in `msvc_fix.cpp`. It builds on the Mac and passes the mock-server suite there; it still has to be built on Linux.
8. The rest can be tracked as tech debt.
