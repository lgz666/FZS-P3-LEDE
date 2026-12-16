# FZS 5GCPE P3 LEDE 在线编译

设备：FZS 5GCPE P3（MediaTek MT7981 / filogic）。
固件源：https://github.com/coolsnowwolf/lede 的 `master`，每次运行时重新拉取。
设备配置：`fzs_5gcpe-p3`。
预装：LuCI、简体中文语言包、Argon 主题、QModem 5G 模组管理（`luci-app-qmodem-next`）及其拨号/驱动依赖。

## 自动编译

- Push 到 `main` 自动触发。
- Actions 页面可手动点 `Run workflow`。
- 每月 1 日 00:00 UTC 定时触发。
- 每次编译成功后自动发布 GitHub Release，标签格式 `fzs-p3-r<run>-a<attempt>`。
- Release 更新日志自动生成：上游 LEDE 提交、上次发布以来的仓库变更、固件大小与 SHA-256、内置插件、刷机说明。
- 固件 Artifact 保留 30 天；失败日志保留 7 天。

## 下载固件

优先打开 [Releases](https://github.com/lgz666/FZS-P3-LEDE/releases)，进入最新版本下载固件。
目标文件：`openwrt-mediatek-filogic-fzs_5gcpe-p3-squashfs-sysupgrade.bin`。

Artifacts 作为 30 天内的备份下载入口：进入最新成功的 `Build LEDE firmware for FZS 5GCPE P3`，下载 `LEDE-FZS-5GCPE-P3-<run>`。

## LuCI 稳定性修复

- 构建时把 `uhttpd` 从 LEDE 固定的 `2025-10-03` 更新到上游 `2026-11-05`（`93b05e0b`），包含移动端浏览器并发脚本请求、连接中断和 TLS 清理的崩溃修复。
- `uhttpd` 进程 respawn 改为无限重试，并把 `max_requests` 默认提高到 `10`，避免 QModem 概览并发请求触发脚本槽位耗尽。

## 5G 模组管理

- 管理界面：LuCI 中的 QModem（`luci-app-qmodem-next`）。
- QModem 使用 generic QMI WWAN 内核驱动，并带入 USB 串口、MBIM/NCM/RNDIS/ECM 等通用驱动；Unisoc 等非 QMI 模组走 MBIM/RNDIS/NCM/ECM。
- 不选 QModem 的 vendor QMI 驱动：其 `qmi_wwan_q.c` 在 LEDE 当前 Linux 6.18 上使用已移除的 `hrtimer_init`，会编译失败。
- 构建前自动应用两处 feed 兼容修补：Argon 的 `wget-any` 改为 LEDE 提供的 `wget-ssl`；QModem 缺失的 `quectel-CM-5G` 依赖映射到 feed 实际提供的 `quectel-CM-5G-M`。
- 不要同时安装其它会读写 AT 端口的模组管理插件，避免端口争用。
- 模组插槽、USB 组合和固件版本会影响识别；首次启动后在 QModem 界面确认模组型号和拨号协议。

## 修改配置

只改仓库根目录的 `.config`，再 push；不要删除 `luci`、`luci-theme-argon`、`luci-i18n-base-zh-cn`、`luci-app-qmodem-next`、`qmodem` 这几行。
需要新插件时，填入对应的 `CONFIG_PACKAGE_<name>=y`，编译前 `make defconfig` 会自动补齐依赖。

## 警告

- 固件只适用于 FZS 5GCPE P3（MT7981），不要刷到其它机型。
- 先确认原厂 Bootloader/分区兼容性并保留恢复手段。
- CI 构建结果不替代真机验证。
