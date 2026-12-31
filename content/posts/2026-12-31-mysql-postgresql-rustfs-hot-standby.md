+++
title = '三种数据热备的共性与坑：MySQL、PostgreSQL 与 RustFS 主从复制实践'
date = '2026-12-31T10:30:00+08:00'
slug = 'mysql-postgresql-rustfs-hot-standby'
draft = false
tags = ['mysql', 'postgresql', 'rustfs', '运维', '数据库', '主从复制']
+++

> 同一天里，我给同一对主机上的三份数据配了热备：MySQL 8.4 的异步复制、PostgreSQL 18.7 的物理流复制、RustFS 1.0.7 的存储桶复制。机制各不相同，但"备端只读、位点成对、改配置先备份、热备不是备份"这几条原则一模一样。这篇笔记把三种做法和遇到的坑放在一起对比。

业务写入只落在主端 `10.0.0.10`，备端 `10.0.0.11` 平时不承接业务写入。三份数据分别是：MySQL 里的 Nacos 配置库、PostgreSQL 里的两个业务库、RustFS 里的对象桶。目标是给每份数据留一份"热"的副本——主端还在跑，备端持续同步；坏了能顶上，但不要自动顶。

先给结论：

- 三种方案都是**异步**的（RustFS 可选同步，默认仍是异步），主端故障时尚未送达的提交可能丢失；三套配置都**没有自动切换**。
- 三种方案都会把**误删、误改**原样同步到备端——热备解决的是"机器挂了"，不是"数据没了"。
- 下面所有 IP、主机名做了脱敏（主端 `10.0.0.10`，备端 `10.0.0.11`），`server_id`、库名也换成了通用写法，命令里的地址、账号、路径请按自己的环境替换。

<!-- more -->

---

## 一、先看全貌

```mermaid
flowchart LR
    subgraph primary ["主端 10.0.0.10"]
        APP["业务应用"]
        MY_P["MySQL 8.4.13<br/>server_id=1"]
        PG_P["PostgreSQL 18.7<br/>primary"]
        RFS_P["RustFS 1.0.7<br/>源桶"]
    end
    subgraph standby ["备端 10.0.0.11"]
        MY_S["MySQL 8.4.13<br/>server_id=2 · 只读"]
        PG_S["PostgreSQL 18.7<br/>standby · 只读"]
        RFS_S["RustFS 1.0.7<br/>目标桶"]
    end
    APP --> MY_P
    APP --> PG_P
    APP --> RFS_P
    MY_P -->|"binlog 文件位点"| MY_S
    PG_P -->|"WAL 流复制"| PG_S
    RFS_P -->|"桶复制规则"| RFS_S
```

| 项目 | MySQL 8.4.13 | PostgreSQL 18.7 | RustFS 1.0.7 |
| :--- | :--- | :--- | :--- |
| 复制单位 | binlog 事件 / 事务 | WAL 记录 | 对象版本 |
| 复制方式 | 异步，文件位点（无 GTID） | 异步物理流复制 | 存储桶复制，默认异步 |
| 备端用途 | 只读，Nacos 停用待机 | 只读查询 | 目标桶（另一套独立 RustFS） |
| 进度怎么看 | `SHOW REPLICA STATUS` 的文件与位点 | LSN，`pg_stat_replication` / `pg_stat_wal_receiver` | 规则状态 + 目标对象（没有全局位点） |
| 写保护 | `read_only` + `super_read_only` | 恢复模式只读（`standby.signal`） | 目标桶本身仍可写，靠凭据与流程收敛 |
| 传输加密 | TLS 1.3（未校验证书） | 未启用（`sslmode=disable`） | 控制台有 `Use TLS` 选项，按实际配置确认 |
| 自动切换 | 无 | 无 | 无 |

---

## 二、三种热备，备的都是"变更流"

先记住这五条，后面三套系统的命令都只是它们的变体。

### 1. 复制的不是文件，是变更

MySQL 复制 binlog 事件，PostgreSQL 复制 WAL 记录，RustFS 复制对象版本。备端拿到的都是"主端发生过什么"，一路回放。这也是为什么误删会同步、表结构变更会同步——只要它进了日志，就会被忠实复制。

### 2. 位点要成对，而且"看到了"不等于"追平了"

- MySQL：主端 `SHOW BINARY LOG STATUS` 的 `File`/`Position` 是主库当前位点；备端 `Relay_Source_Log_File`/`Exec_Source_Log_Pos` 是备库回放到的位点。只有**同一日志文件**下比较才有意义，跨文件不能直接相减。
- PostgreSQL：LSN 是 WAL 里的位置；主端的 `gap_bytes`（当前 LSN 与备端回放 LSN 之差）和备端的 `pending_bytes`（已收到未回放）是两回事。
- RustFS：没有全局位点，只能看规则状态和具体对象是否已在目标桶。

