# lineage_iflytek_ud710

科大讯飞展讯 UD710 平台学习机（Android 9）的 LineageOS 设备树，按硬件批次分为两个分支。

[English](README.md) | 简体中文

| 分支 | 来源 | 适用机型 |
| --- | --- | --- |
| `chip1` | T10 FOTA | 零售版 T10、T20；课堂版 C8 全系 |
| `chip2` | A10 FOTA | 零售版 S 系列、P 系列（P30 5G 除外）、Q 系列（Q10 除外） |

Chip0 机型（X3 Pro 除外）可以直接启动 Android 11-13 的 GSI，因此不提供设备树。

## 用法

按机型把对应分支克隆到设备树路径：

```bash
# chip1 -> device/sprd/ud710_2h10
git clone -b chip1 https://github.com/KawaiiSparkle/lineage_iflytek_ud710 device/sprd/ud710_2h10

# chip2 -> device/sprd/tx20
git clone -b chip2 https://github.com/KawaiiSparkle/lineage_iflytek_ud710 device/sprd/tx20
```

之后按 LineageOS 的常规流程构建：

```bash
source build/envsetup.sh
lunch lineage_ud710_2h10-userdebug    # 或 lineage_tx20-userdebug
mka systemimage
```

设备树由 [aospdtgen](https://github.com/sebaubuntu-python/aospdtgen) 根据
[dumpyara](https://github.com/AndroidDumps/dumpyara) 导出的镜像生成。

## 状态

仍在开发中，并非列表中的每台机型都已验证。欢迎提 Issue 和 PR。

内核和 U-Boot 源码：[iflytek/Kernel_OpenSource](https://github.com/iflytek/Kernel_OpenSource)。

## 许可证

Apache-2.0（见各文件头部的 SPDX 标识）。
