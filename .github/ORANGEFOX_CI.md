# OrangeFox Recovery `fox_16.0` — CI/CD setup guide (miatoll)

Build **OrangeFox Recovery R12.x (Android 16 / `fox_16.0`)** for
**Redmi Note 9S / 9 Pro / 9 Pro Max / POCO M2 Pro** (`curtana`, `excalibur`,
`joyeuse`, `gram`, `miatoll`) entirely on GitHub Actions, from this device tree.

| | |
|---|---|
| Workflow | [`.github/workflows/orangefox-miatoll.yml`](workflows/orangefox-miatoll.yml) |
| Manifest | `https://gitlab.com/OrangeFox/Manifest.git` — branch `fox_16.0` |
| Lunch target | `twrp_miatoll-bp2a-eng` (`twrp_<device>-<release>-<variant>`; `bp2a` = Android 16) |
| Default target | `recoveryimage` — 128 MB dedicated `recovery` partition, dynamic A-only, boot header v2 |
| Variant | `FOX_VARIANT=FBEv2` · prebuilts `prebuilt/fbev2/{Image.gz,dtbo,dtb}` |

---

## 0. Locale — the failure that hides behind "no lunch combo"

Android 16's soong **aborts** if the shell locale is not UTF-8:

```
build/soong/ui/build/config.go: LC_ALL was set to "C", but it must be a UTF-8 locale
```

When that happens `build_build_var_cache` fails, so `lunch` rejects **every** combo and the
run dies with `No <device> lunch combo resolved`. The device tree is usually fine — the
locale is the problem.

`export LC_ALL=C` is an AOSP 7/8-era host workaround (it dodged a crash in the prebuilt
`flex-2.5.39`) and it is **wrong** for Android 16. This workflow therefore:

- sets `LANG=C.UTF-8` / `LC_ALL=C.UTF-8` at workflow level, never `C`;
- re-checks with `locale -a` in the dependency step and falls back to `en_US.UTF-8`;
- runs `build/soong/soong_ui.bash --dumpvar-mode` **before** calling lunch, so a broken
  soong prints its own message instead of a misleading lunch error;
- never silences `lunch` — its output is the diagnostic.

If you see the fatal locale line in a log, that is the cause, not the manifest.

---

## 1. Secrets & repository settings

`Settings → Secrets and variables → Actions`

