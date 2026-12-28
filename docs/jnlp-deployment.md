# atdl4j JNLP 部署与启动指南

本文独立说明 atdl4j Swing Tester 应用通过 Oracle Java Web Start (JWS) / JNLP 的构建、部署、启动、安全配置与限制。配套的快速命令见 [java-web-start.md](./java-web-start.md)。

## 1. 总体方案

atdl4j 使用 `prepareJws` Gradle 任务生成一个标准 JNLP 分发目录：

```text
build/jws/
├── atdl4j.jnlp                    # JNLP 描述文件
├── atdl4j-jws-test.p12            # 默认自动生成的本地测试签名 keystore
└── jars/
    ├── atdl4j-ui-4.0.1-SNAPSHOT.jar
    ├── slf4j-api-1.7.36.jar
    ├── jide-oss-3.6.18.jar
    ├── org.eclipse.swt.win32.win32.x86_64-4.3.jar
    ├── jakarta.xml.bind-api-2.3.3.jar
    ├── jaxb-runtime-2.3.7.jar
    ├── log4j-*.jar
    └── ... (完整 runtimeClasspath)
```

- 主类：`org.atdl4j.ui.swing.app.impl.SwingAtdl4jTesterApp`
- 所有 runtime JAR 都会被复制到 `build/jws/jars/` 并使用同一证书签名
- `atdl4j.jnlp` 以相对路径引用 `jars/*.jar`
- 生成的 `atdl4j-ui` JAR Manifest 包含 JWS 高位安全所需属性：

```text
Application-Name: atdl4j Swing Tester
Permissions: all-permissions
Codebase: *
```

## 2. 构建 JNLP 分发

环境要求：

- 本地 Gradle（本工程验证版本 8.14.5；不需要 Gradle Wrapper）
- JDK 21 用于运行 Gradle 构建（`jarsigner`、`keytool` 来自构建 JDK）
- 目标运行环境使用 Oracle JDK 8 / JRE 8，因为只有 Oracle JDK 8 自带 `javaws` / `jp2launcher`
  - 本环境便携 JDK 8u202 路径：`E:\tools\jdk-8u202-windows-x64\jdk1.8.0_202`

构建命令：

```powershell
cd E:\repos\atdl4j-4.0.1
gradle prepareJws --offline --console=plain
```

`prepareJws` 是可重复执行的 `Copy` 任务，每次都重新复制 JAR、签名并生成 JNLP。

### 2.1 Gradle 属性

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `-PjwsCodebase=http://127.0.0.1:8765/` | `http://127.0.0.1:8765/` | 写入 JNLP 的 `codebase`，必须指向托管 `build/jws` 内容的根 URL，并以 `/` 结尾 |
| `-PjwsKeyStore=path` | `build/jws/atdl4j-jws-test.p12` | 自定义签名 keystore；默认路径不存在时自动生成自签名测试证书 |
| `-PjwsStorePass=...` | `changeit` | keystore / 私钥密码 |
| `-PjwsKeyAlias=...` | `atdl4j-jws` | 签名密钥别名 |

示例：

```powershell
gradle prepareJws --offline --console=plain `
  "-PjwsCodebase=http://192.168.1.10:8765/" `
  "-PjwsKeyStore=E:\secure\atdl4j-signing.p12" `
  "-PjwsStorePass=***" `
  "-PjwsKeyAlias=atdl4j"
```

> 本地测试默认生成自签名证书（CN=`atdl4j Local Test`），仅用于开发/验证；生产部署应使用受信任 CA 颁发的代码签名证书。

## 3. 生成的 JNLP 结构

默认生成的 `build/jws/atdl4j.jnlp` 类似：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jnlp spec="1.0+" codebase="http://127.0.0.1:8765/" href="atdl4j.jnlp">
  <information>
    <title>atdl4j Swing Tester</title>
    <vendor>atdl4j</vendor>
    <description>atdl4j Swing Tester launched with Oracle Java Web Start</description>
  </information>
  <security>
    <all-permissions/>
  </security>
  <update check="always" policy="always"/>
  <resources>
    <j2se version="1.8+" java-vm-args="-Dfile.encoding=UTF-8"/>
    <jar href="jars/atdl4j-ui-4.0.1-SNAPSHOT.jar"/>
    ...
  </resources>
  <application-desc main-class="org.atdl4j.ui.swing.app.impl.SwingAtdl4jTesterApp"/>
