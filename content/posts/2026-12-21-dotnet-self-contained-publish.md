+++
title = '一个 Hello World 为什么有 186 个文件？从 .NET 自包含发布到 DLL 自动分组'
date = '2026-12-21T10:00:00+08:00'
slug = 'dotnet-self-contained-publish'
draft = false
tags = ['dotnet', 'csharp', 'msbuild', 'nuget', 'dll', '部署']
+++

起因是一句很简单的需求：“生产电脑没有安装运行时，能不能编译一个带运行时的版本，复制过去试一下？”

程序当时只有一行：

```csharp
Console.WriteLine("Hello, World!");
```

第一次做成 Windows 自包含单文件，复制一个 EXE 就能跑。接着试了多文件发布，解压一看，目录里有 **186 个文件，其中 182 个是 DLL**。如果再加上相机厂商 SDK、数据库驱动和图像处理库，现场人员该怎么找入口？出了问题，又怎么判断程序到底加载了哪一份 DLL？

最后，我们做出了一个 Windows 版和一个 Linux 版。Windows 版的文件总数反而增加到了 198 个，但根目录只剩下 6 项。更重要的是，我们能通过一次测试解释清楚：运行时从哪里来、第三方库从哪里加载、哪些依赖仍然需要操作系统提供。

<!-- more -->

## 一、先把“免安装”和“单文件”分开

发布时有两个独立的问题：**谁提供 .NET 运行时？文件怎么摆放？**

| 需求 | 对应设置 | 实际效果 |
| --- | --- | --- |
| 目标电脑不预装 .NET | `--self-contained true` | 把选定平台的 .NET 运行时一起交付 |
| 尽量只交付一个文件 | `PublishSingleFile=true` | 把符合条件的文件打包进可执行文件 |
| 原生库也放进单文件 | `IncludeNativeLibrariesForSelfExtract=true` | 需要落盘的原生文件在启动时提取 |
| 保留独立的库和配置文件 | 多文件发布 | 整个发布目录一起复制，不能只拿走 EXE |

当时的构建环境是 Windows 11 x64、.NET SDK `9.0.200`，业务项目目标框架是 `net8.0`。SDK 默认选了运行时 `8.0.13`，后来显式指定为 `8.0.34`。下文的版本号用于复现实验，维护正式项目时应重新评估目标版本和安全补丁。

### 单文件：不一定所有东西都只在内存中运行

最初的 Hello World 用下面的命令发布，最终目录里只有一个约 64.4 MiB 的 EXE，压缩后约 28.2 MiB。

```powershell
dotnet publish ConsoleApp1.csproj -c Release -r win-x64 --self-contained true -p:RuntimeFrameworkVersion=8.0.34 -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=None -p:DebugSymbols=false -o ./publish/win-x64
```

第一次验证时，程序已经输出 `Hello, World!`，退出码也是 0，验证脚本却判定失败。原因是脚本坚持要在临时目录里找到单独的 `coreclr.dll`。

重新查看宿主跟踪日志，看到的是：

```text
Detected Single-File app bundle
Using internal fxr
Executing as a self-contained app ...
Using internal hostpolicy
System.Private.CoreLib.dll found in bundle ...
```

这次错的是验证方法。**没有看到某个 DLL 落盘，并不能证明程序借用了系统运行时。** 对于单文件，应检查宿主识别出的部署模式和实际绑定来源。

第三方托管程序集通常也能打进单文件，例如 Newtonsoft.Json。已打包的托管程序集通常直接从内存加载，`Assembly.Location` 可能为空。原生 DLL、SO 和动态插件则不同：有些要提取到磁盘，有些依赖约定的相对路径。默认提取位置在 Windows 的 `%TEMP%\.net` 或 Linux 的 `$HOME/.net` 下，也可用 `DOTNET_BUNDLE_EXTRACT_BASE_DIR` 指定。

