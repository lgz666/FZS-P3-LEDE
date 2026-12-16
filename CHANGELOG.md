# 更新日志

本仓库每次 GitHub Actions 编译成功后，会自动在 [Releases](https://github.com/lgz666/FZS-P3-LEDE/releases) 发布固件和当次更新日志。
Release 更新日志由 workflow 根据上次发布标签到当前提交的 Git 历史、上游 LEDE 提交、固件 SHA-256 和内置包清单生成。

## FZS 5GCPE P3 LEDE 固件 #6

- 首个编译成功的版本；上游源码 `coolsnowwolf/lede` `master`，设备配置 `fzs_5gcpe-p3`（MediaTek MT7981 / filogic）。
- 预装 LuCI、简体中文语言包、Argon 主题、QModem 5G 模组管理。
- QModem 使用 generic QMI WWAN 驱动；不启用不兼容 Linux 6.18 的 vendor QMI 驱动。
- 适配 Argon 的 `wget-any` 为 `wget-ssl`；QModem 缺失依赖 `quectel-CM-5G` 映射到 `quectel-CM-5G-M`。
- 修复 feeds 安装期间覆盖种子 `.config` 的顺序问题。
- 固件：`openwrt-mediatek-filogic-fzs_5gcpe-p3-squashfs-sysupgrade.bin`，SHA-256 `eb9a0f19353af34a13a6c600df6c5888728baac4e126f19d77de0c723987c8f0`。
