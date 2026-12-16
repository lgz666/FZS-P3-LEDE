# FZS 5GCPE P3 LEDE 在线编译

设备：FZS 5GCPE P3（MediaTek MT7981 / filogic）。
固件源：https://github.com/coolsnowwolf/lede 的 `master`，每次运行时重新拉取。
设备配置：`fzs_5gcpe-p3`。
预装：LuCI、简体中文语言包、Argon 主题。

## 自动编译

- Push 到 `main` 自动触发。
- Actions 页面可手动点 `Run workflow`。
- 每月 1 日 00:00 UTC 定时触发。
- 固件 Artifact 保留 30 天；失败日志保留 7 天。

## 下载固件

打开仓库的 Actions，进入最新成功的 `Build LEDE firmware for FZS 5GCPE P3`，下载 `LEDE-FZS-5GCPE-P3-<run>`。
目标文件：`openwrt-mediatek-filogic-fzs_5gcpe-p3-squashfs-sysupgrade.bin`。

## 修改配置

只改仓库根目录的 `.config`，再 push；不要删除 `luci`、`luci-theme-argon`、`luci-i18n-base-zh-cn` 这三行。
需要新插件时，填入对应的 `CONFIG_PACKAGE_<name>=y`，编译前 `make defconfig` 会自动补齐依赖。

## 警告

- 固件只适用于 FZS 5GCPE P3（MT7981），不要刷到其它机型。
- 先确认原厂 Bootloader/分区兼容性并保留恢复手段。
- CI 构建结果不替代真机验证。