</jnlp>
```

关键点：

- `codebase` 必须与实际托管根 URL 完全一致（协议、主机、端口、路径前缀、末尾 `/`）；不要混用 `localhost` 与 `127.0.0.1`，否则 JWS 缓存、Exception Site List 和安全确认可能分别处理。
- `<security><all-permissions/></security>` 要求所有被引用的 JAR 都已签名；未签名或签名不一致的 JAR 会导致 JWS 拒绝启动。
- `<update check="always" policy="always"/>` 会在每次启动时检查 JNLP/JAR 更新；重建 JAR 后无需修改 URL，但 JWS 可能重新下载并再次弹出安全确认。
- `<j2se version="1.8+">` 表示目标使用 Java 8 或更高版本；Oracle JWS 本身仅存在于 Java 8。
- `application-desc` 指定 Swing Tester 主类；当前不需要命令行参数，策略 XML 在 GUI 中加载。

## 4. 部署方式

JWS 通过 JNLP 的 `codebase` 和相对 `href` 下载 JNLP 与 JAR。推荐使用静态 HTTP(S) 服务托管 `build/jws` 目录。

### 4.1 本地 HTTP 服务（已实测）

```powershell
cd E:\repos\atdl4j-4.0.1
python -m http.server 8765 --bind 127.0.0.1 --directory E:\repos\atdl4j-4.0.1\build\jws
```

验证服务可访问：

```powershell
Invoke-WebRequest http://127.0.0.1:8765/atdl4j.jnlp
```

### 4.2 其他静态服务器

- Nginx / IIS / Apache 等均可；建议对 `.jnlp` 返回 MIME 类型 `application/x-java-jnlp-file`，对 `.jar` 返回 `application/java-archive`。
- 必须支持 HTTP `GET`、`Last-Modified`/`Content-Length`，不要对 JNLP/JAR 做不明原因的压缩或重写。
- 生产环境建议使用 HTTPS（证书需被目标 JRE 信任），避免中间人篡改 JNLP/JAR。
- 不要将 JNLP 放在需要交互式登录/Cookie 的地址后面；JWS 下载流程不保证携带浏览器会话。

### 4.3 本地文件直接打开

理论上可尝试 `javaws file:/.../atdl4j.jnlp`，但 `codebase`、本地文件权限、JWS 安全策略与浏览器行为差异较大，**不作为推荐部署方式**。请使用 HTTP(S) 托管，并让 `codebase` 指向该地址。

## 5. 启动方式

### 5.1 手动启动

使用 Oracle JDK/JRE 8 的 `javaws`：

```powershell
& 'E:\tools\jdk-8u202-windows-x64\jdk1.8.0_202\jre\bin\javaws.exe' `
  'http://127.0.0.1:8765/atdl4j.jnlp'
```

实际进程模型：

1. `javaws.exe` 是包装启动器，通常很快退出（退出码 0）
2. 实际 JWS JVM 进程为 `jp2launcher.exe`
3. atdl4j 主窗口标题为 `atdl4j - The Open-Source Java Solution for FIXatdl (Swing)`，由 `jp2launcher.exe` 承载
4. `jp2launcher.exe` 的命令行中 JNLP URL 以 Base64 形式出现在 `-ma <base64>` 参数中

### 5.2 与自动化测试配合

`atdl4j-automation` 的 `WEB_START` 模式可直接调用 `javaws`，自动发现 `jp2launcher.exe` 目标 PID、注入 Java 8 兼容 Agent 并驱动 GUI：

```powershell
cd E:\repos\otcc-testing\app\atdl4j-automation
gradle :automation-driver:run --offline --console=plain `
  "-Patdl4j.launchMode=WEB_START" `
  "-Patdl4j.jnlpUrl=http://127.0.0.1:8765/atdl4j.jnlp" `
  "-Patdl4j.javawsExecutable=E:\tools\jdk-8u202-windows-x64\jdk1.8.0_202\jre\bin\javaws.exe" `
  "-Patdl4j.agentPort=19010" `
  "-Patdl4j.java8Home=E:\tools\jdk-8u202-windows-x64\jdk1.8.0_202"
