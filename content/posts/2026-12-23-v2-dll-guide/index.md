+++
title = '357 个 DLL 只加载了 120 个：拆解一个 .NET 6 自包含 Web API 发布包'
date = '2026-12-23T12:00:00+08:00'
slug = 'v2-dll-guide'
draft = false
tags = ['dotnet', 'aspnet-core', 'dll', 'self-contained', 'kestrel', 'swagger', '部署']
+++

一个只有几十行业务代码的 Web API，发布成 Windows x64 多文件自包含版本后，目录里出现了 **357 个 DLL**。程序启动、访问首页、调用天气接口、打开 Swagger，再把进程里的模块挨个翻出来对照，实际能观察到加载的只有 **120 个**。

剩下的 237 个可以删吗？先别急。这个发布包里，你自己的程序集只有 1 个，体积约 20 KB；其余绝大部分是 .NET 运行时、ASP.NET Core 框架和 Swagger 组件。**哪些是业务真的在用，哪些只是跟着运行时一起打包，哪些虽然在进程里出现却不代表启用了某项功能**，需要分开看。

我把这个 V2 多文件发布包的 357 个 DLL 逐项核对了一遍，也把结果整理成了可筛选的 Excel 清单。本文是这份清单的导读。

<!-- more -->

## 一、357 个 DLL 都在哪？

按 `WebApplication2.deps.json` 归类，而不是按文件名前缀猜：

| 来源 | DLL 数量 | 占用空间 | 五次快照中已见 |
| --- | ---: | ---: | ---: |
| .NET 基础运行时 | 221 | 68.47 MB | 50 |
| ASP.NET Core 框架 | 131 | 21.58 MB | 65 |
| Swagger / OpenAPI | 4 | 3.38 MB | 4 |
| 项目业务代码 | 1 | 0.02 MB | 1 |
| **合计** | **357** | **93.44 MB** | **120** |

这里是四舍五入后的文件体积，不是进程实际占用的内存。

整个交付目录共 363 个文件，其中 357 个 DLL，剩下 6 个是 EXE、依赖清单、运行时配置、应用配置、首页和诊断工具。357 个 DLL 中又分成 **301 个托管程序集**和 **56 个原生 DLL**。

最容易让人误判的是这个比例：

> **业务代码只有 20 KB，其余 93 MB 左右都是它运行所需的 .NET 环境和框架。**

因为采用了自包含发布（Self-contained），原来应该由目标机器安装的 .NET 运行时也被一起放进了发布目录。换句话说，交付的不只是一个 API，而是这个 API 运行所需的整套环境。

## 二、清单里有什么，又是怎么核对出来的

逐项说明和原始记录都在这份 Excel 里，可以下载后按列筛选、排序：

> [下载《V2-DLL-Guide.xlsx》](v2-dll-guide.xlsx)

| 工作表 | 内容 |
| --- | --- |
| 阅读指南 | 分析方法、统计口径和注意事项 |
| 请求路径 | 从启动 EXE 到返回 JSON、渲染 Swagger 的执行过程 |
| DLL 全表 | 357 个 DLL 的逐项中文说明 |
| MVC 专项 | 13 个 MVC 相关 DLL 的职责和加载情况 |
| 直接引用 | 业务程序集直接引用的 18 个程序集 |
| 谁引用谁 | 2,669 条包内托管程序集引用关系 |
| 其余文件 | EXE、JSON、HTML 等 6 个非 DLL 文件 |

核对对象是 **Windows x64、ASP.NET Core 6.0.36 的 V2 多文件发布包**。ZIP 解压后的 363 个文件与本机发布目录逐字节一致，才算确认了分析对象。

判断依据主要来自四个地方：

- **文件归属**：按 `deps.json` 归类到 .NET 运行时、ASP.NET Core、Swagger 或项目程序集。
- **程序集元数据**：读取 PE 中的 `AssemblyRef`、`TypeDef`、`ExportedType`，区分真实类型、类型转发和原生导出。
- **包内引用关系**：统计两个文件都在包内的托管静态引用，共 2,669 条。
- **运行观测**：以 Production 环境启动原包，只绑定 `localhost:5195`，依次访问首页、天气接口、Swagger 页面和 Swagger JSON，采集进程 `Process.Modules` 中映射到发布目录的 DLL。