这里有个重要的实验边界：**通过单文件测试的是最初的 Hello World。** 后来加入 SQLite、OpenCV 和 FFmpeg 后，实测的是自包含多文件版，不能把两次结果混为一谈。

### 多文件：先用官方命令拿到基线

如果只要求免装 .NET，并不要求按组件分类，两个标准命令就够了。以下命令适用于普通 .NET 8 控制台项目，不需要自定义启动器。

```powershell
dotnet publish ConsoleApp1.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=false -p:RuntimeFrameworkVersion=8.0.34 -p:DebugType=None -o ./publish/plain-win-x64
```

```powershell
dotnet publish ConsoleApp1.csproj -c Release -r linux-x64 --self-contained true -p:PublishSingleFile=false -p:RuntimeFrameworkVersion=8.0.34 -p:DebugType=None -o ./publish/plain-linux-x64
```

最初两端都发布了 186 个文件。查看 `.deps.json`，里面只有业务项目和 `Microsoft.NETCore.App.Runtime` 运行时包，根本没有第三方依赖。Linux 版也有 169 个 `.dll`，因为 .NET 托管程序集在 Linux 上仍然使用这个扩展名。

## 二、根目录只留入口，能不能把 DLL 全部剪切走？

最稳妥的第一版是把整个发布目录原样放进 `bin/`，根目录放一个 `.cmd` 或 `.sh`。它不改变依赖之间的相对位置，两个平台都能跑。如果仅仅是想让同事一眼看见启动入口，做到这里就可以停了。

我们还想从根目录直接启动原生可执行文件，并且按来源区分依赖。最终 Windows 发布目录如下，省略了大部分运行时文件：

```text
ConsoleApp1/
├── ConsoleApp1.exe
├── appsettings.json
├── runtime/
│   ├── ConsoleApp1.Host.dll
│   ├── ConsoleApp1.Host.deps.json
│   ├── ConsoleApp1.Host.runtimeconfig.json
│   ├── coreclr.dll
│   └── …
├── modules/
│   └── ConsoleApp1.dll
├── libs/
│   ├── Newtonsoft.Json/
│   │   ├── Newtonsoft.Json.dll
│   │   └── Newtonsoft.Json.LICENSE.md
│   ├── Microsoft.Data.Sqlite/
│   │   └── Microsoft.Data.Sqlite.dll
│   ├── SQLitePCLRaw/
│   │   ├── SQLitePCLRaw.batteries_v2.dll
│   │   ├── SQLitePCLRaw.core.dll
│   │   ├── SQLitePCLRaw.provider.e_sqlite3.dll
│   │   └── e_sqlite3.dll
│   └── OpenCV/
│       ├── OpenCvSharp.dll
│       ├── OpenCvSharpExtern.dll
│       └── opencv_videoio_ffmpeg4140_64.dll
└── logs/
```

Linux 根目录的入口叫 `ConsoleApp1`，不带 `.exe`。SQLite 和 OpenCV 的原生库分别是 `libe_sqlite3.so` 和 `libOpenCvSharpExtern.so`。`appsettings.json` 和 `logs/` 是预留位置，示例没有实现业务日志系统。

**这里最关键的顺序是：先让运行时启动，再让托管代码解析业务依赖。** 如果把宿主启动前就要用的文件随意搬走，写在 `Main` 里的加载逻辑根本没有执行机会。

### 第一步：在发布阶段生成指向子目录的入口

启动项目（`build/Launcher.csproj`）使用 SDK 的 `CreateAppHost` 任务生成根目录的可执行文件，让它指向 `runtime/ConsoleApp1.Host.dll`。关键片段如下：

```xml
<CreateAppHost AppHostSourcePath="$(AppHostSourcePath)"
               AppHostDestinationPath="$(EntryPath)"
               AppBinaryName="runtime/$(TargetFileName)"
               IntermediateAssembly="@(IntermediateAssembly->'%(FullPath)')" />
```

