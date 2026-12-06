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
| [Linux](#linux) | | | To do |
| [Cross-platform](#cross-platform) | | | To do |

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
review.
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

### Likely: verify before fixing

| # | Issue | Location |
|---|-------|----------|
| W12 | **`SCRNSAVE.EXE` is written as a long, unquoted path**, and the command-line parser treats the first space as the end of argv[0] unless the line starts with a quote. If Windows starts an install under `Program Files` without quotes, `m_ScrMode` stays `eNone` and the saver silently doesn't run. Check the log of one such install. Fix: write `GetShortPathName` (which is what Control Panel stores), and parse with `CommandLineToArgvW`. | `ScreensaverInstallerWin32.cpp:57-85`; `client_win32.h:245-262` |
| W13 | **Paths use the ANSI APIs** (`SHGetFolderPathA`, `GetDiskFreeSpaceExA`, `std::ifstream` in the MD5 code, `GetAppPath`), and the manifest has no `activeCodePage=UTF-8`. A profile name outside the system code page comes back with `?`, so the data folder can't be created. Cheapest fix: add `<activeCodePage>UTF-8</activeCodePage>` to the manifest. | `client_win32.h:394-404`; `dpi-aware.manifest` |
| W14 | **The saver starts at least 1 s late while the app is open.** `WaitForParentPID` can't open winlogon or the control-panel host, so it does `Sleep(1000)` and tries again. Its legacy `es.scr`/`es.exe` check never matches `infinidream.*`, so the logic looks safe to delete. | `MonoInstance.h:96-111` |
| W15 | **GPU % is always -1 on non-English Windows.** `PdhEnumObjectItemsW(L"GPU Engine")` takes the localized object name. It also enumerates every GPU engine instance every 15 s on the render path, which can take 10-100 ms. | `cpu_usage_win32.h:70` |
| W16 | **`ResizeSwapChain` doesn't take `GetD3D11ImmediateContextMutex()`** while it runs `ClearState`/`Flush`/`ResizeBuffers`/`OMSetRenderTargets` on the shared immediate context. The decoder (and FFmpeg's `lock_ctx`), Spout and the renderer all take it. `SetMultithreadProtected` only makes single calls atomic. | `DisplayDX11.cpp:1465-1505` |
| W17 | **RGB8 and I8 images upload with the wrong layout.** `eImage_RGB8` maps to `R8G8B8A8_UNORM`, but each row copies width×3 bytes, so a PNG without alpha draws as garbage and a grey PNG draws red only. Nothing hits this today. | `TextureFlatDX11.cpp:42-54, 162`; `LoadPNG.cpp:143` |
| W18 | **YUV state sticks on a reused texture.** `Upload` doesn't clear `TEXTURE_YUV`, `m_srvY`/`m_srvUV` or `m_spBoundFrame`. After a hardware-to-software fallback, the old NV12 surface stays bound (a stale frame) and a decoder pool surface stays alive. | `TextureFlatDX11.cpp:66-183` |
| W19 | **The window outlives its C++ object.** The `CDisplayDX11` destructor neither destroys the window nor clears `GWLP_USERDATA`, so a late `WM_SETTINGCHANGE`, `WM_SIZE` or `WM_TIMER` would dereference a freed object. | `DisplayDX11.cpp:651-660, 699-705` |
| W20 | **Account-change detection is wrong in both directions.** `g_hasPreviousLoginEmail` is cleared on every Settings open, so sign out → close → reopen → sign in as someone else doesn't restart the app. And the `strcmp` is case-sensitive, so `Foo@x.com` after `foo@x.com` forces a spurious exit. | `CommonSettingsState.inl:90-91`; `SettingsDialogWin32.cpp:656` |
| W21 | **The "Account Change Detected" box** is `MessageBoxA(nullptr, …)` followed by `std::exit(0)` inside an open ImGui frame. With no owner, dragging the main window enters the size-move loop, whose timer re-enters `ImGui::NewFrame`. `std::exit` also runs static destructors while detached threads are still alive. Fix: pass the owner HWND and post a quit message. | `SettingsDialogWin32.cpp:663-667` |
| W22 | **The content folder path can be truncated.** It goes into a 512-byte `strncpy`, possibly cut mid UTF-8 sequence. | `CommonPathDialogs.inl:302` |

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
run for this review.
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
| M9 | **`NSAssert(err == nil, @"%@", error)` names `error`, but the local is `err`.** If the assert fires, it formats the wrong symbol. Separately, `ASSERT(device = …)` and `ASSERT(commandQueue = …)` hide assignments inside an assert macro. That is fine with today's `base.h`, but fragile. | `RendererMetal.mm:132, 137, 147` |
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

---

## Linux

To do.

---

## Cross-platform

To do.