只看一个数字会骗自己：MySQL 的 `Seconds_Behind_Source=0` 只说明已收到的日志执行完了（接收与回放之间没有积压），不代表主库的新提交都已经到备端；PG 备端 `pending_bytes=0` 也只说明收到的 WAL 都回放完了，不代表主库没有更新的 WAL。**永远主、备两端一起看。**

### 3. 三件事各管各的：只读、账号、加密

- 只读保护防误写；
- 专用复制账号保证权限最小化：MySQL 用 `REPLICATION SLAVE` 权限的 `repl_mysql`，PG 的 `repl_pg` 不是超级用户且 `pg_hba` 只允许备端 IP 发起物理复制，RustFS 用只授权目标桶的凭据；
- 加密是传输安全。**加密了 ≠ 校验了对端身份**：MySQL 现场是 TLS 1.3，但 `Source_SSL_Verify_Server_Cert=No`；PostgreSQL 干脆 `sslmode=disable`，只能靠内网隔离兜底。

### 4. "改文件"和"改运行值"是两回事

MySQL 的 `SET PERSIST` 写 `mysqld-auto.cnf`，PG 的 `ALTER SYSTEM` 写 `postgresql.auto.conf`。文件里注释掉了，不代表运行值是关；反过来，改了正式配置文件，也不代表运行的实例已经生效。判断"现在是什么值、下次重启是什么值、值从哪来"：MySQL 查 `performance_schema.variables_info` 和 `persisted_variables`，PG 查 `pg_settings` 的 `source`、`sourcefile`、`pending_restart`。

### 5. 热备不是备份，也不是自动接管

三套方案都把"变更"复制到另一台主机：主端误删一行、误 drop 一张表、误删一个对象，备端很快也删。备端和主端在同一个机房、同一套运维权限下，隔离不了人为事故。三套配置里**都没有自动切换**；故障接管是另一套需要审批和演练的流程（放到第七节说）。独立备份、时间点恢复、定期恢复演练必须另行安排。

---

## 三、MySQL 8.4：文件位点 + 中继日志

### 3.1 形态与关键参数

主端 `server_id=1`，备端 `server_id=2`，版本都是 8.4.13，`gtid_mode=OFF`，按 binlog 文件 + 位点复制。主端 binlog 保留 30 天（`binlog_expire_logs_seconds=2592000`）。注意：**这是过期清理参数，不是"保证能回溯 30 天"**。

备端 `[mysqld]` 里与复制相关的参数：

```ini
[mysqld]
server-id=2
relay-log=relay-bin
relay-log-recovery=ON
relay-log-purge=ON
event-scheduler=OFF
```

- `server-id` 在复制拓扑里必须唯一，绝不能和主端一样；
- `relay-log-recovery` 让异常重启后按已执行进度恢复中继日志，前提是主端还留着需要的 binlog；
- `relay-log-purge` 自动清理不再需要的中继日志（只清备端的，不会动主库 binlog）；
- `event-scheduler=OFF`：备端待机期间不执行定时事件，避免和主端重复执行；
- 两台机器上的目录名可能完全一样，但文件彼此独立。**改哪台的行为，就查哪台的启动参数；不要把备端的 my.cnf 整份复制给主端。**

### 3.2 只读保护为什么在 my.cnf 里是注释？

备端必须全量导入一次数据，导入期间要能写；所以 `read-only` 和 `super-read-only` 在 `my.cnf` 里是注释状态。导入完成后再用 SQL 打开，并 `PERSIST` 下来：

```sql
-- 在备端执行；导入完成、确认备端身份后再做
SET PERSIST read_only=ON;
SET PERSIST super_read_only=ON;
```

这里最容易踩的坑：

- `SET PERSIST` 的值写进 `data/mysqld-auto.cnf`，由 MySQL 自己维护，**不要手改、不要删除、不要从主端复制**；只恢复 `my.cnf` 也不会清掉它。
- `data/auto.cnf` 是另一个东西：实例 UUID，别从主端覆盖过来。
- 接管时反过来：确认旧主已隔离后，先 `super_read_only=OFF` 再关 `read_only`。

核对运行值：

```sql
SELECT @@hostname, @@GLOBAL.read_only, @@GLOBAL.super_read_only;
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.persisted_variables
WHERE VARIABLE_NAME IN ('read_only','super_read_only');
```

两项运行值都应为 1；持久化查询用来确认"下次启动是什么值"，不能替代当前值检查。

