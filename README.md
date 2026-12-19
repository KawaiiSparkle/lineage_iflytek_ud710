# lineage_iflytek_ud710

LineageOS device trees for iFLYTEK learning tablets with the UNISOC UD710 platform
(Android 9). The trees are split into per-batch branches.

English | [简体中文](README.zh-CN.md)

| Branch | Derived from | Devices |
| --- | --- | --- |
| `chip1` | T10 FOTA | Retail T10, T20; classroom C8 series |
| `chip2` | A10 FOTA | Retail S series, P series (except P30 5G), Q series (except Q10) |

Chip0 devices boot Android 11-13 GSIs directly (X3 Pro excepted), so they have no tree here.

## Usage

Clone the branch for your device into the matching device path:

```bash
# chip1 -> device/sprd/ud710_2h10
git clone -b chip1 https://github.com/KawaiiSparkle/lineage_iflytek_ud710 device/sprd/ud710_2h10

# chip2 -> device/sprd/tx20
git clone -b chip2 https://github.com/KawaiiSparkle/lineage_iflytek_ud710 device/sprd/tx20
```

Then build with your LineageOS tree as usual:

```bash
source build/envsetup.sh
lunch lineage_ud710_2h10-userdebug    # or lineage_tx20-userdebug
mka systemimage
```

The trees were generated with [aospdtgen](https://github.com/sebaubuntu-python/aospdtgen)
from dumps made with [dumpyara](https://github.com/AndroidDumps/dumpyara).

## Status

Work in progress. Not every listed device has been tested. Issues and pull requests
are welcome.

Kernel and U-Boot sources: [iflytek/Kernel_OpenSource](https://github.com/iflytek/Kernel_OpenSource).

## License

Apache-2.0 (see the SPDX headers in each file).