启动项目在 `ComputeFilesToPublish` 之后处理 `ResolvedFileToPublish`，根据项目引用、运行时包和 NuGet 包元数据改写文件的 `RelativePath`。例如，`Microsoft.Data.Sqlite.dll` 名字里虽然有 `Microsoft`，它仍然来自 NuGet 包，不能凭文件名前缀把它归进 .NET 运行时。

`CreateAppHost` 是这里用到的 SDK 构建任务，不是一个现成的“按来源分组”开关。升级 SDK 时，应把生成入口、发布清单和启动测试一起回归。

### 第二步：在业务程序集首次加载前注册解析器

启动器（`build/Launcher.cs`）先注册两个解析事件，再调用业务入口：

```csharp
AssemblyLoadContext.Default.Resolving += ResolveAssembly;
AssemblyLoadContext.Default.ResolvingUnmanagedDll += ResolveNative;
Run(args);
```

`Run` 单独标记了 `NoInlining`，避免业务入口被提前内联。启动器从 `AppContext.BaseDirectory` 推导安装根目录，不依赖用户从哪个工作目录启动。默认解析失败时，它在 `modules/` 和 `libs/` 的子目录里查找托管程序集；查找原生库时，优先考虑发起调用的程序集所在目录。

这仍然是同一个默认加载上下文。**分成两个文件夹，不等于做到了两个版本的隔离。** 原生库再依赖其他原生库时，也不能指望每一层都触发 .NET 的解析事件，操作系统的动态加载器仍然要参与。

## 三、以后每加一个 NuGet 包，都要改启动器吗？

最早的版本是把所有第三方库都放进 `libs/`。加完 SQLite 后，目录里突然多了三个 `SQLitePCLRaw.*.dll`。它们来自多个包，但现场排查时通常要把它们和 `e_sqlite3.dll` 视作一组。

为避免每接一个 SDK 就改启动器，我们把分组移进了 `LibraryGroups.json`：

```json
{
  "groups": {
    "OpenCV": ["OpenCvSharp4", "OpenCvSharp4.*"],
    "SQLitePCLRaw": ["SQLitePCLRaw.*"],
    "Microsoft.Data.Sqlite": ["Microsoft.Data.Sqlite", "Microsoft.Data.Sqlite.*"]
  }
}
```

分组任务（`build/GroupLibraries.cs`）在发布时读取这份文件。规则匹配的是 **NuGet 包 ID**，不区分大小写，按书写顺序取首个完整匹配，`*` 表示任意长度，`?` 表示单个字符。没有命中的包按自身 ID 建目录。上面的配置故意没写 `Newtonsoft.Json`，它仍会进入 `libs/Newtonsoft.Json/`。

如果习惯把所有数据库组件放在一起，只要把两条 SQLite 规则合并，重新发布即可：

```json
{
  "groups": {
    "OpenCV": ["OpenCvSharp4*"],
    "Database": ["Microsoft.Data.Sqlite*", "SQLitePCLRaw.*"]
  }
}
```

`LibraryGroups.json` 不需要复制到生产电脑。现场修改这个 JSON 也不会重新整理已发布的文件。不同源文件指向同一发布路径、分组名试图越过目标目录等情况会在发布阶段报错。

## 四、厂商只给了一袋 DLL，没给 NuGet 包怎么办？

把可信且允许分发的厂商 SDK 按原目录放入 `ThirdParty/`。例如下面是一套示意布局，不是实际随包提供的相机驱动：

```text
ThirdParty/
└── Camera/
    ├── managed/CameraSdk.dll
    ├── models/device.json
    ├── win-x64/camera_native.dll
    └── linux-x64/libcamera_native.so
```

构建规则（`build/ThirdParty.targets`）和手动引用任务（`build/ManualReferences.cs`）做了三件事：

