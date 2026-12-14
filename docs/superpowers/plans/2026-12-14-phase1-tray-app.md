# AudiShare Phase 1 (Windows Tray App) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A portable Windows tray app that makes a PC an AirPlay (lossless, PIN-protected) and Bluetooth speaker for the owner's phones and shows what is playing.

**Architecture:** A C# WinForms tray app supervises our own build of UxPlay (forked, with a small patch that prints machine-readable event lines) as a child process, parses its stdout into events, and feeds a single `PlaybackState`. Bluetooth uses the WinRT `AudioPlaybackConnection` API in-process. A packaging script produces one self-contained folder with the app, `uxplay.exe`, its DLLs and GStreamer plugins.

**Tech Stack:** .NET 10 SDK (current LTS), C#, WinForms `NotifyIcon`, WinRT (`Windows.Media.Audio`, `Windows.Media.Control`, `Windows.Devices.Enumeration`), xUnit; UxPlay 1.74 (C, MSYS2 UCRT64, GStreamer 1.28).

**Spec:** `docs/superpowers/specs/2026-12-14-audishare-design.md`

## Global Constraints

- Windows 11 x64 only. All the owner's PCs are Windows.
- Target framework: `net10.0-windows10.0.19041.0` (needed for `AudioPlaybackConnection`), for app and tests.
- UxPlay fork: `https://github.com/frisrsyd/UxPlay`, submodule at `vendor/uxplay`, based on upstream commit `5f22d59` (v1.74). Our changes live on fork branch `audishare`.
- UxPlay launch flags always include `-nh -vs 0 -async -pin -reg <file> -key <file>`. AirPlay audio must stay ALAC 44100/16/2 (lossless).
- PIN required for every new device; registered devices are remembered (`-reg`), server identity is persistent (`-key`).
- Per-PC state (key, register, settings, logs, GStreamer registry) lives in `%LOCALAPPDATA%\AudiShare`, never in the app folder.
- Receiver name defaults to the PC hostname, sanitized (see Task 5).
- AirPlay on Private networks only (firewall rule scope). No QR pairing.
- Portable: output is one folder `dist/AudiShare/` that runs on a PC without MSYS2 or .NET installed. No installer, auto-update or code signing.
- Works while the user is logged in and the PC is awake; no Windows service.
- Personal use only. No "AirPlay" branding in the app name.