这里要先把三个概念分清，否则很容易得出“这个没用，删掉吧”的结论：

| 概念 | 它真正的意思 | 常见误解 |
| --- | --- | --- |
| 直接引用 | `WebApplication2.dll` 的元数据里写明了 18 个程序集引用 | 被当成 18 个 NuGet 包 |
| 已见 | 至少一次进程快照中映射了该 DLL | 被当成该 DLL 的所有功能都启用了 |
| 未见 | 五次快照中都没有观察到 | 被当成可以删除 |

**未见不等于没用到。** 可能是按需加载、只走特定异常分支、依赖反射或动态调用，也可能只是本次测试没有覆盖那条业务路径。反过来，**已见也不等于启用了全部功能**，比如 IIS 适配库可以随默认宿主一起加载，但实际提供服务的仍然是 Kestrel。

## 三、启动时发生了什么：EXE 只是门面

`WebApplication2.exe` 本身是原生 apphost，并不包含控制器代码。真正的入口在 `WebApplication2.dll` 里。启动链大致是这样：

```mermaid
flowchart TD
    A["WebApplication2.exe<br/>原生 apphost"] --> B["hostfxr.dll<br/>读取 runtimeconfig.json"]
    B --> C["hostpolicy.dll<br/>解析 deps.json"]
    C --> D["coreclr.dll<br/>启动 .NET 运行时"]
    D --> E["clrjit.dll + System.Private.CoreLib.dll<br/>即时编译与基础类型"]
    E --> F["WebApplication2.dll<br/>执行 Program"]
    F --> G["Kestrel<br/>监听 localhost:5195"]
```

几个常见核心文件的职责：

| 文件 | 作用 |
| --- | --- |
| `hostfxr.dll` | 解析运行时配置，确定如何启动 .NET |
| `hostpolicy.dll` | 解析依赖关系，准备运行时环境 |
| `coreclr.dll` | .NET 执行引擎，负责执行、内存管理和垃圾回收 |
| `clrjit.dll` | JIT 即时编译器，把 IL 编译成机器码 |
| `System.Private.CoreLib.dll` | 最核心的基础类型及实现 |
| `System.Runtime.dll` | 基础运行时类型契约和兼容入口 |
| `WebApplication2.dll` | 项目业务代码和 `Program` 入口 |

整个发布包最大的 DLL 就是 `System.Private.CoreLib.dll`，有 **10.14 MB**。`string`、`int`、`object`、`DateTime`、`Array`、`Exception`、`Task` 这些最基础的类型，具体实现都在其中。哪怕只写一个 Hello World，也离不开它。

启动完成后，Kestrel 相关组件开始监听端口，Http、Routing、MVC、配置、日志和依赖注入这些框架组件按需进入工作状态。

## 四、一个请求经过哪些 DLL

访问 `http://localhost:5195/WeatherForecast` 时，主要链路可以按职责拆成下面几段。这不是严格的调用栈，而是帮助区分各组件角色的示意图：

```mermaid
flowchart LR
    A["浏览器 /WeatherForecast"] --> B["System.Net.Sockets<br/>TCP 收发"]
    B --> C["Kestrel.Transport.Sockets"]
    C --> D["Kestrel.Core<br/>解析 HTTP"]
    D --> E["Routing<br/>匹配端点"]
    E --> F["Mvc.Core<br/>创建控制器并执行 Get"]
    F --> G["System.Linq<br/>生成 5 条天气数据"]
    G --> H["System.Text.Json<br/>序列化 JSON"]
    H --> D
```

项目的几个主要入口，走的其实是不同的路径：

| 请求 | 关键组件 | 实际做了什么 |
| --- | --- | --- |
| `GET /` | `Http.Results` | `Results.File` 把磁盘上的 `index.html` 发给浏览器；字符地球由浏览器脚本绘制，不需要 Razor |
| `GET /WeatherForecast` | MVC、`System.Linq`、`System.Text.Json` | 控制器用 LINQ 生成 5 条天气记录，再由默认 JSON 格式化器返回；不查询数据库 |
| `GET /swagger` | `Swashbuckle.AspNetCore.SwaggerUI` | 返回 Swagger 交互页和内置前端资源 |
| `GET /swagger/v1/swagger.json` | `Mvc.ApiExplorer`、`SwaggerGen`、`Microsoft.OpenApi`、`Swagger` | 提取控制器动作，生成并写出 OpenAPI 文档 |