1. 对 `.dll` 读取程序集元数据。可识别的普通托管程序集加入编译引用，原生 DLL 不交给 C# 编译器引用。
2. 把厂商目录保留到 `libs/Camera/` 下。配置文件、模型等配套资源一起复制。直接放在 `ThirdParty/` 顶层的文件，才按去掉最后一个扩展名的文件名匹配 JSON。
3. 按目标平台过滤名为 `win-x64` 和 `linux-x64` 的目录。其他目录按公共文件处理，不会自动推测厂商自定义的 `x86`、`x64` 等目录含义。

这里遇到过一个容易漏掉的错误：测试 DLL 明明在 `libs/Device/nested/`，程序也能输出正确结果，但打印 `Assembly.Location` 才发现，真实加载路径是 `modules/LocalDevice.dll`。SDK 从业务项目的 `bin` 又带出了一份副本。

解决办法是让业务项目和启动项目都用同一个源文件的 `HintPath`，发布时再按源路径去重。复测时，Windows 和 Linux 都从嵌套的厂商目录加载了唯一一份 `LocalDevice.dll`。

这也是我现在检查部署包时的习惯：**既检查计算结果，也检查实际加载路径。**

## 五、用三类依赖逐步验证

测试在 Windows 11 x64 和 Ubuntu 24.04 x64（WSL）上完成。每次从压缩包解到新目录，再从发布目录以外的位置启动。测试路径中也包含空格，以便发现对当前目录和引号的错误假设。

### 1. Newtonsoft.Json：验证托管程序集

`Newtonsoft.Json 13.0.3` 对 `Hello, World!` 做序列化和反序列化，比较结果，并通过 `typeof(JsonConvert).Assembly.Location` 打印真实路径。最终路径指向 `libs/Newtonsoft.Json/Newtonsoft.Json.dll`。

在 Linux 的临时测试副本里移走 DLL，程序按预期报 `FileNotFoundException`；恢复后通过。这个反向测试排除了程序悄悄使用另一份副本的可能。

### 2. SQLite：验证托管封装和原生库

`Microsoft.Data.Sqlite 8.0.34` 通过 SQLitePCLRaw 引入原生 SQLite。在 `Program.cs` 中打开内存数据库，不在生产目录创建数据库文件：

```sql
SELECT sum(value) FROM (SELECT 19 AS value UNION ALL SELECT 23);
```

两个平台都返回 `42`。再枚举当前进程已加载的模块，确认 Windows 使用 `libs/SQLitePCLRaw/e_sqlite3.dll`，Linux 使用 `libs/SQLitePCLRaw/libe_sqlite3.so`。Linux 临时移走 `.so` 后触发 `DllNotFoundException`，恢复后再次通过。

### 3. OpenCV：验证真正的多层原生依赖

最初打算让 FFmpeg 打开一张 PNG。Windows 的原生插件已经被调用，却返回了下面的错误：

```text
Could not find decoder for codec_id=61
VIDEOIO/FFMPEG: Failed to initialize VideoCapture
```

这和“DLL 没找到”不是同一件事。这个插件不具备本次测试所需的 PNG 解码能力。我们把 OpenCV 测试（`OpenCvCheck.cs`）改成了更贴近视频处理的流程：生成一张 48×32 的纯红色图像，校验灰度值为 76；显式指定 FFmpeg 写入一帧 MJPEG，再解码并逐像素比较。MJPEG 是有损编码，测试允许最大误差为 5。

两端的实际输出一致：

```text
SQLite 3.53.3  SUM=42
OpenCV 4.14.0  GRAY=76  FFMPEG=48x32  MAX_DIFF=1
```

Windows 进程模块列表里能看到 `OpenCvSharpExtern.dll` 和独立的 `opencv_videoio_ffmpeg4140_64.dll`，都来自 `libs/OpenCV/`。Linux 使用的官方完整包静态链接了 FFmpeg，但动态加载器还记录了以下依赖：

```text
libOpenCvSharpExtern.so
├── libatomic.so.1
└── libgtk-3.so.0
    └── libepoxy.so.0
```

Ubuntu 测试机原本有 GTK3，却缺少 `libatomic.so.1`。我们从 Ubuntu 的 `libatomic1` 包提取了该库，仅在测试进程中提供临时搜索路径，未安装到系统，也没有把它装进发布包。