**Decision recorded here (builder's call allowed by spec):** "newest wins" is applied to what the tray *shows*. Phase 1 does not forcibly stop the older stream; if two sources play at once, Windows mixes them. Revisit if it bothers the owner.

## Review Focus

1. **UxPlay crash loop** (port already in use by a leftover `uxplay.exe`, bad GStreamer plugin): the tray must stop restarting after repeated fast failures and show an error, not spin forever. Pinned by `RestartPolicy` tests (Task 5) and the orphan-kill step (Task 6).
2. **Piped stdout buffering**: when `uxplay.exe` writes to a pipe, C stdio is fully buffered, so PIN and track lines would arrive late or never. Pinned by the unbuffered-stdout patch and its piped verification (Task 2).
3. **PIN missed because the toast was suppressed** (Focus Assist / Do Not Disturb): the PIN must stay visible in the tray menu until the connection starts or closes. Pinned by a `PlaybackState` test (Task 4).
4. **Receiver name with spaces or non-ASCII** (hostname like `Ruang Tamu ♪`): MinGW `main()` reads ANSI argv, so non-ASCII would arrive mangled. Names are sanitized to a safe set and passed as separate arguments. Pinned by `Settings.SanitizeName` and `UxPlayLaunch` tests (Task 5).
5. **Two sources at once, then the newest stops**: the tray must fall back to showing the older source that is still playing, not "idle". Pinned by a `PlaybackState` test (Task 4).

---

## File Structure

```
AudiShare/
  .gitignore                      bin/, obj/, dist/, vendor/uxplay/build/
  .gitmodules
  AudiShare.slnx
  vendor/uxplay/                  submodule (fork, branch audishare)
  scripts/build-uxplay.sh         configure + build uxplay.exe (MSYS2 UCRT64)
  scripts/package.sh              build everything into dist/AudiShare/
  src/AudiShare/
    AudiShare.csproj
    Program.cs                    entry, single-instance mutex, wiring
    TrayApp.cs                    NotifyIcon, menu, toasts; renders PlaybackState
    AppPaths.cs                   %LOCALAPPDATA%\AudiShare paths, uxplay.exe location
    Settings.cs                   settings JSON, name sanitizing
    Log.cs                        append-only file log
    Autostart.cs                  HKCU Run entry
    Playback/PlaybackState.cs     sources, current track, pending PIN
    AirPlay/UxPlayOutputParser.cs stdout line -> events (+ event records)
    AirPlay/UxPlayLaunch.cs       arguments + environment for uxplay.exe
    AirPlay/RestartPolicy.cs      restart/give-up decision
    AirPlay/UxPlayReceiver.cs     process supervisor
    AirPlay/PairingRegister.cs    read/remove -reg entries
    Bluetooth/BluetoothReceiver.cs   AudioPlaybackConnection per paired device
    Bluetooth/MediaSessionWatcher.cs track info for Bluetooth (if Windows exposes it)
  tests/AudiShare.Tests/
    AudiShare.Tests.csproj
    Fixtures/uxplay-session.log   real captured UxPlay output (Task 2)
    UxPlayOutputParserTests.cs
    PlaybackStateTests.cs
    UxPlayLaunchTests.cs          also Settings + RestartPolicy tests
    PairingRegisterTests.cs
```

Run all tests with: `dotnet test` from repo root.

---

### Task 1: Toolchain, repo skeleton, UxPlay submodule build

**Files:**
- Create: `.gitignore`, `.gitmodules` (via `git submodule add`), `AudiShare.slnx`, `src/AudiShare/AudiShare.csproj`, `src/AudiShare/Program.cs` (empty `Main` for now), `tests/AudiShare.Tests/AudiShare.Tests.csproj`, `scripts/build-uxplay.sh`

**Interfaces:**
- Produces: `scripts/build-uxplay.sh` builds `vendor/uxplay/build/uxplay.exe`. Run from PowerShell as `$env:MSYSTEM='UCRT64'; C:\msys64\usr\bin\bash.exe -lc "/c/Users/Administrator/Documents/Faris/AudiShare/scripts/build-uxplay.sh"` (the script `cd`s to its own repo root).

- [ ] **Step 1: Install .NET 10 SDK and ntldd**

Run: `winget install --id Microsoft.DotNet.SDK.10 -e --silent --accept-package-agreements --accept-source-agreements`, then in MSYS2 UCRT64: `pacman -S --needed --noconfirm mingw-w64-ucrt-x86_64-ntldd git`
Expected: `dotnet --list-sdks` shows a `10.0.x` entry.

- [ ] **Step 2: Branch from master** (docs are already committed and pushed to `origin` = `https://github.com/frisrsyd/AudiShare`)

```bash
git switch -c phase-1
```

- [ ] **Step 3: Add the fork as submodule, pinned to 5f22d59**

```bash
git submodule add https://github.com/frisrsyd/UxPlay.git vendor/uxplay
git -C vendor/uxplay checkout 5f22d59
```
Expected: `git -C vendor/uxplay log -1 --format=%h` prints `5f22d59`.

- [ ] **Step 4: Write `scripts/build-uxplay.sh`**

`set -euo pipefail`; `cd "$(dirname "$0")/.."`; `cmake -S vendor/uxplay -B vendor/uxplay/build -G Ninja -DCMAKE_BUILD_TYPE=Release && ninja -C vendor/uxplay/build`. Abort with a clear message if `$MSYSTEM` is not `UCRT64`.

- [ ] **Step 5: Run it**

Expected: `vendor/uxplay/build/uxplay.exe -v` prints `UxPlay version 1.74`.

- [ ] **Step 6: Create solution and projects**

`dotnet new winforms -n AudiShare -o src/AudiShare`, `dotnet new xunit -n AudiShare.Tests -o tests/AudiShare.Tests`, `dotnet new sln --format slnx -n AudiShare`, add both, add project reference tests -> app. Set `<TargetFramework>net10.0-windows10.0.19041.0</TargetFramework>` in both, `<UseWindowsForms>true</UseWindowsForms>` in the app, `<Nullable>enable</Nullable>`. Delete the template `Form1.*`.
Expected: `dotnet build` succeeds; `dotnet test` runs the template test and passes (delete the template test file in Task 3).

- [ ] **Step 7: Commit**

```bash
git add .gitignore .gitmodules vendor/uxplay AudiShare.slnx src tests scripts
git commit -m "build: solution skeleton, UxPlay submodule and build script"
```

---

### Task 2: Fork patch: machine-readable events and unbuffered stdout, plus log fixture

**Files:**
- Modify: `vendor/uxplay/uxplay.cpp` (in the fork, branch `audishare`)
- Create: `tests/AudiShare.Tests/Fixtures/uxplay-session.log`

**Interfaces:**
- Produces: these exact stdout lines, each followed by `fflush(stdout)`:
  - `AUDISHARE PIN <4 digits>` from `display_pin()` (upstream only prints the PIN as ASCII art)
  - `AUDISHARE CONN_OPEN <open_connections>` from `conn_init()`
  - `AUDISHARE CONN_CLOSE <open_connections>` from `conn_destroy()`
  - `AUDISHARE REGISTERED <device_id> <client_name>` from `register_client()` (name last; may contain spaces)
- Existing upstream lines the parser also relies on (unchanged): `start audio connection, format ALAC 44100/16/2`, `====================Audio Metadata==================`, `Title: `, `Artist: `, `Album: ` prefixes, `*** ERROR lost connection with client (network problem?)`.

- [ ] **Step 1: Stop the spike receiver**

The spike `uxplay.exe` (started from `C:\Users\Administrator\Documents\Faris\spike-uxplay\build`) holds the AirPlay ports. Stop that process by its PID.

- [ ] **Step 2: Create fork branch and patch**

`git -C vendor/uxplay switch -c audishare`. In `uxplay.cpp`: add `setvbuf(stdout, NULL, _IONBF, 0);` as the first statement of `main()` (on Windows `_IOLBF` behaves like full buffering, so use `_IONBF`). Add one `static void emit_event(const char *fmt, ...)` that prints `AUDISHARE ` + formatted text + `\n` and flushes; call it at the four points above. Keep the whole diff in one block per function so upstream merges stay easy.

- [ ] **Step 3: Rebuild and verify through a pipe**

Run (MSYS2 UCRT64): `vendor/uxplay/build/uxplay.exe -n AudiShareTest -nh -vs 0 -async -pin -reg "$LOCALAPPDATA/AudiShare-dev/register" -key "$LOCALAPPDATA/AudiShare-dev/key.pem" | tee /tmp/uxplay-session.log`
Owner action on iPhone: pick "AudiShareTest", enter the PIN.
Expected: `AUDISHARE PIN ####` appears in the terminal **immediately** when iOS asks for the code (proves unbuffered output through a pipe), then `AUDISHARE REGISTERED ...`, `AUDISHARE CONN_OPEN 1`.

- [ ] **Step 4: Capture the fixture session (owner + iPhone)**

In the same run: play a track, skip to the next track, stop AirPlay from the iPhone (expect `CONN_CLOSE 0`), reconnect (expect no PIN, device registered), play, then turn iPhone Wi-Fi off mid-track (expect the `lost connection` line). Stop UxPlay. Copy the log to `tests/AudiShare.Tests/Fixtures/uxplay-session.log` and set it to copy to output in the test csproj.

- [ ] **Step 5: Commit and push the fork, then bump the submodule**

```bash
git -C vendor/uxplay commit -am "Add AUDISHARE machine-readable events and unbuffered stdout"
git -C vendor/uxplay push -u origin audishare   # owner's GitHub credentials; ask before pushing
git add vendor/uxplay tests/AudiShare.Tests/Fixtures
git commit -m "build: use fork branch audishare; add captured UxPlay session fixture"
```
Also set `branch = audishare` for the submodule in `.gitmodules`.

---

### Task 3: UxPlay output parser

**Files:**
- Create: `src/AudiShare/AirPlay/UxPlayOutputParser.cs`, `tests/AudiShare.Tests/UxPlayOutputParserTests.cs`

**Interfaces:**
- Consumes: line formats from Task 2.
- Produces:
```csharp
namespace AudiShare.AirPlay;
public abstract record UxPlayEvent;
public sealed record AudioStarted(string Format) : UxPlayEvent;          // "ALAC 44100/16/2"
public sealed record TrackChanged(string? Title, string? Artist, string? Album) : UxPlayEvent;
public sealed record PinShown(string Pin) : UxPlayEvent;
public sealed record ConnectionOpened(int OpenCount) : UxPlayEvent;
public sealed record ConnectionClosed(int OpenCount) : UxPlayEvent;
public sealed record ConnectionLost : UxPlayEvent;
public sealed record ClientRegistered(string DeviceId, string Name) : UxPlayEvent;
public sealed class UxPlayOutputParser { public IReadOnlyList<UxPlayEvent> Feed(string line); }
```
Metadata rule: the `Audio Metadata` header resets title/artist/album to null; each following `Title:`/`Artist:`/`Album:` line updates one field and emits a `TrackChanged` with the current three values. Lines starting `Sort ` are ignored. Unknown lines return an empty list.

- [ ] **Step 1: Write failing tests**

```csharp
[Fact] public void Pin() => Assert.Equal(new PinShown("4821"), Single(new UxPlayOutputParser().Feed("AUDISHARE PIN 4821")));
[Fact] public void AudioStart() => Assert.Equal(new AudioStarted("ALAC 44100/16/2"),
    Single(new UxPlayOutputParser().Feed("start audio connection, format ALAC 44100/16/2")));
[Fact] public void ConnOpenClose() {
    var p = new UxPlayOutputParser();
    Assert.Equal(new ConnectionOpened(1), Single(p.Feed("AUDISHARE CONN_OPEN 1")));
    Assert.Equal(new ConnectionClosed(0), Single(p.Feed("AUDISHARE CONN_CLOSE 0")));
}
[Fact] public void RegisteredNameWithSpaces() => Assert.Equal(new ClientRegistered("AA:BB:CC:DD:EE:FF", "Faris iPhone"),
    Single(new UxPlayOutputParser().Feed("AUDISHARE REGISTERED AA:BB:CC:DD:EE:FF Faris iPhone")));
[Fact] public void MetadataAccumulatesAndResets() {
    var p = new UxPlayOutputParser();
    p.Feed("====================Audio Metadata==================");
    Assert.Equal(new TrackChanged(null, null, "Adam - Single"), Single(p.Feed("Album: Adam - Single")));
    Assert.Empty(p.Feed("Sort Artist: Pamungkas"));
    p.Feed("Artist: Pamungkas");
    Assert.Equal(new TrackChanged("Adam", "Pamungkas", "Adam - Single"), Single(p.Feed("Title: Adam")));
    p.Feed("====================Audio Metadata==================");
    Assert.Equal(new TrackChanged("Next", null, null), Single(p.Feed("Title: Next")));
}
[Fact] public void LostConnection() => Assert.IsType<ConnectionLost>(
    Single(new UxPlayOutputParser().Feed("*** ERROR lost connection with client (network problem?)")));
[Fact] public void ProgressLinesIgnored() => Assert.Empty(new UxPlayOutputParser().Feed("audio progress (min:sec):   2:48; remaining:   1:56; track length 4:44"));
[Fact] public void FixtureSession() {
    var p = new UxPlayOutputParser();
    var events = File.ReadLines("Fixtures/uxplay-session.log").SelectMany(p.Feed).ToList();
    Assert.Single(events.OfType<PinShown>());               // only first pairing asks for PIN
    Assert.Contains(events, e => e is AudioStarted { Format: "ALAC 44100/16/2" });
    Assert.Contains(events, e => e is TrackChanged { Title: not null, Artist: not null });
    Assert.Contains(events, e => e is ConnectionClosed { OpenCount: 0 });
    Assert.Single(events.OfType<ConnectionLost>());
}
static UxPlayEvent Single(IReadOnlyList<UxPlayEvent> e) => Assert.Single(e);
```

- [ ] **Step 2: Run, expect FAIL** (`dotnet test`, types not defined). Delete the template test file.
- [ ] **Step 3: Implement `UxPlayOutputParser.Feed`** with `StartsWith` checks, `TrimEnd('\r')` on input.
- [ ] **Step 4: Run, expect PASS.**
- [ ] **Step 5: Commit** `feat: parse UxPlay output into events`

---

### Task 4: Playback state

**Files:**
- Create: `src/AudiShare/Playback/PlaybackState.cs`, `tests/AudiShare.Tests/PlaybackStateTests.cs`

**Interfaces:**
- Produces:
```csharp
namespace AudiShare.Playback;
public enum Transport { AirPlay, Bluetooth }
public sealed record NowPlaying(Transport Transport, string Device, string? Title, string? Artist);
public sealed class PlaybackState {
    public NowPlaying? Current { get; }          // most recently started source that is still active
    public string? PendingPin { get; }
    public event Action? Changed;                // raised on any change; callers marshal to UI thread
    public void SourceStarted(Transport t, string device);
    public void SourceStopped(Transport t);
    public void TrackChanged(Transport t, string? title, string? artist);
    public void PinShown(string pin);
    public void PinCleared();
}
```
At most one active entry per `Transport`. `SourceStarted` for an already-active transport moves it to newest and clears its track. Thread-safe with one lock (events come from process and WinRT threads).

- [ ] **Step 1: Write failing tests**

```csharp
[Fact] public void NewestWinsAndFallsBack() {           // Review Focus 5
    var s = new PlaybackState();
    s.SourceStarted(Transport.Bluetooth, "Pixel 8");
    s.SourceStarted(Transport.AirPlay, "AirPlay");
    Assert.Equal(Transport.AirPlay, s.Current!.Transport);
    s.SourceStopped(Transport.AirPlay);
    Assert.Equal(new NowPlaying(Transport.Bluetooth, "Pixel 8", null, null), s.Current);
    s.SourceStopped(Transport.Bluetooth);
    Assert.Null(s.Current);
}
[Fact] public void TrackForInactiveTransportIgnored() {
    var s = new PlaybackState();
    s.TrackChanged(Transport.AirPlay, "Adam", "Pamungkas");
    Assert.Null(s.Current);
}
[Fact] public void TrackUpdatesCurrent() {
    var s = new PlaybackState();
    s.SourceStarted(Transport.AirPlay, "AirPlay");
    s.TrackChanged(Transport.AirPlay, "Adam", "Pamungkas");
    Assert.Equal("Adam", s.Current!.Title);
}
[Fact] public void PinStaysUntilAudioStartsOrCleared() { // Review Focus 3
    var s = new PlaybackState();
    s.PinShown("4821");
    Assert.Equal("4821", s.PendingPin);
    s.SourceStarted(Transport.AirPlay, "AirPlay");
    Assert.Null(s.PendingPin);
    s.PinShown("1111"); s.PinCleared();
    Assert.Null(s.PendingPin);
}
[Fact] public void ChangedRaised() {
    var s = new PlaybackState(); var n = 0; s.Changed += () => n++;
    s.SourceStarted(Transport.AirPlay, "AirPlay"); s.PinShown("1234");
    Assert.Equal(2, n);
}
```

- [ ] **Step 2: Run, expect FAIL.**
- [ ] **Step 3: Implement** (an ordered list of active entries; `SourceStarted(AirPlay, …)` also clears `PendingPin`).
- [ ] **Step 4: Run, expect PASS.**
- [ ] **Step 5: Commit** `feat: playback state with newest-wins sources and pending PIN`

---

### Task 5: Paths, settings, UxPlay launch arguments/environment, restart policy

**Files:**
- Create: `src/AudiShare/AppPaths.cs`, `src/AudiShare/Settings.cs`, `src/AudiShare/AirPlay/UxPlayLaunch.cs`, `src/AudiShare/AirPlay/RestartPolicy.cs`, `tests/AudiShare.Tests/UxPlayLaunchTests.cs`

**Interfaces:**
- Produces:
```csharp
namespace AudiShare;
public static class AppPaths {
    public static string DataDir { get; }        // %LOCALAPPDATA%\AudiShare (created on first access)
    public static string SettingsFile => Path.Combine(DataDir, "settings.json");
    public static string RegisterFile => Path.Combine(DataDir, "uxplay.register");
    public static string KeyFile => Path.Combine(DataDir, "uxplay.pem");
    public static string GstRegistryFile => Path.Combine(DataDir, "gst-registry.bin");
    public static string LogFile => Path.Combine(DataDir, "logs", "audishare.log");
    public static string UxPlayExe { get; }      // env AUDISHARE_UXPLAY if set, else <AppContext.BaseDirectory>\uxplay\uxplay.exe
}
public sealed record Settings(string ReceiverName) {
    public static Settings Load(string path);    // missing/corrupt file -> new(SanitizeName(Environment.MachineName))
    public void Save(string path);
    public static string SanitizeName(string raw); // keep [A-Za-z0-9 _-], trim, collapse spaces, max 32 chars, empty -> "AudiShare"
}
namespace AudiShare.AirPlay;
public static class UxPlayLaunch {
    public static IReadOnlyList<string> BuildArguments(string receiverName, string registerFile, string keyFile);
    public static IReadOnlyDictionary<string, string> BuildEnvironment(string uxplayDir, string? currentPath, string gstRegistryFile);
}
public sealed class RestartPolicy {
    public RestartPolicy(int maxRestarts = 5, TimeSpan? window = null /*60 s*/, TimeSpan? delay = null /*2 s*/);
    public TimeSpan? OnUnexpectedExit(DateTime now);   // delay before restart, or null = give up
    public void Reset();                               // called after manual "Restart AirPlay"
}
```
`BuildEnvironment`: if `<uxplayDir>\lib\gstreamer-1.0` exists (packaged), set `PATH=<uxplayDir>;<currentPath>`, `GST_PLUGIN_PATH=<uxplayDir>\lib\gstreamer-1.0`, `GST_PLUGIN_SYSTEM_PATH_1_0=""`, `GST_PLUGIN_SCANNER=<uxplayDir>\libexec\gstreamer-1.0\gst-plugin-scanner.exe`, `GST_REGISTRY_1_0=<gstRegistryFile>`. Otherwise (dev run against `vendor/uxplay/build`) set only `PATH=C:\msys64\ucrt64\bin;<currentPath>`.

- [ ] **Step 1: Write failing tests**

```csharp
[Fact] public void Arguments() => Assert.Equal(
    new[] { "-n", "Ruang Tamu", "-nh", "-vs", "0", "-async", "-pin", "-reg", @"C:\d\uxplay.register", "-key", @"C:\d\uxplay.pem" },
    UxPlayLaunch.BuildArguments("Ruang Tamu", @"C:\d\uxplay.register", @"C:\d\uxplay.pem"));
[Theory]                                                    // Review Focus 4
[InlineData("Ruang Tamu ♪", "Ruang Tamu")]
[InlineData("  DESKTOP-AB12  ", "DESKTOP-AB12")]
[InlineData("♪♪♪", "AudiShare")]
[InlineData("a  b", "a b")]
public void SanitizeName(string raw, string expected) => Assert.Equal(expected, Settings.SanitizeName(raw));
[Fact] public void SanitizeNameMax32() => Assert.Equal(32, Settings.SanitizeName(new string('x', 50)).Length);
[Fact] public void PackagedEnvironment() {
    var dir = Directory.CreateTempSubdirectory().FullName;
    Directory.CreateDirectory(Path.Combine(dir, "lib", "gstreamer-1.0"));
    var env = UxPlayLaunch.BuildEnvironment(dir, @"C:\Windows", @"C:\d\gst.bin");
    Assert.Equal($@"{dir};C:\Windows", env["PATH"]);
    Assert.Equal("", env["GST_PLUGIN_SYSTEM_PATH_1_0"]);
    Assert.Equal(@"C:\d\gst.bin", env["GST_REGISTRY_1_0"]);
}
[Fact] public void DevEnvironment() {
    var env = UxPlayLaunch.BuildEnvironment(Directory.CreateTempSubdirectory().FullName, @"C:\Windows", @"C:\d\gst.bin");
    Assert.Equal(@"C:\msys64\ucrt64\bin;C:\Windows", env["PATH"]);
    Assert.False(env.ContainsKey("GST_PLUGIN_PATH"));
}
[Fact] public void GivesUpAfterFiveFastExits() {           // Review Focus 1
    var p = new RestartPolicy(); var t = new DateTime(2026, 12, 14, 12, 0, 0);
    for (var i = 0; i < 5; i++) Assert.Equal(TimeSpan.FromSeconds(2), p.OnUnexpectedExit(t.AddSeconds(i)));
    Assert.Null(p.OnUnexpectedExit(t.AddSeconds(5)));
}
[Fact] public void SlowExitsKeepRestarting() {
    var p = new RestartPolicy(); var t = new DateTime(2026, 12, 14, 12, 0, 0);
    for (var i = 0; i < 10; i++) Assert.NotNull(p.OnUnexpectedExit(t.AddMinutes(i * 2)));
}
[Fact] public void SettingsRoundTripAndCorruptFallback() {
    var f = Path.GetTempFileName();
    new Settings("Kamar").Save(f);
    Assert.Equal("Kamar", Settings.Load(f).ReceiverName);
    File.WriteAllText(f, "{not json");
    Assert.Equal(Settings.SanitizeName(Environment.MachineName), Settings.Load(f).ReceiverName);
}
```

- [ ] **Step 2: Run, expect FAIL.**
- [ ] **Step 3: Implement** (`System.Text.Json` for settings; `Regex` for sanitizing; restart policy keeps exit timestamps inside the window).
- [ ] **Step 4: Run, expect PASS.**
- [ ] **Step 5: Commit** `feat: settings, UxPlay launch config and restart policy`

---

### Task 6: UxPlay receiver supervisor and pairing register

**Files:**
- Create: `src/AudiShare/AirPlay/UxPlayReceiver.cs`, `src/AudiShare/AirPlay/PairingRegister.cs`, `src/AudiShare/Log.cs`, `tests/AudiShare.Tests/PairingRegisterTests.cs`

**Interfaces:**
- Consumes: `UxPlayOutputParser`, `PlaybackState`, `UxPlayLaunch`, `RestartPolicy`, `AppPaths`, `Settings` (Tasks 3 to 5).
- Produces:
```csharp
namespace AudiShare;
public static class Log { public static void Info(string msg); public static void Error(string msg, Exception? ex = null); } // appends to AppPaths.LogFile, one timestamped line each
namespace AudiShare.AirPlay;
public sealed record RegisteredClient(string DeviceId, string Name, string RegisteredAt);
public static class PairingRegister {
    public static IReadOnlyList<RegisteredClient> Read(string path);   // missing file -> empty
    public static void Remove(string path, string deviceId);
}
public sealed class UxPlayReceiver : IDisposable {
    public UxPlayReceiver(PlaybackState state, Func<Settings> settings);
    public void Start();
    public void Restart();                     // manual: resets RestartPolicy
    public string? FatalError { get; }         // set when RestartPolicy gives up
    public event Action? FatalErrorChanged;
    public void Dispose();                     // kills uxplay.exe process tree
}
```
Register line format (from UxPlay source): `<client_pk>,<YYYY-MM-DD HH:MM:SS>,<device_id>,<name>`; split with a limit of 4 so commas in names survive.
Event mapping: `PinShown` -> `state.PinShown`; `AudioStarted` -> `state.SourceStarted(AirPlay, "AirPlay")`; `TrackChanged` -> `state.TrackChanged(AirPlay, title, artist)`; `ConnectionClosed{OpenCount:0}` and `ConnectionLost` -> `state.SourceStopped(AirPlay)` + `state.PinCleared()`. Every raw line also goes to `Log.Info` (except `audio progress` lines).

- [ ] **Step 1: Write failing register tests**

```csharp
[Fact] public void ReadAndRemove() {
    var f = Path.GetTempFileName();
    File.WriteAllLines(f, new[] {
        "PK1,2026-12-14 17:50:01,AA:AA:AA:AA:AA:AA,Faris iPhone",
        "PK2,2026-12-14 18:00:00,BB:BB:BB:BB:BB:BB,Guest, Phone" });
    var all = PairingRegister.Read(f);
    Assert.Equal(new RegisteredClient("BB:BB:BB:BB:BB:BB", "Guest, Phone", "2026-12-14 18:00:00"), all[1]);
    PairingRegister.Remove(f, "AA:AA:AA:AA:AA:AA");
    Assert.Equal("BB:BB:BB:BB:BB:BB", Assert.Single(PairingRegister.Read(f)).DeviceId);
}
[Fact] public void MissingFileIsEmpty() => Assert.Empty(PairingRegister.Read(@"C:\nope\none.register"));
```

- [ ] **Step 2: Run, expect FAIL.** **Step 3: Implement `PairingRegister`.** **Step 4: Run, expect PASS.**

- [ ] **Step 5: Implement `UxPlayReceiver`**

`ProcessStartInfo` with `ArgumentList` (no manual quoting), `CreateNoWindow`, redirected stdout and stderr (both read line by line into the parser), `StandardOutputEncoding = UTF8`, environment from `BuildEnvironment`. On `Start()`, first kill any running `uxplay.exe` whose `MainModule.FileName` equals `AppPaths.UxPlayExe` (leftover from a crashed tray app holding the ports). On unexpected exit ask `RestartPolicy`; on `null` set `FatalError` to the last stderr line or "UxPlay keeps exiting, see log". `Dispose` uses `Kill(entireProcessTree: true)`.

- [ ] **Step 6: Manual verify (dev run)**

Temporary `Main`: create state, `Log` state changes to console, start receiver with `AUDISHARE_UXPLAY=<repo>\vendor\uxplay\build\uxplay.exe`. Owner: connect iPhone (registered, so no PIN), play, skip, stop.
Expected: console shows AirPlay started, track title/artist changes, then stopped. Kill `uxplay.exe` in Task Manager: it comes back within about 2 s. Run a second `uxplay.exe` by hand on the same name/ports first, then start the app: the leftover is killed and the app's receiver starts.

- [ ] **Step 7: Commit** `feat: supervise uxplay.exe and manage pairing register`

---

### Task 7: Bluetooth receiver

**Files:**
- Create: `src/AudiShare/Bluetooth/BluetoothReceiver.cs`

**Interfaces:**
- Consumes: `PlaybackState` (Task 4), `Log` (Task 6).
- Produces:
```csharp
namespace AudiShare.Bluetooth;
public sealed record BluetoothDevice(string Id, string Name, bool Connected);
public sealed class BluetoothReceiver : IDisposable {
    public BluetoothReceiver(PlaybackState state);
    public void Start();                                  // DeviceWatcher on AudioPlaybackConnection.GetDeviceSelector()
    public IReadOnlyList<BluetoothDevice> Devices { get; }
    public event Action? DevicesChanged;
    public Task<bool> ConnectAsync(string id);            // OpenAsync; false + Log on failure status
    public void Disconnect(string id);                    // dispose that connection, then recreate + StartAsync so it stays ready
    public void Dispose();
}
```
On watcher `Added`: `AudioPlaybackConnection.TryCreateFromId`, `StartAsync`, keep the object in a dictionary (it must stay alive), subscribe `StateChanged`: `Opened` -> `state.SourceStarted(Bluetooth, name)`, `Closed` -> `state.SourceStopped(Bluetooth)`. On `Removed`: dispose and drop.

No unit tests: it is a thin wrapper over hardware APIs; verified manually.

- [ ] **Step 1: Implement `BluetoothReceiver`.**

- [ ] **Step 2: Manual verify with iPhone and an Android phone (owner)**

Pair each phone once in Windows Bluetooth settings. Run the dev app. Check, and write each answer into the spec's "Bluetooth fallback" section:
1. With the app only having called `StartAsync`, picking the PC in the phone's Bluetooth menu plays audio (the spec's "always ready" goal). If not, `ConnectAsync` from the tray is the documented path and the spec says so.
2. Console shows Bluetooth started/stopped with the right device name.
3. Turning Bluetooth off on the phone mid-track produces "stopped", and turning it on again lets it reconnect without restarting the app.

