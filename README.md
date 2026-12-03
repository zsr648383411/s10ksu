# SM-G9730 4.14.357 + KernelSU-Next 云编译

三星 Galaxy S10 骁龙版（SM-G9730 / beyond1q / SM8150）的 GitHub Actions 编译工程。

- 源码：`fengkeqei/android_kernel_samsung_sm8150`（4.14.357-openela，三星 A12 开源包基线，含 RKP/KDP/CFP）
- 工具链：`gcc-10-aarch64-linux-gnu` + binutils（apt 直装）
- KernelSU：**KernelSU-Next `v3.4.0-legacy`**（kprobe + sys_enter tracepoint 挂 syscall，不改 `fs/`）
- 产物：`Image` + 可选 `boot-new.img`

## 为什么不是官方 KernelSU

官方文档写明 *Since KernelSU v1.0, we have dropped official support for non-GKI devices*，4.14 最高只到 `v0.9.5`。
KernelSU-Next 的 `legacy` 线是社区维护的非 GKI 分支，版本更新，还内置了三星 `CONFIG_KDP_CRED` / `SAMSUNG_UH_DRIVER_EXIST` / `SEC_SELINUX_PORTING_COMMON` 的适配判断。

## 只需要一个文件

仓库里只放 `.github/workflows/build.yml` 就能跑，脚本全内联。

1. GitHub 新建空仓库（不要 init README）
2. Add file → Create new file → `.github/workflows/build.yml` → 粘贴 → Commit
3. Actions → `build-kernel` → Run workflow

| 参数 | 默认 | 说明 |
|---|---|---|
| `ksu` | yes | 是否集成 KernelSU-Next |
| `ksu_ref` | v3.4.0-legacy | tag 或分支（想追新可填 `legacy` 分支） |
| `manager_tag` | v3.4.0 | 管理器 APK 所在 release |
| `ksu_vernum` | 33294 | 内核上报版本号，= APK 文件名里的数字 |
| `rkp` | off | 关 RKP/CFP/DEFEX（自制内核常规做法） |
| `boot_img_url` | 空 | 原厂 boot.img 直链，填了才出 `boot-new.img` |

## 管理器证书参数

KSU-Next 的 Kbuild 里 `-DEXPECTED_MANAGER_SIZE=$(KSU_NEXT_MANAGER_SIZE)` 没有默认值，不传就编不过。
流水线会自动下载对应 release 的 APK（`KernelSU_Next_<tag>_<vernum>-release.apk`），解出 v2 签名证书的 DER 长度和 sha256 再传进去。

v3.4.0 实测值（证书 `CN=Rifat Azad, O=KernelSU-Next`）：

```
size = 998
sha256 = 79e590113c4c4c0c222978e413a5faa801666957b1212a328e46c00c69821bf7
```

本地复算：`python3 scripts/apk_cert.py manager.apk`

## 为什么要关 RKP

三星 TZ 里的 RKP 要求内核布局和官方 clang 10.0.6 编出来的一致（CFP 还要编译器在函数入口插 nop）。
用 GCC 编出来的对不上，TZ 会 BRK 崩。社区自制内核统一关掉 RKP/CFP/DEFEX。

## 原厂 boot.img

```sh
su -c 'dd if=/dev/block/by-name/boot of=/sdcard/boot_stock.img'
```

传到仓库/Release 拿直链填 `boot_img_url`。打包逻辑：保留 header（含 id）→ 改 `kernel_size` → cmdline 补 `skip_initramfs` → 换 Image → 保留 DTB 尾巴 → 补零到 64 MB。

## 刷入

```sh
su -c 'dd if=/sdcard/boot-new.img of=/dev/block/by-name/boot'
sync
```

开不了机：Odin 刷回原厂 boot。

## 本地重打包

```sh
python3 scripts/pack_boot.py --stock boot_stock.img \
        --image out/arch/arm64/boot/Image --out boot-new.img --pad-to 64M
```