```

> 上面 `java8Home` 示例路径应按实际 Java 8 目录填写（本环境为 `jdk1.8.0_202`）。如果机器上只有 Oracle JRE 8（无 JDK），可将 `java8Home` 指向 JRE 8 目录，并用 `-Patdl4j.java8ToolsJar=<JDK8>/lib/tools.jar` 单独提供 attach helper 所需的 `tools.jar`。`atdl4j-automation` 的 `EXTERNAL_ATTACH` 模式也可附加到已运行的 JWS 目标。

## 6. 安全说明

### 6.1 签名与权限模型

- JNLP 请求 `<all-permissions/>`，属于不受限制的本地权限；仅对可信来源部署。
- 所有 JAR 必须由**同一签名者**签名；签名不一致、JAR 被篡改或缺少签名会导致 JWS 阻止运行或警告。
- 主 JAR 需要 Manifest `Permissions: all-permissions`（`prepareJws` 已自动加入），否则 JWS 高位安全模式会报告 `Missing Permissions manifest attribute in main jar`。
- 自签名证书的发布者显示为“未知”，首次运行会有“安全警告”并要求勾选“我接受风险并希望运行此应用程序”。生产环境应使用受信任 CA 证书，避免用户手动接受风险。
- 更换 keystore、签名别名或重新签名 JAR 后，JWS 会视为新的发布者/内容，可能再次要求确认。

### 6.2 Java 8u202 高位安全限制

Oracle JDK 8u202 默认 High 安全级别会阻止自签名应用运行。本地自签名测试需要：

1. 在 `%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\security\exception.sites` 添加 JNLP 来源：
   ```text
   http://127.0.0.1:8765
   ```
2. 由于 8u202 已过 Oracle 支持期，JWS 会执行过期检查并阻止启动；本地测试可在
   `%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\deployment.properties` 设置：
   ```properties
   deployment.expiration.check.enabled=false
   ```
3. 首次/更新后接受一次“安全警告”对话框。
4. 如果开启 Java Console（`deployment.console.startup.mode=SHOW`），会额外出现标题含 “Java 控制台 - atdl4j Swing Tester” 的窗口；生产/自动化环境建议保持默认 `HIDE`。

以上仅适用于本地开发验证；生产环境应使用受支持 JRE、HTTPS、受信任证书和受控的 Exception Site List。

### 6.3 与动态自动化 Agent 的权限关系

普通用户通过 JWS 启动 atdl4j 不需要额外 Java 策略文件。但若使用 `atdl4j-automation` 动态注入 Agent，JWS SecurityManager 会对 Agent 代码检查 `SocketPermission`（绑定 localhost 控制端口）以及 Swing/AWT/文件访问权限。需要在目标 JRE 的 `jre\lib\security\javaws.policy` 中为 automation-agent JAR 添加定向授权，例如：

```text
grant codeBase "file:/E:/repos/otcc-testing/app/atdl4j-automation/automation-agent/build/libs/-" {
    permission java.security.AllPermission;
};
```

注意：

- 该授权只应指向受信任的本地 Agent JAR 路径，不要使用全局 `grant { permission java.security.AllPermission; }`。
- JDK 21 Attach API 无法直接向 Java 8u202 JWS 目标 `loadAgent`；`atdl4j-automation` 会使用 JDK 8 `lib/tools.jar` 的 attach helper 完成注入。仅安装 JRE 8 时可用 `-Patdl4j.java8ToolsJar=...` 单独提供 `tools.jar`。
- JWS SecurityManager 下 Agent HTTP 线程没有应用 AWT AppContext，Agent 通过应用 AppContext 的 EventQueue 派发 Swing/AWT 操作；这是自动化兼容实现，不改变 atdl4j 自身 JNLP 的安全边界。
- Agent HTTP API 仅监听 `127.0.0.1` 且无认证，仅可在可信本机环境使用。

### 6.4 部署安全建议

- 使用 HTTPS 提供 JNLP/JAR，证书由目标 JRE 信任。
- 限制 `build/jws` 目录权限与发布流程；不要在 JAR/JNLP 中放置密钥、口令或敏感数据。
- 使用正式代码签名证书并保护 keystore 密码；不要把测试 keystore 或私钥提交到源码仓库。
- 生产环境不要禁用 JRE 过期检查，不要依赖 Exception Site List 绕过证书校验。
- 校验发布产物：`jarsigner -verify -verbose -certs build\jws\jars\*.jar`。

## 7. 缓存、更新与日志

JWS 用户数据目录：

```text
%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment
├── deployment.properties     # 用户级 JWS 配置
├── security\exception.sites  # Exception Site List
├── security\...              # revoke/blacklist 等安全缓存
├── cache\6.0\...             # JNLP/JAR 缓存
└── log\javaws_<pid>_*.trace  # 开启 trace 后的启动日志
```

更新与缓存注意事项：

- `<update check="always" policy="always"/>` 会在启动时向服务器检查更新；重建 JAR 后通常会自动重新下载。
- 如果缓存未刷新，可关闭所有 JWS 进程后删除 `cache\6.0` 下的缓存（或删除 `%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\cache\6.0`）；清除缓存后首次安全确认可能再次出现。
- 修改 `codebase`（包括主机名/端口/路径）会被 JWS 视为新的缓存键与安全来源。
- 开启调试日志（仅排查时使用）：

```properties
deployment.log=true
deployment.trace=true
```

日志位于 `%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\log\javaws_<pid>_*.log` 与 `.trace`。调试结束后建议关闭 `deployment.trace` 以减少日志和磁盘占用。

## 8. 限制与已知问题

### 8.1 Java Web Start 平台限制

- Oracle Java Web Start 仅存在于 Oracle JDK/JRE 8；JDK 11+ 已移除 `javaws`。
- 常见 OpenJDK 8 发行版（如 Temurin/Adoptium 8u504）通常不包含 `javaws`（无 `javaws.exe`/`jp2launcher.exe`），不能直接运行 JNLP 应用。
- `javaws` 必须能在目标操作系统上运行，且 JWS 需要可用的桌面图形会话；无头环境无法显示 Swing GUI。

### 8.2 签名与 JWS 安全限制

- 自签名证书在 High 安全级别默认被阻止；需 Exception Site List + 手动接受风险，无法用于严格无人值守的生产发布。
- JWS `all-permissions` 应用拥有本地不受限权限；请只部署可信 JNLP 内容并保护 HTTP(S) 分发通道。
- 修改 JAR/JNLP 内容后可能触发 JWS 重新下载和重新安全确认；CI/自动化环境需预先完成确认或使用受信任证书。
- 本工程的 `prepareJws` 仅给主 JAR 添加了 `Permissions`/`Codebase`/`Application-Name` Manifest 属性；所有依赖 JAR 已签名，但某些更严格 JWS 环境可能要求每个 JAR 都具有此类 Manifest 属性，此时需要额外处理依赖 JAR 的 Manifest。
- JWS 对 JNLP 的 `java-vm-args` 有白名单限制；不要在 JNLP 中依赖任意 JVM 参数或 `-Djava.security.policy=...` 修改安全策略。

### 8.3 部署与运行限制

- JNLP 与所有 JAR 必须能通过 `codebase` URL 匿名 GET 下载；需要登录、Cookie、客户端证书或特殊 Header 的地址不适用。
- JWS 会下载 JNLP 中列出的所有 `jar` 资源；当前 `prepareJws` 包含 SWT 运行时等 atdl4j 完整 runtimeClasspath，因此包体较大。若裁剪 JAR，必须确认 Swing Tester 运行时不加载被裁剪类。
- JWS 中使用的是目标 JRE 的 Java 8 运行环境，不受构建 JDK 21 的运行时行为影响；`log4j.configurationFile` 等系统属性不会由 Gradle `runSwing` 任务注入，默认使用 JAR 内日志配置（可能较嘈杂）。
- JWS 会创建多个 AWT `AppContext`/EDT，以及可选的 Java Console、splash 等额外窗口；窗口 ID 不保证为 `w0`。手动调试时请用 `/windows` 或窗口标题识别主窗口，不要假设只有一个顶层窗口。
- 在 JWS SecurityManager 沙箱下，若未授予 `all-permissions` 或相应策略，应用读取本地策略 XML、绑定 Agent 端口或写入端口文件会被拒绝；可使用 URL 策略并配合 `atdl4j-automation` 的 `WEB_START`/`EXTERNAL_ATTACH` 权限配置。
- `jp2launcher.exe` 命令行格式随 Oracle 8u 版本/平台可能变化；自动化目标发现已支持 `jp2launcher` 与 Base64 JNLP URL，必要时可通过 `atdl4j-automation` 的 `target-pid`/`target-process-match` 指定。

### 8.4 常见故障

| 现象 | 原因与处理 |
| --- | --- |
| `javaws: command not found` / 无 `javaws.exe` | 使用了 OpenJDK/Temurin 8 或 JDK 11+；改用含 JWS 的 Oracle JDK 8 |
| 首次启动弹“已阻止 Java 应用程序 / 自签名应用” | High 安全级别阻止自签名；配置 Exception Site List，或使用受信任证书签名 |
| 首次启动弹“安全警告 - 我接受风险并希望运行此应用程序” | 自签名首次/更新后的确认；勾选并点击“运行”，或改用受信任 CA 证书 |
| 启动后立即退出或提示 JRE 过期 | 8u202 过期检查；本地测试设置 `deployment.expiration.check.enabled=false` 并重启 JWS（必要时先退出 JWS 再重新启动以刷新配置） |
| `Missing Permissions manifest attribute in main jar` | 主 JAR Manifest 缺少 `Permissions: all-permissions`；确认使用 `prepareJws` 重新构建并签名 |
| 应用能启动但动态 Agent 报 `SocketPermission` 拒绝 | JWS SecurityManager 未授权 Agent JAR；在目标 JRE `javaws.policy` 添加针对 Agent JAR 的定向 grant |
| 修改 JAR 后仍运行旧代码 | JWS 缓存未更新；确认 `update check="always"`，关闭 JWS 后清理 `cache\6.0` |
| 修改 `codebase` 后不确定/安全提示 | 新 codebase 是新来源/新缓存；重新配置 Exception Site List 并接受首次确认 |
| Java Console 窗口干扰自动化 | 将 `deployment.console.startup.mode` 设为 `HIDE`（默认）；自动化代码也会排除控制台窗口 |
