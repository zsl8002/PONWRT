# PONWRT — Nokia XG-040G-MD AN7581 UBI 固件

本仓库以 `pbs05/ponwrt` 为基础，为 Nokia XG-040G-MD UBI 设备配置提供定期同步与自动编译工作流。

## 目标设备

- SoC：Airoha AN7581
- 设备配置：`nokia_xg-040g-md-ubi`
- 固件格式：PonWrt 编译生成的 UBI sysupgrade / recovery 固件文件
- 保留原机 PON 板级数据：`bosa` 和 `ri`（仅备份、恢复本机数据）
- 集成 PassWall、PassWall2 及其简体中文 LuCI 翻译
- 排除 OpenClash / Clash 相关软件包

## 自动化编译

GitHub Actions 工作流：`.github/workflows/sync-build.yml`

- 每周自动运行，也可在 Actions 页面手动启动。
- 检查 ImmortalWrt 和 OpenWrt 发布的最新稳定版标签。
- 将 `pbs05/ponwrt` 的 `master` 分支浅克隆/同步到 `ponwrt-upstream` 分支。
- 编译 Nokia XG-040G-MD UBI 设备配置，并上传编译产物。

本项目的 AN7581 / PON 设备适配补丁来自 PonWrt。工作流会记录 ImmortalWrt 和 OpenWrt 稳定版标签，作为上游版本检查参考；实际编译仍以 PonWrt 源码为基础，避免直接合并其他上游源码、导致 AN7581 PON 适配被破坏。

切换到新的稳定版本前，必须先验证其与 PonWrt 设备适配补丁的兼容性。未经验证，不应直接合并或替换源码。

## 固件与设备安全

**在确认已完成原厂全量备份，并且 Stock2UBI 迁移及恢复路径可用之前，请勿刷写固件。**

`bosa` 和 `ri` 是设备专属的校准 / 身份数据：

- 必须从你自己的设备备份并按正确流程恢复。
- 严禁使用其他光猫的 `bosa` 或 `ri` 数据。
- 不要利用固件或配置冒用其他用户、设备身份，或绕过运营商授权。

仅使用与 Nokia XG-040G-MD UBI 配置匹配的固件。刷写前请核对固件文件名、校验值、分区布局、Bootloader / 恢复模式兼容性，以及 PON 板级数据的备份与恢复步骤。

成功编译并不代表设备一定能够正常启动、光功率校准正常或通过运营商网络注册。