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
| [macOS](#macos) | | | To do |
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

To do.

---

## Linux

To do.

---

## Cross-platform

To do.
