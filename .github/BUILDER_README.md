<div align="center">

# 🦊 OrangeFox Recovery Builder

**Build OrangeFox Recovery for the Xiaomi *miatoll* family on GitHub Actions.**

[![Build](https://img.shields.io/badge/build-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](../../actions/workflows/orangefox-miatoll.yml)
[![OrangeFox](https://img.shields.io/badge/OrangeFox-R12.x%20fox__16.0-C8102E)](https://orangefox.tech)
[![Android](https://img.shields.io/badge/Android-16%20(bp2a)-3DDC84?logo=android&logoColor=white)](https://source.android.com)
[![Device](https://img.shields.io/badge/device-miatoll-FF6900?logo=xiaomi&logoColor=white)](https://github.com/One4Lots/device_xiaomi_miatoll)
[![License](https://img.shields.io/badge/license-GPLv3-blue)](https://www.gnu.org/licenses/gpl-3.0)

</div>

---

## 📖 What this is

A self-contained CI/CD pipeline that syncs the official OrangeFox `fox_16.0` manifest,
drops in the [miatoll device tree](https://github.com/One4Lots/device_xiaomi_miatoll),
compiles a recovery image, and publishes it as a **GitHub Release**, a **workflow
artifact**, and a **Telegram post** — fully unattended.

| | |
|---|---|
| **Workflow** | [`.github/workflows/orangefox-miatoll.yml`](.github/workflows/orangefox-miatoll.yml) |
| **Device tree** | `https://github.com/One4Lots/device_xiaomi_miatoll.git` — branch `fox_16.0` *(default)* |
| **Manifest** | `https://gitlab.com/OrangeFox/Manifest.git` — branch `fox_16.0` |
| **Lunch target** | `twrp_miatoll-bp2a-eng` |
| **Default output** | `recoveryimage` → `OrangeFox-*.img` + `OrangeFox-*.zip` |
| **Default channel** | `Beta` — community/testing build |

### Supported devices

All five `miatoll` variants are covered by one build — they share the same recovery:

| Codename | Model |
|---|---|
| `curtana` | Redmi Note 9S |
| `excalibur` | Redmi Note 9 Pro (India) |
| `joyeuse` | Redmi Note 9 Pro (Global) |
| `gram` | POCO M2 Pro |
| `miatoll` | Redmi Note 9 Pro Max |

---

## 🚀 Quick start

1. **Fork or clone** this repository.
2. Add the two secrets (only needed for Telegram — see [Secrets](#-secrets)).
3. Go to **Actions → OrangeFox Recovery (miatoll · fox_16.0) → Run workflow**.
4. Leave every default as-is and press **Run workflow**.

That's it. A cold run takes roughly **2–3 hours** on a standard runner; a warm run
(with `reuse_source_cache`) skips the sync and saves ~15 minutes.

### Getting the file

| Where | What | Retention |
|---|---|---|
| **GitHub Release** | `.img`, `.zip`, `.sha256`, release notes | permanent |
| **Actions artifact** | same files, zipped | 30 days |
| **Telegram** | status post + the `.zip` if ≤ 50 MB | chat history |

---

## 🔐 Secrets

`Settings → Secrets and variables → Actions → New repository secret`

| Secret | Required for | How to get it |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Telegram delivery | [@BotFather](https://t.me/BotFather) → `/newbot` |
| `TELEGRAM_CHAT_ID` | Telegram delivery | Send `/start` to your bot, then `https://api.telegram.org/bot<TOKEN>/getUpdates` → `chat.id` |

**Optional variable** (Settings → Variables, not secrets): `OF_MAINTAINER` — the name
shown in *Recovery → Settings → About*. Defaults to the repository owner.

> **Telegram is optional.** If both secrets are missing, every Telegram step logs
> `::notice::` and exits `0`. The build, artifacts, and release still work.
>
> **Repository permission:** *Settings → Actions → General → Workflow permissions* must
> be **Read and write**, otherwise the release step fails with
> `Resource not accessible by integration`.

---

## 🎛️ Inputs

All inputs have sane defaults; you normally touch none of them.

| Input | Default | Notes |
|---|---|---|
| `device_tree_repo` | `https://github.com/One4Lots/device_xiaomi_miatoll.git` | Point at a fork to build someone else's tree. |
| `device_tree_branch` | `fox_16.0` | Device tree branch. |
| `device_codename` | `miatoll` | Must match `device/xiaomi/<codename>`. |
| `manifest_branch` | `fox_16.0` | OrangeFox manifest branch. |
| `build_target` | `recoveryimage` | `recoveryimage` = the 128 MB `recovery` partition (correct for miatoll). `bootimage` = legacy boot slot. |
| `lunch_variant` | `bp2a` | Android 16 release config (`twrp_miatoll-bp2a-eng`). |
| `trim_manifest` | `reference-only` | See [Manifest trimming](#-manifest-trimming--storage). |
| `reuse_source_cache` | `false` | Reuse the cached source tree and skip `repo sync`. |
| `strip_repo_metadata` | `true` | Delete `.repo` after sync to reclaim several GB. |
| `fox_build_type` | `Beta` | `Beta` / `Unofficial` / `Stable`. Non-Stable builds are published as **pre-releases**. |
| `fox_default_language` | `en` | `TW_DEFAULT_LANGUAGE`. |
| `allow_missing_dependencies` | `true` | `ALLOW_MISSING_DEPENDENCIES`. |
| `clean_build` | `false` | Wipe `out/` before compiling. |
| `swap_size_gb` | `15` | Swap file size (OOM guard). |
| `make_jobs` | `0` | `0` = `$(nproc --all)`. |
| `runner_label` | `ubuntu-24.04` | `ubuntu-22.04` as fallback. |
| `upload_release` | `true` | Publish a GitHub Release. |
| `send_telegram` | `true` | Telegram post + `.zip`. |

---

## 🧪 Beta vs Stable — which should I pick?

OrangeFox branches the UI on `FOX_BUILD_TYPE`; this pipeline maps it to release channels:

| `fox_build_type` | Use it when | Release | Telegram |
|---|---|---|---|
| **`Beta`** *(default)* | You want a **community test build**. Matches non-maintainer builds, since it makes no maintainer claim. | pre-release | 🧪 Channel: Beta |
| `Unofficial` | Same as Beta, but you want the label to say "Unofficial". | pre-release | 🧪 Channel: Unofficial |
| `Stable` | A maintainer is signing off. Enables `OF_DONT_KEEP_LOG_HISTORY` via `fox_miatoll.mk`. | latest release | 🏅 Channel: Stable |

Beta is the default **on purpose**: it is the honest label for a build produced by
someone who is not the device maintainer, and it never claims to be a Stable release.

---

## 🧠 Manifest trimming & storage

The `fox_16.0` manifest is **already layered and already minimal** — its own
`remove-minimal.xml` strips 602 projects (989 declared → ~411 active). There is no
"full" vs "minimal" pair to choose from upstream. This workflow adds a *second*
reduction layer through `.repo/local_manifests/`, which is the supported way to close
projects out of an upstream manifest (`repo` loads local manifests last, so these win).

| `trim_manifest` | Removes | Active projects |
|---|---|---|
| `none` | nothing | ~411 |
| **`reference-only`** *(default)* | `device/xiaomi/mondrian`, `device/xiaomi/sm84xx-common` — OrangeFox's own POCO F5 bring-up trees, useless for `atoll` and among the biggest checkouts | **~403** |
| `aggressive` | the above **+** `ttyd`, `libwebsockets`, `libuv`, `json-c`, `rclone`, `fox-go`, `fox-ndk`, `fox-cargo` | ~402 |

> `prebuilts/fox-rust` is **kept even in `aggressive`** on purpose:
> `external/foxcli` (the Rust `fox` CLI that `bootable/recovery` requires) links
> against it. Trimming it fails the build with a missing-module error.

The trim is **verified, not assumed**: a gate asserts 13 required projects exist,
confirms the trimmed paths are gone, and walks every `<include>` chain to print a
`declared · removed · active` audit into the log and job summary.

### Cold vs warm builds — the storage question, answered

Manual runner cleanup and a cached source tree solve **different** problems:

| | Where | Wins | Limit |
|---|---|---|---|
| **Manual cleanup** | runner root disk | ~25–35 GB per run; mandatory, nothing else fits otherwise | Repeats every run |
| **Source cache** | Actions cache (outside the runner) | Skips the 12–15 min `repo sync`; a warm run starts compiling almost immediately | ~1–3 GB cached; only saves time, not space |
| **Artifacts** | GitHub artifact storage | Keeps the `.img`/`.zip` after the job ends | Do not help the build at all |

**Recommendation:** keep the cleanup **always on** (it already leaves only the bare
minimum — Android SDK, .NET, Haskell, CodeQL, JVM, mono, browsers and cloud CLIs are all
removed), and turn on `reuse_source_cache` once you build regularly. Artifacts are how you
*keep* results, not how you make room for them.

---

## 🔧 How the pipeline works

```
A  Reclaim disk → pick disk → 15 GB swap → deps → checkout → restore source cache
B  Metadata (release version, tag, commit, timings)
C  repo init --depth=1 (fox_16.0) → local_manifests trim → repo sync (3 tries)
   → verify 13 required projects + audit → strip .repo → install device tree
   → validate FBEv2 prebuilts → lunch twrp_miatoll-bp2a-eng
D  mka -j$(nproc) adbd recoveryimage          (tee → build.log)
E  Package → SHA-256 → release notes
F  upload-artifact → GitHub Release → Telegram post → Telegram .zip
G  on failure: Telegram log tail → log artifact → job summary
```

Notable safeguards, each of which exists because of a real failure mode:

- **UTF-8 locale is mandatory.** Android 16's soong aborts on `LC_ALL=C`, which makes
  `lunch` reject *every* combo. This workflow pins `C.UTF-8`, verifies it with
  `locale -a`, and probes soong *before* lunch so a broken soong reports itself.
- **`repo` version warning is silenced properly.** Installing only a downloaded launcher
  file makes repo compare it against `.repo/repo` and warn *"A new version of repo is
  available"* forever. This clones `git-repo`, installs from the same branch it pins with
  `--repo-rev main`, so the two are identical by construction.
- **`lunch` is never silenced** — its output is the diagnostic.
- **Git LFS pointers are rejected** for the prebuilt kernel, the failure mode that
  otherwise ships a recovery that cannot boot.
- **Swap has a headroom guard**: a 35 GB tree + slack is reserved *first*, so a tight disk
  reduces the swap file (with a warning) instead of filling the disk.
- **Device tree Magisk pin** (`~/Magisk/Magisk-v30.7.zip`) is unset in CI when absent, so
  the prebuilt-Magisk addon is skipped rather than failing the build.

---

## 📲 Flashing

```bash
# 1. verify the download
sha256sum -c OrangeFox-*.img.sha256

# 2. clean install via fastboot
adb reboot bootloader
fastboot flash recovery OrangeFox-*.img
fastboot reboot recovery
```

Or flash the `.zip` from an existing recovery (**Install → select zip**).

> **miatoll is dynamic A-only** — there is one `recovery` partition and no A/B slots. Do
> not flash the image to `boot` unless you know exactly why (`build_target=bootimage`).

### First boot checklist

- [ ] Recovery reaches the OrangeFox splash and the UI responds
- [ ] Touch works across the whole panel
- [ ] `Mount` shows internal storage (`data/media`)
- [ ] `/data` decrypts with your current PIN/pattern (FBEv2)
- [ ] A backup to internal or external SD completes

**No warranty.** Keep a full backup; you flash at your own risk.

---

## 🩺 Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `LC_ALL was set to "C", but it must be a UTF-8 locale` | The build shell is not UTF-8. Keep `LANG`/`LC_ALL` at `C.UTF-8`; never add `LC_ALL=C`. |
| `No miatoll lunch combo resolved` | Almost always the locale line above. Otherwise the tree is missing from `device/xiaomi/miatoll`, or `AndroidProducts.mk` doesn't register it — the diagnostics block prints both. |
| `repo: warning: ... A new version of repo is available` | Means only a loose launcher file was installed. This workflow installs from the cloned `git-repo` base and pins `--repo-rev main`; don't replace `/usr/local/bin/repo` with a bare download. |
| `repo sync failed 3x` | Real manifest/network error — deliberately not ignored. Re-run; check GitLab status. |
| `Manifest is missing required projects: …` | Trim went too far. Re-run with `trim_manifest=reference-only`. |
| `FBEv2 split prebuilt layout requires …/dtbo` | `prebuilt/fbev2/` needs `Image.gz` **+** `dtbo` **+** `dtb` together. |
| `No space left on device` | Lower `make_jobs`, keep cleanup on, check the job summary's storage block. |
| OOM-killed `soong_build`/`ninja` | Swap didn't activate (the step fails early when so) or `make_jobs` exceeds RAM — try `make_jobs: 4`. |
| `Resource not accessible by integration` | Repository workflow permissions are read-only — see [Secrets](#-secrets). |
| Telegram silent | Secrets unset (`::notice::` in the log), wrong `TELEGRAM_CHAT_ID`, or the bot was never started. |
| `.zip` not delivered to Telegram | Over 50 MB Bot API limit — by design it posts the release link instead. |

---

## 📁 Repository layout

```
.github/
├── workflows/
│   └── orangefox-miatoll.yml   # the pipeline (single source of truth)
└── ORANGEFOX_CI.md             # long-form engineering notes
README.md                       # this file
```

The device tree lives in its own repository and is pulled at build time — this repo
contains **only** the automation.

---

## 🔒 Pinned actions

| Action | Pin | Runtime |
|---|---|---|
| `actions/checkout` | `v7` | node24 |
| `actions/cache` | `v6.1.0` | node24 |
| `actions/upload-artifact` | `v7` | node24 |
| `softprops/action-gh-release` | `v3` | node24 |

Self-hosted runners with agent < 2.327.1 can't run node24 actions: downgrade
`upload-artifact` to `v4` and `action-gh-release` to `v2` there.

---

## 🙏 Credits & license

- [OrangeFox Recovery Project](https://orangefox.tech) — recovery and vendor trees (GPLv3)
- [TeamWin Recovery Project](https://twrp.me) — the base recovery
- [miatoll device tree](https://github.com/One4Lots/device_xiaomi_miatoll) — device config
- Android Open Source Project — the build system

OrangeFox Recovery is **GPLv3**. Sources are the linked manifest, the OrangeFox
vendor/recovery trees, and the device tree above.
