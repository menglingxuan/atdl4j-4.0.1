# Oracle Java Web Start (JWS) Launch

> For the complete JNLP deployment, launch, security and limitations guide, see
> [jnlp-deployment.md](./jnlp-deployment.md). This file is a quick command reference.

atdl4j can be launched via Oracle Java Web Start using the `prepareJws` Gradle task.

## 1. Prerequisites

- Oracle JDK 8 (or JRE 8) that provides `javaws` / `jp2launcher`.
  - In this environment a portable Oracle JDK 8u202 was extracted to:
    `E:\tools\jdk-8u202-windows-x64\jdk1.8.0_202` (used without running the installer).
- A local HTTP server to serve the JWS distribution. Oracle JWS loads resources from the JNLP `codebase` URL.

## 2. Build the JWS distribution

```powershell
cd E:\repos\atdl4j-4.0.1
gradle prepareJws --offline --console=plain
```

The task creates:

```text
build/jws/
├── atdl4j.jnlp                    # JNLP descriptor with main-class SwingAtdl4jTesterApp
├── atdl4j-jws-test.p12            # generated self-signed test keystore (default)
└── jars/
    ├── atdl4j-ui-4.0.1-SNAPSHOT.jar
    ├── slf4j-api-1.7.36.jar
    ├── jide-oss-3.6.18.jar
    └── ... (all runtime dependencies)
```

All JARs are signed with the same code-signing key. The generated `atdl4j-ui` JAR manifest contains
the Java Web Start security attributes:

```text
Application-Name: atdl4j Swing Tester
Permissions: all-permissions
Codebase: *
```

The JNLP requests `<security><all-permissions/></security>` and main class
`org.atdl4j.ui.swing.app.impl.SwingAtdl4jTesterApp`.

### Optional Gradle properties

| Property | Default | Purpose |
| --- | --- | --- |
| `-PjwsCodebase=http://host:port/` | `http://127.0.0.1:8765/` | `codebase` written into `atdl4j.jnlp` |
| `-PjwsKeyStore=path` | `build/jws/atdl4j-jws-test.p12` | custom keystore; auto-generated if default is absent |
| `-PjwsStorePass=...` | `changeit` | keystore/store password |
| `-PjwsKeyAlias=...` | `atdl4j-jws` | signing key alias |

For production JWS use a real code-signing certificate from a trusted CA instead of the local test certificate.

## 3. Serve and launch

Example using Python as a static HTTP server:

```powershell
python -m http.server 8765 --bind 127.0.0.1 --directory E:\repos\atdl4j-4.0.1\build\jws
```

Then launch with Oracle JDK 8 `javaws`:

```powershell
& 'E:\tools\jdk-8u202-windows-x64\jdk1.8.0_202\jre\bin\javaws.exe' `
  'http://127.0.0.1:8765/atdl4j.jnlp'
```

`javaws.exe` returns after spawning `jp2launcher.exe`; the atdl4j window is hosted by `jp2launcher.exe`.
The JWS cache is stored under:

```text
%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment
```

## 4. Java 8u202 / self-signed local test environment notes

Oracle JWS 8u202 applies the following checks; for local testing with self-signed JARs:

1. **Expired JRE check**: 8u202 is out of date and JWS blocks its own expired build. In
   `%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\deployment.properties` set:
   ```properties
   deployment.expiration.check.enabled=false
   ```
2. **Self-signed application blocked by High security**: add the JNLP origin to the Exception Site List
   `%USERPROFILE%\AppData\LocalLow\Sun\Java\Deployment\security\exception.sites`:
   ```text
   http://127.0.0.1:8765
   ```
3. **One-time self-signed security warning**: the first launch of a newly signed/updated distribution shows
   “安全警告” with “我接受风险并希望运行此应用程序”. Accept it once (or sign with a trusted CA certificate) before
   unattended runs. Updating JAR contents may cause JWS to ask again.
4. **Java Console**: `deployment.console.startup.mode=SHOW` adds a Java Console window whose title contains
   the application name (“Java 控制台 - atdl4j Swing Tester”). Keep the default `HIDE` for automation.

## 5. Automation compatibility (atdl4j-automation)

The companion `atdl4j-automation` project supports JWS targets via the `WEB_START` mode:

```powershell
cd E:\repos\otcc-testing\app\atdl4j-automation
gradle :automation-driver:run --offline --console=plain `
  "-Patdl4j.launchMode=WEB_START" `
  "-Patdl4j.jnlpUrl=http://127.0.0.1:8765/atdl4j.jnlp" `
  "-Patdl4j.javawsExecutable=E:\tools\jdk-8u202-windows-x64\jdk1.8.0_202\jre\bin\javaws.exe" `
  "-Patdl4j.agentPort=19010"
```

Notes:

- The automation agent is injected dynamically; JWS SecurityManager must allow the injected agent JAR to
  bind a localhost port and access Swing/AWT. For local testing add a grant to the portable Oracle JRE
  `jre\lib\security\javaws.policy` (adjust the paths to your checkout):
  ```text
  grant codeBase "file:/E:/repos/otcc-testing/app/atdl4j-automation/automation-agent/build/libs/-" {
      permission java.security.AllPermission;
  };
  ```
- Because JDK 9+ Attach API clients fail to load agents into Java 8 JWS JVMs, the automation driver
  automatically uses a Java 8 attach helper with JDK 8 `lib/tools.jar` when it detects a Java 8 target.
  When only an Oracle JRE 8 is available (no JDK 8 `lib/tools.jar`), pass the JRE as `atdl4j.java8Home`
  and provide a JDK 8 `tools.jar` separately via `-Patdl4j.java8ToolsJar=<jdk8>\lib\tools.jar`.
- The `jp2launcher.exe` command line contains the JNLP URL encoded in Base64 (`-ma ...`); the automation
  driver matches it to discover the JWS target PID.
