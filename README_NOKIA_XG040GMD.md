# PONWRT — Nokia XG-040G-MD AN7581 UBI 固件

本仓库以 `pbs05/ponwrt` 为源码基础，为 Nokia XG-040G-MD UBI 设备提供自动同步和编译流程。

## 目标设备

- SoC：Airoha AN7581
- 设备配置：`nokia_xg-040g-md-ubi`
- 产物：该设备对应的 UBI recovery 与 sysupgrade 镜像
- PON 板级数据：`bosa` 和 `ri`，必须备份并恢复本机原始数据
- 集成 PassWall、PassWall2，并启用简体中文 LuCI 翻译
- 不集成 OpenClash

## 自动化编译

工作流：`.github/workflows/sync-build.yml`

- 每周自动运行，也可在 Actions 页面手动启动。
- 记录 ImmortalWrt 和 OpenWrt 最新稳定版标签，**仅作版本参考，不会将它们的源码合并进 PonWrt**。
- 从 `pbs05/ponwrt` 的 `master` 分支获取源码快照，记录具体上游 commit。
- 将源码快照发布到 `ponwrt-upstream` 分支，再按 Nokia XG-040G-MD UBI Profile 编译。
- 为减少无关构建，只启用 Nokia XG-040G-MD UBI 设备 Profile。

为避免使用高权限令牌，`ponwrt-upstream` 分支保存源码快照而非完整 Git 历史；上游 `.github/workflows` 自动化文件不会复制到本仓库。设备驱动、DTS、镜像定义、PON 相关代码及其他源码文件仍来自上游 PonWrt。

## 固件与设备安全

**在确认已完成原厂全量备份，并且 Stock2UBI 迁移及恢复路径可用之前，请勿刷写固件。**

`bosa` 和 `ri` 是设备专属的校准 / 身份数据：

- 必须从你自己的设备备份并按正确流程恢复。
- 严禁使用其他光猫的 `bosa` 或 `ri` 数据。
- 不要利用固件或配置冒用其他用户、设备身份，或绕过运营商授权。

刷写前必须核对固件文件名、SHA256、分区布局、Bootloader / 恢复模式兼容性，以及本机 PON 板级数据的备份与恢复步骤。

成功编译不代表设备一定能够正常启动、校准正常或通过运营商网络注册。首次启动和 PON 注册仍需在具备恢复条件的测试环境中验证。
