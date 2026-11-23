# 本地二进制输入

## 先选实际目标 ROM

历史首装对照为 **Marble 国行 OS3.0.5.0.VMRCNXM，Android 15**，官方 OTA 文件 `marble-ota_full-OS3.0.5.0.VMRCNXM-user-15.0-727afd7728.zip`，本地核对 SHA-256 为 30fe4040d3193b7a4a3a945586543657929438d99cb4ba8640e1967df5a18de1。对照 OS2 使用 `OS2.0.215.0.VMRCNXM`。HyperT 采用历史归档的确切版本。记录包的 SHA-256、vendor 构建指纹与架构，从有权使用的完整 ROM 的 `payload.bin` 或本机普通可读分区树取文件。对底包保留原相对路径、文件类型、权限、UID/GID、SELinux 标签和时间戳。通过只读文件系统导出获得元数据完整的基线。 [AOSP 分区说明](https://source.android.com/docs/core/architecture/partitions)

底包需用于本地核对的文件系统和启动输入包括 `boot`、`vendor_boot`、`dtbo`、`vendor`、`vendor_dlkm`、`vbmeta` 及有相应链描述符的子 `vbmeta`。保留目标 ROM 的 HAL、固件、原厂 OEMCrypto、`libminkdescriptor.so`、`libtrustedapploader.so` 与 `ssgtzd`。Group E 的两份 `.ko` 是从锁定公开源码构建的产物。设备本人输入 PIN 验证，不提取锁屏凭据、密钥或用户数据。

## 历史 vendor 配方需要的 18 项

[JSON 清单](../config/vendor-binary-inputs.json)逐一保存目标路径、原底包文件 SHA-256、历史替换文件 SHA-256、字节数与用途。`base_sha256=null` 表示该文件在参考基线中不存在。整套 Android 模块、ramdisk 条目和文件身份另见[模块映射](../config/module-layout-reference.json)。这些哈希通过读取历史 ZIP 的配方和条目内容核对。

| 获取方式 | 文件 |
| --- | --- |
| 从合法配套 ROM／供方取得对应的 HAL 或 RPC 库，并按历史载荷 SHA 核对确切文件；表中同名出厂文件可能仅匹配基线哈希。 | TouchFeature 服务、双位数架构的 CIT 传感器实现、红外 HAL、QTEE connector、`libadsprpc.so`、`libcdsprpc.so`、`libsdsprpc.so`、`android.hardware.common-V2-ndk.so` |
| 以许可允许的来源取得。历史载荷与 PixelOS 来源归档字节一致。 | `vendor/lib64/vendor.qti.hardware.dsp-V1-ndk.so` |
| 三个兼容层可以从本仓库的 [MIT 源码](USERSPACE-COMPAT.zh.md)构建。背光与 FastRPC 链接所需的 ROM 库自行准备。 | `libmarble_touch_compat.so`、`libmb_blfix.so`、`libmrpc_heap.so` |
| 早期卡包配对来自 PixelOS 附带的 Mink 库；历史 r31 的配套 QTEE connector 仍引用这份库。Group E 的 Widevine 修复沿用原厂 Mink。 | `libmink_marble_66.so` |
| 以原厂显示库为基线，实现 [兼容层加载、生命周期和背光回退行为](USERSPACE-COMPAT.zh.md#原厂显示库需要达到的行为)，再复测手动亮度与自动亮度。 | `libsdmcore.so` |
| 从目标 ROM 的原配置出发重建，保持本机已有条目和正确标签。 | `vendor_modprobe.sh`、`vendor_file_contexts`、`ueventd.rc`。Group E 需由 `modules.dep` 声明先加载 `qseecom_dlkm`；光线用 `/dev/mi_display/light_events`，RPC 与红外各自保留设备节点、服务权限和标签。 |

三个自有兼容层的源码和构建入口已收录。历史改版厂商文件和配套供方版本仍有缺口，对应行已标识。配套文件缺失时，可独立复现 Group E、seccomp、UFS/ICE、CWB 等已留源码的修复。触控、自动亮度、卡包和相机的全套结果要待找到兼容用户态输入后重新验收。上述流程只做正常解包、文件提取及哈希校验。