| Name | Kind | Needed for | Notes |
|---|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Secret | Telegram | From [@BotFather](https://t.me/BotFather). |
| `TELEGRAM_CHAT_ID` | Secret | Telegram | Numeric chat id. Send `/start` to the bot first, or the API returns 400. |
| `OF_MAINTAINER` | Variable (optional) | Build identity | Shown in *Settings → About*. Defaults to the repo owner. |

**Repository settings**
1. *Actions → General → Workflow permissions* → **Read and write**. The workflow requests
   `contents: write`; if the repo policy is read-only the release step fails with
   `Resource not accessible by integration`.
2. Nothing else — no PAT, no deploy key, no hardcoded secrets anywhere in the YAML.

Missing Telegram secrets are **never** fatal: those steps log `::notice::` and exit 0.

---

## 2. Inputs

| Input | Default | Purpose |
|---|---|---|
| `device_tree_repo` | *(empty)* | Empty = use **this** repo's checkout (works for private repos). Set an `https://…git` URL to build a fork. |
| `device_tree_branch` | `fox_16.0` | Branch used when `device_tree_repo` is set. |
| `device_codename` | `miatoll` | Must match `device/xiaomi/<codename>` / `out/target/product/<codename>`. |
| `manifest_branch` | `fox_16.0` | OrangeFox manifest branch. |
| `build_target` | `recoveryimage` | `recoveryimage` = 128 MB `recovery` partition (recommended). `bootimage` = legacy `boot` slot. |
| `lunch_variant` | `bp2a` | Release config in the lunch combo. |
| `trim_manifest` | `reference-only` | `none` / `reference-only` / `aggressive` — see §3. |
| `strip_repo_metadata` | `true` | Delete `.repo` after sync (reclaims ~4–8 GB; `mka` does not need it). |
| `fox_build_type` | `Unofficial` | `FOX_BUILD_TYPE`. |
| `fox_default_language` | `en` | `TW_DEFAULT_LANGUAGE`. |
| `allow_missing_dependencies` | `true` | `ALLOW_MISSING_DEPENDENCIES`. |
| `clean_build` | `false` | Wipe `out/` before compiling. |
| `swap_size_gb` | `15` | Swap file size (see the headroom guard in §4). |
| `make_jobs` | `0` | `0` = `$(nproc --all)`. |
| `runner_label` | `ubuntu-24.04` | `ubuntu-22.04` as fallback. |
| `upload_release` | `true` | Publish a GitHub Release. |
| `send_telegram` | `true` | Status post + `.zip` delivery. |

---

## 3. How the manifest is kept minimal

This is the part that decides whether the build fits on a runner.

**The official manifest is already layered, and it is already trimmed:**

```
.repo/manifests/default.xml         989 projects (AOSP 16 release)
        └── twrp-default.xml        OrangeFox/TWRP forks — replaces AOSP ones
                └── fox.xml         OrangeFox extras + *reference device trees*
                        └── remove-minimal.xml   removes 602 unused projects
```

Measured against the real `fox_16.0` manifest: **1037 declared → 411 active projects**.
There is no "full" vs "minimal" pair upstream to choose from — `remove-minimal.xml` *is*
the minimal path, and the workflow always uses it.

What the workflow adds is a second reduction layer, via
`.repo/local_manifests/00-ci-trim.xml` — the supported way to close projects out of an
upstream manifest. `repo` loads local manifests **last**, so these `<remove-project>`
entries win over every included file.

| Profile | Removes | Active projects | Use when |
|---|---|---|---|
| `none` | nothing | 411 | Debugging a manifest regression. |
| `reference-only` **(default, recommended)** | `device/xiaomi/mondrian`, `device/xiaomi/sm84xx-common` | **403** | Normal builds. These are OrangeFox's *own* bring-up trees for a POCO F5 — irrelevant to `atoll`, and among the largest checkouts in the manifest. |
| `aggressive` | the above **+** `external/ttyd`, `external/libwebsockets`, `external/libuv`, `external/json-c`, `external/rclone`, `prebuilts/fox-go`, `prebuilts/fox-ndk`, `external/fox-cargo` | 402 | When you need every last MB. |

> `prebuilts/fox-rust` is **deliberately kept even in `aggressive`**: `external/foxcli`
> (the Rust `fox` CLI required by `bootable/recovery`) builds against it. Trimming it
> would fail the build with a missing-module error.
>
> Start with `reference-only`. Use `aggressive` only if storage is still tight; if soong
> reports a missing module, drop back — the workflow prints exactly that advice.

**The trim is verified, not assumed.** The *Verify the tree is complete and actually
minimal* step:
1. asserts 13 required projects exist (`build/make`, `bootable/recovery`, `vendor/recovery`,
   `vendor/twrp/config/common.mk`, `device/qcom/twrp-common`, `external/foxcli`,
   `external/rust/android-crates-io`, `bash`, `libncurses`, `ntfs-3g`, `tools-lineage`, …)
   and **fails the job** if one is missing;
2. asserts the trimmed paths are really gone;
3. walks every `<include>` chain plus the local manifests and prints a project audit
   (declared / removed / active) into the log and job summary.

Other storage wins: `repo init --depth=1` (shallow), `--no-clone-bundle --no-tags`,
`.repo` removal after sync, `ccache` capped at 2 GB, and `compression-level: 0` on
artifact upload (the zip/img are already compressed).

---

## 4. Storage & swap

The standard runner guarantees only ~14 GB on `/`, with a separate, much larger disk at
`/mnt`. The first step therefore:

1. **Reclaims space** — stops `systemd-oomd`/docker, prunes container storage, deletes
   Android SDK (~12 GB), hostedtoolcache/CodeQL (~8.5 GB), Haskell (~5.5 GB), .NET,
   Swift, LLVM, JVM, mono, browsers, cloud CLIs; purges heavyweight apt packages it can
   find; clears caches, `/usr/share/doc`, `/usr/share/man`, locales, and the apt index.
   Every path is existence-guarded, so image changes cannot break the job.
2. **Measures** `/` and `/mnt` and places the source tree on the roomiest filesystem.
3. **Allocates the swap file** — with a headroom guard. A 35 GB tree plus `out/` must
   survive, so if the disk cannot host `tree + swap + slack` the step **reduces the swap
   size and says so** rather than filling the disk:
   > `::warning::Reducing swap 15 GB → 8 GB to keep 35 GB of build headroom.`
4. Tunes `vm.swappiness=10`, `vm.vfs_cache_pressure=50`, dirty ratios `15`/`5`,
   `vm.overcommit_memory=1`.
5. **Verifies** `SwapTotal` in `/proc/meminfo` covers ≥95 % of the requested size and
   fails immediately otherwise — before an hour is spent building.

**Reality check on runner size.** With deep cleanup a GitHub-hosted runner has roughly
30–40 GB usable and ~7 GB RAM. A trimmed `fox_16.0` + `out/` fits, but the build leans on
swap and takes hours. A **larger runner (4 vCPU / 16 GB / 150 GB)** is the single biggest
quality-of-life upgrade: no swap pressure, roughly half the wall time. Set
`runner_label` accordingly; nothing else changes.

---

## 5. Pipeline

```
A  Reclaim disk → layout/swap → deps → checkout tree → ccache
B  Metadata (release string, tag, SHA, timings)
C  repo init --depth=1 fox_16.0 → local_manifests trim → repo sync (3 tries)
   → verify required projects + audit → strip .repo → install device tree
   → validate FBEv2 prebuilts → lunch twrp_miatoll-bp2a-eng
D  mka -j$(nproc) adbd <target>            (tee → build.log)
E  Package → SHA-256 → release notes
F  upload-artifact → GitHub Release → Telegram post → Telegram .zip
G  failure: Telegram log tail → log artifact → job summary
```

Failure handling choices worth knowing:
- `repo sync` uses `--fail-fast` and retries three times; the third attempt drops `-c`
  as the most tolerant form. After that it **fails** — a broken project must not yield a
  half-synced tree.
- `PIPESTATUS` is read with errexit temporarily disabled, so `mka`'s exit code reaches
  GitHub instead of being swallowed by `tee`.
- The build runs with `oom_score_adj=250` so the kernel prefers killing anything else.
- **Git LFS pointers are detected and rejected** for the prebuilt kernel files — the
  failure mode that otherwise ships a recovery that cannot boot.
- `lunch` tries four combos and only accepts one where `TARGET_DEVICE=miatoll`.

---

## 6. Outputs

| File | Purpose |
|---|---|
| `OrangeFox-<rel>-<type>-miatoll.zip` | Installer (Recovery → Install). Uploaded when produced. |
| `OrangeFox-<rel>-<type>-miatoll.img` | Raw image → `fastboot flash recovery`. |
| `*.sha256`, `SHA256SUMS.txt` | Verifiable with `sha256sum -c`. |

- **Actions artifact** `orangefox-miatoll-fox16-<YYYYmmdd-HHMM>` — 30 days.
- **GitHub Release** tag `fox16-miatoll-<YYYYmmdd-HHMM>-<treesha>`, notes include device
  specs, build info, checksum table, install steps and a first-boot checklist.
- **Telegram**: a formatted report (device, base, target, tree, trim profile, duration,
  SHA-256, release link, flash command) plus the `.zip` when it is ≤ 50 MiB; above that
  it posts the release link instead of failing.

---

## 7. Flashing

```bash
sha256sum -c OrangeFox-R12.0-Unofficial-miatoll.img.sha256

adb reboot bootloader
fastboot flash recovery OrangeFox-R12.0-Unofficial-miatoll.img
fastboot reboot recovery
```

Or flash the `.zip` from an existing recovery. Then confirm `/data` decryption with your
PIN/pattern — that is the one behaviour that depends on the ROM you are running (FBEv2,
metadata encryption).

---

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `repo sync` fails 3× | Real manifest/network error — intentionally not ignored. Re-run; check GitLab status. |
| `LC_ALL was set to "C", but it must be a UTF-8 locale` | The build shell is not UTF-8. This workflow pins `C.UTF-8`; never re-add `LC_ALL=C`. See §0. |
| `No <device> lunch combo resolved` | Almost always the locale line above. Otherwise the tree is not in `device/xiaomi/<device>`, or `AndroidProducts.mk` does not register the product — the diagnostics block prints both. |
| `Manifest is missing required projects: …` | Trim went too far. Re-run with `trim_manifest=reference-only`. |
| `missing module … foxcli` / soong module error with `aggressive` | `prebuilts/fox-rust` was trimmed by a custom local manifest — keep it, or use `reference-only`. |
| `FBEv2 split prebuilt layout requires …/dtbo` | `prebuilt/fbev2/` needs `Image.gz` **+** `dtbo` **+** `dtb` together. |
| `No space left on device` | Lower `make_jobs`; keep `strip_repo_metadata=true`; check the job summary's storage block. |
| OOM-killed `soong_build`/`ninja` | Swap did not activate (the step fails early when so) or `make_jobs` exceeds RAM — try `make_jobs: 4`. |
| `Resource not accessible by integration` | Repo workflow permissions are read-only — §1. |
| Telegram silent | Secrets unset (look for `::notice::`), wrong `TELEGRAM_CHAT_ID`, or bot never started. |
| `.zip` missing from Telegram | Over 50 MiB — by design it posts the release link. |

---

## 9. Pinned actions

| Action | Pin | Runtime |
|---|---|---|
| `actions/checkout` | `v7` | node24 |
| `actions/cache` | `v6.1.0` | node24 |
| `actions/upload-artifact` | `v7` | node24 |
| `softprops/action-gh-release` | `v3` | node24 |

Self-hosted runners with agent < 2.327.1 cannot run the node24 actions — downgrade
`upload-artifact` to `v4` and `action-gh-release` to `v2` in that case.