**所以本文的 Linux 测试结果是“依赖补齐后通过”，不是“任意裸机解压即用”。** 在目标机上可对可信发布包执行以下检查，查找输出中的 `not found`：

```bash
ldd ./libs/OpenCV/libOpenCvSharpExtern.so
```

Windows 精简系统或 Server 也要留意 Media Foundation。自包含解决了 .NET 运行时问题，不能替系统提供所有图形、视频和设备驱动组件。

## 六、怎么复现最终版本？

以下命令依赖示例项目中的 `build/` 目录、构建任务和配置文件。它们不是原生 `dotnet publish` 自带的分类选项。示例只支持未裁剪的自包含多文件版，目标为 `win-x64` 或 `linux-x64`。

在项目根目录分别发布：

```powershell
dotnet publish build/Launcher.csproj -c Release -r win-x64
```

```powershell
dotnet publish build/Launcher.csproj -c Release -r linux-x64
```

输出分别位于 `publish/ConsoleApp1-win-x64-grouped/` 和 `publish/ConsoleApp1-linux-x64-grouped/`。命令生成目录，ZIP 和 tar.gz 是后续单独制作的交付包。复制整个目录或完整解压，不要只复制根目录的启动文件，也不要把新版直接覆盖到留有旧 DLL 的目录中。

在 Windows 发布目录里运行：

```powershell
.\ConsoleApp1.exe --check-nuget --check-native --check-opencv
```

在 Linux 发布目录里运行：

```bash
./ConsoleApp1 --check-nuget --check-native --check-opencv
```

Linux 上要保留可执行权限。交付时用 tar.gz 保存权限；直接从 Windows 复制则要单独检查。无参数启动只会执行 JSON 往返测试并打印问候语，不会验证 SQLite 和视频链路。

### 发布包实测数据

以下是各阶段实际压缩包的大小，按 MiB 计算。括号内是包中的文件数，不计目录。不同阶段引入了不同依赖，不能把体积变化全部归因于发布方式。

| 实验阶段 | Windows x64 · ZIP | Linux x64 · tar.gz |
| --- | ---: | ---: |
| Hello World 单文件 | 28.2 MiB（1） | 未做 |
| Hello World 多文件 | 31.7 MiB（186） | 30.7 MiB（186） |
| 加入 Newtonsoft.Json | 32.0 MiB（190） | 31.0 MiB（190） |
| 再加入 SQLite | 33.1 MiB（195） | 31.7 MiB（195） |
| 加入 OpenCV，配置化分组 | 71.2 MiB（198） | 77.6 MiB（197） |

**已验证的边界：** 正式发布包验证了 NuGet 托管库、原生库和 FFmpeg；手动 DLL 路径用独立编译的托管样例验证了引用与加载，手动原生样例验证了分类、平台筛选和字节一致性。没有实测具体厂商的相机或 PLC 驱动，也没有在生产电脑上做验收。

## 七、有没有现成的开源方案？