其中还有一个和配置相关的细节：`appsettings.json` 里的 `Swagger:Enabled` 由 `Configuration.Json` 读入，再通过 `Configuration.Binder` 的 `GetValue<bool>` 转成布尔值。**Swagger 页面和文档受同一个开关控制**，修改后需要重启进程才会生效。

## 五、13 个 MVC DLL，为什么只加载了 6 个？

项目只用了 API 控制器，`AddControllers` 注册的是 MVC 的 API 部分。以下是全部 13 个 MVC 相关 DLL，省略公共前缀 `Microsoft.AspNetCore.`：

| DLL | 快照中已见 | 作用 |
| --- | :---: | --- |
| `Mvc.dll` | ✅ | MVC 服务注册入口，提供 `AddControllers` 等组合方法 |
| `Mvc.Core.dll` | ✅ | `ControllerBase`、动作调用、模型绑定和默认 JSON 格式化器 |
| `Mvc.Abstractions.dll` | ✅ | 控制器动作、过滤器、模型绑定等公共契约 |
| `Mvc.ApiExplorer.dll` | ✅ | 把控制器动作整理成 API 描述，供 SwaggerGen 使用 |
| `Mvc.Cors.dll` | ✅ | 把跨域策略和过滤器接入 MVC 动作 |
| `Mvc.DataAnnotations.dll` | ✅ | 将 `Required` 等数据注解接入模型元数据与验证 |
| `Mvc.Formatters.Json.dll` | ❌ | 兼容旧程序集名的 JSON 类型转发入口 |
| `Mvc.Formatters.Xml.dll` | ❌ | XML 输入输出格式化器 |
| `Mvc.Localization.dll` | ❌ | MVC 多语言支持 |
| `Mvc.Razor.dll` | ❌ | Razor 视图查找和渲染 |
| `Mvc.RazorPages.dll` | ❌ | Razor Pages 页面路由和页面模型 |
| `Mvc.TagHelpers.dll` | ❌ | 表单、链接、脚本等 HTML 标签助手 |
| `Mvc.ViewFeatures.dll` | ❌ | 视图结果、`ViewData`、`TempData` 等视图功能 |

**13 个 MVC 相关 DLL 中，五次采样合并后观察到 6 个，另外 7 个没有出现。**

这并不奇怪。`Mvc.Cors.dll` 或 `Mvc.DataAnnotations.dll` 被加载，只说明默认的 MVC 宿主会触及这些集成点，不表示项目配置了跨域策略或触发了某个模型的字段验证。Razor 和 Razor Pages 则更直接：项目没有注册视图，首页是静态 HTML，所以这些能力不需要工作。

至于为什么发布包里还带着 Razor 相关 DLL：**自包含发布带上的是 ASP.NET Core 整个共享框架的运行时组件，而不是按业务调用链裁剪后的最小集合**。打包存在，和运行时是否用它，是两件事。

## 六、最容易被文件名骗的几个地方

### 1. 返回 JSON，不等于加载了 `Mvc.Formatters.Json.dll`

天气接口确实返回 JSON，但 `Mvc.Formatters.Json.dll` 在五次快照中都没出现。这个文件只有 **17,208 字节**，读取元数据后可以看到：它没有自己的顶层公共类型定义，只包含对 `JsonResult` 的类型转发。

真正负责序列化的是 `Mvc.Core.dll` 里的 `SystemTextJsonOutputFormatter`，最终调用 `System.Text.Json.dll`。

类型转发是为了兼容历史程序集名称：旧名字仍然能找到新实现，并不代表这里有一份独立的旧版 JSON 逻辑。**DLL 文件名不一定等于它在当前版本里承担的实际职责。**

### 2. 加载了 IIS 适配库，不代表跑在 IIS 上

运行快照中观察到了：