### 3.3 初始化：快照和位点必须来自同一次导出

备端的数据来自主端的一次一致性快照，增量从快照对应的位点开始。先导出一份（下面是已上线实例的重建参考，日常不需要重导）：

```bash
sudo -u mysql /opt/data/mysql/app/bin/mysqldump --no-defaults \
  --socket=/opt/data/mysql/run/mysql.sock -u root -p \
  --single-transaction --source-data=2 --quick --no-tablespaces \
  --set-gtid-purged=OFF --hex-blob --routines --events --triggers \
  --default-character-set=utf8mb4 \
  --result-file=/var/backups/mysql48_replication/mysql48_full.sql \
  --databases nacos_config
```

几个关键参数：

- `--single-transaction`：InnoDB 的一致性快照，导出过程不锁表（取位点时可能短暂加锁）；
- `--source-data=2`：把导出时刻的 binlog 文件名和位点写成注释，**这就是增量的起点**；
- `--set-gtid-purged=OFF`：没用 GTID；
- `--quick`、`--hex-blob`、`--routines`、`--events`、`--triggers`：避免漏对象、避免二进制内容被转义坏。

导出后经 SSH 传到备端并校验 SHA256，再在备端导入。两个坑：

1. **不要用导出后再查一次主库最新位点当起点**，那之间提交的事务会丢；
2. 快照里带着重建同名表的语句，**不要在已经运行、已有数据的备端重复导入**。

### 3.4 建通道：地址、凭据、起点

`SOURCE_HOST` 之类的参数**写在通道里，不写在 my.cnf 里**。下面只用于新通道或重建，已经在跑的通道不要直接照抄执行：

```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='10.0.0.10', SOURCE_PORT=3306,
  SOURCE_USER='repl_mysql', SOURCE_PASSWORD='<受控注入>',
  SOURCE_LOG_FILE='binlog.000008', SOURCE_LOG_POS=1290735,
  SOURCE_AUTO_POSITION=0, SOURCE_SSL=1;
START REPLICA;
```

| 参数 | 说明 |
| :--- | :--- |
| `SOURCE_HOST` / `SOURCE_PORT` | 备端主动连接主端，填主端地址，不是自己的监听地址 |
| `SOURCE_USER` / `SOURCE_PASSWORD` | 主端上的专用复制账号；密码用工具受控注入，不落 my.cnf、不写工单 |
| `SOURCE_LOG_FILE` / `SOURCE_LOG_POS` | **成对**取自同一份快照；文件轮转后文件名会变 |
| `SOURCE_AUTO_POSITION` | `0`：按文件位点复制，不是 GTID 自动定位 |
| `SOURCE_SSL` | `1`：要求加密传输；但没开启服务器证书身份校验 |

主端的复制账号只允许备端 IP 连接、要求 SSL：

```sql
SHOW GRANTS FOR 'repl_mysql'@'10.0.0.11';
```

密码轮换时要同时安排备端更新，且不要出现在终端命令、my.cnf 或工单里。连接元数据保存在 MySQL 内部的 `mysql.slave_master_info` 中，不要手编、不要截图导出。

### 3.5 巡检：线程、位点、错误、过滤

备端：

```sql
SELECT @@hostname, @@server_id, @@GLOBAL.read_only,
       @@GLOBAL.super_read_only, @@GLOBAL.event_scheduler;
SHOW REPLICA STATUS\G
```

重点看这些字段：

| 字段 | 正常值 / 怎么判断 |
| :--- | :--- |
| `Source_Server_Id` | 应为主端的 `1` |
| `Replica_IO_Running` / `Replica_SQL_Running` | 都为 `Yes`；`No`、`Connecting` 或查不到都算异常 |
| `Seconds_Behind_Source` | `0` 表示接收与回放之间没有积压；`NULL` 不能当 0 |
| `Last_IO_Errno` / `Last_SQL_Errno` | 都应为 0；非零要记录错误和脱敏上下文 |
| `Relay_Source_Log_File` / `Exec_Source_Log_Pos` | 回放进度；`Read_Source_Log_Pos` 与它之差反映回放是否积压 |
| 过滤项 / `Auto_Position` | 库表过滤应为空，`Auto_Position=0`；不要擅自加排除规则 |

主端：

```sql
SHOW BINARY LOG STATUS;

SELECT t.PROCESSLIST_HOST, t.PROCESSLIST_COMMAND,
       s.ssl_version, s.ssl_cipher
FROM performance_schema.threads t
LEFT JOIN sys.session_ssl_status s ON s.thread_id = t.THREAD_ID
WHERE t.PROCESSLIST_USER = 'repl_mysql';
```

