# Device tree for Redmi miatoll devices (codenamed _curtana/excalibur/joyeuse/gram_)


## Device specifications

| Device                  | Redmi miatoll (Note 9S/Pro/Pro Max/POCO M2 Pro)             |
| ----------------------- | :---------------------------------------------------------- |
| SoC                     | Qualcomm SM7125 Snapdragon 720G                             |
| CPU                     | Octa-core (2x2.3 GHz Kryo 465 Gold & 6x1.8 GHz Kryo 465 Silver) |
| GPU                     | Adreno 618                                                  |
| Memory                  | 4GB / 6GB RAM                                               |
| Shipped Android version | 10 (MIUI 11)                                                |
| Storage                 | 64/128GB                                                    |
| MicroSD                 | MicroSDXC                                                   |
| Battery                 | Non-removable Li-Po 5020 mAh                                |
| Display                 | 1080 x 2400 pixels, 20:9 ratio, 6.67 inches, IPS LCD (~395 ppi density)                              |

## Device image

![Redmi Note 9S](https://camo.githubusercontent.com/ffd6c3fbdcb8e4cc6ed9ad884b32a9d5009d307a8bae29e760019f8457e8fcf5/68747470733a2f2f63646e2d66696c65732e6b696d6f76696c2e636f6d2f64656661756c742f303030342f33362f7468756d625f3333353731385f64656661756c745f6269672e6a706567 "Redmi Note 9S")

---
## Kernels
- [FBE v1](https://github.com/Klozz/android_kernel_xiaomi_sm6250)

- [FBE v2](https://github.com/RiteshSahany/kernel_xiaomi_sm6250.git)

## Build on OrangeFox fox_16.0

From the root of a synced `fox_16.0` source tree, with this device tree at `device/xiaomi/miatoll`:

```bash
export FOX_BUILD_DEVICE=miatoll
source build/envsetup.sh
lunch twrp_miatoll-bp2a-eng
mka recoveryimage
```

`bp2a` is the Android 16 release config used by fox_16.0 builds. The explicit `FOX_BUILD_DEVICE` export lets this tree's `vendorsetup.sh` set its FBEv2 build variables. This target is specific to fox_16.0; don't reuse a fox_14.0 lunch string.

### FBEv2 prebuilt kernel files

For separate FBEv2 kernel outputs, place all three files in `prebuilt/fbev2/`:

| File | Expected contents |
| --- | --- |
| `Image.gz` | Gzip-compressed ARM64 kernel image |
| `dtbo` | Your prebuilt Android DTBO image (renamed from `dtbo.img`) |
| `dtb` | Your prebuilt DTB image (renamed from `dtb.img`) |

The device config selects this split layout when `Image.gz` exists, passes `dtbo` as the prebuilt recovery DTBO, and passes `dtb` directly to `mkbootimg` without renaming or rebuilding its contents. Both `dtbo` and `dtb` must be present with `Image.gz`; a missing file produces a clear make error instead of silently mixing old and new kernel artifacts. If `Image.gz` is absent, the original layout remains supported: `Image.gz-dtb`, `dtbo.img`, and raw `*.dtb` files under `prebuilt/fbev2/dtbs/`. Do not place a prebuilt DTB image in the legacy `dtbs/` directory, which concatenates raw `*.dtb` files.

---
## Copyright notice
 ```
  /*
  *  Copyright (C) 2020-2026 The OrangeFox Recovery Project
  *
  * This program is free software: you can redistribute it and/or modify
  * it under the terms of the GNU General Public License as published by
  * the Free Software Foundation, either version 3 of the License, or
  * (at your option) any later version.
  *
  * This program is distributed in the hope that it will be useful,
  * but WITHOUT ANY WARRANTY; without even the implied warranty of
  * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  * GNU General Public License for more details.
  *
  * You should have received a copy of the GNU General Public License
  * along with this program.  If not, see <http://www.gnu.org/licenses/>.
  *
  */
  ```