有。微软 SDK 仓库里甚至有一个几乎同题的提案：[把发布依赖放进独立的 lib 或 bin 目录](https://github.com/dotnet/sdk/issues/42191)。维护者提到的顾虑也很实际：不少库默认认为程序集就在可执行文件旁边。

如果从头选型，我会先看下面几个项目，再决定是否需要维护自己的加载器。

| 项目 | 解决的问题 | 采用前要确认的事 |
| --- | --- | --- |
| [NetBeauty2](https://github.com/nulastudio/NetBeauty2) | 整理依赖、定制 AppHost、共享运行时 | 文档没展示本例这种按包 ID 和 JSON 分组的规则；需验证原生插件和目标平台 |
| [dotnetCampus.PublishFolderCleaner](https://github.com/dotnet-campus/dotnetcampus.DotNETBuildSDK) | 根目录只留 EXE 和 `lib` | 仓库文档注明面向 Windows 应用 |
| [PrettyBin](https://github.com/slmjy/PrettyBin) | 通过 MSBuild 和 `App.config` 整理依赖 | 更适合传统项目，不能据此认定支持现代 .NET 自包含发布 |
| [dnSpyEx AppHostPatcher](https://github.com/dnSpyEx/dnSpy/tree/master/Build/AppHostPatcher) | 修改宿主内嵌的入口 DLL 路径 | 适合参考实现，不负责完整的依赖分类 |

这里只核对了公开文档和包内容，没有把这些工具装进示例做横向实测。.NET 9 起的 `AppHostDotNetSearch` 和 `AppHostRelativeDotNet` 可以配置宿主查找 .NET 安装的位置，也不等同于自动按 NuGet 来源整理 DLL。

当前方案仍然是项目级实现：启动器直接调用 `ConsoleApp1.Program.Main(args)`，不是可直接装进任意项目的通用 NuGet 工具。如果只是想把根目录收拾干净，未必值得为此引入一套自定义启动流程。

## 八、老项目是 .NET Framework 3.5，能照搬吗？

**不能照搬。** 传统 .NET Framework 3.5 没有现代 .NET 这种受微软支持的自包含发布模式。把 Framework 目录里的 DLL 复制到程序旁边，不能代替系统安装的 CLR 和框架组件。

要先区分老项目究竟卡在哪里：

- **仅仅是 DLL 太多**：可以评估 `App.config` 里的 `probing privatePath`，显式列出私有程序集目录。它不自动递归，也不替原生库处理全部依赖。
- **目标机已有 .NET Framework 4.x**：在副本上评估 `supportedRuntime`，验证旧程序能否切换到 CLR 4。混合程序集、COM、旧厂商 SDK 和位数都要单独检查，这不是自包含。
- **必须保留 3.5**：按目标 Windows 版本启用或安装 3.5。Windows 11 从 26H1（内部版本 28000）起改用对应的独立安装程序；不要把旧版系统的可选功能安装方法直接套用到新版。
- **必须做到不预装 .NET**：先盘点第三方 SDK，再评估迁移到受支持的现代 .NET。完成迁移后才谈自包含发布。

## 结语：把“能启动”改成“能证明加载正确”

这次最有用的两个发现，恰好来自相反的误判。第一次，程序已经正确使用内置运行时，脚本却因为没有找到独立的 `coreclr.dll` 判定失败。第二次，厂商样例跑出了正确结果，实际却加载了错误目录下的副本。

现在验收发布包时，我会把它解压到一个新的、带空格的目录，从别的工作目录启动，执行一次真正的业务操作，再核对运行时、托管程序集和原生模块的位置。对一台不能随意安装软件的生产电脑来说，这些证据比一张整齐的目录截图更有用。

## 参考资料

- [微软文档：.NET 应用程序发布概述](https://learn.microsoft.com/zh-cn/dotnet/core/deploying/)
- [微软文档：单文件部署和可执行文件](https://learn.microsoft.com/zh-cn/dotnet/core/deploying/single-file/overview)
- [微软文档：默认探测与程序集加载](https://learn.microsoft.com/zh-cn/dotnet/core/dependency-loading/default-probing)
- [OpenCvSharp 官方仓库：平台包与原生依赖](https://github.com/shimat/opencvsharp)
- [微软运行时提案：为软件套件共享库和运行时](https://github.com/dotnet/runtime/issues/71282)
- [微软文档：Windows 11 上的 .NET Framework 3.5 常见问题](https://learn.microsoft.com/en-us/dotnet/framework/install/dotnet-35-windows-11-faq)
- [微软文档：supportedRuntime 元素](https://learn.microsoft.com/zh-cn/dotnet/framework/configure-apps/file-schema/startup/supportedruntime-element)
- [微软文档：probing 元素](https://learn.microsoft.com/zh-cn/dotnet/framework/configure-apps/file-schema/runtime/probing-element)
