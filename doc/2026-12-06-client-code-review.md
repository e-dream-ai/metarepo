# Client Code Review

A general code review of `e-dream-ai/client`, looking for bugs and departures from best practice,
by platform and then for the shared code. Each platform's findings carry its own prefix
(W = Windows, M = macOS, L = Linux, X = cross-platform), so numbers stay stable as sections are
added.

**Related:** [2026-12-04-client-security-review.md](2026-12-04-client-security-review.md) covers
security; this document covers correctness, robustness and performance.

| Section | Date | Commit reviewed | Status |
|---------|------|-----------------|--------|
| [Windows](#windows) | 2026-12-06 | `d54cef1a` (#985) | Done |
| [macOS](#macos) | 2026-12-06 | `3125eda4` (#982) | Done |
| [Linux](#linux) | 2026-12-06 | `3125eda4` (#982) | Done |
| [Cross-platform](#cross-platform) | 2026-12-06 | `3125eda4` (#982) | Done |

## Status as of 2026-12-10

Between 2026-12-08 and 2026-12-10, 38 more findings were fixed in client `master` (at `e66297d9`).
Of the review's 126 findings, 52 are now fixed, 5 partly fixed, 3 made moot by other work, and 66
still open. **None of the fixes is released yet.** `master` is 80 commits past 0.17.5. These were
*read* in the pull requests and on `master`; the test notes come from each PR's description.

| Section | Fixed | Partly fixed | Moot | Still open |
|---------|-------|--------------|------|------------|
| Windows (29) | W3, W4, W10, W17, W23, W27, W28 | W5 (the Settings half is moot) | W15, W20, W21 | W1, W2, W6 to W9, W11 to W14, W16, W18, W19, W22, W24 to W26, W29 |
| macOS (29) | M1 to M4, M6 to M12 | M14, M16 | | M5, M13, M15, M17 to M29 |
| Linux (29) | L1 to L12, L14, L15, L18 to L21, L23 to L29 | | | L13, L16, L17, L22 |
| Cross-platform (39) | X1 to X3, X6 to X9, X34, X36 | X12, X28 | | X4, X5, X10, X11, X13 to X27, X29 to X33, X35, X37 to X39 |

### Fixed since 2026-12-08

| # | Fix | Pull request | Test |
|---|-----|--------------|------|
| M1 | The gamut matrix is removed, so the Mac's YUV math is the same as Windows'; the YUV sampler clamps to the edge. Compared with ffmpeg's BT.709 decode: mean difference 2.6 to 2.7 out of 255, down from 15.6 to 19.5. **It changes how every dream looks on the Mac.** | [#1029](https://github.com/e-dream-ai/client/pull/1029) | `e2e`; frames compared in numpy |
| M2 | Reachability is an `nw_path_monitor` behind an atomic flag, not a DNS lookup every 0.5 s | [#1023](https://github.com/e-dream-ai/client/pull/1023) | None; going offline not tried |
| M3 | Power assertions are made in `windowDidEnterFullScreen:` and released in `windowDidExitFullScreen:`, once each | [#1014](https://github.com/e-dream-ai/client/pull/1014) | `power_assertion_test.py` (fails on the old build) |
| M4 | `GetYUVMetalTextures` returns false when a plane can't be made | [#1017](https://github.com/e-dream-ai/client/pull/1017) | None |
| M6 | The saver's drawable is cleared after each frame, so a nil one skips the frame | [#1019](https://github.com/e-dream-ai/client/pull/1019) | None; not run as a screensaver |
| M7 | **Removed:** `GetAppPath` is gone from the Mac; Windows and Linux have `GetExeDir` | [#1022](https://github.com/e-dream-ai/client/pull/1022) | None; Windows and Linux not built |
| M8 | The SIGSEGV handler uses `write` and `_exit` only | [#1021](https://github.com/e-dream-ai/client/pull/1021) | None |
| M9 | A missing `default.metallib` is logged in every build. Failing `Initialize` instead moved the crash to the OSD, so it was not done. | [#1018](https://github.com/e-dream-ai/client/pull/1018) | Tried by hand with the library deleted |
| M10 | OK and Cancel do nothing while a sign-in request runs | [#1016](https://github.com/e-dream-ai/client/pull/1016) | None |
| M11 | One mouse-move monitor on the Mac; one idle-cursor timer on every platform, not one per move (on Linux that was a thread per move) | [#1020](https://github.com/e-dream-ai/client/pull/1020) | By hand on the Mac |
| M12 | The email comparison ignores case (then made moot by #1074, below) | [#1015](https://github.com/e-dream-ai/client/pull/1015) | None |
| M14 | **In part:** each saver display uses its own screen's scale. The manual `viewDidEndLiveResize` call is unchanged. | [#1056](https://github.com/e-dream-ai/client/pull/1056) | By hand, Retina and 1× displays |
| M16, W17, L18 | **In part for M16:** `CImage::Load` refuses any image that is not RGBA8 and names the file; the Metal and D3D11 uploads refuse other formats too. A Metal texture uploaded at another size is unchanged. | [#1058](https://github.com/e-dream-ai/client/pull/1058) | Linux, with bad PNGs; Mac and Windows not built |
| L1 | Wayland bindings use the base keysym | [#1025](https://github.com/e-dream-ai/client/pull/1025) | None |
| L2 | Held keys repeat on Wayland | [#1027](https://github.com/e-dream-ai/client/pull/1027) | None |
| L3, L15 | A deferred-destruction queue (`Retire`) frees textures and descriptor sets once no frame in flight uses them, and a resize retires the old image | [#1035](https://github.com/e-dream-ai/client/pull/1035), with [#1045](https://github.com/e-dream-ai/client/pull/1045) | None |
| L4 | A failed submit, fence wait or acquire stops drawing with one error line instead of hanging | [#1031](https://github.com/e-dream-ai/client/pull/1031) | None |
| L5, L6, L7 | Settings' sign-in runs off the render thread and shows its errors; an account change explains itself and quits through `ESRequestQuit()` | [#1032](https://github.com/e-dream-ai/client/pull/1032) | None |
| L8 | `AppRun` no longer sets `LD_LIBRARY_PATH`; the bundled libraries are found by RUNPATH, and the build checks that | [#1033](https://github.com/e-dream-ai/client/pull/1033) | By hand: Chrome started cold loads the system libraries |
| L9, L10 | Wayland follows a fullscreen the compositor starts, and leaving fullscreen restores the old size | [#1034](https://github.com/e-dream-ai/client/pull/1034) | L10 by hand on GNOME and KDE; L9 not exercised |
| L11 | Each window-close path logs a line | [#1030](https://github.com/e-dream-ai/client/pull/1030) | None |
| L12 | `HOME` unset falls back to the password database | [#1024](https://github.com/e-dream-ai/client/pull/1024) | `home_unset_test.py` (fails on the old build) |
| L14, L26 to L29 | The glibc shim forwards to the C99 scanners; `capture()` checks exit status; the builder's `LD_LIBRARY_PATH` no longer wins; OpenSSL's target follows the architecture; the host's headers come after zig's | [#1043](https://github.com/e-dream-ai/client/pull/1043) | A full AppImage build; aarch64 not built |
| L19 | The swapchain uses a supported `compositeAlpha` and checks for formats | [#1038](https://github.com/e-dream-ai/client/pull/1038) | None |
| L20 | Semaphores are destroyed after the swapchain; a failed `createFramebuffers` is retried | [#1042](https://github.com/e-dream-ai/client/pull/1042) | None |
| L21 | GPU timing respects `timestampValidBits` | [#1039](https://github.com/e-dream-ai/client/pull/1039) | None |
| L23 | The wizard takes up worker results every frame, so a sign-in after Skip still signs in | [#1041](https://github.com/e-dream-ai/client/pull/1041) | None |
| L24 | One shared font search that walks the font folders, then falls back to the bundled Lato | [#1036](https://github.com/e-dream-ai/client/pull/1036) | Not tried on Fedora |
| L25 | The Disk tab checks the disk at most once a second | [#1037](https://github.com/e-dream-ai/client/pull/1037) | None; the Windows dialog shares the code and was not built |
| X7 | Sign-out says goodbye and closes the websocket before logout, and reconnects are blocked until the next sign-in | [#1074](https://github.com/e-dream-ai/client/pull/1074) | By hand on all three platforms, switching accounts |
| X12 | **In part:** the dislike list (`m_evictedUUIDs`) is locked and synced as a whole. `history` is unchanged. | [#1086](https://github.com/e-dream-ai/client/pull/1086) | `hello_test.py` |
| X28 | **In part:** `SignOut()` catches the throw from `Stop()` joining its own thread, so the account is still forgotten. The join itself is unchanged. | [#1086](https://github.com/e-dream-ai/client/pull/1086) | `hello_test.py` |

How these were checked:

- **Linux:** the full mock-server suite passed (29 of 29, 2 skipped as Mac only) on one Release
  build with all of #1024 to #1045 merged together, not on each branch alone. Most of the Linux
  fixes have no test of their own, since the tests cannot press keys, click in the dialogs or make
  the GPU fail. L1, L2, L5 to L7, L23 and L25 have not been tried by hand.
- **Mac:** each fix was built (Debug), and `e2e` passes. M3 has a new test. Most of the rest were
  not exercised; M6 and M8 are in the screensaver, which the mock server does not run.
- **Windows:** not built for most of these. Shared code changed by M11, M16/W17, L25 and the
  account work needs a Windows build before the release.

### Made moot by other work

- **The account-change exit is gone (#1074).** Settings no longer has its own sign-in form;
  signing out closes Settings and opens the wizard, and the next sign-in, to any account, happens
  in place with no restart. So the account-change detection in W20 (both halves), the message box
  and `std::exit` in W21, the Settings half of W5, and M12 and L7 no longer apply. The account
  state that the restart used to clear is now cleared by `ForgetAccount()` (#1086, #1089).
- **W15:** the GPU busy % and its PDH query are removed on every platform (#1068, #1069).

### Related fixes not in this review

- A preload left marked in progress at sign-in froze playback and made the client ping twice a
  frame, which took production down on 2026-12-08 (#1048, issue #1047). Pings are now at most one
  a second, and every test checks for no more than 10 in a second.
- Crossfades no longer freeze the outgoing clip mid-clip, and a cancelled crossfade is undone
  (#1071). Shuffle's next never picks the dream already playing (#1066). A damaged PNG is logged
  instead of crashing at launch (#1060).
- The appcast's release notes are escaped and the feed must parse before publishing (#1079). That
  is C8 in the system security review; it broke the production feed for 0.17.5.

### What to do next

1. **A release.** Build `master` on Windows and the Mac and run the suite on each: many shared
   changes above were built only on Linux or only on the Mac. Compare M1's colours on a real
   display.
2. **W1 and W2 on Windows**, the two remaining crash and hang classes there, and W5's wizard half
   with M15 on the Mac (a sign-in finishing after Skip; Linux is fixed by L23).
3. **The cross-platform threading findings**, still mostly open: X4 (the cache index, which can
   delete videos), X5 and X16 (download loops), X10 and X11.
4. M5 (no `CVMetalTextureCacheFlush`) and M13 (saver pacing).

## Status as of 2026-12-07

Fifteen findings are fixed in client `master` (at `372939d1`), none of them released yet. They were
the easy wins from the "Confirmed" lists of the Windows and cross-platform sections; nothing from the
macOS or Linux sections has been fixed. Security findings fixed the same day (C1 to C3 of the
system security review) are recorded there, not here.

| # | Fix | Pull request | Test |
|---|-----|--------------|------|
| X1 | The status ping copies the playing dream's uuid and fps under the player's lock, instead of keeping a pointer to the clip | [#989](https://github.com/e-dream-ai/client/pull/989) | None |
| X2 | A null check after `PlayNextDream()` when the playlist changes in a seamless transition | [#990](https://github.com/e-dream-ai/client/pull/990) | None |
| X3 | `Perform()` reports failure when curl failed, even after a 200 status | [#991](https://github.com/e-dream-ai/client/pull/991) | None |
| X6 | The `stream_index` check moved to right after `av_read_frame`, before the packet is decoded | [#992](https://github.com/e-dream-ai/client/pull/992) | None (see below) |
| X8 | A `settings.json` that doesn't parse is no longer logged (only its path, size and the error), and is kept as `settings.json.corrupt` instead of being overwritten | [#988](https://github.com/e-dream-ai/client/pull/988) | `corrupt_settings_test.py` |
| X9 | Skip back sends its state update before returning | [#993](https://github.com/e-dream-ai/client/pull/993) | None |
| X34 | The `user:pass@` part of an unusable proxy string is stripped before it is logged | [#994](https://github.com/e-dream-ai/client/pull/994) | None |
| X36 | The first `Set` of a new string setting stores the value | [#995](https://github.com/e-dream-ai/client/pull/995) | None |
| W3 | **Removed instead of fixed:** the battery check, on every platform | [#996](https://github.com/e-dream-ai/client/pull/996) | None |
| W4 | `s_shutdownCancelled` is `inline`, so the whole program shares one | [#997](https://github.com/e-dream-ai/client/pull/997) | None |
| W10 | The `/p` preview pump stops when `GetMessageW` returns -1 | [#998](https://github.com/e-dream-ai/client/pull/998) | None |
| W20 | **Half fixed:** the email comparison ignores case | [#1000](https://github.com/e-dream-ai/client/pull/1000) | None |
| W23 | `release.py` stops when it can't check the release, and replaces files only on a prerelease or draft | [#1002](https://github.com/e-dream-ai/client/pull/1002) | None |
| W27 | Settings doesn't open while the first-run wizard is showing | [#999](https://github.com/e-dream-ai/client/pull/999) | None |
| W28 | The GPU wait before a seek ends on a failed `GetData` or after 500 ms | [#1001](https://github.com/e-dream-ai/client/pull/1001) | None |

Notes on the rows above:

- **How they were checked.** The fixes were built together on Windows (Release x64), one build for
  the cross-platform set and one for the Windows set, not each branch alone, and the mock-server
  tests `e2e`, `commands`, `bad_setting` and `timeout` passed on both. None was built on Mac or
  Linux, including the shared-code fixes and the Mac half of W3. W23 was only syntax-checked; it
  should be watched on the next release. Except for X8, the fixed paths were not exercised.
- **W3** turned out to matter less than written: the result of the battery check was stored in a
  string that nothing read, and what used it (half speed on battery) had been commented out since
  2011. So the check was deleted on Windows and Mac instead (Linux never had one), which also
  removes a per-frame power-source query on the Mac.
- **W20:** only the case-sensitive comparison is fixed. The first half, `g_hasPreviousLoginEmail`
  being cleared on every Settings open so that a different account isn't noticed, is still open.
- **X6:** a test with an audio track was written and then dropped: the videos have no audio
  tracks and won't (sound will come from the microphone), so the fix stands without one.
- **X36** is milder than written: settings are loaded several times at startup, so the empty
  value heals itself. The fix stands, but the test written for it passed on the old build too and
  was dropped.
- **Related, found while testing:** signing out with no email session does nothing at all, a wider
  form of X7. It is in client [#1012](https://github.com/e-dream-ai/client/issues/1012), with the removal of API-key sign-in.
- **Not filed:** none of the open findings has a GitHub issue; this document is the list. M2
  (the `www.apple.com` reachability check every 0.5 s) is related to client [#737](https://github.com/e-dream-ai/client/issues/737).

---

## Windows

**Date:** 2026-12-06
**Commit reviewed:** client `master` at `d54cef1a` (#985)
**Scope:** Windows-only code: `DisplayOutput/D3D11/*`, `Client/client_win32.h`, the `_WIN32` parts
of `Client/main.cpp` and `Client/client.h`, `MSVC/PlatformUtils_win.cpp`, `MSVC/cpu_usage_win32.h`,
`Client/ScreensaverInstallerWin32.*`, the Win32 dialogs (`SettingsDialogWin32*`,
`FirstTimeSetupWin32.*`, `AboutDialogWin32.*`, `AuthFailureDialogsWin32.inl`, `ThemeWin32.h`),
and the `_WIN32` blocks in shared code.
**Method:** A read-only review of about 12k lines, done in about 10 minutes by four parallel
reviewers. The top findings were then checked against the code. Nothing was built or run for this
review. W23-W29 come from a second pass at `3125eda4`, made with the Linux and cross-platform
sections (one reviewer on D3D11, one on the Win32 client, dialogs and build scripts).
**Verdict:** Most of the code is sound. The real bugs cluster around GPU device loss, thread
ownership of the ImGui dialogs, and a few small logic errors.


### Confirmed: worth fixing

| # | Issue | Location |
|---|-------|----------|
| W1 | **GPU device loss is never recovered from.** On `DXGI_ERROR_DEVICE_REMOVED` or `DEVICE_HUNG`, `SwapBuffers` sets `m_deviceLost`, but nothing reads `IsDeviceLost()`, and `ResetDevice()` is declared but never defined. `WaitForNextFrame` then returns at once, so the render loop spins at full CPU on a frozen or black window until the process restarts. A driver update or TDR while the screensaver runs overnight is enough to trigger it. `DXGI_ERROR_DEVICE_RESET` is not handled at all; it logs "Present failed" every frame. The device is shared across monitors, but the flag is per display. The comment at 1527 labels 0x887A0006 as `DEVICE_RESET`, but that code is `DEVICE_HUNG`. | `DisplayDX11.cpp:1955-1971, 2003`; `DisplayDX11.h:69`; `RendererDX11.cpp:1456-1468` |
| W2 | **ImGui is torn down off the render thread.** `ESShowPreferences()` calls its callback right away on the caller's thread. When `GetCurrentServerPlaylist` finds an invalid session, it calls it from the player startup thread. On Windows the callback runs `AboutDialogWin32_DismissWithoutSaveForExternalOverlay()` → `ShutdownImGui()`, which shuts down the DX11/Win32 backends and destroys the current context. If About is open on the render thread at that moment, this can crash or use freed memory. Fix: set a flag and let the render thread do the teardown. None of the `ShutdownImGui` functions call `ImGui::SetCurrentContext` first, which makes this worse. | `EDreamClient.cpp:59-65, 1997`; `SettingsDialogWin32.cpp:262-268`; `AboutDialogWin32.cpp:568-579` |
| W3 | **The battery check is always "no battery".** `BatteryFlag && 128 != 0` parses as `BatteryFlag && true`. It should be `(BatteryFlag & 128)` and `BatteryFlag == 255`. | `client_win32.h:927-928` |
| W4 | **`static` atomic in a header.** `s_shutdownCancelled` is `static` in `client.h`, which several files include, so each file gets its own copy. The inline `Startup()`/`Shutdown()` that use it are an ODR violation. If the linker keeps the cancel and the watchdog from different files, the restart after the wizard writes a different variable than the 200 ms watchdog reads, and the restarting app gets `TerminateProcess`ed. Fix: `inline std::atomic<bool>`, as `g_ForceExitStarted` already does. | `client.h:93, 871, 1084, 1105` |
| W5 | **A sign-in result is lost if Settings closes mid-request.** `FinishAuthRequest` runs only from `DrawSettingsDialog`. If you click Validate and then press Esc, the request succeeds, but `DidSignIn()` never runs, so the app stays logged out until Settings is reopened. A stale result is then applied to the freshly reset form; for example, a Send Code result turns `g_sentCode` back on. The first-run wizard has the same problem with Skip while "Verifying..." is shown (`PollWorkerResults` runs only while the wizard is visible). | `SettingsDialogWin32.cpp:620, 709`; `FirstTimeSetupWin32.cpp:1497` |
| W6 | **The software-decode path reallocates GPU textures every frame.** With `_mipMapLevel == 0`, each `Upload` creates a new STAGING texture, a new DEFAULT texture and a new SRV, then does a blocking `Map` and `CopyResource`. At 1080p that is about 16 MB per frame at 30-60 fps whenever hardware decode is off or has fallen back. Fix: create the texture once per size and use `UpdateSubresource`, or a DYNAMIC texture with `WRITE_DISCARD`. If `Map` fails, `Upload` still returns true. | `TextureFlatDX11.cpp:94-171`; caller `Clip.cpp:746` |
| W7 | **`m_yuvShaderVariants` only grows.** It is keyed by raw `CShader*`, and nothing erases its entries. Frame-display shaders are built per clip, so a long screensaver session keeps adding shader objects. A freed address can also be reused by a later shader, which would then pick up a stale YUV variant. Fix: hold the variant inside `CShaderDX11`, or use a `weak_ptr` key. | `RendererDX11.cpp:2547, 2768`; `RendererDX11.h:121` |
| W8 | **A resize uses the wrong renderer.** `ResizeSwapChain` calls `g_Player().Renderer()`, which returns the *overlay* display's renderer. When a secondary monitor in the multi-monitor `/s` saver changes size, its own renderer still holds a view on the back buffer, so `ResizeBuffers` fails, and the primary renderer's targets are rebuilt for nothing. | `DisplayDX11.cpp:1469-1473, 1510-1517`; `Player.h:331-339` |
| W9 | **A failed resize leaves nothing to draw into.** The early returns after `ResizeBuffers`, `GetBuffer` or `CreateRenderTargetView` fail come after the display's and the renderer's targets were released. Nothing rebuilds them until a later `WM_SIZE` arrives with a different size. | `DisplayDX11.cpp:1475-1499` |
| W10 | **The `/p` preview pump can spin.** `GetMessageW`'s -1 return is not handled. If Screen Saver Settings destroys the preview child before the pump clears, `GetMessageW` returns -1 forever and the process runs at 100% CPU. | `DisplayDX11.cpp:1873-1879` |
| W11 | **F11 out of a fullscreen start can put the window off-screen.** With no saved windowed rect, `SetFullscreen(false)` passes `CW_USEDEFAULT` (INT_MIN) as x and y to `SetWindowPos`, which does not accept it. The saved style can also keep `WS_MAXIMIZE` while a fixed rect is restored. | `DisplayDX11.cpp:2207-2216` |
| W23 | **The release script's "never replace a final exe" guard fails open.** It runs only when `gh release view` succeeds. On an auth hiccup, a rate limit or a network error it is skipped, and `gh release upload --clobber` runs, which can replace an exe whose sha256 winget and Homebrew have pinned. Fix: exit unless the error says the release doesn't exist, and drop `--clobber` for final releases. | `WinBuild/release.py:424-441` |

### Likely: verify before fixing

| # | Issue | Location |
|---|-------|----------|
| W12 | **`SCRNSAVE.EXE` is written as a long, unquoted path**, and the command-line parser treats the first space as the end of argv[0] unless the line starts with a quote. If Windows starts an install under `Program Files` without quotes, `m_ScrMode` stays `eNone` and the saver silently doesn't run. Check the log of one such install. Fix: write `GetShortPathName` (which is what Control Panel stores), and parse with `CommandLineToArgvW`. | `ScreensaverInstallerWin32.cpp:57-85`; `client_win32.h:245-262` |
| W13 | **Paths use the ANSI APIs** (`SHGetFolderPathA`, `GetDiskFreeSpaceExA`, `std::ifstream` in the MD5 code, `GetAppPath`), and the manifest has no `activeCodePage=UTF-8`. A profile name outside the system code page comes back with `?`, so the data folder can't be created. Cheapest fix: add `<activeCodePage>UTF-8</activeCodePage>` to the manifest. | `client_win32.h:394-404`; `dpi-aware.manifest` |
| W14 | **The saver starts at least 1 s late while the app is open.** `WaitForParentPID` can't open winlogon or the control-panel host, so it does `Sleep(1000)` and tries again. Its legacy `es.scr`/`es.exe` check never matches `infinidream.*`, so the logic looks safe to delete. | `MonoInstance.h:96-111` |
| W15 | **GPU % is always -1 on non-English Windows.** `PdhEnumObjectItemsW(L"GPU Engine")` takes the localized object name. It also enumerates every GPU engine instance every 15 s on the render path, which can take 10-100 ms, whether or not the HUD is showing. After a failed rebuild (VMs, RDP, no GPU counters) the time isn't updated, so it enumerates every second. | `cpu_usage_win32.h:70, 241-251`; `client.h:716` |
| W16 | **`ResizeSwapChain` doesn't take `GetD3D11ImmediateContextMutex()`** while it runs `ClearState`/`Flush`/`ResizeBuffers`/`OMSetRenderTargets` on the shared immediate context. The decoder (and FFmpeg's `lock_ctx`), Spout and the renderer all take it. `SetMultithreadProtected` only makes single calls atomic. | `DisplayDX11.cpp:1465-1505` |
| W17 | **RGB8 and I8 images upload with the wrong layout.** `eImage_RGB8` maps to `R8G8B8A8_UNORM`, but each row copies width×3 bytes, so a PNG without alpha draws as garbage and a grey PNG draws red only. Nothing hits this today. Same bug as M16 and L18. | `TextureFlatDX11.cpp:42-54, 162`; `LoadPNG.cpp:143` |
| W18 | **YUV state sticks on a reused texture.** `Upload` doesn't clear `TEXTURE_YUV`, `m_srvY`/`m_srvUV` or `m_spBoundFrame`. After a hardware-to-software fallback, the old NV12 surface stays bound (a stale frame) and a decoder pool surface stays alive. | `TextureFlatDX11.cpp:66-183` |
| W19 | **The window outlives its C++ object.** The `CDisplayDX11` destructor neither destroys the window nor clears `GWLP_USERDATA`, so a late `WM_SETTINGCHANGE`, `WM_SIZE` or `WM_TIMER` would dereference a freed object. | `DisplayDX11.cpp:651-660, 699-705` |
| W20 | **Account-change detection is wrong in both directions.** `g_hasPreviousLoginEmail` is cleared on every Settings open, so sign out → close → reopen → sign in as someone else doesn't restart the app. And the `strcmp` is case-sensitive, so `Foo@x.com` after `foo@x.com` forces a spurious exit. | `CommonSettingsState.inl:90-91`; `SettingsDialogWin32.cpp:656` |
| W21 | **The "Account Change Detected" box** is `MessageBoxA(nullptr, …)` followed by `std::exit(0)` inside an open ImGui frame. With no owner, dragging the main window enters the size-move loop, whose timer re-enters `ImGui::NewFrame`. `std::exit` also runs static destructors while detached threads are still alive. Fix: pass the owner HWND and post a quit message. | `SettingsDialogWin32.cpp:663-667` |
| W22 | **The content folder path can be truncated.** It goes into a 512-byte `strncpy`, possibly cut mid UTF-8 sequence. | `CommonPathDialogs.inl:302` |
| W24 | **A resize leaves the renderer's state caches stale, and messages are pumped mid-frame.** `ClearState()` unbinds shaders, textures and constant buffers, but CRenderer still thinks they are bound (`m_spActiveShader`, the uniforms' `m_bDirty`), so `Apply` skips rebinding and the video quad can be skipped or black until the shader changes. Separately, `Update()` pumps messages between the HUD and `EndFrame`. A size-move or menu `WM_TIMER` then runs a nested frame, and a `WM_SIZE` there resizes the back buffer the outer frame drew into, so a garbage or black frame flashes after a resize. Fix: unbind only the render targets, and pump at a frame boundary. | `DisplayDX11.cpp:911-919, 1466, 1913-1919`; `client.h:2273` |
| W25 | **A silent winget upgrade can install a second copy.** `InstallDirRegKey HKLM …App Paths\infinidream.exe` is read before `.onInit` runs `SetRegView 64`, so it reads the 32-bit view and finds nothing. A custom install folder is ignored, a new copy goes into Program Files, and the old one is orphaned. Fix: read `Software\Infinidream\InstallDir` in `.onInit` after `SetRegView 64`. | `nsis_installer.nsi:42, 137` |
| W26 | **The preview and config modes hold the single-instance mutex.** `CMonoInstance` takes it in the constructor in every mode, so while Screen Saver Settings shows our preview, starting the app finds it taken and runs offline in busy mode. Fix: take it only after parsing, and never for `/p` or `/c`. | `client_win32.h:224, 424-439` |
| W27 | **Settings can open on top of the first-run wizard.** `OnShowPreferencesRequested` doesn't check `FirstTimeSetupWin32_IsWizardVisible()` (About does). Both ImGui contexts then take the same keys, and closing Settings unpauses the player and downloader under the wizard. | `SettingsDialogWin32.cpp:262-269`; `AboutDialogWin32.cpp:561` |
| W28 | **The decoder's D3D11 copy wait has no timeout.** `while (GetData(...) != S_OK \|\| !done) sleep` spins forever on `DXGI_ERROR_DEVICE_REMOVED` while holding the frame-queue mutex and the immediate-context mutex, so the render thread blocks and `Stop()`'s join never returns. Compounds W1. Fix: break on any failed HRESULT other than `S_FALSE`, and cap the wait. | `ContentDecoder.cpp:1622` |
| W29 | **The D3D11VA frame pool is fixed at 32.** Queue high-water (21 at the default BufferLength 25), plus the DPB (up to 16), plus about 4 held by the cubic frame display, can exceed it. High-reference HEVC or a larger BufferLength then drops frames. The comment's "~16 frame-queue slots" is out of date. | `ContentDecoder.cpp:497` |

### Best-practice nits

- `MessageBoxA` is given UTF-8 text, so non-ASCII server messages show garbled. Use `MessageBoxW`. (`SettingsDialogWin32.cpp:574,580`; `FirstTimeSetupWin32.cpp:300,306`)
- No `SetDefaultDllDirectories` call, which matters for a `.scr` whose working folder varies.
- Shaders are compiled at runtime through d3dcompiler_47, mitigated by the per-run cache (#798). Precompiling with fxc would drop the DLL and the first-use stall. A failed `CreateBuffer` leaves a null constant buffer that `Apply` then maps. (`ShaderDX11.cpp:30,50,95`)
- No WARP fallback when the GPU lacks feature level 11_0.
- `ShowCursor` calls are not balanced. (`DisplayDX11.cpp:1763,1893,2196,2217`)
- The dialogs fix their DPI scale when opened and don't handle `WM_DPICHANGED` while open.
- `CoInitializeEx` is called without a matching uninit on every dialog open. It's harmless on an STA thread that is already initialized.
- `m_ScrMode` is not initialized in the constructor.
- `m_pD3D11->Release()` on a `ComPtr` would double-release. It's latent, because the member is never assigned. (`client_win32.h:178-181`)
- `PlatformUtils_win.cpp:432` runs the timer callback while holding `m_TimerMutex`, so it deadlocks if the callback re-arms the timer.
- The Windows `CDelayedDispatch` has no destructor that kills its timer.
- `CreateProcessA("cmd.exe /C git …")` (dev builds only) uses an unqualified `cmd.exe`, inherits handles, and its `ReadFile` loop isn't bounded by the 5 s wait. (`PlatformUtils_win.cpp:80-123`)
- The `HWND_BROADCAST` `SendMessageTimeout` in `Startup` is synchronous, and its 1 s timeout is per window. (`ScreensaverInstallerWin32.cpp:110`)
- `WM_NCCREATE` returns TRUE without `DefWindowProc`, so the window text is never set. (`DisplayDX11.cpp:685-691`)
- Spout: `g_spout` is checked outside the lock. A failed `EnsureSender` logs an Error every frame. (`SpoutOutput.cpp:85-88`)
- The glyph atlas size search goes up to 32768, which exceeds D3D11's maximum of 16384. `GetDIBits` is called on a bitmap still selected into a DC. (`GlyphAtlasDX11.cpp:533,678`)
- 16-bit text indices cap a text batch at about 2730 glyphs, and anything past that is silently dropped. (`RendererDX11.cpp:2204-2216`)
- The "no vertex shader bound" early return skips restoring the viewport and shader. (`RendererDX11.cpp:2803`)
- The wizard saves the email untrimmed. Settings trims it. (`FirstTimeSetupWin32.cpp:~1024`)
- The Settings and About fonts are hard-coded to `C:\Windows\Fonts\…`. With Windows on another drive, ImGui falls back to 13 px ProggyClean. The wizard already uses `GetWindowsDirectoryA`. (`SettingsDialogWin32.cpp:478-504`; `AboutDialogWin32.cpp:~331`)
- `EndFrame` holds the context mutex across `Present`, which can block at interval 1 and stall the decoder threads that share the lock. (`RendererDX11.cpp:1737, 2072`)

### Looked fine

- All COM references are held in `ComPtr`, and the frame-latency waitable handle is closed.
- The swap chain uses flip-discard with the frame-latency waitable and `SetMaximumFrameLatency(1)`. `DXGI_MWA_NO_ALT_ENTER` is set and fullscreen is borderless. Not using tearing flags is correct with vblank pacing.
- Window messages: `WM_SIZE` skips minimize and zero sizes, `WM_DPICHANGED` applies the suggested rect, the close/destroy/quit chain is correct, and the size-move and menu timers are handled.
- Constant buffer layouts match the HLSL and are 16-byte aligned. Map/Unmap are paired on every path, RowPitch is respected, and `WRITE_DISCARD` is used only on DYNAMIC buffers.
- NV12 surfaces are created with `BIND_SHADER_RESOURCE`, and the coded-size crop and half-texel clamp are handled.
- The screensaver argument forms `/p:1234`, `/p 1234`, `/c:…` and `/S` are parsed correctly. The per-user SID mutex is cleaned up properly.
- Registry keys are closed, and `REG_SZ` values are NUL-terminated on both write and read. `OpenURLExternally` allows only http(s).
- `_aligned_malloc`/`_aligned_free` are paired. Both `AlignedBuffer.cpp` issues from the 2026-04-10 scan are resolved on Windows: the `realloc` is gone, and the `unsigned long` pointer cast is now only in the non-Windows branch, where `unsigned long` is 64-bit.
- The dialogs guard against double clicks, terminate every fixed-buffer `strncpy`, have correct UTF-8/wide helpers, open only constant URLs, and have keyboard navigation on.
- `SheepDownloader.cpp:601` (`flags =` instead of `|=`) is dead code, because no file includes the header.

### Suggested order

1. W3 (a one-line fix) and W4 (a one-word fix).
2. W2 and W5 (dialog threading and lost sign-in results).
3. W1 (device-loss recovery). At minimum, quit or restart cleanly instead of spinning.
4. W6 and W7 (per-frame allocation and the shader map that only grows).
5. W12: confirm with a `Program Files` install, then fix if needed.
6. W23 (the release script's guard) and W25 (the installer's upgrade folder), before the next release.

---

## macOS

**Date:** 2026-12-06
**Commit reviewed:** client `master` at `3125eda4` (#982)
**Scope:** macOS-only code: `MacBuild/*.mm`/`.h`/`.cpp`/`.inl` (`ESScreensaverView`, `ESWindow`,
`ESConfiguration`, `ESScreensaver.cpp`, `PlatformUtils_Mac.mm`, `ScreensaverInstaller`,
`ScreensaverHelper.swift`, `FirstTimeSetupManager`, `First startup/*`, `MagicLinkAuthAlertsApple.inl`,
`KeysHelpApple.inl`), `DisplayOutput/Metal/*` and `MetalShaders.metal`, the plists and entitlements,
and a skim of `Client/client_mac.h`. Vendored Syphon and the imgui examples were left out.
**Method:** A read-only review of about 7k lines, done in about 10 minutes by three parallel
reviewers (one on the core view, window and platform code, one on Metal and the installer, one on
the settings and first-run UI). Findings under "Confirmed" were checked against the code; those
under "Likely" come from one reviewer's report and were only partly checked. Nothing was built or
run for this review. M24-M29 come from a second pass by one reviewer, made with the Linux and
cross-platform sections.
**Verdict:** The code is ARC throughout, network calls run off the main thread with results posted
back to it, and long-lived observers use weak references. The real bugs cluster in the Metal video
path (colour conversion, texture-cache handling, drawables), a blocking reachability check on the
render thread, a power assertion leaked by going fullscreen, and sign-in replies that arrive after
their window is gone.

### Confirmed: worth fixing

| # | Issue | Location |
|---|-------|----------|
| M1 | **The YUV-to-RGB gamut step is computed in place.** The line that sets `rgba.x` overwrites it, and the next two lines read the new `rgba.x` (and new `rgba.y`) instead of the originals, so green and blue are wrong on every video pixel. The coefficients also look like a BT.2020→BT.709 matrix applied to gamma-encoded BT.709 video, the shader always assumes limited range, and the sampler uses `address::repeat`, so linear filtering pulls the opposite edge into the border. Compare against a reference player before and after fixing. | `DisplayOutput/Metal/MetalShaders.metal:77-92` |
| M2 | **A synchronous, leaking reachability check runs on the render thread every 0.5 s.** `IsInternetReachable` creates an `SCNetworkReachabilityRef` for `www.apple.com` and never releases it: about 170k leaked objects a day. A hostname target can block while DNS resolves, and it is called from `RefreshConnectivityState` (via `Update`/`DoFrame`), so a flaky network stalls frames. It also runs on the quit path. The API is deprecated in macOS 14. Fix: an `NWPathMonitor` that updates an atomic flag. | `PlatformUtils_Mac.mm:27-51`; `client.h:703, 1115`; `ProgressiveHttpStream.cpp:437` |
| M3 | **Going fullscreen leaks a power assertion, so the display may never sleep again.** `windowWillEnterFullScreen:` loops over `s_ExtraWindows`, which contains `self`, and calls `toggleFullScreen:` again while `mIsFullScreen` is still NO. That creates a second pair of `IOPMAssertionCreateWithName` assertions, overwriting the IDs of the first pair, which is never released. On exit the same IDs are released twice. Fix: create and release the assertions in `windowDidEnterFullScreen:`/`windowDidExitFullScreen:`, and drop the loop (`newWindow:` is dead code, see below). | `ESWindow.mm:175-245` |
| M4 | **A failed YUV texture creation crashes on uninitialised pointers.** `GetYUVMetalTextures` ignores both results of `CreateMetalTextureFromDecoderFrame` (and a null `GetPixelBuffer()`) and always returns true. `yTextureRef`/`uvTextureRef` are then garbage, go to `CVMetalTextureGetTexture`, are pushed into `metalTexturesUsed`, and are `CVBufferRelease`d in the completion handler. | `RendererMetal.mm:603-609, 643-650` |
| M5 | **`CVMetalTextureCacheFlush` is never called**, so the cache's IOSurface-backed textures are never purged during long screensaver sessions. Apple recommends flushing once per frame. | `DisplayOutput/Metal/` (no call anywhere) |
| M6 | **The screensaver can present a drawable it already presented.** When `nextDrawable` returns nil, `_currentDrawable` keeps last frame's drawable, so the `!colorTexture` skip in `BeginFrame` never fires for the saver. Holding the drawable in an ivar across frames also shrinks the pool of three, which makes the nil returns more likely. Fix: clear `_currentDrawable` after each frame. | `ESMetalView.m:75-85`; `RendererMetal.mm:361` |
| M7 | **`GetAppPath()` can crash.** `CFStringGetCStringPtr` may return NULL depending on the string's internal storage (for example, a non-ASCII path), and `std::string(NULL)` crashes. Use `CFStringGetCString` with a buffer, or `fileSystemRepresentation`. Mac doesn't call it today, but it is a shared API. | `PlatformUtils_Mac.mm:185-194` |
| M8 | **The screensaver's SIGSEGV handler can hang the process.** It calls `g_Log->Info` and `exit(0)` inside a signal handler, and neither is async-signal-safe. `exit` also runs the `ESLogExitTiming` atexit handler, which logs and `usleep`s. A fault while the log mutex is held deadlocks `legacyScreenSaver`. It also turns crashes into clean exits that never reach a crash report. `SIGKILL` in the check can't be caught. | `ESScreensaverView.mm:732-740, 801` |
| M9 | **`NSAssert(err == nil, @"%@", error)` names `error`, but the local is `err`.** If the assert fires, it formats the wrong symbol. Separately, `ASSERT(device = …)` and `ASSERT(commandQueue = …)` hide assignments inside an assert macro. That is fine with today's `base.h`, but fragile. The `newLibraryWithFile:` result is checked only by `ASSERT`, so a missing `default.metallib` in a Release build gives nil pipelines and a black screen with no log line. | `RendererMetal.mm:132, 137, 142-148` |
| M10 | **Settings can be closed while a sign-in request is running.** `ok:` and `cancel:` (and the Escape monitor, which goes through `cancel:`) don't check `m_authBusy`. Press Send code, then Esc: the sheet closes, and the reply later attaches an alert sheet to a window that is no longer shown. Fix: add `|| m_authBusy` to both guards. | `ESConfiguration.mm:48-59, 453-458, 568, 1048-1062` |
| M11 | **Mouse-move monitors pile up.** `SetOnMouseMovedCallback` adds an `NSEvent` local monitor on every `Startup()` and discards the returned token, so each engine restart (settings sheet, sign-in, skip) adds another monitor and another `CDelayedDispatch`. | `PlatformUtils_Mac.mm:134-150`; `client.h:1042-1063` |
| M12 | **Re-signing in with different capitalisation counts as an account change** and restarts the app (`isEqualToString:` is case-sensitive). Same bug as W20's second half. | `ESConfiguration.mm:1134-1136` |
| M13 | **Screensaver frame pacing is an `NSTimer` on the main run loop.** It isn't synced to vsync, it drifts, and it doesn't fire in tracking run-loop modes. `setPreferredFramesPerSecond:0` divides by zero. The timer also retains the view, which leaks unless `stopRedrawTimer` is called. Fix: `NSView.displayLink` (macOS 14) or `CVDisplayLink`. | `ESMetalView.m:30-50` |
| M14 | **Retina scale comes from `[NSScreen mainScreen]`**, not the window's screen, so with mixed-DPI displays the saver on the other display gets a drawable at half or double resolution. The drawable size only updates in `viewDidEndLiveResize`, which callers must invoke by hand after a programmatic resize. | `ESMetalView.m:23, 71-72`; `ESScreensaverView.mm:437` |

### Likely: verify before fixing

| # | Issue | Location |
|---|-------|----------|
| M15 | **Setup wizard replies can arrive after Skip.** Skip stays enabled during requests (its hiding is commented out "to prevent crash"). After Skip, `handleSheetCompletion` frees the controller and `self.view.window` is nil: a failure falls back to an app-modal `runModal` over the player, and a success runs `DidSignIn()` after the player already restarted as a cancelled setup. Fix: disable Skip during a request, or check `self.view.window` in the reply block. | `StartupWindowController.mm:60-61`; `CodeStepViewController.mm:283-308`; `EmailStepViewController.mm:120-135` |
| M16 | **Flat textures are created once at their first size and format.** A later `Upload` with another size does an out-of-bounds `replaceRegion`. `eImage_RGB8` maps to `RGBA8Unorm` with 3-byte pixels (as W17 on Windows), unsupported formats create a nil texture, and `replaceRegion` writes to a texture a frame in flight may still sample. | `TextureFlatMetal.mm:98, 128-156` |
| M17 | **The screensaver installer compares `CFBundleShortVersionString` only**, so a same-version rebuild never replaces the installed saver, and an unreadable plist means it never updates. It removes the old bundle and then copies, which isn't atomic: a failed copy leaves no saver installed. Fix: copy to a temp folder alongside, then `replaceItemAtURL:`. | `ScreensaverInstaller.mm:106-169` |
| M18 | **`EndFrame` leaks a semaphore slot if encoder creation failed.** `BeginFrame` returns true with a nil encoder, and `EndFrame`'s early return neither commits nor signals `inFlightSemaphore`, nor releases that slot's CVMetalTextureRefs. Three such frames and `BeginFrame` blocks forever. Rare. | `RendererMetal.mm:301, 375-378, 463-473` |
| M19 | **The settings move-progress timer can't be cancelled.** It isn't stored, holds `self`, `panel` and `bar` strongly, and stops only when the move finishes. A mover stuck on a stalled network volume keeps it ticking every 0.1 s forever. | `ESConfiguration.mm:380-406` |
| M20 | **`showFirstTimeSetupIfNeeded` runs on the auth thread** and reads settings there. If no window is visible yet, the wizard is skipped with a warning and never retried (`shownSettingsOnce` is already set). A second call would replace a controller whose sheet is still showing. | `FirstTimeSetupManager.mm:30-63`; `EDreamClient.cpp:973` |
| M21 | **`CopyDLBundle_ex` loops forever with no enclosing bundle**, because `dirname("/")` is `"/"` and the loop only stops at `"."`. It also casts away `const` on `dli_fname` and uses the non-reentrant `dirname`. `[NSBundle bundleForClass:]`, already used elsewhere, replaces it. | `ESScreensaver.cpp:13-53` |
| M22 | **Small crashes on bad input.** `GetFlockSizeBytes` does `substr(size()-1)` on a possibly empty path, which throws. `GetDictValue` passes a possibly nil `NSData` to `JSONObjectWithData:` (throws if `BuildData.json` is missing), checks `error` instead of the return value, and initialises its static `dict` without a lock. `PathString` returns nil for non-UTF-8 bytes (possible on SMB volumes), and a nil in an `@[…]` literal throws. `GetAppVersion` builds a `std::string` from a possibly nil `UTF8String`. | `ESScreensaver.cpp:317-322`; `PlatformUtils_Mac.mm:53-89`; `ESConfiguration.mm:101-104, 170-173` |
| M23 | **YUV and RGB textures can overwrite each other's slots.** RGB textures bind at index `i`, YUV at `i*2` and `i*2+1`, so mixing the two across texture units collides. | `RendererMetal.mm:653, 671` |
| M24 | **A saver view that is stopped and started again freezes or stays black.** `stopAnimation` invalidates the redraw timer, and `startAnimation` on the same view doesn't recreate the view, so the timer restarts only if `preferredFramesPerSecond` changes. When it was the last view, `m_graphicsContextAdded` also stays YES after `ESScreensaver_Deinit`, so the restarted engine has no display. | `ESScreensaverView.mm:363-364, 515, 575-579, 641`; `ESMetalView.m:43-60` |
| M25 | **The defaults for Preserve Aspect Ratio disagree.** Settings loads `preserve_AR` with default false. `ESScreensaverView` and `ESWindow` use true, and the shared `FrameDisplay.h:135` uses false. On a fresh install the view is boxed to 16:9 while the checkbox shows off, and pressing OK writes false and changes the layout. Use one constant. | `ESConfiguration.mm:815`; `ESScreensaverView.mm:202, 1097`; `ESWindow.mm:179, 416, 445` |
| M26 | **`release.py` publishes the appcast before checking the release.** The appcast is built from the local DMG and pushed before anything compares it with the GitHub asset (that only happens in the Homebrew step), so a DMG rebuilt after upload gives a signature Sparkle rejects. A missing EdDSA signature is only a warning, and the "Windows exe uploaded" check comes last. When the bundle's `CFBundleVersion` differs from `-v`, the script rewrites `<sparkle:version>` instead of failing, so users can be offered the same update over and over. | `MacBuild/release.py:157-181, 382-394, 559, 636-653` |
| M27 | **Each full-screen saver view creates its own `SPUUpdater`.** Views that stop while others run never tear theirs down, and the last one clears only its own, so the leftover updaters keep scheduled checks (and the process) alive. Use one process-wide updater. | `ESScreensaverView.mm:113-145, 660-680, 874-884` |
| M28 | **NULL CF results crash `client_mac.h`.** `CFStringGetCString` gets a NULL when `CFBundleShortVersionString` is missing. `GetBundleVersion` returns a dictionary value after `CFRelease(bundle)`. `GetACLineStatus` passes possibly-NULL power-source results to `CFArrayGetCount`. | `client_mac.h:122-131, 373-386, 549-554` |
| M29 | **The screensaver's forced exit runs destructors under live threads.** `ForceExitProcess()` uses `exit(0)` in the `SCREEN_SAVER` build, and the 200 ms watchdog calls it from a detached thread while `Shutdown()` is still running on the main thread. The comment says this is deliberate, so that destructors run, but that is the #918 crash pattern (static destructors under live threads). Related to M8. | `client.h:101-111, 1103-1122` |

### Best-practice nits

- **Dead, dangerous code:** an `NSURLConnection` challenge handler trusts any server certificate and answers the challenge twice. Nothing creates an `NSURLConnection`. Delete it with `m_httpData` and `m_checkTimer`. (`ESConfiguration.mm:746-809`)
- **Dead code:** `newWindow:`, `blackScreensExcept:`, `unblackScreens` and `fadeWindow:` are unused. If revived, `newWindow:` starts a second view whose window close tears down the shared engine, and windows created with `alloc`/`init` are released on close while still held in `s_ExtraWindows`. (`ESWindow.mm:261-347, 540-554`)
- **Sparkle internals:** hiding Skip uses private KVC (`activeUpdateAlert`), matches the English title "Skip", and sets `allowsSkippingUpdates` through `setValue:forKey:`. All three are fragile across Sparkle versions and languages. `checkForUpdatesInBackground` right after starting the updater is discouraged; the updater runs its own schedule. The `DEBUG` feed fallback points a Debug prod build at the stage appcast. (`ESScreensaverView.mm:129-164, 1300-1304, 1339-1379`)
- **Duplicated layout logic:** the aspect-ratio and rotation box is computed in `_setVideoRectForSize:` and again in `windowDidResize` (with a different threshold and no zero-height check), and again in `ESWindow`. (`ESScreensaverView.mm:191-217, 1079-1132`; `ESWindow.mm:179-205, 416-428, 442-459`)
- **Cursor hide/unhide is unbalanced:** `stopAnimation` calls `[NSCursor unhide]` unconditionally and again when `m_isHidden`, and every view unhides though only one hid. (`ESScreensaverView.mm:640, 688-689`)
- **Deprecated APIs:** `NSOKButton` (`ESConfiguration.mm:988, 1005`); `[NSApp endSheet:]` (`ESConfiguration.mm:58, 77, 445, 457`; `ESScreensaverView.mm:1265`); the wizard already uses `sheetParent endSheet:`. `NSAnimationNonblockingThreaded` animates windows off the main thread (`ESWindow.mm:342`). OpenSSL 1.x `MD5_*`, read in 1 KB chunks, which is slow for large videos (`PlatformUtils_Mac.mm:227-254`). `<GLUT/glut.h>` and `<OpenGL/OpenGL.h>` are included but unused (`ESScreensaver.cpp:8-9`; `ESScreensaverView.mm:1`).
- **KVO** on `effectiveAppearance` uses a nil context and never calls `super` for other keys. Override `viewDidChangeEffectiveAppearance` instead. (`StartupWindowController.mm:58, 76`)
- **`keyDown:` builds a `std::map` on every keypress**; make it `static const`. (`ESScreensaverView.mm:1184`)
- **`awakeFromNib` centres the window** using the main screen's size but not its origin, which can misplace it on multi-monitor setups. Use `[self center]`. (`ESWindow.mm:73-75`)
- **`Cmd-W` is handled in `performKeyEquivalent:`** rather than a menu item, and also matches Cmd-Shift-W and Cmd-Option-W. (`ESWindow.mm:491-500`)
- **Web links are hard-coded three times** with an `#ifdef STAGE` each. (`ESWindow.mm:556-581`)
- **The wizard doesn't trim the email**, so a pasted trailing space leaves Send code greyed out with no explanation. Settings trims it. Same as the Windows nit. (`EmailStepViewController.mm:83-98`)
- **The cache size field** uses `intValue` with no number formatter, so negative values and `1,000` are accepted. (`ESConfiguration.mm:240, 343, 918`)
- **`%ld` with a `size_t`.** Use `%zu`. (`ESConfiguration.mm:634`)
- **`KeysHelp_Build` runs once in `viewDidLayout`**, guarded by `subviews.count`, so a first layout at zero size is never rebuilt. (`TipsStepViewController.mm:27-30`)
- **Accessibility:** the red/yellow/green `loginStatusImage` has no label, so VoiceOver reads only "image". The code field needs a label such as "6-digit code".
- **No colour space** is set on the `CAMetalLayer`/`MTKView`, so there is no colour matching on P3 displays. `ShaderMetal.mm` hard-codes `BGRA8Unorm`, while the Syphon texture follows `colorPixelFormat`.
- **The renderer destructor** waits at most 500 ms for frames in flight. After a timeout, pending CVMetalTextureRefs leak. (`RendererMetal.mm:112-115`)
- **`ScreensaverHelper.swift`** marks a singleton `nonisolated(unsafe)` whose `PaperSaver` is called from both the main thread and a detached `Task`.
- **Entitlements and plists:** the `mach-lookup` temporary exceptions for Sparkle (and `SUEnableInstallerLauncherService`) only matter in a sandbox, and the app isn't sandboxed. `Screensaver-Info.plist` still has ATS insecure-HTTP exceptions for electricsheep.org and sheepserver.net. Both plists have `UIAppFonts` (an iOS key) and an empty `ATSApplicationFontsPath`. `LSMinimumSystemVersionByArchitecture` lists only x86_64.

### Looked fine

- ARC is on for every Objective-C file. The occlusion timer and `NSWorkspace`/distributed observers are removed on stop, and the Sparkle skip-button block and occlusion timer use weak references.
- Network and auth calls run off the main thread and post their results to the main queue. `QuitCallback` and `ShowPreferencesCallback` hop to the main queue.
- `OpenURLExternally` allows only http(s) (#959).
- A missing Metal device is handled in both the app and the saver (#929). `BeginFrame` signals the semaphore on its skip paths.
- The screensaver lifecycle workarounds (instance lock, ghost instances, the orphan watchdog, the shared-engine refcount, the exit hold after `willstop`) are documented with issue numbers and look consistent with each other.
- `_updateDisplayRefreshRate` releases its `CGDisplayModeRef`. The nil-screen fallback for secondary displays is careful.
- The About panel and the Syphon occlusion clock (App Nap activity begun and ended in pairs) look correct.

### Suggested order

1. M1 (colour): check visually against a reference player, then fix the in-place math and choose the right matrix.
2. M2 (reachability) and M3 (power assertion): small fixes that affect every session.
3. M4, M5 and M6 (the YUV, texture-cache and drawable handling in the Metal path).
4. M10 and M15 (sign-in replies after the window is gone), together with W2 and W5 on Windows.
5. M8 (signal handler) and M13/M14 (saver pacing and Retina scale).
6. Delete the dead `NSURLConnection` handler and the unused `ESWindow` code.
7. M26 (check the release before publishing the appcast), before the next release.

---

## Linux

**Date:** 2026-12-06
**Commit reviewed:** client `master` at `3125eda4` (#982)
**Scope:** Linux-only code: `DisplayOutput/Vulkan/*` (window, renderer, textures, shaders, fonts),
`Client/client_linux.h`, `LinuxBuild/PlatformUtils_Linux.cpp`, `Client/cpu_usage_linux.h`,
`Client/ImGuiKeyFeedLinux.h`, `Client/DialogImageLinux.h`, `Client/ThemeLinux.cpp`, the Vulkan ImGui
dialogs (`FirstTimeSetupVulkan.cpp`, `SettingsDialogVulkan*`), `LinuxBuild/glibc_compat.c`,
`CMakeLists.txt`, `build_appimage.py` and `AppRun`. Vendored ImGui, the bundled curl, FFmpeg and
OpenSSL, and the generated Wayland protocol files were left out.
**Method:** A read-only review of about 10k lines. The window code (Wayland, libdecor and X11) and the
platform glue were read in full first; then two parallel reviewers took the Vulkan renderer and the
dialogs and build. Findings under "Confirmed" were checked against the code; those under "Likely" come
from one reviewer's report. Nothing was built or run for this review.
**Verdict:** The platform glue is careful (the instance lock, the shell-free `xdg-open`, the route-table
reachability check). The real bugs are in Wayland input (Caps Lock and key repeat), Vulkan resource
lifetime and error handling, and the ImGui Settings dialog's sign-in, which hides its errors and blocks
the event loop.

### Confirmed: worth fixing

| # | Issue | Location |
|---|-------|----------|
| L1 | **Wayland letter shortcuts stop working with Caps Lock or Shift on.** `xkb_state_key_get_one_sym` applies Caps Lock and Shift, so Caps+F gives `XKB_KEY_F`, which matches no binding. F, S, A, D, Ctrl+Q, Ctrl+R and the rest all do nothing; a non-Latin layout breaks them the same way. X11 uses the base keysym (`syms[0]`, line 1896) and works. Fix: look up the bindings with `xkb_keymap_key_get_syms_by_level(keymap, keycode, 0, 0)`, and keep the current lookup for typed text. | `DisplayVulkan.cpp:901, 910-950` |
| L2 | **Held keys never repeat on Wayland.** The client must repeat keys itself on Wayland, but `onKeyboardRepeatInfo` is empty and there is no repeat timer. Holding Backspace in the email field deletes one character; holding an arrow key skips once. X11 repeats in the server. Fix: store the rate and delay, and send repeats from `checkEvents` while a key is held. | `DisplayVulkan.cpp:980` |
| L3 | **Textures are freed while frames in flight may still sample them.** `DestroyVulkanResources` waits only on the upload fence, then frees the descriptor sets, image, view and memory. Clips are safe because they call `WaitForIdle` first; the startup logo and the CrossFade texture are not, so dropping them is a GPU use-after-free (possible fault or device loss). Fix: a deferred-deletion queue that frees after `MAX_FRAMES_IN_FLIGHT` frames. | `TextureFlatVulkan.cpp:24-79`; `StartupScreen.h:62-65`; `CrossFade.h:63-65` |
| L4 | **A failed submit hangs the render loop forever.** `vkQueueSubmit`'s result is unchecked. If it fails (device lost, out of memory), the frame's fence never signals, and the next `vkWaitForFences(…, UINT64_MAX)` on it never returns. `vkAcquireNextImageKHR` handles only `OUT_OF_DATE`; on any other error it goes on with a stale image index. Fix: check both, and on `DEVICE_LOST`/`SURFACE_LOST` log it and stop drawing rather than wait. Same class as W1. | `RendererVulkan.cpp:1405-1414, ~1538` |
| L5 | **Settings never shows sign-in errors.** `OpenPopup("##auth_error")` is called inside `BeginChild("account_centered_body")`, but `BeginPopupModal("##auth_error")` runs in the parent window after `EndChild`. ImGui hashes popup ids per window, so the modal never opens: a wrong code, a send failure or a server error shows nothing. Fix: call `BeginPopupModal` inside the child. | `SettingsDialogVulkan.TabAccount.inl:31, 152, 190, 233, 236` |
| L6 | **Signing in from Settings freezes the window.** `SendCode`, `ValidateCodeDetailed` and `SignOut` run on the render and event thread and can each block for 10-30 s (`kQuickTimeouts`). No frames are drawn and no Wayland or X11 events are handled, so GNOME shows "not responding". The wizard already uses a worker thread. | `TabAccount.inl:66, 135, 170` |
| L7 | **An account change in Settings exits silently.** `std::exit(0)` is called mid-frame with no message, and runs static destructors while network and decoder threads are live. Same as W21 (Windows at least shows a box first). Fix: show a modal, then quit through `ESRequestQuit()`, as `QuitToRestart` does. | `TabAccount.inl:179-180` |
| L8 | **The AppImage's libraries leak into the programs it starts.** `AppRun` puts the bundled `usr/lib` first on `LD_LIBRARY_PATH`. `xdg-open` (spawned with `environ`) inherits it, so a browser started cold from "Create account", "Help" or "Playlists" loads the bundled libavcodec, libcrypto and libcurl; so do `wl-paste` and `xclip` started through `popen`. Fix: save the host value in `AppRun` and restore it for children, or drop `LD_LIBRARY_PATH` for an RPATH of `$ORIGIN/../lib`. | `LinuxBuild/AppRun:13`; `PlatformUtils_Linux.cpp:262`; `FirstTimeSetupVulkan.cpp:1064`; `SettingsDialogVulkan.cpp:238` |
| L9 | **KDE and Sway: fullscreen started by the compositor is ignored.** On the plain xdg-toplevel path, a fullscreen configure the client didn't ask for is dropped as "stale", so a desktop shortcut or window-menu fullscreen shows the window fullscreen while the client keeps its old size and still thinks it's windowed. The libdecor (GNOME) path handles it. | `DisplayVulkan.cpp:526-528` |
| L10 | **Leaving fullscreen on Wayland always resizes to 1280×720**, losing the size the window had before. Fix: remember the size on entering fullscreen. | `DisplayVulkan.cpp:2031, 2053` |
| L11 | **None of the window-close paths logs anything.** The libdecor close, xdg-toplevel close, X11 `WM_DELETE_WINDOW` and Ctrl+Q only set `m_bClosed`. A mock-server `commands` failure on 2026-12-06 took a process of elimination to trace to an outside window close. One log line in each makes it obvious. | `DisplayVulkan.cpp:180, 617, 1879`; `client_linux.h:194` |
| L12 | **Crash when `HOME` is unset** (a systemd unit, `env -i`): `std::string(getenv("HOME"))` with a null pointer. Fix: fall back to `getpwuid(getuid())->pw_dir`. | `client_linux.h:98, 100`; `client.h:395` |
| L13 | **The mouse wheel does nothing in the dialogs.** Wayland's `onPointerAxis` is empty, and X11 maps buttons 4 and 5 to 0, which is dropped. | `DisplayVulkan.cpp:1081, 1996-1998` |
| L14 | **`build_appimage.py` lets the caller's environment override the build's library path.** `env={"LD_LIBRARY_PATH": …, **os.environ}` puts `os.environ` last, so a builder with `LD_LIBRARY_PATH` set loses the OpenSSL, curl and FFmpeg minimal-build paths, and linuxdeploy bundles the host's libraries. Put the override last. | `build_appimage.py:584, 662, 795` |

### Likely: verify before fixing

| # | Issue | Location |
|---|-------|----------|
| L15 | **A texture resize rewrites a descriptor set that pending command buffers still use.** `ensureImage` destroys the old image without waiting, then calls `vkUpdateDescriptorSets` on a set that may be bound (no `UPDATE_AFTER_BIND`), which is undefined behaviour. Happens when a stream changes resolution or an `Upload` changes size. Fix: allocate a new image and set, and retire the old ones through L3's queue. | `TextureFlatVulkan.cpp:187-248` |
| L16 | **Textures outlive the device.** The header says the renderer's destructor calls `DestroyVulkanResources` before `vkDestroyDevice`; it doesn't. Textures held elsewhere (the HUD logo, CrossFade) leak past `vkDestroyDevice`, and their destructors later call into the deleted renderer. | `RendererVulkan.cpp:45-121`; `TextureFlatVulkan.h:88-91` |
| L17 | **Texture error paths leave unusable state.** If `vkAllocateMemory` fails in `allocStaging`, the buffer handle stays with no memory and the old size, so the next upload maps `VK_NULL_HANDLE`. If `createImage2D` fails after the old view was destroyed, `m_descSet` still points at it, and `createImage2D` leaves partial objects behind. | `TextureFlatVulkan.cpp:111-134, 144-175, 193-214` |
| L18 | **`Upload(spCImage)` always copies w×h×4 bytes**, whatever the image's format, so an RGB8, I8 or IA8 PNG over-reads the heap. `logo.png` is RGBA today, so nothing hits it. Same bug as W17 and M16. | `TextureFlatVulkan.cpp:320-340, 760-769`; `LoadPNG.cpp:133-147` |
| L19 | **Swapchain creation ignores what the surface supports.** `compositeAlpha` is hard-coded to `OPAQUE` without checking `supportedCompositeAlpha`, and `formats[0]` is read even when there are no formats. | `RendererVulkan.cpp:317, 363` |
| L20 | **`recreateSwapchain` destroys the render-finished semaphores before the swapchain.** `vkDeviceWaitIdle` doesn't cover the presentation engine's waits, so a present may still be using one. `createFramebuffers`' result is ignored, leaving null framebuffers for `BeginFrame`. | `RendererVulkan.cpp:1323-1372, 1469` |
| L21 | **GPU timing ignores `timestampValidBits`.** `vkCmdWriteTimestamp` on a family with 0 valid bits is invalid, and with fewer than 64 bits a wraparound shows a huge GPU frame time. | `RendererVulkan.cpp:1239-1257, 1443` |
| L22 | **Possible freeze while the window is hidden on Wayland.** FIFO present with no timeout can block in some Mesa versions until a frame callback that a minimized window never gets, and the same thread answers Wayland pings. Check by minimizing for a minute and watching the log's heartbeat lines. | `RendererVulkan.cpp:332, 1409` |
| L23 | **Wizard: a sign-in that finishes after Skip is lost.** `PollWorkerResults` runs only while the wizard is visible, so a validate that succeeds after Skip stores the session but never calls `DidSignIn()`. The done flags also aren't cleared when the wizard is shown again. Same as W5's second half and M15. | `FirstTimeSetupVulkan.cpp:493-500, 1153-1158` |
| L24 | **The dialogs fall back to 13 px ProggyClean on Fedora and openSUSE.** The font search knows only Debian- and Arch-style folders, and the wizard's list lacks Debian's `truetype/dejavu/`. Fix: fall back to the bundled `Lato-Regular.ttf`, or ask `fc-match`. | `FirstTimeSetupVulkan.cpp:305-313`; `SettingsDialogVulkan.cpp:146-155` |
| L25 | **The Disk tab does disk I/O every frame.** `getCacheSize()` walks the whole mp4 folder, and once the folder field is edited `checkFolder` creates and deletes a write-test file in it, about 60 times a second. That stalls on an HDD, NAS or sleeping USB drive. Cache the results. | `SettingsDialogVulkan.TabDisk.inl:190, 200`; `PathManager.cpp:274-282` |
| L26 | **`__isoc23_*scanf` forward to glibc's GNU-mode scanners** (`vfscanf@GLIBC_2.2.5`), where `%as` means "allocate" rather than a float, and C23's `0b` prefix is lost. Pin to `__isoc99_vfscanf`/`__isoc99_vsscanf@GLIBC_2.7`. | `glibc_compat.c:76-98, 108-126` |
| L27 | **The AppImage's ABI-ceiling checks pass without checking anything when `readelf` or `ldd` is missing**: `capture()` ignores the exit status, and neither tool is in the preflight checks. | `build_appimage.py:73-78, 272, 671-685` |
| L28 | **OpenSSL is configured for `linux-x86_64` even when building for aarch64**, though the script fetches aarch64 tools and names outputs by architecture. | `build_appimage.py:351` |
| L29 | **The zig wrappers' `-isystem /usr/include` and `-L/usr/lib`** come before zig's glibc-2.35 sysroot, so the host's newer glibc headers shadow it, which defeats the glibc ceiling (and L27 can hide that). | `build_appimage.py:296, 302` |

### Best-practice nits

- **X11:** `XGetKeyboardMapping` makes a server round trip on every key event; `XLookupKeysym(&ev.xkey, 0)` is cached. The `ClientMessage` close check doesn't confirm `message_type == WM_PROTOCOLS`. (`DisplayVulkan.cpp:1877, 1891`)
- **Wayland:**
  - Globals are bound at fixed versions (seat 4, compositor 4) without capping at the advertised version.
  - The cursor surface is re-attached and committed on every pointer motion.
  - The pointer and keyboard are destroyed rather than released, and the registry is never destroyed. (`DisplayVulkan.cpp:391-466, 1130-1171, 1176-1226`)
- **Vulkan:**
  - `FindMemType` returns 0 when nothing matches.
  - `createWhiteTexture` ignores every `VkResult`.
  - `loadShader` doesn't validate the file size or check `vkCreateShaderModule`.
  - `findQueues` can split graphics and present across families without need, and doesn't check for `VK_KHR_swapchain`.
  - Each texture upload is its own `vkQueueSubmit` plus a map and unmap (up to 4 a frame). (`RendererVulkan.cpp:133-145, 205-219, 540-552, 1046-1146`; `TextureFlatVulkan.cpp:293-341`)
- **Build:**
  - A missing `glslc` is only a warning, so the binary fails at run time, and the AppImage build fails only after the whole build.
  - There is no default `CMAKE_BUILD_TYPE`, so a plain `cmake -B build` gives -O0 with neither `DEBUG` nor `NDEBUG`.
  - FFmpeg, Wayland and xkb are linked by bare names without `IMPORTED_TARGET`. (`CMakeLists.txt:49-57, 92-100, 244-248, 414-423`)
- **Platform glue:**
  - `MD5_*` is deprecated in OpenSSL 3; use EVP, as on the Mac.
  - `cpu_usage_linux.h` reads `uint64_t` with `%lu`, which works only on 64-bit, and its system figure leaves out iowait, irq, softirq and steal time. (`PlatformUtils_Linux.cpp:360`; `cpu_usage_linux.h:26, 80`)
- **Dialogs:**
  - The wizard doesn't trim the email; Settings does. Same as the Windows and macOS nits. (`FirstTimeSetupVulkan.cpp:660-671`)
  - ImGui is fed no Up, Down, PageUp or PageDown keys. (`ImGuiKeyFeedLinux.h`)

### Looked fine

- The instance lock is an `flock` on a close-on-exec file, so the relaunch after a content-folder move doesn't inherit it. A lock that can't be made at all (full or read-only disk) doesn't force busy mode.
- `OpenURLExternally` spawns `xdg-open` with `posix_spawnp` and one argument, with no shell, and reaps the child.
- Internet reachability reads `/proc/net/route` and `ipv6_route` instead of connecting, so it never blocks the render thread.
- `CDelayedDispatch`'s timer thread holds shared state and its own copy of the function, never `this`.
- The Wayland keymap fd is mapped, closed on every path, and swapped in only after the new state is built. Clipboard reads use a close-on-exec pipe and are capped at 500 ms and 64 KB.
- Wayland events are dispatched on the render thread with the prepare-read/cancel-read pattern, so input callbacks don't race the renderer.
- Decoder frames, including Vulkan Video ones, are copied to system memory before upload, so there is no cross-device image ownership or semaphore to get wrong. Clip textures are released after `WaitForIdle`.
- `renderFinished` semaphores are indexed per swapchain image. `SUBOPTIMAL` is deliberately not treated as a reason to recreate (documented driver loops).
- The theme watcher loads libdbus with `dlopen` on a private connection, with a read timeout.

### Suggested order

1. L1 and L2 (Wayland input): every Wayland user hits them.
2. L5, L6 and L7 (Settings sign-in), together with W2, W5 and M10 on the other platforms.
3. L3, L4 and L15 (Vulkan lifetime and error handling), with one deferred-deletion queue for all three.
4. L8 (the AppImage library path in child processes) and L14 (the build's library path).
5. L11 (log the close paths): a few lines that save time in every future window-close investigation.

---

## Cross-platform

**Date:** 2026-12-06
**Commit reviewed:** client `master` at `3125eda4` (#982)
**Scope:** The shared code: `Networking/` (`EDreamClient`, `Networking`, `ProgressiveHttpStream`, the
Beast socket.io shim `sio_beast.cpp`), `ContentDownloader/` and `Client/ContentFolderChange.h`,
`ContentDecoder/`, `Client/Player.*` with its frame displays and playlists, `Client/client.h` and the HUD,
`TupleStorage/` and `Common/`. Platform blocks inside these files that belong to one platform are listed
in that platform's section (W28, W29, M29). The vendored socket.io headers, Boost, ImGui and the JSON
libraries were left out.
**Method:** A read-only review of about 30k lines by five parallel reviewers (networking, downloader,
decoder, player, client core and storage). Findings under "Confirmed" were checked against the code;
those under "Likely" come from one reviewer's report. Nothing was built or run for this review.
**Already in the security review:** signed URLs and the full user object written to the log (N14),
curl's default redirect protocols (N9), the websocket listener race (N17), a non-object node in
`settings.json` throwing at startup (N18), and the signing password on the command line (N19). They
are still open at `3125eda4` and aren't repeated here.
**Verdict:** The download, decode and playback design is sound and has clearly been hardened. The real
bugs are threading at the edges: the network thread reading player and HUD state without the lock, cache
index structures read and written without theirs, and a few error paths that report success.

### Confirmed: worth fixing

| # | Issue | Location |
|---|-------|----------|
| X1 | **The status ping reads a clip the render thread may have freed.** `GetCurrentPlayingClipMetadata()` returns a raw pointer into `m_currentClip`/`m_nextClip` and drops the reader lock. `SendPing` then reads the uuid and fps through it on the io thread while a crossfade, a seamless swap or a skip destroys that clip. The next line already copies the frame metadata for this reason. Fix: copy the uuid and fps under the lock. | `Player.cpp:2849-2859`; `EDreamClient.cpp:223-251` |
| X2 | **Null dereference when the playlist changes in a seamless transition.** When `moveToNextDream` returns null, `PlayNextDream` sets `m_currentClip = nullptr`, and `Update` then calls `m_currentClip->Update()` unconditionally. That path, and `m_nextClip = nullptr` at 1695, also destroy clips on the render thread instead of through `destroyClipAsync`. | `Player.cpp:1236-1240, 1638-1646, 1695` |
| X3 | **A transfer that dies after a 200 status counts as success.** A stall timeout, `CURLE_PARTIAL_FILE` or a reset sets `m_CurlCode`, which is only logged; `CURLINFO_RESPONSE_CODE` is still 200, so `Perform()` returns true with a truncated body. `FetchPlaylist`, `FetchDefaultPlaylist` and `FetchDreamMetadata` then save the truncated JSON over the good cached copy. Fix: `return false` when `m_CurlCode != CURLE_OK`. | `Networking.cpp:355-393` |
| X4 | **The cache index is read and saved without its lock.** `diskCached` is read without `diskCachedMutex` by `saveDiskCachedToJson`, `isPlaylistFillingCache` (from the render thread), `getAllCachedDreams`, `cleanupDiskCache`, `removeUnknownVideos`, `deleteDream` and `getCachedDreamCount`, while the download thread `push_back`s. `addDiskCachedItem`/`removeDiskCachedItem` unlock and then save. Two concurrent saves can also land in the wrong order, so `diskcached.json` misses a dream that was just downloaded, and `removeUnknownVideos` deletes its mp4 at the next launch. Fix: copy under the shared lock wherever it's read, and serialize saves so only the newest snapshot is written. | `CacheManager.cpp:83, 201, 255, 302, 785-800, 825-841, 896-905`; `CacheManager.h:173` |
| X5 | **Prefetch evicts playlist dreams to make room for other playlist dreams.** When nothing outside the playlist is left, the downloader calls `removeOldestVideo(false)`, with no check of `isPlaylistFillingCache` or the lookahead. With a playlist bigger than the cache limit it downloads A and evicts B, then downloads B and evicts C, forever, burning quota and bandwidth. Fix: never evict playlist dreams for a prefetch, and stop prefetching when the playlist fills the cache. | `DreamDownloader.cpp:268-290` |
| X6 | **The decoder checks a packet's stream after decoding it, and reads a blanked field.** The `stream_index` check comes after `av_bsf_send_packet` (which blanks the packet, so the field reads 0) and after `avcodec_send_packet`. Packets of other streams, such as audio, reach the video decoder; if the video isn't stream 0, nearly every frame is dropped. Matters only for files with more than one stream. Fix: check right after `av_read_frame`. | `ContentDecoder.cpp:1093, 1129-1137` |
| X7 | **Signing out doesn't close the socket, so it stays signed in as the previous account.** `DeinitializeClient` stops the timers and the io_context, but never closes `s_SIOClient` (the `close()` was disabled for an upstream socket.io crash the Beast shim doesn't have). On the next sign-in, `ConnectRemoteControlSocket` sees it open and only rebinds, and the server checks the cookie only at the handshake, so remote control and state sync go to the old account. | `EDreamClient.cpp:641-681, 3070-3088` |
| X8 | **A broken `settings.json` leaks its secrets into the log, and is then overwritten.** On a parse error the whole file is logged at Error level, including `sealed_session`, `refresh_token` and `api_key`, into the log users send to support. Parsing then goes on with empty settings, so the next `Commit()` overwrites the file with defaults, signing the user out with no backup. Fix: log only the error and the file size, and rename the bad file to `settings.json.corrupt`. (N18 is a different bug in the same file.) | `JSONStorage.cpp:34-50` |
| X9 | **Skip back never sends the new position to the server.** `return true;` comes before `EDreamClient::SendStateUpdate();` in `CLIENT_COMMAND_SKIP_BW`; skip forward syncs. | `client.h:2582-2584` |

### Likely: verify before fixing

| # | Issue | Location |
|---|-------|----------|
| X10 | **`SkipForward` (L and J) changes clip state without `m_UpdateMutex`.** It writes `m_nextClip`, `m_isTransitioning`, `m_pendingSeekCrossfade` and `m_nextDreamDecision` and calls `PlayClip` unlocked, while `SendPing` reads the clips under the reader lock. `SkipToNext` and `ReturnToPrevious` take the writer lock for exactly this reason. | `Player.cpp:2620-2704` |
| X11 | **The HUD map is shared across threads with no lock.** `SendPing` calls `hudManager->Get(…)` on the ping strand, and `Get` is an inserting `std::map::operator[]`, while the render thread adds and erases entries. `GetHudManager()` also copies `m_HudManager` while `Shutdown()` assigns null. | `Hud.h:80, 92`; `Hud.cpp:23, 66`; `EDreamClient.cpp:259-268`; `client.h:1135` |
| X12 | **More cache state with no lock at all.** `history` is appended from the md5 backfill, playlist and player threads, is never read, grows forever and is rewritten and fsynced on every eviction. `m_evictedUUIDs` is cleared and then refilled one at a time from the network thread (one fsync per dislike, O(N²) duplicate check) while the playlist thread filters with it, so a prepare in between lets disliked dreams back in. | `CacheManager.cpp:870-873, 915, 1022-1040`; `EDreamClient.cpp:1930-1932` |
| X13 | **`Dream::streamingUrl` is a `mutable std::string`** written on shared `const Dream`s by the player, network and cache threads while others read it. | `Dream.h:33, 78`; `Player.cpp:325, 2346, 3038`; `EDreamClient.cpp:2561`; `CacheManager.cpp:385` |
| X14 | **Detached threads outlive shutdown.** The md5 backfill worker (which hashes multi-GB files) and the telemetry thread are never stopped or joined; at exit they run on a destroyed `CacheManager`, log and player. | `CacheManager.cpp:402-405, 473-476` |
| X15 | **The md5 backfill can overwrite a correct md5.** It checks the field is empty, hashes for seconds, then writes; a dream invalidated and downloaded again meanwhile gets the old file's hash, and its next check throws the good file away. | `CacheManager.cpp:494-508` |
| X16 | **A failure that recurs is retried every second, forever.** An md5 mismatch or "Download link denied" makes `GetNextDreamToDownload` return the same uuid each second, so it re-downloads or re-requests the link indefinitely. Fix: per-uuid backoff. | `DreamDownloader.cpp:310-320, 369-372, 511-515` |
| X17 | **Eviction can delete the dream about to play.** `removeOldestVideo` doesn't skip the preflighted next dream (removal succeeds on open files on macOS and Linux), and unlike `invalidateVideo` doesn't cancel its preload. | `CacheManager.cpp:1105-1145` |
| X18 | **Play-history positions go stale when the playlist changes.** The periodic `updatePlaylist` replaces `m_playlist` but keeps the history's positions, so after the server shrinks a playlist `getPreviousDream` and `removeLastFromHistory` index past the end. Store uuids instead. | `PlaylistManager.cpp:227-242, 1142, 1157-1159, 1192` |
| X19 | **A stale `parsePlaylist` is treated as a failure.** It returns false for both "failed" and "a newer initialize has started"; offline, the older call then runs `initializeOfflinePlaylist()` over the newer playlist. | `PlaylistManager.cpp:72-80` |
| X20 | **Index saves skipped during a content move are lost if the move fails.** Saves are dropped while `contentMoving` is set, and clearing it doesn't write them, so a dream committed meanwhile can be deleted as unknown at the next launch. | `CacheManager.cpp:882-885`; `ContentFolderChange.h:260, 311` |
| X21 | **The decoder's send and receive loop breaks FFmpeg's contract.** On `avcodec_send_packet` EAGAIN the packet is freed rather than re-sent after draining. At most one frame is received per packet. A normal EAGAIN from `receive_frame` sleeps 10 ms, so every clip start and seek with software decode pays 10 ms per priming packet. | `ContentDecoder.cpp:1129-1182` |
| X22 | **Frame rates, durations and timestamps from files and the server go unchecked.** An `avg_frame_rate` of 0/0 gives NaN, then `round()` of it is cast to an integer and the seek divides by zero. A NOPTS duration is used. A total of 0 makes `MaxFrameIdx` `UINT32_MAX`. A `pts` of `AV_NOPTS_VALUE` overflows. A server `activityLevel` of 0 or less gives an infinite or negative decode rate (four sites in `Player.cpp`). | `ContentDecoder.cpp:906-913, 1029, 1249, 1250, 1640-1651`; `Player.cpp:1499, 1536, 1728, 3072` |
| X23 | **A skip can be lost.** `m_SkipForward` is read at 1563 but cleared with `exchange(0)` at 1591, so a `SkipTime()` in between is dropped, or paired with the previous skip's target. | `ContentDecoder.cpp:1563-1591` |
| X24 | **Any negative `av_read_frame` result ends the clip**, including the `EAGAIN` that the `AVFMT_FLAG_NONBLOCK` flag allows. That flag and `IGNIDX` are set after the file is opened, where they do little. The custom AVIO callbacks return 0 for EOF and -1 for interrupts, which FFmpeg reads as EPERM. | `ContentDecoder.cpp:889-890, 950-967, 1060-1064` |
| X25 | **The shutdown abort reads the decoder's stream pointers while the decoder thread assigns them.** `signalShutdown()` → `StopOwnedStream()` reads `m_httpStream`/`m_httpStreamShared` from the player thread while `Open()` or `FinalizeCacheFile` writes them, a `shared_ptr` race. | `ContentDecoder.cpp:262-266, 582-606, 985-991, 1986` |
| X26 | **`WaitUntilFinished` can hang the decoder thread.** It doesn't check `m_done`, so if the worker exits on an abort reason that later reverts (#728), no exit condition ever holds. | `ProgressiveHttpStream.cpp:299-308`; `ContentDecoder.cpp:1724` |
| X27 | **Seamless playback freezes on the last frame when the preload failed.** With no `m_nextClip`, the seamless branch does nothing and keeps `m_nextDreamDecision`, so preflight never runs again. Ways in: a failed link fetch, a failed `PreloadClip`, a preload dropped in `Update`, or `Stop()` during the fetch. The crossfade branch has a fallback `PlayClip`. | `Player.cpp:1603-1605, 1680-1686, 3004-3035, 3084-3087` |
| X28 | **`Player::Stop` can join its own thread.** The chain is startup thread → invalid session → `SignOut()` → `g_Player().Stop()` → `m_startupThread->join()`. The join throws (swallowed by a `catch(...)`), so the rest of `Stop` is skipped: `m_bStarted` stays true and the position isn't saved. | `Player.cpp:748-750`; `EDreamClient.cpp:1246, 1988-1989` |
| X29 | **Crossfade progress isn't clamped, and skips restart it.** While the outgoing clip rebuffers the timeline keeps going, so progress passes 1, the old dream pops back, and the fade finishes as a hard cut. `SkipToNext` and an interrupted seamless transition set `m_transitionDuration = 1.0` before reading progress, so 2 s into a 5 s fade reads as 200%. | `Player.cpp:1477-1479, 2255-2259, 2474-2501, 2573, 2587` |
| X30 | **The resume position is lost on quit.** `Player::Stop()` sets `last_played_*` and `perceptual_fps` without committing; they reach disk only in `g_Settings()->Shutdown()`, after the 200 ms watchdog may already have killed the process. The offline fast exit skips `Stop` entirely. Fix: commit before arming the watchdog. | `Player.cpp:760-767`; `client.h:1103-1117, 1154` |
| X31 | **A rotated session cookie can be overwritten by a stale one.** `ParseAndSaveCookies` stores `wos-session` outside `RefreshSealedSession`'s mutex, so a response to a request sent with the old session can put it back over the refreshed one, and the next refresh signs the user out. | `EDreamClient.cpp:738, 1781-1826` |
| X32 | **Reconnects pile up `io_context` threads.** Every full `ConnectRemoteControlSocket` detaches a new thread running `io_context->run()`, which never returns while the timers re-arm. The connect-error refresh can do this once a minute. | `EDreamClient.cpp:591, 3154-3156` |
| X33 | **`sync_close` posts a lambda that captures stack locals by reference** and waits at most 2 s. If the strand is slower, the lambda later signals a destroyed mutex and condition variable. | `sio_beast.cpp:502-516` |
| X34 | **The proxy password is logged.** An unusable proxy string (such as `socks5://user:pass@host` from `all_proxy`) is printed in full. | `sio_beast.cpp:447-448`; `EDreamClient.cpp:3136` |
| X35 | **The curl loop can busy-spin** when `curl_multi_fdset` reports no descriptors (the resolver phase on some builds). Use `curl_multi_poll`, which also removes the `FD_SETSIZE` limit. | `Networking.cpp:227-231, 256-271` |
| X36 | **The first `Set` of a new string setting stores "".** `Set(entry, string_view)` passes a local empty string as the default, which `_emplace` stores, dropping the value. A fresh install writes `InstallDir: ""`. | `JSONStorage.cpp:225-236`; `JSONStorage.h:36-38` |
| X37 | **Filesystem calls that can throw run on threads that don't catch.** `getVideoFileSize` (`exists` then `file_size`), the directory iterators and `areMetadataCached`/`deleteMetadata` use the throwing overloads, and `FindDreamsThread` catches only `thread_interrupted`. | `CacheManager.cpp:185-187, 250-251, 616-670, 1200-1201`; `DreamDownloader.cpp:329` |
| X38 | **Server playlists and metadata are parsed all-or-nothing.** One item with a missing `uuid`, or a `timestamp` sent as a double, throws and drops the rest of the list without notice. | `EDreamClient.cpp:2361-2362, 2462-2470` |
| X39 | **Download bodies have no size cap.** `CFileDownloader::customWrite` appends without limit. (Restricting protocols is N9.) | `Download.cpp:44`; `Networking.cpp:327` |

### Best-practice nits

- **Logging:**
  - The variadic log functions take `std::string_view` as the last named parameter. `va_start` on a class type is undefined, and it rules out `format(printf)` checking of the many calls.
  - `Exception.cpp`'s `CollectArguments` uses `vsprintf` into a static 8 KB buffer, and `ThrowArgs` has no callers. (`Log.h:140-144`; `Log.cpp:478-484`; `Exception.cpp:52-62`)
- **Threading:**
  - `BlockingQueue::pop` checks under a shared lock and pops under a unique lock with no re-check; waits have no predicate. It's safe today only because ContentDecoder serializes consumers.
  - `ProcessCommandQueue` holds the queue mutex while it runs each command, so the socket thread blocks, and a command that enqueues another deadlocks.
  - `m_updateThreadId` is a plain `thread::id`, written lazily on the render thread and read by download threads.
  - `SetPerceptualFPS` and the shared-render `SetDisplaySize` change clips under the reader lock. (`BlockingQueue.h:51-147`; `client.h:2358-2367`; `Player.cpp:296-297, 1154, 1740-1750`)
- **Player:**
  - The Player's own `if (!fIsWebSocketConnected) boost::thread(Connect…)` is check-then-act, so a late sign-in can start two connects. Make the connect idempotent in `EDreamClient`.
  - `PlayClip` and `PreloadClip` index `m_displayUnits[0]` without the lock or an empty check. (`Player.cpp:615-618, 1514, 3052`)
- **`LinearFrameDisplay::InheritFramesFrom`** sets `m_State = 1`, but `RequestTargetTexture` toggles first, so the first new frame overwrites the inherited one, and a seamless swap in DisplayMode 1 can flash black. (`LinearFrameDisplay.h:135-136`)
- **`StatsConsole`:** `m_Value /= _time - m_Time / m_Rate` is missing parentheses (it works only because `m_Rate` is 1), and the `+1` after it shows display fps one too high. (`StatsConsole.h:124-125`)
- **`Clip::GetCurrentFrameMetadata()`** returns a reference past its lock. Use `CopyCurrentFrameMetadata()` everywhere. (`Clip.cpp:788-792`; `client.h:1310, 1646`)
- **Unsigned wraparound:** `maxIdx - idx` wraps when the estimated frame count is low, so `IsNearEnd()` is false past the end and the tail rebuffers. (`Clip.cpp:599, 772`)
- **Unchecked results:**
  - `Frame.h` leaves `m_FrameNumber` unset in one constructor, ignores `av_frame_ref`'s result, and null-checks `m_pFrame` only after using it.
  - `avcodec_alloc_context3` and `avcodec_parameters_copy` results are unchecked. (`Frame.h:74-145`; `ContentDecoder.cpp:717-862`)
- **Blocking:**
  - `resolvePath()` makes a network request on the decoder thread that `Stop()` can't cancel, and `Stop()` joins with no timeout.
  - `Move::Start` joins the downloader on the UI thread. (`ContentDecoder.cpp:1465-1467, 1833`; `ContentFolderChange.h:251-253`)
- **Null checks:** `client.h` dereferences `Renderer()`, `Display()`, `m_spOSD` and `m_HudManager` in places without the null checks used elsewhere in the same functions, and C-casts `spStats->Get(…)` results unchecked. (`client.h:723-725, 1661-2209, 2616-2625`)
- **Dead code that still has bugs:**
  - `SheepDownloader.cpp`, which is in no build;
  - `DownloadImmediately`, `DownloadDreamNow` and `cacheAndPlayImmediately` (no callers, and they call back "success" on failure);
  - `RepeatClip`;
  - ContentDecoder's `Close()`, `m_futures` and the cache-file functions;
  - `CLoopingPlaylist::Next` (doesn't match the virtual, and wraps on `capacity()`).

  `CClip::Start` also calls `decoder->Start` twice. (`DreamDownloader.cpp:342-348, 575`; `CacheManager.cpp:686-703`; `Player.cpp:2610-2618`; `ContentDecoder.cpp:923-948, 1890-1936`)

### Looked fine

- Clip destruction goes through `destroyClipAsync`, and clip textures are released after `WaitForIdle`. `CopyCurrentFrameMetadata` copies under the lock, which is the model X1 needs.
- ContentDecoder holds `m_FrameQueueMutex` at every pop, so `BlockingQueue`'s gaps can't fire today.
- The Beast socket.io shim posts `connect` and `set_proxy` to its strand and keeps a shared promise in `wait_for_writes`. Only the listener setters (N17) and `sync_close` (X33) break the pattern.
- Ids from the server are validated as UUIDs before they name files (N4), and log calls with server text pass it as an argument (N3).
- The test-only `quit` command is honoured only when `INFINIDREAM_DATA_DIR` is set.

### Suggested order

1. X1, X2 and X10 (player state read or changed without the lock, which can crash during normal use).
2. X3 and X8 (error paths that overwrite good data), and X4 (the cache index, which can delete videos).
3. X5 and X16 (download loops that never end and burn bandwidth and quota).
4. X7 and X31 (the socket and cookie after sign-out and refresh).
5. X6, X21 and X22 (decoder input handling), checked against a file with an audio track and against a file with a broken frame rate.
6. X9 and the `StatsConsole` nit (one-line fixes).
