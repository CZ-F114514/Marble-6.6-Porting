# 用户态兼容层

项目的触控、背光、FastRPC 三个小型兼容层来自早期 r31‑E 构建工作区。`userspace/` 包含对应 C 源码、符号导出表和可移植的构建脚本。C 源码与构建脚本采用 [MIT 许可](../LICENSES/MIT.txt)。替换库需和目标 ROM 的接口及加载配置匹配。

## 构建

使用带 AArch64 Android API 35 支持的 Clang 和 LLD。历史构建的触控和 FastRPC 使用 Clang 21。源代码与编译产物可放在不同目录，`OUT` 是本地输出目录。`ROM_VENDOR_LIB64`、`ROM_BIONIC_LIB64` 和 `ROM_VNDK_LIB64` 分别指向用户自行提供的目标 ROM vendor、Bionic 和匹配的 VNDK 库目录。请用同一底包或已验证的配套版本提供链接输入。[Android NDK 编译文档](https://developer.android.com/ndk/guides/other_build_systems)

~~~sh
CC=clang-21 ./userspace/build.sh touch "$OUT"

CC=clang-21 ./userspace/build.sh backlight "$OUT" \
    "$ROM_VENDOR_LIB64/libhidltransport.so" "$ROM_VENDOR_LIB64/libsdmutils.so"

CC=clang-21 ./userspace/build.sh rpc-heap "$OUT" \
    "$ROM_BIONIC_LIB64/libc.so" "$ROM_VNDK_LIB64/libdmabufheap.so"
~~~

- `libmarble_touch_compat.so` 只转换目标触控服务在 `/dev/xiaomi-touch` 上的旧版请求，其他 fd 的请求继续转发。它需要经验证的 TouchFeature 服务加载关系。
- `libmb_blfix.so` 提供经过 CFI 核对的背光回退。它依赖目标 ROM 的 `libsdmutils.so` 和 `libhidltransport.so`。加载方需满足下一节的行为。
- `libmrpc_heap.so` 为经验证的 FastRPC 库提供 `DmabufSetName`，其他 heap API 继续从底包的 `libdmabufheap.so` 解析。配套的厂商 RPC 文件见[本地输入清单](VENDOR-INPUTS.zh.md)。

可以用 `llvm-readelf -h -d --dyn-syms` 验证 AArch64、SONAME、依赖和导出。触控导出 `ioctl@@LIBC`，FastRPC 导出 `DmabufSetName`。背光应依赖目标 ROM 两个输入库，并保持 `NODELETE`。不同版本的工具链和链接输入可能改变历史文件 SHA‑256。

## 原厂显示库需要达到的行为

适配点是目标 composer 使用的 `libsdmcore.so`。历史基线见 [vendor 清单](../config/vendor-binary-inputs.json) 中该文件的 `base_sha256`。

1. 让显示库在自己的加载组加载 `libmb_blfix.so`。`libhidltransport.so` 和 `libsdmutils.so` 仍须能通过原接口解析。
2. 保持该加载组及其兼容函数在 `Sys::open_` 引用期间有效。历史实现使用 `NODELETE` 固定显示库的根加载组，避免 compositor 关闭句柄后留下悬空函数指针。
3. 打开旧 `brightness_clone` 或 `max_brightness_clone` 路径遇到 `ENOENT` 时，分别回退到标准内核背光的 `brightness` 或 `max_brightness` 节点。保留原路径成功的结果，权限和 I/O 错误沿原路径返回。写亮度、色彩、温控仍由原组件处理。
4. 验收真实 composer 进程加载及重开、手动调光、息屏唤醒、自动亮度与无细闪。自动亮度还需要独立的 `light_events` 接口及匹配的传感器 HAL。

这里记录显示库应达到的行为。厂商 `libsdmcore.so` 与修改后的二进制由使用者在许可范围内自行准备。此构建脚本仅生成三个自有兼容库。

## 构建复验

三份源码均用 Clang 21、LLD 与本地配套 ROM 输入重编为 AArch64 Android 共享库。产物 SHA‑256 全部与历史 r31 的对应项一致。[历史校验值](../config/vendor-binary-inputs.json)

触控与 FastRPC 的主机行为测试通过。ELF 检查通过，包括导出符号、SONAME、链接依赖和背光的 NODELETE。本次源码发布未重新上机验证。