现场看到备端 IP、`Binlog Dump`、`TLSv1.3`、`TLS_AES_128_GCM_SHA256`，但 `Source_SSL_Verify_Server_Cert=No`——加密是加密了，主端身份没校验。

比较位点的方法：先查主端 `SHOW BINARY LOG STATUS` 记下 `File`/`Position`，再查备端 `SHOW REPLICA STATUS` 的 `Relay_Source_Log_File` 与 `Exec_Source_Log_Pos`。只有同一来源、同一日志序列才能判断是否追到，跨文件不能相减。

### 3.6 异常处理

| 现象 | 处理 |
| :--- | :--- |
| IO 为 `No` 或持续 `Connecting` | 查主端 3306、网络、复制授权、TLS，以及主端 binlog 是否还覆盖备端需要的位点 |
| SQL 为 `No` | 查 `Last_SQL_Error` 和 `performance_schema.replication_applier_status_by_worker` 的工作线程错误，排查重复键、表结构偏差、账号定义冲突；**禁止跳过事务掩盖差异** |
| 双线程都是 `Yes` 但延迟增加 | 连续采样位点，对比网络接收、回放速度、磁盘负载和长事务；单次延迟数字不是一致性证明 |
| 需要的 binlog 已被清理 | 先找归档；补齐不了就按新快照 + 新位点重建，**不能跳到主库最新位置** |

还有两个容易忽略的点：

- **重试次数有限。** 现场 `Connect_Retry=60` 秒、`Source_Retry_Count=10`，也就是大约 10 次重试后 IO 线程就不再自动重连了。长时间断连后要人工确认并重新 `START REPLICA`，再立刻复查。
- **复制范围比快照范围大。** 通道不设库表过滤，主端写入 binlog 的新库新表都会同步过来；但 `mysql` 系统库没被快照覆盖，备端的旧账号和授权不保证和主端一致。接管时要单独核对本地账号（例如 Nacos 用的 `nacos`@`127.0.0.1`）。
- **文件复制不等于状态复制。** Nacos 服务端、控制台、服务注册状态、操作系统文件都不在 MySQL 复制范围内。备端 Nacos 停用待机（`inactive`、`disabled`），接管时先确认**服务端和控制台两份 `application.properties`** 都指向本机库，再启动。

---

## 四、PostgreSQL 18.7：整实例的物理流复制

### 4.1 形态

主端 `10.0.0.10:5432`，备端 `10.0.0.11:5432`，两边集群标识（system identifier）相同——说明这是同一份数据的克隆，不是另一个实例。复制范围是**整个实例**：`postgres` 和两个业务库全带上。启动验收时两边都报 `streaming`，备端处于只读恢复状态。

我这边的重要配置：

| 参数 | 主端 | 备端 |
| :--- | :--- | :--- |
| `wal_level` | `replica` | — |
| `max_wal_senders` | `10` | — |
| `max_replication_slots` | `10`（上限，**没配永久复制槽**） | — |
| `archive_mode` | `off`（未开 WAL 归档） | — |
| `wal_keep_size` | `1GB`（通过 `ALTER SYSTEM`） | — |
| `hot_standby` | — | `on` |
| `primary_conninfo` | — | 见 4.4 |
| 复制加密 | 未启用（`sslmode=disable`） | — |

复制账号 `repl_pg` 不是超级用户，只用于物理复制。没有归档、没有复制槽，意味着**备端断连超过 WAL 保留量，就只能重做基础备份**。

### 4.2 pg_hba.conf：先精准放行，再把该账号其余入口全拒绝

主端 `pg_hba.conf` 给复制账号写了五条规则，顺序很重要：

```conf
# 只允许备端 IP 用 repl_pg 拉物理复制日志，密码认证
host  replication  repl_pg  10.0.0.11/32  scram-sha-256
# 拒绝该账号从其他地址发起复制
host  replication  repl_pg  all            reject
# 拒绝该账号通过主端本地 Unix 套接字做复制
local replication  repl_pg                 reject
# 拒绝该账号通过 TCP 登录普通数据库（包括从备端登录）
host  all          repl_pg  all            reject
# 拒绝该账号通过主端本地 Unix 套接字登录普通数据库
local all          repl_pg                 reject
```

`pg_hba.conf` 是**第一条匹配生效**，认证失败也不会继续往下找，所以放行必须写在拒绝之前。备端换 IP 时只改第一条里的 `/32`，不要图省事放开成整个网段。

改完先验证，再重载：

```sql
SELECT rule_number, file_name, line_number, type, database, user_name,
       address, netmask, auth_method, error
FROM pg_hba_file_rules
ORDER BY rule_number;

SELECT pg_reload_conf();
```

