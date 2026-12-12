+++
title = '本地轻量级 MSSQL：LocalDB 安装与连接全记录'
date = '2026-12-12T17:05:00+08:00'
slug = 'localdb-mssql-local-setup'
draft = false
tags = ['mssql', 'localdb', 'sql server', 'express', 'ssms', 'windows']
+++

> 记录一次在本地使用轻量级 SQL Server 的完整过程：从认识 LocalDB、检查是否已安装、连接查看，到迁移到其他电脑时需要下载什么。适合需要本地开发测试、又不想折腾完整 SQL Server 服务的场景。

想在本地跑个带数据库的小程序，却不想为一个测试环境装上一整套 SQL Server 服务——这类需求其实有官方答案，而且大概率你电脑上早就装好了。

<!-- more -->

---

## 一、什么是 LocalDB

微软官方提供了一款符合"本地"且"轻量级"要求的 MSSQL 版本：**SQL Server Express LocalDB**。

它并非第三方精简版，而是微软官方 SQL Server 产品线中的一员，专门为轻量级开发场景设计：

- **本地运行**：运行在用户模式下，不需要作为后台服务常驻，随用随启。
- **轻量零配置**：安装包小，安装速度快，几乎不需要配置，适合在本地开发机上快速使用。
- **兼容性好**：包含 Express 版的所有可编程功能，T-SQL 代码和管理工具（如 SSMS）与正式版基本通用，方便后续升级。

其他相关的免费/轻量选项：

| 版本 | 定位 | 适合场景 |
| :--- | :--- | :--- |
| **SQL Server Express** | 标准免费入门级版本，是真正的服务器实例 | 小型桌面或小型服务器应用，有资源限制（内存和数据库大小上限） |
| **Developer 版** | 功能与 Enterprise 版完全相同，但仅授权用于开发和测试，不能用于生产 | 本地开发需要用到全部高级功能时可选；它并不"轻量" |

**小结**：只是本地写代码、做测试，不想折腾服务配置，**LocalDB** 是最省心的选择；需要模拟真实服务器环境（远程连接、代理作业等），选 **Express** 或 **Developer** 版。

> **⚠️ 选型前先知道 LocalDB 的几条硬限制**
>
> - 不能被远程管理：SSMS 只能在本机连，别的机器连不上；
> - 不支持 FILESTREAM，Service Broker 只允许本地队列，也不能做合并复制的订阅端；
> - 实例级排序规则固定为 `SQL_Latin1_General_CP1_CI_AS`，改不了（数据库级、列级排序规则仍可正常指定）；
> - 实例默认归当前 Windows 用户所有；由 `NT AUTHORITY\SYSTEM` 这类内置账户拥有的实例，容易因文件系统重定向出现可管理性问题。

---

## 二、LocalDB 是不是和 VS 一起装的？如何检查

是的，它通常会在安装 Visual Studio 时一并装上，但取决于当时选择的工作负载。如果勾选了"数据存储和处理"（Data Storage and Processing）相关工作负载（或"ASP.NET 和 Web 开发"），VS 默认就会安装 LocalDB。

### 检查方法

最直接的方法是用命令行：

1. 按 `Win + R`，输入 `cmd` 并回车，打开命令提示符。
2. 输入检查命令：

```cmd
sqllocaldb info
```

3. 看结果判断：
   - **已安装**：命令会返回一个实例列表，通常至少包含一个名为 `MSSQLLocalDB` 的默认实例。
   - **未安装**：提示 `'sqllocaldb' 不是内部或外部命令，也不是可运行的程序或批处理文件`。

想看某个实例的版本、所有者和运行状态，再带上实例名即可：

```cmd
sqllocaldb info MSSQLLocalDB
sqllocaldb start MSSQLLocalDB
```

第二条命令用于手动启动实例——平时不需要这么做，建立连接时会自动拉起。

如果发现没安装，可以打开 **Visual Studio Installer**，在"单个组件"里搜索并勾选"SQL Server Express LocalDB"来补充安装。

---

## 三、如何连接上去查看

连接 LocalDB 最常用的方式有两种：图形化工具看数据，或命令行快速验证。

### 方法一：图形化工具连接（推荐）

如果安装了 Visual Studio，或有 SQL Server Management Studio (SSMS)，可以直接在里面连接。

1. **打开连接窗口**：VS 的"视图"菜单里打开"服务器资源管理器"或"SQL Server 对象资源管理器"，右键添加连接；SSMS 启动时会弹出连接窗口。
2. **填写服务器名称**（关键一步）：输入

```
(localdb)\MSSQLLocalDB
```

3. **身份验证**：选择"Windows 身份验证"。
4. **点击连接**：第一次连接时系统需要几秒钟创建并启动实例，如果提示超时，稍等片刻再重试。

连接成功后，左侧能看到默认的 `master` 等系统数据库，可以新建查询或附加自己的 `.mdf` 文件。

### 方法二：命令行连接（快速验证）

1. 打开命令提示符（cmd）。
2. 输入：

```cmd
sqlcmd -S "(localdb)\MSSQLLocalDB"
```

3. 连接成功后提示符会变成 `1>`。输入 `SELECT @@VERSION;` 回车，再输入 `GO` 回车，即可看到数据库版本信息。输入 `EXIT` 退出。

> 提示：`(localdb)\MSSQLLocalDB` 是当前 Windows 用户默认拥有的自动实例。用 `sqllocaldb info` 看到的如果也是这个名字，直接连它就行。

### 程序里怎么写连接串

到了代码里，走 Windows 集成认证的连接串就是这一句：

```text
Server=(localdb)\MSSQLLocalDB;Integrated Security=true
```