| DLL | 是否已见 |
| --- | :---: |
| `Microsoft.AspNetCore.Server.Kestrel.Core.dll` | ✅ |
| `Microsoft.AspNetCore.Server.Kestrel.Transport.Sockets.dll` | ✅ |
| `Microsoft.AspNetCore.Server.IIS.dll` | ✅ |
| `Microsoft.AspNetCore.Server.IISIntegration.dll` | ✅ |
| `Microsoft.AspNetCore.Server.HttpSys.dll` | ❌ |

但实际 HTTP 响应头是：

```http
Server: Kestrel
```

程序没有使用外部 IIS，真正提供 Web 服务的是 Kestrel。ASP.NET Core 的默认宿主需要兼容多种部署方式，所以相关适配程序集可能被一起带入进程；**模块被加载不等于对应功能已经启用**。同理，QUIC 组件出现也不能直接推断 HTTP/3 已经开启。

另外，依赖清单里提到的 `aspnetcorev2_inprocess.dll` 并不在 ZIP 中，所以没有计入这 357 个 DLL。

### 3. `SwaggerUI.dll` 为什么有 3.10 MB？

因为它不只是一个“中间件代码”的 DLL。Swagger 页面的 HTML、JavaScript、CSS 等前端资源被打包在 `Swashbuckle.AspNetCore.SwaggerUI.dll` 里面，浏览器看到的那套交互界面就来自这里。4 个 Swagger/OpenAPI DLL 在本次测试中全部加载了。

### 4. 42 个 `api-ms-win-*` 是什么？

它们是 Windows 原生 API 和 C 运行库的兼容组件，比如 `api-ms-win-core-file-l1-1-0.dll`、`api-ms-win-crt-heap-l1-1-0.dll`。本次测试中没有观察到它们被加载，因为现代 Windows 通常直接提供相应实现；这不代表它们在所有目标系统上都没有意义。同类的还有 `ucrtbase.dll`。**这类文件更不应该仅根据一次运行结果就删除。**

## 七、五次快照，最后只看到 120 个

按顺序在几个关键动作后采集进程模块：

| 测试阶段 | 发布目录中已加载的 DLL |
| --- | ---: |
| 启动并访问首页 | 119 |
| 访问 `WeatherForecast` | 119 |
| 访问 Swagger UI | 119 |
| 访问 Swagger JSON | 120 |
| 浏览器完整加载 Swagger UI | 120 |

最终结果：

| 指标 | 数量 |
| --- | ---: |
| 发布 DLL 总数 | 357 |
| 五次快照中观察到 | 120 |
| 本次未观察到 | 237 |
| 业务程序集直接引用 | 18 |
| 已见 DLL 的磁盘体积合计 | 43.94 MB |
| 未见 DLL 的磁盘体积合计 | 49.51 MB |

统计的是磁盘文件体积，不是进程内存占用。

**237 个未观察到的 DLL 不能全部删除。** 静态引用不包含所有反射、动态加载、原生调用和依赖注入路径；包外类型转发目标和系统库也不在统计里。即使某个功能当前没人访问，异常处理、序列化、诊断工具或另一个操作系统环境，都可能在别的时刻把它拉起来。

如果目标是减小发布体积，应该从 `dotnet publish` 的发布设置、裁剪策略和实际功能回归入手，而不是手工删文件。相关思路可以看另一篇：[一个 Hello World 为什么有 186 个文件？从 .NET 自包含发布到 DLL 自动分组](/posts/2026/12/dotnet-self-contained-publish/)。

## 八、18 个直接引用，和 2,669 条引用边

`WebApplication2.dll` 的元数据只有 **18 个程序集直接引用**。注意，这是编译后的程序集引用，不是 18 个 NuGet 包。

| 分类 | DLL |
| --- | --- |
| Web 宿主与 HTTP 管线 | `Microsoft.AspNetCore.dll`、`Http.Abstractions`、`Http.Results`、`Routing`、`Authorization.Policy` |
| MVC | `Mvc`、`Mvc.Core`、`Mvc.ApiExplorer` |
| 配置、依赖注入、日志 | `Configuration.Abstractions`、`Configuration.Binder`、`DependencyInjection.Abstractions`、`Logging.Abstractions` |
| HTTP 头 | `Microsoft.Net.Http.Headers` |
| Swagger | `Swashbuckle.AspNetCore.Swagger`、`SwaggerGen`、`SwaggerUI` |
| 基础类库 | `System.Linq`、`System.Runtime` |

