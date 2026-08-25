# SFG → CKYC SFTP Pull Utility

Pulls the daily batch of LCPC zip files from the SFG/GMB server into the
CKYC web server's Main and Backup folders, for all 20 configured LCPC
folders in parallel. Matches Utility 1 of the CKYC Solution Architecture
Document.

- **Java 25**, plain **Spring Framework 7** (core container only — no
  Spring Boot), built with **Gradle** (no Maven).
- SFTP via **SSHJ** (`com.hierynomus:sshj`).
- Concurrency via `ExecutorService` — one virtual thread per LCPC folder
  by default (I/O-bound workload), or a configurable fixed thread pool.
- Packaged as a single runnable fat jar (Shadow plugin).

## Why it's safe to run all 20 folders in parallel

1. **Independent work units** – each LCPC folder is fetched by its own
   task; one folder's SFTP session, retries, and I/O never touch another
   folder's files or state.
2. **Per-LCPC locking** (`FileLockManager`) – an in-process lock stops two
   tasks in the same run from racing, and an OS-level file lock on disk
   stops two *overlapping runs of the jar itself* (e.g. a slow run plus
   the next cron tick) from double-processing the same LCPC.
3. **Atomic writes** (`FileTransferService`) – every file is downloaded to
   a temp file and only `move`d into the Main/Backup folder once complete,
   so nothing downstream ever sees a partially written zip.
4. **Timestamp tracking** (`TimestampTracker`) – the newest remote
   modified-time already pulled is persisted per LCPC, so re-running the
   utility (or a second overlapping instance that lost the lock race)
   never re-downloads a file it already has. State is also written
   atomically (temp file + `ATOMIC_MOVE`).
5. **Isolated SFTP sessions** – SSHJ's `SSHClient`/`SFTPClient` are not
   thread-safe, so every task opens its own connection; none is shared
   across threads.

## Project layout

```
build.gradle
settings.gradle
src/main/java/com/sbi/ckyc/sftp/
  SftpPullApplication.java        entry point
  config/AppConfig.java           Spring @Configuration + ExecutorService bean
  config/SftpProperties.java      typed view over application.properties
  model/LcpcConfig.java           one LCPC entry (code + name)
  model/FetchResult.java          per-LCPC outcome
  registry/LcpcRegistry.java      loads the 20 LCPC entries
  util/FileLockManager.java       per-LCPC in-process + cross-process locking
  util/TimestampTracker.java      "already fetched" state, persisted atomically
  util/NamedThreadFactory.java
  transfer/FileTransferService.java   SSHJ session + atomic download logic
  task/LcpcFetchTask.java         Callable<FetchResult>, one per LCPC
  service/SftpPullService.java    submits tasks to the executor, aggregates results
src/main/resources/
  application.properties          connection, path templates, concurrency, retry
  lcpc-list.properties             the 20 LCPC code/name entries
  simplelogger.properties
```

## Configuring the 20 LCPC folders

Edit `src/main/resources/lcpc-list.properties` (or an external copy on the
classpath at deploy time — see below):

```properties
lcpc.count=20
lcpc.1.code=10001
lcpc.1.name=MUMBAI_USER
...
lcpc.20.code=10020
lcpc.20.name=NAGPUR_USER
```

`code` is the 5-digit LCPC code used to build the SFG remote path
(`LCPC_<code>`); `name` is the `<LCPCName_User>` folder used on the
destination side, matching the SAD's naming convention.

## Configuring connection, paths, concurrency

All in `src/main/resources/application.properties`, overridable via
environment variables at runtime (`${SFG_HOST}`, `${SFG_USERNAME}`, etc.)
since Spring's placeholder resolution falls back to `System.getenv()`.
Key settings:

| Property | Purpose |
|---|---|
| `sftp.host`, `sftp.port`, `sftp.username`, `sftp.privateKeyPath` | SFG connection + key-based auth (preferred over password) |
| `sftp.remoteBasePathTemplate` | `/CKYC/REKYC/LCPC_%s/INPUT` |
| `sftp.localMainFolderTemplate` | `/REKYC/LCPC_INPUT/%s` |
| `sftp.localBackupFolderTemplate` | `/REKYC/LCPC_INPUT_ZIP/%s` |
| `sftp.useVirtualThreads` | `true` (default) → one virtual thread per LCPC; `false` → fixed pool sized by `sftp.threadPoolSize` |
| `sftp.maxRetries`, `sftp.retryBackoffMillis` | retry behaviour for transient SFTP failures |
| `sftp.stateFilePath`, `sftp.lockDirPath` | where "already fetched" state and lock files live |

## Build

Requires network access to Maven Central (this project was authored
offline, so run the build wherever that access exists — a dev laptop or
your CI runner, not necessarily the CKYC server itself):

```bash
./gradlew clean build
# fat jar at: build/libs/sftp-pull-utility-1.0.0.jar
```

(No `gradlew` wrapper jar is included here — run `gradle wrapper` once
with a local Gradle install to generate it, or use your own Gradle 8.x.)

## Run

```bash
export SFG_HOST=sfg.sbi.internal
export SFG_USERNAME=ckyc_svc
export SFG_PRIVATE_KEY_PATH=/opt/ckyc/config/id_rsa

java -jar sftp-pull-utility-1.0.0.jar
```

Exit code `0` = every LCPC succeeded, `1` = one or more LCPC failed
(check logs), `2` = fatal startup error. Wire the exit code into your
scheduler's alerting.

To point at a different `lcpc-list.properties` or `application.properties`
without rebuilding, put an edited copy earlier on the classpath, e.g.:

```bash
java -cp /opt/ckyc/config:sftp-pull-utility-1.0.0.jar com.sbi.ckyc.sftp.SftpPullApplication
```

## Scheduling

Run on a cron / systemd timer as frequently as the daily batch requires.
Overlapping invocations are safe (see locking above) — a run that starts
while a previous one is still processing a given LCPC will simply skip
that LCPC for this cycle and pick it up next time, rather than corrupting
in-flight downloads.