要直接按文件路径挂载一个现成的 `.mdf`，再加 `AttachDbFileName`：

```text
Server=(localdb)\MSSQLLocalDB;Integrated Security=true;AttachDbFileName=D:\Data\MyDB1.mdf
```

### 实例文件与日志在哪

排查问题时这两个路径很有用：

- 实例目录：`%LOCALAPPDATA%\Microsoft\Microsoft SQL Server Local DB\Instances\MSSQLLocalDB\`
- 错误日志：上面目录下的 `error.log`，启动失败、权限问题基本都能在这里找到线索。

---

## 四、安装到其他电脑需要下载哪些安装包

如果只装 LocalDB，核心安装包其实只有一个：**`SqlLocalDB.msi`**。如果需要图形化管理工具，再额外下载 **SSMS**。

### 核心安装包：LocalDB

根据微软官方文档，LocalDB 的独立安装程序名为 `SqlLocalDB.msi`。获取方式取决于安装的 SQL Server 版本：

- **SQL Server 2025 (17.x) 及更新版本**：LocalDB 直接包含在 SQL Server Express 版的下载中。
- **SQL Server 2022 (16.x) 及更早版本**：需要下载"Express Advanced"版本，或在下载选项里专门选择独立的 LocalDB 包。

下载后在目标电脑上直接运行 `SqlLocalDB.msi` 即可完成安装。装完后同样可以在命令行用 `sqllocaldb info` 验证。

> **💡 安装介质里 msi 的确切位置**
>
> 除了 Express Core 版之外，`SqlLocalDB.msi` 都在安装介质的这个目录下：
>
> ```text
> <安装介质根目录>\<LCID>_ENU_LP\x64\Setup\x64\SqlLocalDB.msi
> ```
>
> 其中 `LCID` 是语言代码，例如 `1033` 对应 `en-US`。把整个安装包目录留着别删，以后拷这个 msi 到别的电脑就够了。

### 可选安装包：管理工具（SSMS）

`SqlLocalDB.msi` 只提供数据库引擎，没有图形界面。习惯可视化查看数据的话，需要在目标电脑上额外安装 **SQL Server Management Studio (SSMS)**。

注意：最新版的 SSMS 22 没有独立的 `.msi` 安装包，需要下载引导程序 `vs_SSMS.exe`，运行后通过 Visual Studio 安装器完成安装。

如果只需要运行程序、不需要图形界面操作，那只装 `SqlLocalDB.msi` 一个文件就够了。

---

## 五、下载链接说明

根据微软官方信息，LocalDB 的安装包（`SqlLocalDB.msi`）通常不提供一个孤立的直接下载链接，而是包含在 SQL Server Express 的下载中。需要下载 Express 安装程序，然后在其中选择 LocalDB 组件。

### LocalDB 下载（核心安装包）

**首选方案：SQL Server 2025 Express（最新版）**

微软官方文档指出，在 SQL Server 2025 及更新版本中，LocalDB 直接包含在 Express 版的下载里。

- **官方下载引导链接**（微软托管，长期有效）：<https://go.microsoft.com/fwlink/?linkid=2216019>
- **操作关键**：下载并运行安装程序后，在"功能选择 / 共享功能"界面**务必勾选"LocalDB"**。安装完成后，`SqlLocalDB.msi` 文件通常也会保存在安装介质目录下（见上一节的路径），方便拷贝到其他电脑使用。

**备选方案：SQL Server 2022 Express Advanced**

如果需要 2022 版本，下载时请选择 "Express Advanced" 或专门的 LocalDB 包。

- **官方下载引导链接**：<https://go.microsoft.com/fwlink/?linkid=2215160>
- 该链接指向的是 Express 安装程序，下载后同样需要在安装选项中选择 LocalDB。

更早版本的引导链接（按需取用）：

| 版本 | 下载链接 |
| :--- | :--- |
| SQL Server 2019 Express | <https://go.microsoft.com/fwlink/?linkid=866658> |
| SQL Server 2017 Express | <https://go.microsoft.com/fwlink/?linkid=853017> |
| SQL Server 2016 Express | <https://go.microsoft.com/fwlink/?linkid=799012> |

### 可选：SSMS 管理工具下载

需要图形化界面可以下载 SSMS。最新版（SSMS 22）没有独立的 `.msi` 安装包，下载的是引导程序 `vs_SSMS.exe`。

- **官方下载引导链接**：<https://aka.ms/ssms/22/release/vs_SSMS.exe>
- 也可以在微软官网搜索 "Download SQL Server Management Studio (SSMS)" 获取当前版本入口。

> 建议优先访问微软官方下载页面，确保获取安全、最新的安装程序。下载时注意辨认，避免误装成仅包含数据库引擎的 Express Core 版本（该版本不含 LocalDB）。

---

## 六、速查清单

| 需求 | 需要下载 | 验证方式 |
| :--- | :--- | :--- |
| 只跑程序，不要图形界面 | `SqlLocalDB.msi`（随 Express 安装程序获取） | `sqllocaldb info` |
| 需要图形化查看数据 | LocalDB + SSMS（`vs_SSMS.exe`） | 用 `(localdb)\MSSQLLocalDB` 连接 |
| 已在 VS 开发机上 | 通常已随 VS 安装 | 命令行 `sqllocaldb info` 检查 |

---

以上就是在本地使用轻量级 MSSQL（LocalDB）的完整记录。核心结论：**LocalDB 是官方轻量方案，VS 可能已自带，连接串用 `(localdb)\MSSQLLocalDB`，迁移到其他电脑只需拿到 `SqlLocalDB.msi`，需要界面再加装 SSMS。**
