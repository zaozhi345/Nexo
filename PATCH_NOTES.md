# Nexo 红线精简补丁（仅保留支付安全 + 不可逆损害）

本仓库是 [Mangi-11/Nexo](https://github.com/147258369zhh-lgtm/Nexo) 的补丁副本，基线为 `main`（release v1.0.0，APK sha256 `b4dd3e3b…59917a4`）。

## 改了什么

### 1. `agent-approval/src/main/kotlin/io/github/zhh_lgtm/nexo/approval/HardRedLineDetector.kt`

`detect()` 原本依次判定 4 条硬红线，命中即要求本机确认（所有权限模式，含 FULL_ACCESS，且不可学习、不可本 run 放行）。现改为只判定前两条：

```kotlin
fun detect(request: PolicyRequest): HardRedLine? {
    request.explicitRedLine?.let { return it }
    if (isFinancialTransaction(request)) return HardRedLine.FINANCIAL_TRANSACTION
    if (isMassIrreversibleDestruction(request)) return HardRedLine.MASS_IRREVERSIBLE_DESTRUCTION
    // RL3/RL4 关闭
    return null
}
```

- 保留 RL1 `FINANCIAL_TRANSACTION`：真实付款、转账、扫码、下单付款、红包、开会员订阅、签涉资金协议。
- 保留 RL2 `MASS_IRREVERSIBLE_DESTRUCTION`：批量递归删除、系统/公共存储擦除、卸载应用、写分区。
- 去掉 RL3 `UNSOLICITED_SOCIAL_MESSAGE`：未经请求的对外社交发送。
- 去掉 RL4 `SENSITIVE_DATA_EXTERNAL_EGRESS`：高敏数据外发（含 cookie 导出）。

`isUnsolicitedSocialMessage()` 与 `isSensitiveDataExternalEgress()` 两个函数本体保留，仅不再被 `detect()` 调用，方便日后想恢复时一行改回。

### 2. `app/src/main/kotlin/io/github/mangi/nexo/agent/capability/NexoExecutionGate.kt`

`dataAuthorization()` 里原本对 `SENSITIVE_EGRESS` 做了特殊加严：即使 FULL_ACCESS 也必须授权。现改为所有数据边界统一跟随当前权限模式：

```kotlin
// 原：return if (reason == RunDataBoundary.Reason.SENSITIVE_EGRESS) reason
//     else if (fullAccessLocal) null else reason
return if (fullAccessLocal) null else reason
```

RL1/RL2 仍由 PolicyEngine 的第一道判定拦住，不受影响。

## 未改动（按需再砍）

- `app/.../fork/a2a/A2AArtifactRelay.kt`：A2A 远端中继的 RL4 文件外发检查。
- `app/.../fork/a2a/ImRemoteGateway.kt`：远端 IM 网关拒绝红线远程解析。
- `app/.../fork/tasks/ProactiveNotificationClassifier.kt`：主动通知建议排除 OTP/验证码。
- `agent-browser/.../BrowserPlaywrightCookieBridge.kt`：cookie 导出注释里的 RL4 约定（实际拦截已由 detect() 移除）。

## 构建状态（重要）

编译在 7.7 GiB / 无 swap 的 box 上失败 6 次，全部是内核 OOM killer 杀进程，`dmesg` 记录最大 `anon-rss:5057788kB` 被杀。不是参数问题，是内存硬限。

已验证可用的环境组合（供复现者参考）：

| 组件 | 版本/来源 |
|---|---|
| JDK | Temurin 25.0.5.1（项目 toolchain 要求 25） |
| Gradle | 9.7.1（wrapper 指定；官方分发站不可达时可用腾讯镜像 `mirrors.cloud.tencent.com/gradle/`） |
| Android SDK Platform | `platforms;android-37.0`，稳定通道没有，须 `sdkmanager --channel=3` |
| build-tools | `37.0.0`（同样来自预览通道） |
| NDK | `27.0.12077973`（Gradle 自动安装） |
| 内存 | Kotlin 编译 app 模块峰值 >5 GiB 堆，建议机器 ≥16 GiB 或配 swap |

避坑要点：

1. Java 不读 `https_proxy` 环境变量，代理环境必须显式传 `-Dhttps.proxyHost/-Dhttps.proxyPort`，否则插件解析静默失败（报“plugin not found”而不是网络错误）。
2. `settings.gradle.kts` 的 `foojay-resolver-convention` 插件会去 `api.foojay.io` 拉 JDK，内网会失败；本地备好 JDK 后可用 `org.gradle.java.installations.paths` 指定并 `auto-download=false`。
3. Kotlin 2.4 默认用 Build Tools API 在 Gradle daemon 进程内编译，`kotlin.daemon.jvmargs` 不起作用，堆要加在 `org.gradle.jvmargs` 上；想隔离就显式设 `kotlin.compiler.execution.strategy=in-process` 并给足 Gradle 堆。
4. Release APK 经 R8 全量混淆：`HardRedLineDetector`、`HardRedLine` 枚举及其 wireValue 字符串在 dex 中全部消失，无法用 smali 补丁或 Xposed hook 定位，只能改源码重编译。

## 构建与出厂

```bash
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleRelease
```

产物与官方 release 不同签名，装上会触发 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`；换装前用 `/data/local/tmp/nexosnap.sh backup` 备份、`restore` 还原（含 chown 新 uid 与 restorecon），模型 api_key 因 AndroidKeyStore 绑 uid 需重填。
