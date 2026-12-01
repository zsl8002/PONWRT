# PONWRT — Nokia XG-040G-MD AN7581 UBI

This repository provides a scheduled PonWrt source mirror and build workflow for the Nokia XG-040G-MD UBI profile.

## Target

- SoC: Airoha AN7581
- Device profile: `nokia_xg-040g-md-ubi`
- Firmware format: UBI sysupgrade/recovery artifacts as emitted by PonWrt
- Preserve stock PON board data: `bosa` and `ri` (back up and restore from your own device only)
- Include PassWall and PassWall2 with Simplified Chinese LuCI translations
- Exclude OpenClash / Clash packages

## Automation

GitHub Actions workflow `.github/workflows/sync-build.yml`:

- Runs weekly and can be started manually from Actions.
- Checks the latest stable release tags published by ImmortalWrt and OpenWrt.
- Shallow-syncs `pbs05/ponwrt` master to branch `ponwrt-upstream`.
- Builds the Nokia XG-040G-MD UBI profile and uploads the artifacts.

The device-specific AN7581/PON patches are taken from PonWrt. Stable release tags are recorded as upstream reference checks; the build intentionally uses the PonWrt source branch so its AN7581 PON integration is not discarded by an unsafe blind merge of unrelated upstream trees. Updating to a new stable series must be validated against the PonWrt device patches before switching the build base.

## Firmware safety

**Do not flash until you have a verified full stock backup and a tested Stock2UBI migration/recovery path.** The `bosa` and `ri` data are device-specific calibration/identity data. Never copy these partitions from another ONT, and do not use firmware or settings to impersonate another subscriber/device or bypass operator authorization.

Use only the firmware artifact that matches the Nokia XG-040G-MD UBI profile. Confirm the image name, checksum, partition layout, bootloader/recovery compatibility, and PON board data restoration procedure before flashing. Building a firmware image does not guarantee successful boot, optical calibration, or operator registration.