- `pg_hba_file_rules` 的 `error` 必须为空，放行规则也确实排在拒绝规则之前；
- `pg_reload_conf()` 返回 `true` 只代表信号已发出，不代表已经生效；
- 老连接不会重新认证；
- **`pg_hba.conf` 不会随 WAL 复制**，两台各自维护，别指望主端改了备端自动变。

### 4.3 改参数：ALTER SYSTEM 与 WAL 保留

主端为备端保留的 WAL 下限用 `wal_keep_size` 设置，我这边是 1GB，通过 SQL 写入自动配置文件：

```sql
SHOW wal_keep_size;
ALTER SYSTEM SET wal_keep_size = '1GB';
SELECT pg_reload_conf();
SHOW wal_keep_size;

SELECT setting, unit, sourcefile, pending_restart
FROM pg_settings
WHERE name = 'wal_keep_size';
```

- `ALTER SYSTEM` 写的是 `postgresql.auto.conf`，不要用编辑器直接改它；优先级是**启动命令行 > 自动配置文件 > 主配置文件**，同一参数别在两处重复改；
- `ALTER SYSTEM` 必须单独执行，不能放进事务；
- 回退时只 `RESET` 这一个参数，别 `RESET ALL`；
- `wal_keep_size` 是**下限**不是磁盘上限，也不是固定保留天数；它不能替代归档或复制槽。

### 4.4 备端配置：primary_conninfo 与密码文件

备端 `postgresql.conf`：

```conf
listen_addresses = '127.0.0.1,10.0.0.11'
port = 5432
hot_standby = on
primary_conninfo = 'host=10.0.0.10 port=5432 user=repl_pg application_name=pg49 sslmode=disable passfile=/opt/data/postgresql/repl_pg.pass connect_timeout=10'
```

| 字段 | 说明 |
| :--- | :--- |
| `host` / `port` | 指向上游主库，不是自己的监听地址 |
| `user` / `application_name` | 专用复制账号；`pg49` 是主端巡检视图里看到的备库名 |
| `passfile` | 备端本地的密码文件，密码不写进连接串 |
| `sslmode` | `disable`：这条链路没有传输加密 |
| `connect_timeout` | 单次连接超时秒数，不代表复制延迟 |

`passfile` 只在备端，属主 `postgres`、权限 `0600`，格式是：

```text
10.0.0.10:5432:replication:repl_pg:<密码>
```

第三项填 `replication`，不是业务库名；密码里的冒号和反斜杠要用反斜杠转义。改完用下面的命令测一条**新连接**（它只验证连接，不代表复制追平）：

```bash
sudo -u postgres /opt/data/postgresql/app/bin/psql -X -w \
  -d 'host=10.0.0.10 port=5432 dbname=replication user=repl_pg replication=true sslmode=disable passfile=/opt/data/postgresql/repl_pg.pass connect_timeout=5' \
  -c 'IDENTIFY_SYSTEM;'
```

返回的 `systemid` 要和主端一致。`-w` 禁止交互输入密码，方便确认密码文件真的可用。

另外别漏了 `data/standby.signal`：空文件，标记"启动时进入恢复/备库模式"，删了它备库就不再是备库。

生效方式：

- 改 `primary_conninfo`：重载即可触发 WAL 接收进程重连；
- 改 `listen_addresses`、`port`、`hot_standby`：要重启；
- 改完先用 `pg_file_settings` 查语法错误，再做 `pg_reload_conf()`；`pg_settings.pending_restart` 能看到哪些改动还需要重启：

```sql
SELECT sourcefile, sourceline, name, error FROM pg_file_settings
WHERE error IS NOT NULL;
```

### 4.5 巡检：主端看发送，备端看接收和回放

主端：

```sql
SELECT now() AS checked_at, application_name, client_addr,
       state, sync_state, replay_lsn,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS gap_bytes
FROM pg_stat_replication
WHERE application_name = 'pg49';
```

应有 1 行，`state=streaming`、`sync_state=async`（刚启动可能短暂 `catchup`）。0 行说明没找到这个发送连接；`gap_bytes` 是字节数不是秒数；`NULL` 不能当 0。

备端：

```sql
SELECT pg_is_in_recovery() AS is_standby,
       current_setting('transaction_read_only') AS read_only;

SELECT status, sender_host, sender_port, received_tli,
       flushed_lsn, last_msg_receipt_time
FROM pg_stat_wal_receiver;

SELECT pg_last_wal_receive_lsn() AS received,
       pg_last_wal_replay_lsn() AS replayed,
       pg_wal_lsn_diff(pg_last_wal_receive_lsn(),
                       pg_last_wal_replay_lsn()) AS pending_bytes;
```

