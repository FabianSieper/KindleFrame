# AGENTS.md — orientation for a fresh agent

You are picking up this project from the repo alone. This file tells you the
current state, what to read first, the hard technical rules, and what must
never happen.

## Reading order

1. `README.md` — goal + architecture
2. This file
3. `SETUP.md` — deployment on a fresh Kindle (the executable manual)
4. `TROUBLESHOOTING.md` — failure cases, field analysis, final verdicts
5. `docs/01`–`docs/05` — hardware, jailbreak, eips constraints, n8n, build
6. `n8n/README.md` — workflow wiring + placeholder table
7. `artifacts/` — the deployable files (sanitized)

## Current state (as of 30.09.2026)

- **v10 deployed on the card** (30.09; refresh.sh only — the `dash` binary
  is UNCHANGED, still the 30.09 pin below; the card's pre-v10 binary copy
  is kept on the card as `dash.bak-prev`, and the v9 script as
  `refresh.sh.bak-v9`). `artifacts/refresh.sh` (v10) is the live script:
  10 s tick, download every 300 s, **`eips -c` clear before every
  NEW-image render (anti-ghosting, killer switch `CLEAR_ON_NEW=0`)**,
  render only on image change, wake-gap guard (>120 s), fb-snapshot-diff
  Auto-Restore (≤3×/h, 60 s cooldown), killer switch `AUTO_RESTORE=0`.
  The new file runs from the user's next reboot (~ds re-entry).
- Pinned `dash` binary: `artifacts/binaries/dash` — 5,177,496 B, SHA-256
  `9894cf2d…` (Go 1.23.12, static ARM, `-trimpath` — 30.09 rebuild, no
  build-host paths). Source: `src/kindle-dash/`. **Card file updated 30.09**
  (rename-swap; the pre-update 5,243,032 B / `b0736ae4…` copy stays on the
  card as `dash.bak-prev`); the running loop hot-re-stages on size change or
  picks it up at the next reboot — the staged size shows up in the logs after
  the user's reboot.
- Open items:
  - User reboot + verification (covers the S2 binary redeploy and the v10
    clear in one go): re-enter `~ds`; on the first NEW-image load the
    screen should clear briefly and then show a ghost-free image;
    `refresh.log` should log `clear rc=0`; the staged binary should be the
    pin (5,177,496 B / `9894cf2d…`). Round 6 (boot image holds + 30 s
    auto-restore) rides along the same observation. Visual effect of `-c`
    on this device: [unverified — v10 first use].
  - The wake code path in `refresh.sh` **never fired** in the field
    (0 wake lines in all logs) — documented in `TROUBLESHOOTING.md`
    ("Wake-Kriterium"), v9 verdict is FINAL as-is.
  - n8n-side grayscale conversion is optional and blocked on an n8n API key
    (401). The card-side grayscale pipeline in `dash` covers it meanwhile.

## Hard technical rules (all artifact-verified)

- eips renders reliably only with **8-bit grayscale (IHDR color type 0) +
  exactly one IDAT chunk** — this is the verified-safe output spec
  (a reliability heuristic, not a proven complete parser description).
  Details and failure modes: `docs/03`.
- `eips -b` is a no-op on this device; never build logic on it.
- t180 transform (`rotate: 90` + horizontal flip = 90° CW + h-flip) is the
  console correction; reference images in `artifacts/images/`.
- Go toolchain cap: **≤ 1.23** (Go 1.24+ requires Linux kernel ≥ 3.2; the KV
  kernel is 3.0.35). Build command + rebuild/trimpath caveat: `docs/05`.
- No exec from `/mnt/us` (noexec mount) — `refresh.sh` stages `dash` to
  `/tmp/dash`. Never run the SD copy directly.
- No free terminal on the device: all interaction via MRPI (`;log mrpi`,
  `;log runme`) and files on `/mnt/us/` (via the USB mount).

## Prohibitions

- **No PII anywhere in the repo** — that includes personal names, account
  addresses, serial numbers, and **LAN IPs / private hostnames/domains**.
  Use the `REPLACE_WITH_*` placeholder convention (standard: `docs/04`
  §"Sanitizing (bei Workflow-Exports)").
- All paths in repo files are relative (repo-relative or `~`-relative);
  device-internal paths (`/mnt/us/`, `/tmp`, `/usr/sbin/eips`) and standard
  mounts (`/Volumes/Kindle`) are the only exceptions.
- No large binaries or raw dumps (the `kf_fb/` raw dumps stay out for size;
  their conclusions are documented in `docs/03`).
- Don't break the live card: the card runs the pinned files; deploy changes
  deliberately per `SETUP.md`.
- No git on the device.
- Never present unverified results as verified — mark findings `[verified]`
  (artifact/log evidence) or `[assumption]`.

## Repo map

| Path | Content |
|---|---|
| `SETUP.md` | Step-by-step deployment on a fresh Kindle |
| `TROUBLESHOOTING.md` | Failure cases, field analysis, final verdicts |
| `docs/01`–`05` | Hardware / jailbreak / eips / n8n / build |
| `src/kindle-dash/` | Go source for `dash` (flat layout, Go ≤ 1.23) |
| `artifacts/` | Deploy-ready sanitized files: `refresh.sh` (v9), `binaries/dash` (pinned), `RUNME.sh` (reboot test script), `logs/` (field logs, anonymized), `images/` (test/reference PNGs) |
| `n8n/` | Sanitized workflow export + `code/t180-n8n.js` (gold transform; sandbox PASS, never live) |

## History note

A cleanup commit (`25595a2`, 30.09) removed all personal information from
main. Every deleted file, and the full pre-cleanup history, remains
reachable in branch `archive/downloads-working-2026-09-30`. **Do not copy
from that branch without re-sanitizing** — it contains raw PII.