- [ ] **Step 3: Commit** `feat: Bluetooth audio receiver via AudioPlaybackConnection`

---

### Task 8: Bluetooth track info (Windows media session path)

**Files:**
- Create: `src/AudiShare/Bluetooth/MediaSessionWatcher.cs`
- Modify: `docs/superpowers/specs/2026-12-14-audishare-design.md` (record the finding)

**Interfaces:**
- Consumes: `PlaybackState`, `Log`.
- Produces: `public sealed class MediaSessionWatcher : IDisposable { public MediaSessionWatcher(PlaybackState state); public Task StartAsync(); }` — calls `state.TrackChanged(Transport.Bluetooth, title, artist)` from the matching session's media properties.

- [ ] **Step 1: Find out what Windows exposes**

Implement `StartAsync` first as a probe: `GlobalSystemMediaTransportControlsSessionManager.RequestAsync()`, on `SessionsChanged` and each session's `MediaPropertiesChanged` log `SourceAppUserModelId`, title, artist. Owner plays music on the iPhone over Bluetooth, then on Android.
Expected: either a session appears for the phone (note its `SourceAppUserModelId` pattern) or none does.

- [ ] **Step 2a: If a session appears**, filter on the observed `SourceAppUserModelId` pattern and forward title/artist to the state only while a Bluetooth source is active. Manual verify: tray state shows the phone's track and updates on skip.

