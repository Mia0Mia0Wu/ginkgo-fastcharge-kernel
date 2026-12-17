# ginkgo 快充修复内核 · 自动构建

红米 Note 8（ginkgo，国行 C3J）在 LineageOS 24 上快充失效的修复内核。由 GitHub Actions 自动构建，每周检查官方内核更新并重新编译。

## 问题与修复原理

国行 ginkgo 的 base dtbo 设置了三个充电属性（step-charging、connector-mitigation、connector-internal-pull），但 ginkgo dtbo 未覆盖它们，导致 smb5 驱动读取到错误值，快充握手失败、锁在 5V/0.5A。

补丁 [`patches/c3j-fastcharge.patch`](patches/c3j-fastcharge.patch) 让内核在定义 `CONFIG_MACH_XIAOMI_C3J` 时跳过读取这三个属性，恢复默认（禁用）值。该补丁来自社区 commit `081c871`，官方 LineageOS 24 内核尚未合入。

## 自动化流程

1. **定时触发**：每周北京时间周一 04:00，检查 LineageOS `lineage-24.0` 内核分支是否有新提交。
2. **手动触发**：在 Actions 页面点 `Run workflow`。
3. 若有更新：克隆官方源码 → 打补丁 → 用 AOSP clang r383902 编译 → 打包成 AnyKernel3 → 发布为 GitHub Release。
4. 若源码无变化：跳过构建，避免浪费资源。

构建配置：`vendor/trinket-perf_defconfig` + `xiaomi-trinket.config` + `ginkgo.config`（与 LineageOS 官方 device 树一致）。

## 如何刷入

1. 打开本仓库的 **Releases**，下载最新版本的 `.zip`（AnyKernel3 格式）。
2. 手机重启到 recovery（LineageOS recovery 即可）。
3. 选择「Apply Update / Install」→ 选中该 zip → 确认刷入。
4. 重启。

AnyKernel3 会**保留当前系统的 ramdisk**，只替换内核，因此不影响你的 OTA 系统。

## 每周 OTA 后要做什么

LineageOS 每周 OTA 会用官方 boot 覆盖修复内核，快充退回慢充。所以：

- OTA 完成后，重新刷一次本仓库最新的 AnyKernel3 zip 即可。
- 本仓库会自动跟进官方内核更新并发布新版本；通常刷「最新 Release」就行。

如果某周官方内核没有更新（构建被跳过），沿用上一版 zip 即可，无需重新下载。

## 验证快充是否生效

刷入后插上 QC 充电头（9V），执行：

```sh
adb shell dumpsys battery | grep -E "Max charging voltage|Max charging current"
```

- 电压约 `9000000`（9V）、电流显著大于 `500000` → 快充已恢复。
- 仍是 `5000000` / `500000` → 检查是否用了支持 QC3.0 的充电头，或在 Issues 反馈。

## 风险提示

- 刷内核有变砖风险。刷之前请确认已备份 boot 分区（本地备份位于工作区 `backups/ginkgo_20261217_233045/`）。
- 出问题可在 fastboot 下恢复：`fastboot flash boot boot.img && fastboot flash dtbo dtbo.img && fastboot reboot`。
