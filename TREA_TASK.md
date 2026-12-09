# 交给 trea 的任务：编译 Nexo 红线精简版 APK

## 一句话
把本分支编成 release APK，装到目标 Android 17 手机上，验证只有“支付安全”和“不可逆破坏”两条红线还会弹确认。

## 基线
- 上游：`147258369zhh-lgtm/Nexo` main，release **v1.0.0**（官方 APK sha256 `b4dd3e3bf87dc9705923abbf186652daafb47ba06b8fcbb0136e0946559917a4`）
- 本分支 `nexo-patched` = 上游源码 + 两处补丁，环境改动已全部还原为上游原值

## 补丁内容（两处，已在仓库里）
1. `agent-approval/src/main/kotlin/io/github/zhh_lgtm/nexo/approval/HardRedLineDetector.kt`
   `detect()` 只保留 `isFinancialTransaction` 与 `isMassIrreversibleDestruction` 两个分支，RL3/RL4 直接 `return null`。
2. `app/src/main/kotlin/io/github/mangi/nexo/agent/capability/NexoExecutionGate.kt`
   `dataAuthorization()` 去掉对 `RunDataBoundary.Reason.SENSITIVE_EGRESS` 的特殊加严，FULL_ACCESS 下统一返回 null。

自检命令（两条都要命中）：
```bash
grep -n -A4 'fun detect' agent-approval/src/main/kotlin/io/github/zhh_lgtm/nexo/approval/HardRedLineDetector.kt | grep -c 'RL3 (unsolicited social send)'   # 期望 1
grep -n 'return if (fullAccessLocal) null else reason' app/src/main/kotlin/io/github/mangi/nexo/agent/capability/NexoExecutionGate.kt   # 期望命中 1 行
```

## 构建环境（已实测可行，务必按此版本）
| 组件 | 版本 | 备注 |
|---|---|---|
| JDK | Temurin **25**（25.0.5.1 实测） | 项目 toolchain 要求 languageVersion=25，JDK 21 会直接失败 |
| Gradle | **9.7.1** | wrapper 已指定 |
| Android SDK Platform | `platforms;android-37.0` | 稳定通道没有 37，必须 `sdkmanager --channel=3 --install "platforms;android-37.0"` |
| build-tools | `37.0.0` | 同样来自 `--channel=3` |
| NDK | `27.0.12077973` | Gradle 会自动装，约 2 GB |
| 内存 | **≥16 GiB**，或 8 GiB + swap ≥8 GiB | Kotlin 编译 app 模块峰值 >5 GiB 堆，7.7 GiB 无 swap 会被内核 OOM killer 杀掉 |

构建命令：
```bash
export ANDROID_HOME=/path/to/android-sdk
echo "sdk.dir=$ANDROID_HOME" > local.properties
./gradlew :app:assembleRelease
```

## 已踩过的四个坑
1. Java **不读** `https_proxy` 环境变量。有代理时必须显式传 `-Dhttps.proxyHost=… -Dhttps.proxyPort=… -Dhttp.proxyHost=… -Dhttp.proxyPort=…`，否则插件解析会静默报 “plugin not found” 而不是网络错误。
2. `settings.gradle.kts` 的 `foojay-resolver-convention` 会去 `api.foojay.io` 下载 JDK，内网直接失败。本地备好 JDK 25 后设 `org.gradle.java.installations.paths=<jdk25路径>` 与 `org.gradle.java.installations.auto-download=false`。
3. Kotlin 2.4 走 Build Tools API 在 Gradle daemon 进程内编译，`kotlin.daemon.jvmargs` 不生效，堆必须加在 `org.gradle.jvmargs`；要隔离就显式设 `kotlin.compiler.execution.strategy=in-process`。
4. Release APK 经 R8 全量混淆：`HardRedLineDetector`、`HardRedLine` 枚举及全部 wireValue 字符串在 dex 中都不存在，所以 smali 补丁和 Xposed hook 都定位不到，只有改源码重编译这一条路。

## 验收
1. `./gradlew :app:assembleRelease` 成功，产物在 `app/build/outputs/apk/release/`。
2. `aapt2 dump badging <apk>`：package 为 `io.github.zhh_lgtm.nexo`，versionName 取本分支配置。
3. `apksigner verify --print-certs <apk>` 记录签名 SHA-256（必然 ≠ 官方 `91…`/`b4dd3e3b…` 那套作者签名）。
4. 装机后行为验收：
   - 应**不再弹**红线确认：发微信/邮件、发帖、上传文件到外部地址、导出浏览器 cookie、读取剪贴板后外发。
   - 应**仍然弹出**：真实付款/转账/扫码支付、批量递归删除或写分区。

## 交付
- release APK 文件 + `sha256sum`
- 构建日志尾部（含 `BUILD SUCCESSFUL`）
- 签名证书 SHA-256 指纹

## 装机注意（交给手机端执行）
本分支产物与官方 APK 签名不同，覆盖安装会 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`。正确顺序：
1. 手机端用 `/data/local/tmp/nexosnap.sh backup <tag>` 备份数据（`/data/data/io.github.zhh_lgtm.nexo` 全量 + 原 APK）。
2. `pm uninstall io.github.zhh_lgtm.nexo`。
3. `pm install -r <新apk>`。
4. `/data/local/tmp/nexosnap.sh restore <tag>` 还原数据（脚本会 chown 到新 uid 并 restorecon）。
5. 重新授予运行时权限、无障碍、通知使用权；重开 LSPosed 模块作用域；重填模型 api_key（AndroidKeyStore 绑 uid，换装后旧密文解不开）。

## 不要做的事
- 不要改动 `kernel-api` 的架构门禁（无 Android/Compose/Room 依赖）、插件不得在 UI 进程执行等既有约束。
- 不要提交签名密钥、`local.properties`、构建产物。
- 不要为了让编译通过而降低 `compileSdk`（必须 37）。
