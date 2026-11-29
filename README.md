# xnuDroid

在 **ARM64 Android 设备** 上，把苹果的 **XNU 内核** 作为 Linux 内核模块加载，让 macOS 用户态直接跑在手机内核之上。

本项目是 [`AFK-surf/xnulinux`](https://github.com/AFK-surf/xnulinux) 的 Android 适配分支，负责把 XNU / FKI 这套机制移植到真实安卓设备（GKI 内核、4K 页、模块装载限制等）。

---

## 它是什么，不是什么

| | |
|---|---|
| ✅ 是 | 两个 Linux 内核模块（`fki.ko` + `xnu.ko`）运行在安卓宿主内核里 |
| ✅ 是 | 无需改动 bootloader、无需单独刷 UEFI、无需重编整颗手机内核 |
| ✅ 是 | macOS 与 Android 同机共存，后台拉起 XNU 实例 |
| ❌ 不是 | Docker / LXC 这类用户态容器（**不能**在 DroidSpaces 里跑） |
| ❌ 不是 | 虚拟机 / Hypervisor 方案（没有 QEMU、没有 KVM） |
| ❌ 不是 | UniXNU 那种独立固件启动链（那条路要单独 UEFI + bootimg） |

## 工作原理

```
Android 宿主内核 (Linux, arm64)
├── fki.ko   Foreign Kernel Interface：给 XNU 转发内存 / CPU / 定时器 / IO / hostcall
└── xnu.ko   把编译好的 XNU 装进宿主，拉起 Darwin 用户态
              ↳ 依赖 kc-k27.bin（kernelcache）+ rootfs.img（macOS 用户态镜像）
```

`fki.ko` 先加载、`xnu.ko` 后加载，两者通过导出的 `fki_*` 符号通信（`xnu.ko` 编译时用 `fki` 的 `Module.symvers`）。

## 目录结构

```
.
├── src/            fki 模块源码（core / hook / tool）
├── include/        fki.h 对外接口
├── deps/           sdk 部署的依赖库（gitignore，构建前生成）
├── mk/deps.mk      依赖声明解析
├── noGPL/          xnu.ko 源码（XNU 装载器、macho 解析、ADT、world 切换）
├── patches/        linux64 侧补丁（16K 分块 RAM、PAC、physmap、32 CPU 等）
├── scripts/        fetch-deps / build-ddkk 等构建脚本
└── deps.lst        依赖版本锁定（KallRecon / Type_info / HooKern）
```

## 已验证的编译结果

用 [ylarod/ddk](https://github.com/ylarod/ddk) 的 `ddk-min` 内核树（GKI `modules_prepare` 完成态）+ AOSP clang 编译：

| 目标 | KDIR | vermagic | 大小 |
|---|---|---|---|
| `android14-6.1` | GKI 6.1.166 / 4K | `6.1.166-dirty SMP preempt mod_unload modversions aarch64` | fki 3.0 MB / xnu 820 KB |
| `android16-6.12` | GKI 6.12.76 / 4K | `6.12.76-4k SMP preempt mod_unload modversions aarch64` | fki 2.75 MB / xnu 650 KB |

两个模块均**未签名**，`__versions`（KABI CRC）随对应内核树生成，符号表可互相匹配。

## 从源码构建

### 方式一：Docker（推荐，也用于 CI）

```bash
# 1. 部署依赖（KallRecon / Type_info / HooKern）
git clone --depth 1 https://github.com/Dere3046/KMSDK.git .sdk
sh .sdk/scripts/deploy-deps.sh "$PWD"

# 2. 编译 fki.ko
docker run --rm -v "$PWD":/src -w /src \
  -e KDIR=/opt/ddk/kdir/android14-6.1 \
  ghcr.io/ylarod/ddk-min:android14-6.1 \
  sh -c 'make VER=android14-6.1'

# 3. 编译 xnu.ko（自动读取 ../out/<VER>/Module.symvers）
docker run --rm -v "$PWD":/src -w /src/noGPL \
  -e KDIR=/opt/ddk/kdir/android14-6.1 \
  ghcr.io/ylarod/ddk-min:android14-6.1 \
  sh -c 'make VER=android14-6.1'
```

产物：
```
out/<VER>/fki.ko
noGPL/out/<VER>/xnu.ko
```

### 方式二：Host 模式（Linux 本机）

按 [ddk README](https://github.com/ylarod/ddk) 把内核树和 clang 解压到 `/opt/ddk`，然后：

```bash
export PATH=/opt/ddk/clang/<clang-dir>/bin:$PATH
KDIR=/opt/ddk/kdir/android14-6.1 make VER=android14-6.1 LLVM=1 ARCH=arm64
cd noGPL && KDIR=/opt/ddk/kdir/android14-6.1 make VER=android14-6.1 LLVM=1 ARCH=arm64
```

> 若内核树被搬到别的路径，记得同步改 `kdir/Makefile` 里 `include` 的源码树绝对路径，以及 `source` 软链。

### 匹配你设备的 vermagic

GKI 通用树的 `KERNELRELEASE` 通常不等于设备 `uname -r`。要对齐：

```bash
make VER=android14-6.1 KERNELRELEASE=$(uname -r) LLVM=1 ARCH=arm64
```

## 加载

1. 设备需要具备加载**未签名内核模块**的能力（KernelSU / KernelPatch 一类），stock 内核签名校验会直接拒绝；
2. `insmod fki.ko` → `insmod xnu.ko`；
3. 准备 `kc-k27.bin`（对应版本 kernelcache）与 `rootfs.img`（macOS 用户态）；
4. 通过控制台分配 vCPU / 内存，拉起 XNU 实例。

## 已知限制

- **强绑定宿主内核**：模块按 GKI 版本 / 页大小 / vermagic 编译，内核升级后需重新编；
- **寄生式运行**：宿主内核崩溃或资源异常会连带 XNU 一起挂；
- **图形**：GPU 走宿主 Linux 驱动转译，不是原生 Metal；
- **不是容器方案**：DroidSpaces / LXC 里加载不了宿主内核模块；
- **许可**：`fki` 侧 GPL-2.0；macOS 用户态仍受 Apple 许可约束，仅限研究实验用途。

## CI

`.github/workflows/build.yml` 会在 push / tag / 手动触发时，用 ddk-min 镜像分别构建 `android14-6.1` 与 `android16-6.12`：

- 普通构建 → 产物作为 workflow artifact 下载；
- 打 `v*` 标签 → 自动创建 Release 并附上 `fki.ko` / `xnu.ko`。

## 致谢

- 上游机制：[AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux)
- 内核树与工具链：[ylarod/ddk](https://github.com/ylarod/ddk)
- LKM 依赖：[Dere3046/KMSDK](https://github.com/Dere3046/KMSDK) 生态

## License

`fki` 部分 GPL-2.0（见 LICENSE），`noGPL/` 部分遵循其自带许可。