- [ ] **Step 2b: If no session appears**, keep the watcher out of `Program.cs`, record "Windows does not expose Bluetooth track info; AMS over BLE needed" in the spec, and report back to the owner. The AMS fallback is a separate follow-up plan, not part of this task.

- [ ] **Step 3: Commit** `feat: Bluetooth track info from Windows media sessions` (or `docs: record Bluetooth metadata finding`)

---

### Task 9: Tray app, autostart, single instance

**Files:**
- Create: `src/AudiShare/TrayApp.cs`, `src/AudiShare/Autostart.cs`
- Modify: `src/AudiShare/Program.cs`

**Interfaces:**
- Consumes: everything above.
- Produces:
```csharp
namespace AudiShare;
public static class Autostart {
    public static bool IsEnabled { get; }       // HKCU\Software\Microsoft\Windows\CurrentVersion\Run, value "AudiShare"
    public static void Set(bool enabled);       // value = "\"<Environment.ProcessPath>\""
    public static void RepairPathIfMoved();     // enabled but pointing elsewhere (folder copied/moved) -> rewrite
}
public sealed class TrayApp : ApplicationContext { public TrayApp(PlaybackState s, UxPlayReceiver a, BluetoothReceiver b, Func<Settings> get, Action<Settings> save); }
```

