# WinTact — Implementation Plan

A keyboard-driven window tiling tool for Windows 11, inspired by the GNOME Tactile extension. Press `Win+T` to show a grid overlay, then press two keys to tile the active window into the bounding rectangle of those two cells.

## Reference Material

- **GNOME Tactile source:** https://gitlab.com/lundal/tactile — The interaction model (two-keypress region selection, modal grid overlay, monitor cycling)
- **AHK prototype:** `specs/wintact.ahk` — Working proof-of-concept validating the UX on Windows. Fixed 3x3 grid, DPI-aware, click-through overlay, border compensation.
- **Virtual Desktop API:** `Slion/VirtualDesktop` NuGet — C# wrapper around undocumented `IVirtualDesktopManagerInternal` COM interfaces for cross-process window movement between desktops.

## Technology Stack

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Framework | .NET 8, C#, WinForms | Lighter weight (~35MB vs ~60MB), faster startup (~50-100ms vs ~200-400ms), lower idle memory (~15-20MB vs ~40-50MB). No XAML layout engine needed — we bypass layout entirely for the overlay. Direct Win32 interop is simpler without WPF's abstraction layer. |
| Target | `net8.0-windows10.0.19041.0` | Required for C#/WinRT interop used by VirtualDesktop NuGet. |
| DPI | PerMonitorV2 via app manifest + `SetProcessDpiAwarenessContext(-4)` as fallback | Correct multi-monitor DPI handling. WinForms handles `WM_DPICHANGED` directly — no WPF logical-unit ambiguity. |
| Keyboard hook | `RegisterHotKey` for Win+T trigger; `WH_KEYBOARD_LL` hook during modal only | Minimal system impact — hook only active during the brief grid interaction. |
| Virtual desktops | `Slion/VirtualDesktop` NuGet | Actively maintained, handles GUID versioning across Windows builds. |
| System tray | Built-in `NotifyIcon` (WinForms) | WinForms has native `NotifyIcon` — no NuGet dependency needed for tray icon. |
| Publish | Single-file, self-contained, win-x64 | Zero-dependency deployment. |

### Why WinForms over WPF