这 18 个在五次快照的并集中都能看到。但它们只是业务程序集“亲手写下”的引用；启动宿主、框架自身、配置和路由还会沿着 `deps.json` 拉起更多传递依赖，所以最终进程里出现了 120 个 DLL。

Excel 的“谁引用谁”工作表另外列出了 **2,669 条包内托管静态引用**。它回答的是“A 的程序集元数据里有没有 B”，适合反查某个库被谁依赖、排查冗余来源；它不表示发起一次请求就一定调用过 B。这个区别在排查“为什么它被带进来了”时很有用，在判断“能不能删”时则要谨慎。

## 九、体积最大的 DLL 都在干什么？

按实际发布包的文件大小排序，前 12 个是：

| 排名 | DLL | 大小 | 本次已见 |
| ---: | --- | ---: | :---: |
| 1 | `System.Private.CoreLib.dll` | 10.14 MB | ✅ |
| 2 | `System.Private.Xml.dll` | 8.11 MB | ❌ |
| 3 | `coreclr.dll` | 4.89 MB | ✅ |
| 4 | `System.Linq.Expressions.dll` | 3.68 MB | ✅ |
| 5 | `Swashbuckle.AspNetCore.SwaggerUI.dll` | 3.10 MB | ✅ |
| 6 | `System.Data.Common.dll` | 2.85 MB | ❌ |
| 7 | `Microsoft.DiaSymReader.Native.amd64.dll` | 2.20 MB | ❌ |
| 8 | `Microsoft.AspNetCore.Server.Kestrel.Core.dll` | 2.00 MB | ✅ |
| 9 | `System.Private.DataContractSerialization.dll` | 1.98 MB | ❌ |
| 10 | `Microsoft.AspNetCore.Mvc.Core.dll` | 1.80 MB | ✅ |
| 11 | `System.Net.Http.dll` | 1.72 MB | ❌ |
| 12 | `System.Text.Json.dll` | 1.42 MB | ✅ |

最显眼的是 `System.Private.Xml.dll`：单个文件 8.11 MB，比整个 MVC 系列加起来还大，却不在这次快照的已加载列表里。但这不代表它可以从发布包里安全删除——XML 序列化、配置文件处理和某些框架路径都可能在特定场景使用它。**文件大、没看到加载、可以删，是三个完全不同的判断。**

## 十、结论：打包不等于正在使用

这个 V2 发布包可以简单理解成四层：

```text
WebApplication2
├── 自己的业务程序集                 20 KB
├── Swagger / OpenAPI               3.38 MB
├── ASP.NET Core 框架             21.58 MB
│   ├── Kestrel
│   ├── MVC
│   ├── HTTP 与 Routing
│   ├── 配置、依赖注入、日志
│   └── Razor、Blazor、SignalR 等框架组件
├── .NET 运行时                   68.47 MB
│   ├── CLR 与 JIT
│   ├── 基础类库
│   ├── 网络、XML、数据访问
│   ├── 调试诊断组件
│   └── Windows 兼容层
└── 启动器、配置、首页等其他文件
```

所以，357 个 DLL 里只有 120 个在本次运行中被观察到加载，并不是说剩下 237 个都是垃圾文件；反过来，120 个也不等于项目用到了 120 种业务功能。

理解这三件事，发布包就不再是一堆吓人的 DLL：

1. **业务程序集只有 1 个，直接引用只有 18 个程序集。**
2. **框架和运行时为了支持多种部署方式，会带上暂时没有走到的组件。**
3. **判断一个文件的作用，要看元数据、依赖和实际加载路径，不能只看文件名。**

本文的统计只对这份 V2 多文件版、Windows x64、ASP.NET Core 6.0.36 发布包有效。逐项说明、请求路径、MVC 专项、直接引用和完整引用关系，都在 [V2-DLL-Guide.xlsx](v2-dll-guide.xlsx) 中。