- `is_standby=true` 且 `read_only=on`，但**只读本身不能证明还在接收日志**；
- `pg_stat_wal_receiver` 应有一条来自主端 IP:5432 的 `streaming` 记录；
- `pending_bytes` 衡量"已收到未回放"；即使它是 0，也要结合主端 `gap_bytes` 判断；
- 业务空闲时，`last_msg_receipt_time` 比较旧不一定代表掉线。

### 4.6 数据验收与登录排查

流复制"看起来正常"不等于业务数据能对上。在主端提交后，用 LSN 卡一个点，再到备端验证回放到了这个点：

```sql
-- 主端：记下目标位置
SELECT now() AS checked_at, pg_current_wal_lsn() AS target_lsn;
```

```sql
-- 备端：把占位符换成上一步完整的目标位置
SELECT pg_is_in_recovery() AS is_standby,
       pg_last_wal_replay_lsn() AS replayed,
       pg_last_wal_replay_lsn() >= '<目标位置>'::pg_lsn AS caught_up;
```

两个都为 `true` 后，再在主备两端按主键查同一行，比对业务字段。**表清单一致不是数据一致的证明**：UNLOGGED 表根本不会通过物理流复制同步。

现场还踩过一个登录问题：图形客户端连备端报 `password authentication failed（SQLSTATE 28P01）`。排查顺序是：

1. 先区分身份：业务查询用已授权的业务只读角色；`postgres` 是管理账号；`repl_pg` 只允许复制、不能登录普通库；服务器本地 `psql` 走的是 Unix 套接字，和远程密码认证是两条路。
2. 确认连接的是备端 `10.0.0.11:5432`，清掉客户端保存的旧密码，用主端上验证过的同名角色凭据重试。
3. 查角色本身：`SELECT rolname, rolcanlogin, rolvaliduntil FROM pg_roles WHERE rolname = 'postgres';`，别查密码散列，也别直接重置主库密码。
4. 最后在备端本机用套接字登录，查 `pg_hba_file_rules` 看来源地址和认证规则。

不要为了一个客户端登录去放开 `trust`、删拒绝规则或反向切主备。登录结果和复制链路状态要分开记录。

### 4.7 异常处理

| 现象 | 处理 |
| :--- | :--- |
| 备端 `pg_is_in_recovery()` 为 `false` | 先阻断对备端的业务写入，确认是不是已有人切主；核实两端角色、时间线，避免双主，不要直接接回旧主 |
| 主端查不到 `pg49`，或备端接收视图为空 | 查服务、网络、5432、密码文件权限、主端 `pg_hba.conf` 和两边日志 |
| `gap_bytes` 持续增长 | 接收落后看网络与上游；回放落后看磁盘、冲突、是否暂停恢复 |
| 提示所需 WAL 已移除 | 找归档；补不齐就重新做基础备份，**不能跳过日志、删 `standby.signal` 或强制提升** |
| 主端不可用 | 本方案没有自动切换；先停写、隔离旧主，评估可接受的数据损失，获批后按演练方案切 |

---

## 五、RustFS 1.0.7：对象存储的存储桶复制

### 5.1 单机进程，两个端口

RustFS 是 Rust 写的 S3 兼容对象存储。现场是两个独立实例（不是集群），启动命令几乎一样：

```bash
# 主端
/opt/data/rustfs/app/rustfs server --address 10.0.0.10:9100 \
  --console-enable --console-address 10.0.0.10:9101 \
  /opt/data/rustfs/data

# 备端
/opt/data/rustfs/app/rustfs server --address 10.0.0.11:9100 \
  --console-enable --console-address 10.0.0.11:9101 \
  /opt/data/rustfs/data
```

- `9100`：S3 API 端口；
- `9101`：控制台端口；
- 最后一个参数是数据目录；
- 两个节点版本一致：RustFS 1.0.7，`rustc 1.100.0`。

查实际运行参数别靠记忆，看进程命令行和版本：

```bash
sudo cat /proc/<pid>/cmdline | tr '\0' ' '
sudo /opt/data/rustfs/app/rustfs --version
```

两条启动命令里都没看到 TLS 选项；复制是否加密，要看控制台规则里的 `Use TLS` 和实际配置，不能因为复制"在内网"就默认安全。

### 5.2 桶复制：远程目标 + 规则

RustFS 的存储桶复制分两层：

1. **远程目标（remote target）**：目标端点、目标桶、访问凭据，注册后生成一个 target ARN；
2. **复制规则**：挂在源桶上，引用这个 target ARN，决定复制哪些对象、复制哪些删除行为。