`Program.Main`: named mutex `Local\AudiShare.SingleInstance`; if already owned, exit silently. Enable autostart on first run (no settings file yet). Call `RepairPathIfMoved()`. Wire state, receivers, watcher, `Application.Run(new TrayApp(...))`. Global exception handler logs via `Log.Error`.

Tray behavior (wording and icon art are the builder's call):
- Tooltip and first menu line: idle / `AirPlay: <title> – <artist>` / `Bluetooth: <device>` (+ track if known). Max tooltip 127 chars.
- On `PinShown`: balloon/toast "PIN for <receiver name>: 4821", and a bold menu line `PIN: 4821` while `PendingPin` is set.
- Bluetooth submenu: `Devices` with a check for connected ones; click toggles `ConnectAsync`/`Disconnect`.
- `Paired AirPlay devices` submenu from `PairingRegister.Read`; click asks for confirmation, then `Remove` + `UxPlayReceiver.Restart()`.
- `Rename speaker…`: small input dialog, saves `Settings.SanitizeName(input)`, restarts UxPlay.
- `Start with Windows` (checkable), `Restart AirPlay`, `Open log`, `Quit` (disposes receivers, which kills uxplay.exe).
- When `FatalError` is set: tray shows a warning icon and the error text as the first menu line.
- If no AirPlay connection has happened 2 minutes after the first start on a PC, show one hint: "Not visible on iPhone? Allow uxplay.exe for Private networks in Windows Firewall." (once per PC, remembered in settings).
- All UI updates marshal to the UI thread (`SynchronizationContext` captured in the constructor).

- [ ] **Step 1: Implement `Autostart`, `TrayApp`, `Program`.**

- [ ] **Step 2: Manual checklist (owner + iPhone)**

Run the dev build. Expected:
1. Tray icon appears; starting the exe a second time adds no second icon.
2. A device that is not registered asks for a PIN; the toast and the menu both show it; turn on Focus Assist and repeat with a removed device: the menu still shows the PIN.
3. Playing shows title and artist; stopping returns to idle.
4. Removing the iPhone from `Paired AirPlay devices` makes the next connection ask for the PIN again.
5. Rename to `Kamar Faris`: the iPhone list shows the new name within about 10 s.
6. Sign out and back in: app starts by itself.
7. Quit: no `uxplay.exe` left in Task Manager.

- [ ] **Step 3: Commit** `feat: tray app with PIN display, devices, rename and autostart`

---

### Task 10: Portable package

**Files:**
- Create: `scripts/package.sh`

**Interfaces:**
- Consumes: `scripts/build-uxplay.sh` (Task 1), the app project.
- Produces: `dist/AudiShare/` with `AudiShare.exe` (self-contained publish) and `uxplay/` containing `uxplay.exe`, its DLLs, `lib/gstreamer-1.0/*.dll`, `libexec/gstreamer-1.0/gst-plugin-scanner.exe` (layout matches `UxPlayLaunch.BuildEnvironment`).

- [ ] **Step 1: Write `scripts/package.sh`** (MSYS2 UCRT64)

1. Run `build-uxplay.sh`.
2. `"/c/Program Files/dotnet/dotnet.exe" publish src/AudiShare -c Release -r win-x64 --self-contained -o dist/AudiShare`.
3. Copy `uxplay.exe`, all of `/ucrt64/lib/gstreamer-1.0/*.dll`, and `/ucrt64/libexec/gstreamer-1.0/gst-plugin-scanner.exe` into the layout above. `# ponytail: copies every installed GStreamer plugin (large folder); trim to the plugins UxPlay loads if size matters`.
4. Collect DLL dependencies: run `ntldd -R` on `uxplay.exe`, the scanner and every plugin; keep only resolved paths under `/ucrt64/bin`; copy them, deduplicated, into `dist/AudiShare/uxplay/`.
5. Print the folder size.

- [ ] **Step 2: Verify without MSYS2 on PATH**

Quit the dev app. Run from PowerShell: `$env:PATH='C:\Windows\System32;C:\Windows'; Remove-Item Env:AUDISHARE_UXPLAY -ErrorAction SilentlyContinue; & .\dist\AudiShare\AudiShare.exe`
Expected: Windows Firewall prompts for the new `uxplay.exe` path (allow Private); the iPhone sees the speaker and plays lossless (log line `start audio connection, format ALAC 44100/16/2`); the log shows no `missing plugin` / `could not load` GStreamer errors. Check `Process Explorer` or `listdlls`-style inspection if unsure that no DLL loads from `C:\msys64`.

- [ ] **Step 3: Verify on a second PC (owner)**

Copy `dist/AudiShare` to another Windows PC (no MSYS2, no .NET), run `AudiShare.exe`. Expected: its own hostname appears on the iPhone as a separate speaker; PIN pairing works; both PCs can be picked one at a time.

- [ ] **Step 4: Commit** `build: portable package script`