This project doesn't use any WPF advantages (no data binding, no complex animations, no vector graphics, no dynamic layouts, no theming). The overlay is 6 rectangles + 6 text labels — drawn via `OnPaint` or simple `Label` controls. WPF's layout system is bypassed entirely because `Window.Left`/`Window.Top` are broken with PerMonitorV2 on multi-monitor (see dotnet/wpf#4127). Using WPF means paying its overhead (larger binary, slower startup, higher memory) without any benefit.

WinForms wins here because:
- **Smaller single-file binary:** ~35MB vs ~60MB
- **Faster cold start:** ~50-100ms vs ~200-400ms
- **Lower idle memory:** ~15-20MB vs ~40-50MB
- **Direct DPI handling:** `WM_DPICHANGED` message arrives at the form — no ambiguous WPF logical-unit coordinate transforms
- **Simpler Win32 interop:** `CreateParams` override for extended styles, no XAML/HWND mismatch issues
- **Native tray icon:** `NotifyIcon` built in, no NuGet dependency

## Grid Layout (Fixed for v1)

3 columns x 2 rows, equal weight, no gaps:

```
Q [0,0]    W [1,0]    E [2,0]
A [0,1]    S [1,1]    D [2,1]
```

Two keypresses define a rectangular region by bounding box:
- Same key twice = single cell (e.g., `Q Q` = top-left third, top half)
- Different keys = bounding rect (e.g., `Q D` = full screen, `Q S` = left two-thirds)

## Interaction Model

### Tiling Flow
1. User presses `Win+T` (global hotkey)
2. App captures the foreground window HWND *before* showing anything
3. Semi-transparent grid overlay appears on the monitor containing that window (**locked to this monitor**)
4. All keyboard input is captured (low-level hook), suppressed from other apps
5. User presses first tile key — that cell highlights visually
6. User presses second tile key — window moves/resizes to bounding rect, overlay closes
7. Same key twice = single cell tile

### Monitor Cycling (while grid is active)
- The grid is **locked** to the monitor where you pressed `Win+T` — it does NOT follow if you Alt+Tab to a window on a different monitor
- `Ctrl+Left Arrow` — move the grid to the previous monitor (left/up in monitor order)
- `Ctrl+Right Arrow` — move the grid to the next monitor (right/down in monitor order)
- When you cycle monitors, the grid re-renders on the new monitor but **keeps the same target window** (the window doesn't need to be visible on that monitor)
- Monitor order is determined by `EnumDisplayMonitors` enumeration order (typically left-to-right, top-to-bottom)

### Escape / Cancel
- `Escape` dismisses the grid without tiling
- `Win+T` again dismisses the grid (toggle behavior)

### Virtual Desktop Movement (while grid is active)
- `Ctrl+1..9` moves the target window to virtual desktop N and switches view to follow it
- Grid dismisses after the move

### Error Handling
- If no focusable window is active, `Win+T` does nothing
- If the target window is destroyed while the grid is showing, dismiss the grid

## Architecture

```
src/WinTact/
  WinTact.csproj
  Program.cs                          # Entry point, single-instance check, DPI init, Application.Run()
  app.manifest                        # PerMonitorV2 DPI awareness declaration

  Core/
    TilingEngine.cs                   # State machine: Idle -> GridActive -> FirstKeySelected -> Done
    GridLayout.cs                     # 3x2 grid model, cell coordinates, bounding rect calculation
    TileRegion.cs                     # x, y, width, height struct with CombineWith()

  Services/
    HotkeyService.cs                  # RegisterHotKey for Win+T, WH_KEYBOARD_LL during modal
    WindowService.cs                  # GetForegroundWindow, SetWindowPos, restore-if-maximized
    MonitorService.cs                 # EnumDisplayMonitors, work areas, DPI per monitor
    VirtualDesktopService.cs          # Move window to desktop N, switch to desktop N

  Overlay/
    GridOverlayForm.cs                # Borderless, transparent Form with OnPaint rendering

  Interop/
    NativeMethods.cs                  # P/Invoke declarations (user32, dwmapi, shcore)
    Constants.cs                      # Win32 constants (WS_EX_*, WM_*, etc.)

  Tray/
    TrayIconManager.cs                # NotifyIcon setup, context menu (Enabled, Exit)
```

## Critical Technical Details

### DPI and Window Positioning

WinForms handles PerMonitorV2 directly via the `WM_DPICHANGED` message. Unlike WPF, there is no ambiguous logical-unit coordinate system. All coordinates in `SetWindowPos` and `GetMonitorInfo` are physical pixels when the process is PerMonitorV2-aware.

Approach:
1. Declare PerMonitorV2 in `app.manifest`
2. Call `SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)` in `Program.Main` as belt-and-suspenders
3. Set `Form.AutoScaleDimensions = new SizeF(96f, 96f)` and `Form.AutoScaleMode = AutoScaleMode.Dpi` for the overlay form
4. Position the overlay using `SetWindowPos` with physical pixel coordinates — no conversion needed
5. Get monitor work areas from `GetMonitorInfo` (returns physical pixels under PerMonitorV2)
6. All coordinate math operates in physical (screen) pixels

### Overlay Form Implementation

The grid overlay is a WinForms `Form` rendered via `OnPaint`:

- `FormBorderStyle = FormBorderStyle.None`
- `ShowInTaskbar = false`
- `TopMost = true`
- `StartPosition = FormStartPosition.Manual`
- Override `CreateParams` to set extended window styles:
  ```csharp
  protected override CreateParams CreateParams
  {
      get
      {
          var cp = base.CreateParams;
          cp.ExStyle |= WS_EX_TOOLWINDOW | WS_EX_TRANSPARENT | WS_EX_NOACTIVATE | WS_EX_LAYERED;
          return cp;
      }
  }
  ```
  - `WS_EX_TOOLWINDOW` — hidden from Alt-Tab
  - `WS_EX_TRANSPARENT` — click-through (mouse events pass to windows below)
  - `WS_EX_NOACTIVATE` — does not steal focus from target window
  - `WS_EX_LAYERED` — allows per-pixel alpha via `SetLayeredWindowAttributes`
- Override `OnPaint` to draw grid lines and key labels directly via `Graphics`
- Use `SetLayeredWindowAttributes` with `LWA_ALPHA` for semi-transparent background (e.g., 40% opacity dark overlay)
- Show with `ShowWindow(SW_SHOWNOACTIVATE)` via P/Invoke to prevent focus steal

### Grid Rendering (OnPaint)

The overlay `OnPaint` method draws:
1. Semi-transparent dark background over the entire monitor work area
2. Bright grid lines dividing the work area into 3 equal columns and 2 equal rows
3. Large centered key labels (Q, W, E, A, S, D) in each cell
4. When a cell is highlighted (first key pressed), fill that cell with a brighter accent color

All rendering uses `Graphics.DrawLine`, `Graphics.FillRectangle`, `Graphics.DrawString` with physical pixel coordinates from `ClientRectangle`. No layout engine needed.

### Invisible Window Border Compensation

Windows 10/11 windows have invisible borders (DWM shadow area) that are part of `GetWindowRect` but not visible. We compute this dynamically:

1. Call `DwmGetWindowAttribute(DWMWA_EXTENDED_FRAME_BOUNDS)` to get the visible rect
2. Call `GetWindowRect` to get the full rect (includes invisible borders)
3. Difference = invisible border insets (typically 7-8px per side at 100% DPI)
4. When calling `SetWindowPos`, expand the target rect by these insets so the *visible* window aligns with the grid cell

If `DwmGetWindowAttribute` fails, fall back to zero insets.

### Win+T Hotkey Conflict

Windows assigns `Win+T` to focus the taskbar. Start with `RegisterHotKey(MOD_WIN, VK_T)` — it takes priority over shell hotkeys when registered first. If testing reveals the shell still processes it, switch to intercepting via the `WH_KEYBOARD_LL` hook.

### Maximized Window Handling

**Problem:** Maximized windows are in a special window-manager state, not just "full screen." Calling `SetWindowPos` on a maximized window is ignored — the window manager immediately restores the maximized state. The AHK prototype fails here because it doesn't restore first.

**Solution:** Always check `IsZoomed(hwnd)` before tiling. If maximized:
1. Call `ShowWindow(hwnd, SW_RESTORE)` to restore to normal state
2. Optionally wait ~50ms for the restore to complete (prevents flicker/race)
3. Then call `SetWindowPos` with the target rect

**Side effects:**
- The window may briefly flash as it transitions maximized → restored → tiled (acceptable for v1)
- The window's "restored position" becomes the tiled rect (usually fine — user can manually restore later if needed)
- Some UWP/Store apps may resist `ShowWindow(SW_RESTORE)`; document as limitation if encountered

**Test cases:**
- Maximize Notepad → Win+T → Q → D → should tile full screen (not stay maximized)
- Maximize Chrome → Win+T → Q → A → should tile left third (restored first, then positioned)
- Snap a window with Win+Left (not maximized, just snapped) → Win+T → should tile without restore

---

## Phase 1: Core Tiling (MVP)

Goal: `Win+T` shows a 3x2 grid on the current monitor. Two keypresses tile the active window. Works on a single monitor.

### Step 1.1 — Project Scaffolding

- [ ] Create .NET 8 WinForms project: `dotnet new winforms -n WinTact -o src/WinTact --framework net8.0-windows10.0.19041.0`
- [ ] Add `app.manifest` with PerMonitorV2 DPI awareness
- [ ] Configure `.csproj`: `ApplicationManifest`, `PublishSingleFile`, `SelfContained`, `RuntimeIdentifier`
- [ ] Modify `Program.cs` — remove default `Form1` creation, add `SetProcessDpiAwarenessContext(-4)` call, and `Application.Run()` without a main form (message loop only)
- [ ] Create folder structure: `Core/`, `Services/`, `Overlay/`, `Interop/`, `Tray/`
- [ ] Create `Interop/NativeMethods.cs` with P/Invoke signatures for: `SetProcessDpiAwarenessContext`, `RegisterHotKey`/`UnregisterHotKey`, `SetWindowsHookEx`/`UnhookWindowsHookEx`/`CallNextHookEx`, `GetForegroundWindow`, `SetWindowPos`, `GetWindowRect`, `DwmGetWindowAttribute`, `GetMonitorInfo`/`MonitorFromWindow`, `SetWindowLongPtr`/`GetWindowLongPtr`, `ShowWindow`, `IsZoomed`, `GetAsyncKeyState`, `GetModuleHandle`, `SetLayeredWindowAttributes`
- [ ] Create `Interop/Constants.cs` with Win32 constants (`WS_EX_*`, `WM_*`, `SWP_*`, `DWMWA_*`, `MOD_*`, `WH_KEYBOARD_LL`, `SW_*`, `LWA_*`, etc.)
- [ ] Delete auto-generated `Form1.cs` / `Form1.Designer.cs`
- [ ] Verify project builds and runs (empty app, no visible window)

### Step 1.2 — Grid Model

- [ ] Create `Core/TileRegion.cs` — record struct with `X, Y, Width, Height` and static `CombineWith(a, b)` returning the bounding rect
- [ ] Create `Core/GridLayout.cs` — fixed 3x2 grid, key-to-cell map (`Q`=`[0,0]` through `D`=`[2,1]`), methods to compute cell region and bounding region from a monitor work area
- [ ] Unit test key combinations: `Q+Q` on 1920x1080 → `(0,0,640,540)`, `Q+D` → `(0,0,1920,1080)`, `Q+S` → `(0,0,1280,1080)`, `E+D` → `(1280,0,640,1080)`

### Step 1.3 — Monitor Service

- [ ] Create `Services/MonitorService.cs`:
  - `GetMonitorForWindow(IntPtr hwnd)` — returns `MonitorInfo` (handle, work area as `TileRegion`, DPI) using `MonitorFromWindow` + `GetMonitorInfo`
  - `GetMonitorByIndex(int index)` — returns `MonitorInfo` for the given monitor index (0-based, from `EnumDisplayMonitors` order)
  - `int GetMonitorCount()` — returns total number of monitors via `GetSystemMetrics(SM_CMONITORS)`
  - `MonitorInfo` record: `IntPtr Handle, TileRegion WorkArea, int Dpi`

### Step 1.4 — Window Service

- [ ] Create `Services/WindowService.cs`:
  - `GetActiveWindow()` — wraps `GetForegroundWindow()`
  - `RestoreIfMaximized(hwnd)` — `ShowWindow(SW_RESTORE)` if `IsZoomed`
  - `GetBorderInsets(hwnd)` — compares `GetWindowRect` vs `DwmGetWindowAttribute(DWMWA_EXTENDED_FRAME_BOUNDS)`, falls back to zero
  - `MoveWindow(hwnd, targetRegion)` — restore if maximized, get insets, expand target by insets, call `SetWindowPos`

### Step 1.5 — Hotkey Service

- [ ] Create `Services/HotkeyService.cs`:
  - **Trigger:** hidden message-only window (`HWND_MESSAGE` parent), `RegisterHotKey(MOD_WIN | MOD_NOREPEAT, VK_T)`, exposes `event Action HotkeyTriggered`
  - **Modal hook:** `StartCapture(Action<Key> onKeyPress, Action<MonitorCycle> onMonitorCycle)` installs `WH_KEYBOARD_LL`, callback maps:
    - `WM_KEYDOWN` vkCode to tile keys (Q/W/E/A/S/D) and Escape — invokes `onKeyPress`, suppresses matched keys
    - `Ctrl+Left Arrow` / `Ctrl+Right Arrow` — invokes `onMonitorCycle`, suppresses keys
    - Unmatched keys — call `CallNextHookEx` (let through)
  - `StopCapture()` removes hook
  - Store hook delegate as field to prevent GC

### Step 1.6 — Grid Overlay Form

- [ ] Create `Overlay/GridOverlayForm.cs` — subclass `Form`:
  - `FormBorderStyle = FormBorderStyle.None`, `ShowInTaskbar = false`, `TopMost = true`, `StartPosition = FormStartPosition.Manual`
  - Override `CreateParams` to add `WS_EX_TOOLWINDOW | WS_EX_TRANSPARENT | WS_EX_NOACTIVATE | WS_EX_LAYERED`
  - Override `OnPaint` to draw:
    - Semi-transparent dark background (whole form)
    - Grid lines (3 cols × 2 rows)
    - Key labels (Q, W, E, A, S, D) centered in each cell
    - Highlighted cell (first key press) with accent color fill
  - `ShowOverlay(TileRegion workArea)` — set `ClientSize` from work area, call `SetWindowPos` with `SWP_NOACTIVATE` to position on the correct monitor, call `SetLayeredWindowAttributes` for semi-transparency, `ShowWindow(SW_SHOWNOACTIVATE)`
  - `MoveToMonitor(int monitorIndex)` — re-renders the grid on a different monitor:
    - Call `MonitorService.GetMonitorByIndex(monitorIndex)` to get the new monitor's work area
    - Update internal work area reference
    - Call `SetWindowPos` to reposition and resize the form to the new monitor
    - Call `Invalidate()` to repaint
  - `HighlightCell(int col, int row)` — sets highlight state, calls `Invalidate()` to repaint
  - `ClearHighlight()` — resets highlight state, calls `Invalidate()`
  - `HideOverlay()` — `Hide()` the form
  - `int CurrentMonitorIndex` — property to track which monitor the grid is currently on

### Step 1.7 — Tiling Engine (State Machine)

- [ ] Create `Core/TilingEngine.cs` — states: `Idle`, `GridActive`, `FirstKeySelected`
  - **Idle → GridActive** (Win+T):
    1. Capture foreground HWND via `WindowService.GetActiveWindow()` — if null, stay Idle
    2. Store `targetHwnd`
    3. Call `MonitorService.GetMonitorForWindow(targetHwnd)` to get initial monitor work area and index
    4. Store `currentMonitorIndex` and `targetHwnd`
    5. Call `GridOverlayForm.ShowOverlay(workArea)`
    6. Call `HotkeyService.StartCapture(OnKeyPress, OnMonitorCycle)`
    7. Transition to `GridActive`
  - **GridActive → FirstKeySelected** (tile key Q/W/E/A/S/D):
    1. Store `firstCell = GridLayout.KeyMap[key]`
    2. Call `GridOverlayForm.HighlightCell(firstCell)`
    3. Transition to `FirstKeySelected`
  - **FirstKeySelected → Idle** (tile key):
    1. `secondCell = GridLayout.KeyMap[key]`
    2. `region = GridLayout.GetBoundingRegion(firstCell, secondCell, currentWorkArea)`
    3. Call `WindowService.MoveWindow(targetHwnd, region)`
    4. Call `GridOverlayForm.HideOverlay()`
    5. Call `HotkeyService.StopCapture()`
    6. Transition to `Idle`
  - **GridActive or FirstKeySelected → Idle** (Escape or Win+T):
    1. Call `GridOverlayForm.HideOverlay()`
    2. Call `HotkeyService.StopCapture()`
    3. Transition to `Idle`
  - **GridActive or FirstKeySelected → GridActive** (Ctrl+Left/Right):
    1. Compute new monitor index: `newIndex = (currentIndex + delta + monitorCount) % monitorCount`
    2. Call `MonitorService.GetMonitorByIndex(newIndex)` to get new work area
    3. Call `GridOverlayForm.MoveToMonitor(newIndex)`
    4. Update `currentMonitorIndex` and `currentWorkArea`
    5. **Clear first key selection** (`firstCell = null`, call `GridOverlayForm.ClearHighlight()`) — monitor change resets the tile selection to avoid confusion
    6. Stay in `GridActive` state (even if was in `FirstKeySelected`)
  - Store `targetHwnd`, `currentMonitorIndex`, `currentWorkArea`, `firstCell` as instance fields
- [ ] Wire up in `Program.cs`: instantiate engine, connect hotkey event, run message loop

### Step 1.8 — Build and Verify

- [ ] Full flow test: Win+T → grid → Q → highlight → D → window tiles full screen → grid gone
- [ ] Test all common regions: Q+Q (top-left), W+S (center), E+D (right third), Q+S (left 2/3), Q+D (full screen)
- [ ] Test escape cancels correctly
- [ ] Test Win+T toggles (dismisses grid if already showing)
- [ ] **Test monitor cycling:**
  - On a dual-monitor setup: Win+T on monitor 1 → Ctrl+Right → grid moves to monitor 2 (re-renders with monitor 2's work area)
  - While grid is on monitor 2: press Q → A → target window (on monitor 1) tiles to left third of **monitor 2's work area** (window moves to monitor 2)
  - Cycle multiple times: Ctrl+Right → Ctrl+Right → grid wraps around to original monitor
  - First key then cycle: Q (highlight top-left on monitor 1) → Ctrl+Right (grid moves to monitor 2, highlight clears) → D → tiles target window using monitor 2's grid (first key selection is discarded on monitor change **OR** preserved? **Decision: discard first key on monitor change to avoid confusion**)
- [ ] Test maximized windows: Maximize Notepad → Win+T → Q → A → should restore then tile to left third (not stay maximized)
- [ ] Test snapped windows (Win+Left): Win+T → should tile without flicker (not maximized, no restore needed)
- [ ] Test border alignment: tiled window should have no gaps or overlaps with adjacent tiles
- [ ] Test with UWP apps (Calculator, Settings): document any that resist `SetWindowPos` or `ShowWindow(SW_RESTORE)`

---

## Phase 2: Multi-Monitor Support

Goal: Grid works correctly on any monitor with any DPI.

### Step 2.1 — Multi-Monitor Detection

- [ ] Extend `MonitorService` with `GetAllMonitors()` via `EnumDisplayMonitors`, including DPI per monitor from `GetDpiForMonitor`

### Step 2.2 — Verify Overlay Positioning

- [ ] Since overlay is positioned via `SetWindowPos` with physical coordinates, it should already work on any monitor
- [ ] Test: window on secondary monitor with different DPI → Win+T → grid covers exactly that monitor's work area
- [ ] Test: window straddling two monitors → grid appears on the "nearest" monitor

---

## Phase 3: Virtual Desktop Support

Goal: `Ctrl+1..9` moves the target window to the specified virtual desktop and follows it.

### Step 3.1 — Virtual Desktop Service

- [ ] Add NuGet package for virtual desktop manipulation (evaluate `Slion/VirtualDesktop` vs `Grabacr07/VirtualDesktop` for current Windows 11 compatibility)
- [ ] Create `Services/VirtualDesktopService.cs`:
  - `bool IsAvailable` — false if COM interfaces fail to init
  - `int GetDesktopCount()`
  - `MoveWindowToDesktop(IntPtr hwnd, int index)` — moves window and switches to that desktop
  - All calls wrapped in try/catch for graceful degradation

### Step 3.2 — Integrate with Tiling Engine

- [ ] In the keyboard hook, detect `Ctrl+1..9` (check `GetAsyncKeyState(VK_CONTROL)` + `VK_1..VK_9`)
- [ ] In tiling engine: if grid is active and `Ctrl+N` pressed, call `VirtualDesktopService.MoveWindowToDesktop(targetHwnd, N-1)`, close grid, return to Idle
- [ ] If service unavailable or desktop index out of range, ignore silently

---

## Phase 4: System Tray and Single Instance

Goal: Silent tray app with single-instance enforcement. Launch-on-boot will be handled separately.

### Step 4.1 — System Tray

- [ ] Create `Tray/TrayIconManager.cs` — WinForms `NotifyIcon` with `.ico` resource, tooltip "WinTact", context menu:
  - "Enabled" — checkbox toggle to temporarily disable the Win+T hotkey
  - Separator
  - "Exit" — calls `Application.Exit()` to shut down the app
- [ ] No NuGet needed — `NotifyIcon` is built into WinForms
- [ ] The tray icon should be visible immediately on app startup
- [ ] Right-click shows context menu; left-click does nothing (or optionally shows/hides a future settings dialog)

### Step 4.2 — Single Instance

- [ ] In `Program.Main`, before any initialization:
  - Create `new Mutex(true, "Global\\WinTact_SingleInstance", out bool createdNew)`
  - If `!createdNew`, show a brief toast/balloon notification ("WinTact is already running") via `TrayIconManager.ShowBalloonTip()`, then exit
  - Keep the mutex alive for the lifetime of the app (store as static field)
- [ ] This prevents multiple instances from competing for the Win+T hotkey

### Step 4.3 — Final Validation

- [ ] `dotnet publish -c Release -r win-x64 --self-contained`
- [ ] Verify the published exe:
  - Starts silently (no window, tray icon appears immediately)
  - Win+T tiling works
  - Ctrl+1..9 virtual desktop movement works
  - Right-click tray → context menu shows Enabled/Exit options
  - "Enabled" toggle disables/enables Win+T hotkey
  - "Exit" shuts down the app cleanly
  - Second launch attempt shows "already running" balloon and exits
- [ ] Test on multi-monitor with different DPI scales
- [ ] Test with common apps: Notepad, VS Code, Chrome, Windows Terminal, File Explorer
- [ ] Test with maximized windows (should restore then tile correctly)