几个前提和事实：

- **源桶和目标桶都必须开启版本控制**；规则生效期间不要暂停源桶版本控制；
- 复制默认是异步的；源端上传成功只代表源端接受了对象，不代表目标端已经到了；
- 复制是**有方向**的：从主端到备端配一条规则就得到单向主从；要双向就两个方向各配一套；
- 规则可以按前缀、标签筛选，没匹配到的对象只留在源桶；
- 规则的可选项包括：是否复制已有对象、是否复制删除标记、是否复制特定版本的删除。按 RustFS 文档，控制台的 `Replicate Existing Objects`、`Replicate Delete Markers`、`Replicate Delete` 默认都是打开的（以你所用版本的界面为准）——想做"镜像"就保持打开，想做"防误删的备份"就要把删除相关项关掉。

控制台配置路径（以所用版本为准）：

1. 登录**主端**控制台，进入 `Buckets` → 源桶 → `Settings`；
2. 在 `Data Protection` 下确认版本控制已开启；
3. 在 `Automation` 下打开 `Bucket Replication`；
4. `Add Replication Rule`，填写目标与规则：

| 字段 | 填什么 |
| :--- | :--- |
| `Priority` | 规则优先级，默认 1 |
| `Mode` | `Asynchronous`（默认）或 `Synchronous` |
| `Endpoint` | 目标 S3 API 地址，`host:port`，不带协议头 |
| `Bucket` | 已开启版本控制的目标桶名 |
| `Access Key` / `Secret Key` | 只在目标桶上有复制权限的专用凭据，别用 root |
| `Region` | 目标端 region，默认 `us-east-1` |
| `Prefix` / `Tags` | 可选，限定复制范围 |
| `Use TLS` | 目标端是否走 HTTPS |
| `Replicate Existing Objects` / `Replicate Delete Markers` / `Replicate Delete` | 按"镜像"还是"备份"的目标取舍 |
| `Health Check Interval` / `Bandwidth Limit` | 健康检查间隔与带宽限制，按需 |

5. 保存时 RustFS 会校验源桶、目标连通性、凭据和目标桶版本控制，通过后才接受规则。

习惯命令行的，可以用 `rc`（先给 source / target 配好 alias）：

```bash
rc bucket replication add source/my-bucket \
  --remote-bucket target/my-bucket-replica \
  --id replicate-all --priority 1 \
  --replicate delete,delete-marker,existing-objects

rc bucket replication list source/my-bucket
rc bucket replication status source/my-bucket
```

`--replicate` 后面跟着不想要的删除行为就去掉；加 `--sync` 才是同步复制。`rc bucket replication export` 导出的配置包含目标 Access Key（不含 Secret Key），导出文件也要当敏感文件保管。

### 5.3 怎么验证

对象存储没有"位点"这种全局坐标，验证只能落到具体对象上：

1. 往主端源桶上传一个测试对象（或挑一个已有对象）；
2. 稍等片刻，在备端目标桶查同一个 key；
3. 比对 `ETag`、大小，最好再看一眼内容；
4. 如果开了删除标记复制，删一次源对象，在两端 `list versions` 看最新版本是否都是 delete marker。

`rc` 下大致是这样：

```bash
printf 'hello from RustFS replication\n' > /tmp/hello.txt
rc object copy /tmp/hello.txt source/my-bucket/hello.txt
rc object stat source/my-bucket/hello.txt --json
rc object stat target/my-bucket-replica/hello.txt --json

rc bucket replication status source/my-bucket
```

注意 `replication status` 返回的是源节点内存里的统计，**可能对象已经到了目标端，这里的数字还是 0**；它只能作为参考，不能当唯一判据。

### 5.4 对象存储热备的坑

- **版本控制必须两边都开**，否则规则保存不了；
- **桶复制不是站点复制**：复制的是对象版本，不是 IAM、用户、桶策略、生命周期等整套配置。备端这些要单独配（或用站点复制，那是另一回事）；
- **目标桶仍然是可写桶**：它没有"备库只读模式"，必须在凭据和权限上收敛，只允许复制账号写，业务只读或干脆不给写权限；
- **删除是否传播要想清楚**：删除标记和版本删除默认参与复制的话，主端误删对象，备端也会删；
- 规则删掉后，已经复制到目标桶的对象不会被删；清理要按目标桶的生命周期和保留要求单独做；
- 删除规则后如果提示 `Remote target not found`（`rc` 0.1.29 有这种情况），用 `rc bucket replication list ... --json` 看 `rules` 是否已为空，确认规则真的没了即可。

