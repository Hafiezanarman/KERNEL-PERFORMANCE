# Changelog

## v1.0.6 - 2026-12-06

### WebUI

- Redesign the WebUI as a restrained system dashboard: solid surfaces, clear
  typography, tabular telemetry values and a compact header/tab bar. Telemetry,
  actions and unavailable-interface states are unchanged.

## v1.0.5 - 2026-12-06

### WebUI

- Fix the KernelSU WebUI transport. `ksu.exec` now receives a global callback
  name, which is the API KernelSU and WebUI X actually implement, instead of a
  JavaScript function. The Dashboard no longer waits for the 30 s bridge
  timeout, and managers that only expose the synchronous `exec(cmd)` overload
  fall back to it automatically.
- Replace the Dashboard banner with the updated CJ7 artwork. The asset is a real
  PNG at `webroot/assets/banner.png` and is still served locally.

## v1.0.4 - 2026-12-06

### WebUI

- Add the CJ7 banner to the top of the Dashboard, served locally from
  `webroot/assets/banner.png`. The image is a normal WebUI asset and is included
  in the module ZIP.

## v1.0.3 - 2026-12-06

### Game apps

- Add a **Game Apps** tab to the WebUI with a manual, device-stored list of game
  package names. Add and remove entries; nothing is guessed or installed.
- Add an optional foreground guard (`GAME_AUTO_PROFILE=1`): when a listed game
  comes to the foreground the module applies the **gaming** profile and restores
  the previous profile when it leaves. If foreground detection is unavailable on
  the device, the list still works as a record.
- A reboot during an active game session restores the profile saved before the
  game instead of leaving gaming applied permanently.

## v1.0.2 - 2026-12-05

### Community

- Add a YouTube subscribe button to the WebUI header and About page
  (`@CJ7xGAM1NG`, opened with YouTube's `sub_confirmation=1` prompt).
- Open the channel once after each module install/update. The installer queues
  a marker that the first boot consumes; `YOUTUBE_AUTO_OPEN=0` (WebUI →
  Advanced) disables it. If Android blocks the launch, the URL is saved to
  `/data/local/tmp/cj7_youtube_url.txt`.
- YouTube login itself cannot be automated; the module only opens the channel
  so the user can subscribe with one tap.

## v1.0.1 - 2026-12-05

### Updates

- Point `updateJson`, `support` and the WebUI project link at the
  `Hafiezanarman/KERNEL-PERFORMANCE` repository.
- Add `tools/release.py`: bumps the version, regenerates `update.json`, builds,
  verifies, commits the OTA metadata, creates the release and uploads the ZIP.
- `build.sh` now fails when `module.prop`, `update.json` and the ZIP disagree on
  version, versionCode or the release asset name.

## v1.0.0 - 2026-12-05

Initial release.

### Engine

- Runtime capability detection for CPU clusters, governors, GPU devfreq/KGSL,
  memory/PSI/ZRAM/LMK, scheduler tunables, top-app uclamp, block I/O devices,
  thermal zones and cooling devices.
- Five profiles: Balanced, Performance, Gaming, Battery and Default.
  Default restores the exact values captured before the first write.
- Transactional writes: a failed or rejected node write rolls the whole profile
  back to the pre-apply snapshot.
- Persistent backups survive module updates and are archived per boot.
- Thermal guard honours the vendor thermal framework: it applies conservative
  frequency ceilings above the configured limit and never disables, stops or
  masks thermal services.
- Manual WebUI overrides are layered over the active profile and kept across
  `apply_current` and thermal resumes; switching profiles clears them.
- Bootloop protection disables automatic profile application after more than
  three incomplete boots.

### WebUI

- Liquid Glass AMOLED-purple interface with 13 sections: Dashboard, CPU, GPU,
  RAM, Kernel Info, Scheduler, I/O, Thermal, Profiles, Advanced, Logs,
  Restore Defaults and About.
- Every control maps to a real `bin/cj7` API action. Unsupported kernel
  interfaces are reported as unavailable and the control is disabled.
- Transports: KernelSU, MMRL/WebUI-X root shell bridges, plus a token-protected
  localhost `busybox httpd` CGI fallback.
- Base64url-encoded API payloads avoid shell quoting problems.
- Live polling is throttled and stops while the page is hidden or a control is
  being edited; logs poll separately.
- Telemetry generation uses shell builtins on the hot path, so a full status
  scan takes ~1.2 s instead of ~9 s on the test device.
- Profile names and descriptions are returned without the literal quotes used
  in the profile config files.

### Safety

- No system partition payloads.
- No fake controls, mock telemetry or hardcoded device paths.
- Uninstall restores captured originals before removing runtime state.
- The local WebUI server binds to `127.0.0.1` only and requires a random token.

### Compatibility

- Magisk, KernelSU and APatch module installation.
- Android 12 (API 31) and newer, ARM64.
- Tested on Android 17 / MediaTek MT6899 / Mali as a read-only capability and
  telemetry target; write paths were exercised against a synthetic kernel
  fixture. See `TESTING.md` for the exact tested/untested matrix.
