# KERNEL PERFORMANCE

A hardware-aware kernel tuning module for Magisk, KernelSU and APatch, with a
Liquid Glass AMOLED-purple WebUI.

`cj7_kernel_performance` never assumes a SoC, kernel version or sysfs layout.
At boot it scans the interfaces the running kernel actually exposes, applies a
conservative reversible profile, and leaves anything it cannot prove safe
untouched. It never disables, stops or masks vendor thermal protection.

- **Module ID:** `cj7_kernel_performance`
- **Version:** `v1.0.4` (`versionCode 10004`)
- **Author:** CJ7xGAMING
- **License:** MIT
- **YouTube:** [`@CJ7xGAM1NG`](https://www.youtube.com/@CJ7xGAM1NG?sub_confirmation=1) — opened once after each install/update unless `YOUTUBE_AUTO_OPEN=0`.

---

## Requirements

- Magisk, KernelSU or APatch.
- Android 12 (API 31) or newer.
- ARM64 device.
- A kernel with standard cpufreq and/or devfreq sysfs nodes for the features you
  want to use. Interfaces that are missing are reported as unavailable instead
  of being faked.

The module was developed against an Android 17 / MediaTek MT6899 / Mali device.
Read-only detection and telemetry were verified on that device; write paths were
verified against a synthetic kernel fixture. The full tested/untested matrix is
in [`TESTING.md`](TESTING.md).

---

## Installation

1. Install the ZIP in Magisk, KernelSU or APatch.
2. Reboot once so `post-fs-data.sh` and the late-start `service.sh` run.
3. Open the module WebUI:
   - Magisk: module **Action** button.
   - KernelSU / MMRL / WebUI-X: the module **Open** button.
   - If the manager has no WebUI transport, use **Advanced → Start local WebUI**
     or run `su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 webui open'`.

The installer:
- verifies the architecture and Android API level,
- creates `/data/adb/cj7_kernel_performance` for persistent state,
- preserves an existing runtime configuration on update,
- runs a read-only capability probe,
- does **not** write any kernel tunable during installation.

---

## Profiles

| Profile | Behaviour |
| --- | --- |
| **Balanced** | Stock-like daily use. Keeps the vendor CPU/GPU/VM policy and applies only a conservative storage read-ahead and I/O scheduler preference. |
| **Performance** | Selects a supported responsive CPU governor, raises CPU/GPU floors modestly, enables input boost when a real node exists, and uses cache-friendly VM values. |
| **Gaming** | Higher CPU/GPU floors, foreground-first top-app uclamp, larger read-ahead, and a queue scheduler preference. Thermal limits are always respected. |
| **Battery** | Caps CPU/GPU frequency windows, disables input boost, lowers read-ahead and uses a more conservative VM policy. |
| **Default** | Restores the exact values captured before the first module write. |

Before applying a non-default profile the engine restores the original snapshot
first, so values from the previous profile cannot linger. If any write fails
verification, the whole profile is rolled back.

### Thermal behaviour

- Default limit: **95 °C**, resume: **85 °C** (configurable).
- Above the limit, an aggressive profile is deferred and conservative CPU/GPU
  ceilings are applied. Vendor thermal throttling stays in control.
- A lightweight daemon re-applies the requested profile after the device cools
  down. It only manages the module's own sysfs writes.
- Temperatures in millidegrees, tenths and degrees are normalised; sentinel
  values such as `-274000` are ignored.

### Bootloop protection

Each `post-fs-data` run increments a boot counter; a completed boot resets it.
After more than three incomplete boots, automatic profile application is
disabled (`state/auto_disabled`) until the user re-enables it. The module does
not modify boot images.

---

## WebUI

14 real sections: **Dashboard, CPU, GPU, RAM, Kernel Info, Scheduler, I/O,
Thermal, Profiles, Game Apps, Advanced, Logs, Restore Defaults, About**.

Every visible control calls a real `bin/cj7` action. If an interface is absent,
the UI labels it unavailable and disables the control; it does not display a
fake value or a decorative switch.

The Dashboard opens with the module banner (`webroot/assets/banner.png`). Replace
that file with another image using the same filename, or update the path in
`webroot/app.js`. It is served as a normal WebUI asset and does not require a
rebuild of the engine.

Transports, in order:

1. **KernelSU** `window.ksu.exec`
2. **MMRL / WebUI-X** root shell bridges
3. **Local server** `busybox httpd` on `127.0.0.1` with a random per-session
   token and a CGI bridge (`webroot/cgi-bin/api`)

The local server is on-demand and stops with `cj7 webui stop`. It is not
started automatically at boot.

### Game apps

The **Game Apps** tab keeps a manual list of Android package names. Add the
exact package name (for example `com.mojang.minecraftpe`) and press **Add game**;
remove entries from the same list. Nothing is guessed or installed by the
module.

With `GAME_AUTO_PROFILE=1` (the default) the guard checks the current foreground
activity on every daemon tick. When a listed package comes to the foreground it
applies the **gaming** profile and remembers the profile that was active before.
When the game leaves, that previous profile is restored. Switching profiles
manually pauses the automatic switch until the listed game leaves the
foreground. The list is stored in
`/data/adb/cj7_kernel_performance/state/game_apps.list` and survives reboots and
module updates.

If the running Android build does not expose the foreground activity through
`dumpsys`, no automatic switch happens; the list still works as a record.

### Manual controls and overrides

Changes made from the CPU/GPU/I/O/VM/Scheduler tabs are written immediately and
stored in `overrides.conf`. `apply_current` and thermal resumes keep those
overrides. Selecting a profile from the Profiles tab clears them so the profile
is applied cleanly.

---

## Command line

The `bin/cj7` CLI is available on the device:

```sh
su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 status'
su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 detect'
su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 apply gaming'
su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 apply default'
su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 logs 100'
su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 daemon status'
su -c '/data/adb/modules/cj7_kernel_performance/bin/cj7 webui start'
```

Commands: `status`, `apply`, `restore`, `detect`, `logs`, `daemon`, `webui`,
`api`, `api_b64`, `cgi`, `post-fs-data`, `boot`, `uninstall`, `version`,
`help`.

`status` prints one JSON document containing device, CPU, GPU, memory, I/O,
scheduler, thermal, profile, config and capability data. Missing metrics are
`null` or `false`, never invented.

---

## Runtime layout

```
/data/adb/cj7_kernel_performance/
├── config.conf              # survives module updates
├── overrides.conf           # manual WebUI overrides
├── caps/                    # detected capabilities
├── backup/                  # original values, archived per boot
├── state/                   # profile, thermal fallback, boot attempts, server
└── logs/cj7.log             # rotating log
```

The module directory itself contains no system payload; the `system/` directory
is intentionally empty. Runtime state is outside the module so updating or
removing the module package does not silently erase your settings.

### Configuration

`config/default.conf` documents every key. Important values:

| Key | Default | Meaning |
| --- | --- | --- |
| `PROFILE` | `balanced` | Last selected profile |
| `AUTO_APPLY` | `1` | Re-apply the saved profile at boot |
| `ENABLE_CPU` / `ENABLE_GPU` | `1` | Per-subsystem switches |
| `ENABLE_CPU_FREQ` / `ENABLE_GPU_FREQ` | `1` | Allow frequency window changes |
| `ENABLE_THERMAL_FALLBACK` | `1` | Conservative cooling instead of ignoring heat |
| `THERMAL_LIMIT_C` / `THERMAL_RESUME_C` | `95` / `85` | Thermal thresholds |
| `MONITOR_INTERVAL` | `30` | Daemon polling interval (seconds) |
| `UI_REFRESH_MS` | `2500` | WebUI polling interval |
| `LOG_LEVEL` | `info` | `info` or `debug` |
| `GAME_AUTO_PROFILE` | `1` | Apply **gaming** while a package in the Game Apps list is in the foreground |
| `YOUTUBE_AUTO_OPEN` | `1` | Open the CJ7xGAM1NG channel once after install/update |

Overrides such as `CPU_GOVERNOR_OVERRIDE`, `GPU_GOVERNOR_OVERRIDE`,
`READ_AHEAD_OVERRIDE`, `TOP_APP_UCLAMP_MIN` and the VM overrides can be left
empty. Invalid values are rejected by the API and at boot.

---

## Safety model

- **Detection first.** Governor and scheduler names are only written when the
  kernel advertises them.
- **Verify every write.** A read-back mismatch is treated as a failure.
- **Transactional rollback.** The pre-apply snapshot is restored if any part of
  a profile fails.
- **Boot snapshot.** Original values are captured once per boot before the
  first write.
- **No thermal bypass.** The module never writes `mode=disabled`, never stops
  thermal services and never masks temperature sensors.
- **No fake features.** If there is no GPU, no thermal zone or no writable
  core-control node, the UI says so.
- **Safe uninstall.** `uninstall.sh` restores captured originals, stops helper
  processes and removes runtime state. If restore fails, state is kept for
  inspection.

### Conflict notice

If `cj7_game_engine` is installed, both modules may back up and restore
overlapping CPU/GPU nodes. The installer and WebUI warn about this. Use one
tuning profile at a time to avoid two engines fighting over the same floors.

---

## Build and test

```sh
sh build.sh                 # -> dist/CJ7-KERNEL-PERFORMANCE-v1.0.4.zip
sh tests/run_tests.sh       # offline suite (276 checks)
sh tests/live_webui_test.sh # real httpd + CGI over loopback (needs su)
```

The builder uses Python 3 (`zipfile`) because the `zip` binary is often absent
on Android. It verifies the archive, required paths and executable modes.

The offline suite creates a synthetic `/sys`, `/proc` and `/dev`, then drives
the real CLI/API/CGI/boot/uninstall paths. The live test starts the actual
`busybox httpd` server, checks static assets, token enforcement, JSON responses
and real profile writes over loopback. See [`TESTING.md`](TESTING.md).

---

## Release and OTA updates

Magisk, KernelSU and APatch read `updateJson` from `module.prop` and show an
update when the remote `versionCode` in `update.json` is **higher** than the
installed one. Three URLs must be publicly reachable:

| Where | Must point at |
| --- | --- |
| `module.prop` → `updateJson` | raw `update.json` on the default branch |
| `update.json` → `zipUrl` | the release ZIP asset (same filename as `dist/`) |
| `update.json` → `changelog` | raw `changelog.md` |

Bump, build, verify and publish in one command:

```sh
# 1. add a "## v1.0.1" section to changelog.md first
# 2. publish (needs a token with Contents: Read and write):
GITHUB_TOKEN=github_pat_xxx python3 tools/release.py v1.0.1

# local-only check: bumps and builds, publishes nothing
python3 tools/release.py v1.0.1 --dry-run
```

The release helper keeps `module.prop`, `update.json`, the runtime version
strings and the release filename in sync, commits and pushes the release tree,
creates the GitHub release, uploads the ZIP and then verifies that both public
URLs answer. `build.sh` refuses to build when the version metadata disagrees,
and the token is read from the environment only.

Verify manually after publishing:

```sh
curl -fsSL https://raw.githubusercontent.com/Hafiezanarman/KERNEL-PERFORMANCE/main/update.json
curl -fsSI https://github.com/Hafiezanarman/KERNEL-PERFORMANCE/releases/download/v1.0.1/CJ7-KERNEL-PERFORMANCE-v1.0.2.zip
```

Managers check for updates roughly once a day, so a new release can take up to
24 hours to appear in the Magisk app; reopening the Modules page forces a
check. Never publish with an unchanged `versionCode` — clients will not see it.

---

## Uninstall

Use the manager's uninstall action. `uninstall.sh` runs `bin/cj7 uninstall`,
which:

1. stops the WebUI server and thermal daemon,
2. restores every captured original value,
3. writes a final log to `/data/local/tmp/cj7_kernel_performance_uninstall.log`,
4. removes `/data/adb/cj7_kernel_performance`.

If a node cannot be restored, the runtime directory is kept so the log can be
inspected.

---

## Troubleshooting

**The WebUI says "No root shell bridge is available".**
The manager does not expose a JavaScript bridge. Open the local server from
**Advanced**, or run `cj7 webui open` in a root shell.

**A control is disabled.**
The kernel does not expose that interface, or the node is read-only. Read
`cj7 status` / **Kernel Info** for the exact reason.

**Nothing changes after boot.**
Check `cj7 logs 100`. Bootloop protection may have disabled automatic apply, or
the selected profile may have been deferred because the device was above the
thermal limit.

**I want the device exactly as it was.**
Apply **Default** (or run `cj7 apply default`). This restores the values
captured at the start of the current boot.

---

## Credits

Engine, installer, WebUI and documentation by CJ7xGAMING.

Built for the CJ7xGAMING device family, but deliberately vendor-neutral.