---

## 六、把三套热备放在一起管

单看每套都不复杂，麻烦的是三套系统在同一天里都要巡检。我的顺序是：

### 1. 先确认自己在哪台机器上

MySQL 用 `SELECT @@hostname, @@server_id`；PG 查 `pg_is_in_recovery()` 并核对主机/IP（套接字连接时 `inet_server_addr()` 可能为空）；RustFS 看进程命令行里的 `--address`。很多"配置不生效"最后都是改错了主机——两台上的目录名可能完全一样，但文件彼此独立。

### 2. 每套的"健康"至少看两处

| 系统 | 主端看 | 备端看 |
| :--- | :--- | :--- |
| MySQL | `SHOW BINARY LOG STATUS`；`repl_mysql` 的 `Binlog Dump` 连接与 TLS | `Replica_IO_Running` / `Replica_SQL_Running`；`Seconds_Behind_Source`；`Last_IO_Errno` / `Last_SQL_Errno`；位点 |
| PostgreSQL | `pg_stat_replication` 中 `application_name='pg49'` 的 `state`/`sync_state`、`gap_bytes` | `pg_is_in_recovery()`；`pg_stat_wal_receiver.status`；`pending_bytes` |
| RustFS | 目标可达、规则状态 | 对象是否已出现；`list versions` 结果 |

### 3. 记录，而不是只"看一眼"

每次巡检记下采样时间、两端状态、关键数字（位点 / 延迟字节数）、错误码。延迟不是一次采样能说明问题的，**连续增长**才是信号。

### 4. 改配置的固定动作

备份原件（带 `cmp` 校验）→ 改副本 → 校验（MySQL `mysqld --validate-config`；PG `pg_file_settings`）→ 比对差异 → 替换 → 重载或重启 → 按巡检项复查 → 失败用本次备份回退。每一步都要打印出实际路径，不能凭记忆；失败立即停止，不要连续试错。

---

## 七、故障接管：三套系统的共同底线

这里不是接管手册（每套的审批、授权、演练都不在这篇范围内），只记三条底线：

1. **先隔离旧主，再谈提升。** 无论是停应用写入、断网络还是下电，必须证明旧主不会再写，而不是"连不上了应该挂了"。异步复制下，先明确业务能接受多少数据损失。
2. **先排空已收到的日志，再解除只读。**
   - MySQL：先保存 `SHOW REPLICA STATUS` 输出，停接收线程（`STOP REPLICA IO_THREAD`），让回放线程把已收到的中继日志执行完，比较同一源文件下 `Read_Source_Log_Pos` 与 `Exec_Source_Log_Pos`；业务负责人接受剩余风险后再 `STOP REPLICA SQL_THREAD`。之后在 `my.cnf` 的 `[mysqld]` 配 `skip-replica-start=ON`（防止重启后自动连回旧主），再依次关闭 `super_read_only`、`read_only`。
   - PostgreSQL：本方案没有自动切换，也没有允许提升的脚本；先停业务写入、隔离旧主，评估回放位置与潜在损失，获批后按演练方案处理。
   - RustFS：主端确认不可写后，把应用切到备端目标桶（或按预演方案变更访问地址），并确认桶权限、凭据都已在备端单独配好。
3. **恢复后的旧主，只能作为新备端重建。** 以已接管端为唯一权威源，做新快照 / 基础备份，重新配置反向复制；不能把旧主直接加回来当第二主。MySQL 的切换不会自动切换 PostgreSQL，也不会切换 RustFS，三套都要各自切换、各自验证。

---

## 八、小结

三套系统、三种日志，说到底就一句话：**热备复制的是"变更"，不是"时光机"。**

- 它让"主端机器挂了"这件事有退路；
- 它管不了误删、误改、逻辑错误——那些会一起同步到备端；
- 它也不会自己切换，接管永远是另一套流程。

如果还要继续加固，我会优先做三件事：给三套复制加上"线程/连接状态 + 延迟 + 日志/WAL 空间"的告警；给 MySQL、PostgreSQL 补上独立备份与恢复演练；把三套接管步骤真正演练一遍——没演练过的预案只是一份文档。

参考文档：

- MySQL 8.4：[Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html)、[SHOW REPLICA STATUS](https://dev.mysql.com/doc/refman/8.4/en/show-replica-status.html)
- PostgreSQL 18：[Warm Standby](https://www.postgresql.org/docs/18/warm-standby.html)、[Replication Configuration](https://www.postgresql.org/docs/18/runtime-config-replication.html)、[pg_hba.conf](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
- RustFS：[Bucket Replication](https://docs.rustfs.com/en/administration/data/bucket/replication)
