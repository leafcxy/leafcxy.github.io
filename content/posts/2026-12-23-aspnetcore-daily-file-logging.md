+++
title = 'ASP.NET Core 文件日志实战：每天一个 TXT，严格限制 2 MiB，写满后保留最新记录'
date = '2026-12-23T12:30:00+08:00'
slug = 'aspnetcore-daily-file-logging'
draft = false
tags = ['aspnet-core', 'dotnet', 'logging', 'serilog', 'csharp']
+++

假设你把一个 Web API 打成单个 EXE，交给现场人员双击运行。上午一切正常，下午三点接口突然报错。对方发来当天的日志，你打开一看：**最后一条记录停在上午十点，文件恰好写满了。**

这说明“限制文件大小”和“保留最有用的日志”其实是两个问题。再加上“写日志不能拖慢接口”，就需要做三个决定：

1. **记录什么？** 用日志分类和级别控制，让高频接口不要淹没真正的错误。
2. **什么时候写？** 让请求线程直接写文件，还是先入队、由后台线程写？
3. **写满了怎么办？** 停写、分卷，还是用较新的记录替换较早的记录？

本文选择的策略是：**按本地日期每天一个 TXT，每个文件最多 2,097,152 字节。下一条写不下时，保留文件末尾约 1 MiB 的完整记录，再追加新记录。** 先用原生 `ILoggerProvider` 实现，再让 Serilog 接管异步队列。两个版本共用同一套文件规则。

<!-- more -->

> 示例环境：Windows x64、.NET 6、单进程 Kestrel Web API。适用于已有项目维护；新项目建议选择仍受支持的 .NET LTS 版本。

## 1. 先看结果与代价

部署时可以只交付一个自包含 EXE。`appsettings.json` 是可选的外部覆盖配置；`logs` 是启动后产生的业务数据，不是运行时解压出来的 DLL。

```text
D:\ApiService\
├── WebApplication2.exe
├── appsettings.json          # 可选，覆盖内置配置
└── logs\
    ├── 2026-12-21.txt
    ├── 2026-12-22.txt
    └── 2026-12-23.txt
```

同一天所有接口共用一个文件。即使进程重启，也按日期打开原文件，不会新建 `_001.txt`。以本文的 Serilog 格式为例：

```text
2026-12-23 10:02:13.045 [INF] [API.WeatherForecast.Get] 开始查询天气，RequestId=R1001
2026-12-23 10:02:13.048 [DBG] [API.WeatherForecast.Get] 查询参数：Days=5
2026-12-23 10:02:13.052 [INF] [API.WeatherForecast.Get] 查询完成，返回 5 条，RequestId=R1001
2026-12-23 10:02:15.006 [WRN] [API.WeatherForecast.Get] 天数超限：Days=90，RequestId=R1002
```

**为什么不直接用 Serilog 的滚动文件功能？** 看看四种策略的区别：

| 文件写满后的策略 | 每天一个 TXT | 能看到最新记录 | 严格控制字节上限 | 代价 |
|---|---|---|---|---|
| 标准 File Sink，达到阈值后停写 | 是 | 否 | 不保证 | 当天后续错误可能缺失 |
| 标准 File Sink，按大小继续分卷 | 否 | 是 | 不保证 | 同一天会生成多个文件 |
| 写入前检查，超限时清空旧文件 | 是 | 是 | 可以 | 刚清空时几乎没有历史上下文 |
| **写入前检查，保留最近约一半** | **是** | **是** | **可以** | 触发整理时需要复制一段旧内容 |

标准文件 Sink 的大小阈值通常按日志事件边界处理，不能把它当作逐字节的硬上限。`retainedFileCountLimit` 控制的是保留多少份文件，也不等于保留多少天。

本文的策略适合排障日志，不适合必须完整保存的审计流水。它只限制**每个日期文件**，没有自动删除旧日期的文件。若要求“整个日志目录加起来不超过 2 MiB”，那是另一个需求。

## 2. 业务代码：给每个接口一个稳定的日志分类

`ILogger<T>` 默认使用类型全名作为日志分类。同一个控制器里的 `Get()` 和 `Update()` 如果都用同一个 `ILogger<WeatherForecastController>`，就没法仅通过分类过滤单独打开 `Get()` 的调试日志。

`ILoggerFactory.CreateLogger("API.WeatherForecast.Get")` 允许自己命名分类。这个名字既不要求是真实命名空间，也不会改变 HTTP 路由。

### 2.1 一个能直接使用的控制器示例

以下是演示用控制器。已有同名控制器的项目可以只移植日志部分，不要重复注册同一路由。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;
using System;
using System.Linq;
using System.Runtime.CompilerServices;

[ApiController]
[Route("[controller]")]
public sealed class WeatherForecastController : ControllerBase
{
    private readonly ILoggerFactory _factory;

    public WeatherForecastController(ILoggerFactory factory)
        => _factory = factory;

    private ILogger GetLogger([CallerMemberName] string action = "")
        => _factory.CreateLogger($"API.WeatherForecast.{action}");

    [HttpGet]
    public IActionResult Get(int days = 5)
    {
        var log = GetLogger();
        var id = HttpContext.TraceIdentifier;

        log.LogInformation("开始查询天气，RequestId={RequestId}", id);
        log.LogDebug("查询参数：Days={Days}", days);

        if (days is < 1 or > 30)
        {
            log.LogWarning("天数超限：Days={Days}，RequestId={RequestId}", days, id);
            return BadRequest(new { message = "天数应在 1 到 30 之间", traceId = id });
        }

        var data = Enumerable.Range(1, days).Select(i => new
        {
            Date = DateTime.Today.AddDays(i),
            TemperatureC = Random.Shared.Next(-20, 55)
        }).ToArray();

        log.LogInformation("查询完成，返回 {Count} 条，RequestId={RequestId}", data.Length, id);
        return Ok(data);
    }
}
```

这里有四个容易忽略的细节：

- `CallerMemberName` 由编译器填入直接调用者的成员名。这里是 `Get`，不是 URL，也不是 `[HttpGet(Name = "...")]` 的路由名。如果从公共辅助函数中调用，拿到的是辅助函数名。
- 日志分类应该是**数量有限、稳定可预测**的值。别把订单号、用户 ID、GUID 或原始 URL 拼进分类，默认工厂会缓存按类别创建的 Logger。动态值放进 `{OrderId}`、`{RequestId}` 等字段。
- `LogInformation("返回 {Count} 条", count)` 保存了模板与属性；字符串插值通常只留下拼好的文本。本文的 TXT 最终保存可读文本，若要按独立字段查询，需要另外选择结构化存储。
- `LogWarning()` 写给运维人员看，`BadRequest()` 返回给客户端。服务端可以记录诊断信息，但不要把内部堆栈、连接字符串或密钥原样返回给客户端。

### 2.2 掌握级别和分类的边界

| .NET 级别 | Serilog 级别 | 适合记录的内容 |
|---|---|---|
| `Trace` | `Verbose` | 极细的处理步骤，通常临时开启 |
| `Debug` | `Debug` | 参数摘要、分支选择、排查细节 |
| `Information` | `Information` | 正常业务结果、服务启动和停止 |
| `Warning` | `Warning` | 需要关注但仍能处理的情况 |
| `Error` | `Error` | 本次操作失败，例如数据库超时 |
| `Critical` | `Fatal` | 服务整体可能无法继续运行 |
| `None` | 无同名级别 | .NET 内置过滤器可用它关闭某一分类 |

一个常用的层次是 `API` → `API.WeatherForecast` → `API.WeatherForecast.Get`。内置日志过滤器会先考虑提供程序专属规则，再选择更具体的分类前缀。它不是按 C# 命名空间解析的，因此要留意 `API.Order` 也可能匹配 `API.OrderHistory`。

## 3. 配置：控制台少打，文件多记

下面这份配置用于**方案 A：原生 Provider**。目标是控制台只显示正常信息和错误，只有天气查询接口在文件里多留一份 Debug 细节。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information",
      "System": "Warning"
    },
    "Console": {
      "FormatterName": "simple",
      "FormatterOptions": {
        "SingleLine": true,
        "TimestampFormat": "yyyy-MM-dd HH:mm:ss.fff "
      }
    },
    "File": {
      "LogLevel": {
        "API.WeatherForecast.Get": "Debug"
      }
    }
  },
  "FileLogging": {
    "Enabled": true,
    "Directory": "logs"
  },
  "Swagger": {
    "Enabled": true
  },
  "AllowedHosts": "*"
}
```

| 配置项 | 谁负责 | 改变什么 |
|---|---|---|
| `Logging:LogLevel` | .NET 日志框架 | 所有提供程序的通用过滤规则 |
| `Logging:Console` | 内置控制台提供程序 | 控制台时间戳、单行格式等 |
| `Logging:File:LogLevel` | .NET 日志框架 | 匹配别名为 `File` 的自定义提供程序 |
| `FileLogging:Enabled` | 本文的代码 | 是否把日志写入 TXT |
| `FileLogging:Directory` | 本文的代码 | 日志目录，相对路径以 EXE 所在目录为基准 |

仅在 JSON 中写入 `Logging:File` 不会自动创建日志文件。必须注册对应的 Provider。本文把 2 MiB 写成代码常量，避免改错配置后突破硬上限。

默认的可重载外部 `appsettings.json` 可以动态调整原生日志级别。以下示例每次检查 `Enabled`，而目录只在启动时读取，改路径后需重启。单文件内嵌的 JSON 不能原地修改；如需现场调整，使用 EXE 旁的外部配置，并确保其优先级高于内嵌默认值。

## 4. 共用实现：每天一个文件，写入前检查字节数

先把存储规则从日志框架里分离出来。这样将来从原生方案换成 Serilog，不需要重新实现日期、大小和整理逻辑。

**工作假设：** 单机、单进程、一个写入器独占该目录中的日期文件，存放在支持 `File.Replace` 的本地文件系统。参考实现采用 UTF-8 无 BOM、每条一行、CRLF 换行。目录只允许受信任的服务账户写入。

### 4.1 `DailyTextStore.cs`

```csharp
using System;
using System.Globalization;
using System.IO;
using System.Text;

public sealed class DailyTextStore
{
    public const int MaxBytes = 2 * 1024 * 1024;
    private const int KeepBytes = MaxBytes / 2;
    private static readonly Encoding Utf8 = new UTF8Encoding(false);
    private readonly object _gate = new();
    private readonly string _directory;

    public DailyTextStore(string directory)
    {
        _directory = Path.GetFullPath(directory, AppContext.BaseDirectory);
    }

    public void Append(DateTimeOffset timestamp, string text)
    {
        // 使用日志产生时间，而不是后台线程取出日志的时间。
        var local = timestamp.ToLocalTime();
        var name = local.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture) + ".txt";
        var path = Path.Combine(_directory, name);

        // 一条事件占一行，整理文件时就不会把异常堆栈拆开。
        string line = text.Replace("\r", "\\r").Replace("\n", "\\n");
        if (Utf8.GetByteCount(line) > MaxBytes - 2)
        {
            line = $"{local:yyyy-MM-dd HH:mm:ss.fff} [WRN] 单条日志超过 2 MiB，正文已跳过";
        }
        byte[] bytes = Utf8.GetBytes(line + "\r\n");

        lock (_gate)
        {
            Directory.CreateDirectory(_directory);
            var file = new FileInfo(path);
            if (file.Exists && file.Length > MaxBytes - bytes.Length)
            {
                CompactAndAppend(path, bytes);
                return;
            }

            using var output = new FileStream(path, FileMode.Append,
                FileAccess.Write, FileShare.Read);
            output.Write(bytes);
        }
    }

    private static void CompactAndAppend(string path, byte[] incoming)
    {
        int keep = Math.Min(KeepBytes, MaxBytes - incoming.Length);
        string temp = path + ".tmp";

        // 先写同目录的临时文件，写成功并关闭句柄后才替换原文件。
        using (var source = new FileStream(path, FileMode.Open,
                   FileAccess.Read, FileShare.Read))
        using (var target = new FileStream(temp, FileMode.Create,
                   FileAccess.Write, FileShare.None))
        {
            long start = Math.Max(0L, source.Length - keep);
            if (start > 0)
            {
                // 查看候选起点前一个字节。如果恰好是 LF，就从完整行开头复制。
                source.Position = start - 1;
                int b;
                while ((b = source.ReadByte()) != -1 && b != '\n') { }
            }

            source.CopyTo(target);
            target.Write(incoming);
            target.Flush(flushToDisk: true);
        }

        File.Replace(temp, path, null);
    }
}
```

### 4.2 为什么这样写？

**先算字节，不能先写再判断。** `"查询成功"` 有 4 个汉字，UTF-8 正文是 12 字节，再加 CRLF 共 14 字节。`string.Length` 不是磁盘占用。写入前把时间戳、分类、异常和换行都算进去，刚好等于上限时仍允许写入。

**保留的是完整行，不是恰好 1 MiB。** 假设文件已经有 2,097,100 字节，新记录占 100 字节，它会超出 48 字节。此时只读取尾部约 1 MiB，从一个完整行的起点开始复制，最后写入新记录。整理后最多是 1,048,676 字节。若最后一条旧记录本身就超过保留窗口，可能没有可保留的完整旧行。

**新记录很大时，先给它留出空间。** 用 `min(1 MiB, 2 MiB − 新记录字节数)` 计算旧内容的最大保留量。单条超过上限时不截断 UTF-8 字符，而是写一条简短告警替代正文。生产中还应在创建超大日志之前限制输入，避免消耗大量内存。

**每天一个 TXT 不等于磁盘上永远只有一个对象。** 整理期间会短暂出现 `.txt.tmp`，需要预留临时空间。同目录替换比直接截断原文件更稳妥，但不能保证断电零丢失。若替换失败，原文件通常仍在，临时文件也可能留下；示例下次整理会覆盖它，不会自动恢复未提交的内容。

**这不是多进程文件锁。** `lock` 只协调同一实例内的线程。同一台机器启动两份服务应分目录，或者改用专门的日志收集服务。外部程序若独占文件或禁止替换，也会造成写入失败。

## 5. 方案 A：实现原生 ILoggerProvider

`ILoggerFactory` 按类别创建日志器，`ILoggerProvider` 定义一种输出目标，`ILogger` 接收已通过过滤的日志事件。关键是让不同分类的 Logger 共用同一个存储对象，不要每个接口各建一把文件锁。

### 5.1 `DailyFileProvider.cs`

```csharp
using System;
using System.IO;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;

[ProviderAlias("File")]
public sealed class DailyFileProvider : ILoggerProvider
{
    private readonly IConfiguration _config;
    private readonly DailyTextStore _store;

    public DailyFileProvider(IConfiguration config)
    {
        _config = config;
        _store = new DailyTextStore(config["FileLogging:Directory"] ?? "logs");
    }

    public ILogger CreateLogger(string categoryName) => new Writer(this, categoryName);

    // 每次写完即关闭文件，没有常驻句柄需要释放。
    public void Dispose() { }

    private sealed class Writer : ILogger
    {
        private readonly DailyFileProvider _owner;
        private readonly string _category;

        public Writer(DailyFileProvider owner, string category)
            => (_owner, _category) = (owner, category);

        public bool IsEnabled(LogLevel level) =>
            level != LogLevel.None &&
            !string.Equals(_owner._config["FileLogging:Enabled"], "false",
                StringComparison.OrdinalIgnoreCase);

        // 本示例不将 Scope 展开到 TXT，必要的 RequestId 显式放入消息模板。
        public IDisposable BeginScope<TState>(TState state) => NoScope.Instance;

        public void Log<TState>(LogLevel level, EventId eventId, TState state,
            Exception? exception, Func<TState, Exception?, string> formatter)
        {
            if (!IsEnabled(level)) return;
            var now = DateTimeOffset.Now;
            var message = formatter(state, exception);
            if (exception != null) message += " | " + exception;
            var line = $"{now:yyyy-MM-dd HH:mm:ss.fff} [{level}] [{_category}] {message}";
            try
            {
                _owner._store.Append(now, line);
            }
            catch (Exception ex) when (ex is IOException or UnauthorizedAccessException)
            {
                // 不能在这里再调用 ILogger，否则失败时可能无限递归。
                // 正式服务应对报警限频，并记录写入失败计数。
                try { Console.Error.WriteLine($"日志写入失败：{ex.Message}"); }
                catch (IOException) { }
            }
        }
    }

    private sealed class NoScope : IDisposable
    {
        public static readonly NoScope Instance = new();
        public void Dispose() { }
    }
}
```

### 5.2 在 `Program.cs` 注册

把下面这行放在配置源准备完毕之后、`builder.Build()` 之前。保留 ASP.NET Core 默认的控制台提供程序，不调用 `ClearProviders()`。

```csharp
builder.Services.AddSingleton<ILoggerProvider, DailyFileProvider>();
```

在启用隐式 `using` 的 Web 项目里可以直接使用；否则引入 `Microsoft.Extensions.DependencyInjection` 和 `Microsoft.Extensions.Logging`。

请求 `/WeatherForecast?days=5` 后，控制台应显示开始和结束两条 `Information`，而 TXT 里还会多一条 `Debug` 参数日志。将 `Logging:File:LogLevel:API.WeatherForecast.Get` 改为 `None`，只会停止这个分类向文件输出，不会禁用接口或关闭控制台。

### 5.3 这个版本适合什么场景？

这是同步版：每次追加都会打开并关闭文件，并发请求可能在 `_gate` 处等待。低频内部 API、现场工具或不希望引入额外包的项目可以先用它。若接口延迟受磁盘影响，下一步是把写盘移出请求线程，而不是再加几把锁。

## 6. 方案 B：Serilog、异步队列和自定义 Sink

**Serilog 本身不等于异步日志。** `Serilog.Sinks.Async` 才是这里负责排队和后台消费的组件。自定义 Sink 则只负责把 Serilog 事件格式化并交给前面的 `DailyTextStore`。

```text
Controller / Service
    │ ILogger<T> 或 ILoggerFactory
    ▼
Serilog 日志管线 ───────────────→ Console（此例同步）
    │
    ▼
Async 有界队列 → 后台消费 → DailyTextSink → DailyTextStore → yyyy-MM-dd.txt
```

**方案 A 和 B 二选一。** 使用 B 时保留 `DailyTextStore.cs`，不要再注册 `DailyFileProvider`，也不要让另一个 File Sink 写同一路径。否则可能重复记录，甚至出现多个写入器竞争。

### 6.1 依赖及职责

| 组件 | 在本文中的职责 |
|---|---|
| `Serilog.AspNetCore` | 连接 ASP.NET Core 宿主、`ILogger` 和请求日志中间件 |
| `Serilog.Sinks.Async` | 将文件输出放入有界队列，由后台线程消费 |
| `Serilog.Sinks.Console` | 输出控制台日志 |
| `Serilog.Settings.Configuration` | 通过 `ReadFrom.Configuration()` 读取 Serilog 配置 |
| `Serilog.Sinks.File` | 标准滚动文件方案使用；本文自定义 Sink 不需要调用它 |

选用与目标框架兼容的包版本，检查传递依赖后再补充缺失的直接引用。对于已有 .NET 6 项目，可先核对 `Serilog.AspNetCore` 6.x 系列对应的依赖范围。不要把最新主版本直接套到旧项目上。

### 6.2 `DailyTextSink.cs`

```csharp
using System.Globalization;
using System.IO;
using Serilog.Core;
using Serilog.Events;
using Serilog.Formatting.Display;

public sealed class DailyTextSink : ILogEventSink
{
    private readonly DailyTextStore _store;
    private readonly MessageTemplateTextFormatter _formatter = new(
        "{Timestamp:yyyy-MM-dd HH:mm:ss.fff} [{Level:u3}] " +
        "[{SourceContext}] {Message:lj} {Exception}",
        CultureInfo.InvariantCulture);

    public DailyTextSink(string directory) => _store = new DailyTextStore(directory);

    public void Emit(LogEvent logEvent)
    {
        using var writer = new StringWriter(CultureInfo.InvariantCulture);
        _formatter.Format(logEvent, writer);
        _store.Append(logEvent.Timestamp, writer.ToString());
    }
}
```

`SourceContext` 对应 .NET 的日志分类，例如 `API.WeatherForecast.Get`。`logEvent.Timestamp` 是事件产生时间；假如 23:59:59 产生的事件排队到第二天才写盘，它仍归入前一天的文件。

### 6.3 在 `Program.cs` 注册异步文件输出

在文件顶部引入 `using Serilog;` 和 `using Serilog.Events;`，在 `builder.Build()` 前注册：

```csharp
builder.Host.UseSerilog((context, config) =>
{
    var settings = context.Configuration;
    var folder = settings["FileLogging:Directory"] ?? "logs";

    config.ReadFrom.Configuration(settings)
          .Enrich.FromLogContext()
          .WriteTo.Console(
              restrictedToMinimumLevel: LogEventLevel.Information,
              outputTemplate: "{Timestamp:HH:mm:ss.fff} [{Level:u3}] " +
                              "[{SourceContext}] {Message:lj}{NewLine}{Exception}");

    if (settings.GetValue("FileLogging:Enabled", true))
    {
        config.WriteTo.Async(
            sinks => sinks.Sink(new DailyTextSink(folder)),
            bufferSize: 2000,
            blockWhenFull: false);
    }
});
```

这里仅文件链路异步，控制台仍同步。如果控制台输出本身很慢，它仍会影响请求。`Async` 也不会自动把每条日志合并成批量磁盘写入，存储类仍是一次一开一关。

### 6.4 方案 B 的 `appsettings.json`

这是替代方案 A 的配置片段。项目已有的 Swagger、AllowedHosts 等节点照常保留。

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.Hosting.Lifetime": "Information",
        "System": "Warning",
        "API.WeatherForecast.Get": "Debug"
      }
    }
  },
  "FileLogging": {
    "Enabled": true,
    "Directory": "logs"
  }
}
```

`Serilog:MinimumLevel` 决定哪些事件可以进入管线，控制台再额外限制为 `Information` 以上。因此指定接口的 `Debug` 可以写文件，但不会在控制台刷屏。如果上游已经过滤了 `Debug`，下游 Sink 无法把它找回来。

这个示例在代码里明确注册输出目标，有利于单文件部署时避免依赖配置自动发现 Sink 程序集。不要又在 `Serilog:WriteTo` 中注册相同的输出。`Enabled` 和 `Directory` 在构建管线时读取，修改后重启；Serilog 级别动态重载要根据配置源和组件版本单独验证。

### 6.5 队列满了怎么办？

`bufferSize: 2000` 是 **2,000 条事件**，不是 2,000 字节。每条事件可能含消息模板、参数对象和异常，不能从 TXT 的 2 MiB 上限反推队列占用。

| 配置 | 队列满时 | 适合场景 |
|---|---|---|
| `blockWhenFull: false` | 新事件可能被丢弃，业务优先 | 普通诊断日志，能接受丢失 |
| `blockWhenFull: true` | 生产者等待可用空间，延迟可能传递到 API | 更看重减少队列丢弃，允许反压 |

容易忽略的一点：**文件整理丢弃的是旧记录，队列满时丢弃的却可能是新记录。** 如果两者都启用，就不能承诺“最新一条错误一定保留”。重要错误可另设独立通道；审计数据应采用有持久化保障的存储。

可以在配置 Serilog 之前打开内部诊断，检查队列丢弃或 Sink 写入失败等问题：

```csharp
Serilog.Debugging.SelfLog.Enable(
    TextWriter.Synchronized(Console.Error));
```

`SelfLog` 不能再回写到同一条 Serilog 管线。正式服务还应监控队列占用、丢弃数、磁盘余量和写入失败。正常停止时让拥有 Logger 的宿主完成释放，给后台队列留出排空时间；若自行创建并持有静态 Logger，则在 `finally` 中调用对应的关闭刷新方法。强制结束进程、掉电或硬盘故障时仍可能丢失事件。

## 7. 如何记录请求耗时和定位一次失败

用 Serilog 时可在 `builder.Build()` 之后、希望覆盖的中间件和端点之前加入以下代码。无需在每个 Controller 中重复启动 `Stopwatch`。

```csharp
app.UseSerilogRequestLogging(options =>
{
    options.MessageTemplate =
        "{RequestMethod} {RequestPath} → {StatusCode}，" +
        "耗时 {Elapsed:0.000} ms，RequestId={RequestId}";

    options.EnrichDiagnosticContext = (diagnostics, http) =>
    {
        diagnostics.Set("RequestId", http.TraceIdentifier);
    };
});
```

把该中间件放在 Swagger 之后，可跳过已由 Swagger 中间件直接处理的文档请求。`EnrichDiagnosticContext` 补充的是**请求完成事件**，不会自动把 `RequestId` 填进 Controller 的每条消息。因此前面的业务示例在关键日志中显式记录了同一个标识。

```text
[INF] [API.WeatherForecast.Get] 开始查询天气，RequestId=R1001
[INF] [API.WeatherForecast.Get] 查询完成，返回 5 条，RequestId=R1001
[INF] [Serilog.AspNetCore.RequestLoggingMiddleware] GET /WeatherForecast → 200，耗时 7.345 ms，RequestId=R1001
```

需要关联更多层时，可以用 `BeginScope()` 传递上下文，但要确保目标格式化器或 Sink 确实写出了这些属性。原生简化版 Provider 未展开作用域，不能只创建 Scope 就预期 TXT 中出现 `RequestId`。

**记录异常时传入异常对象**，例如 `log.LogError(ex, "查询失败，RequestId={RequestId}", id)`。若全局异常中间件已经记录完整堆栈，业务层通常只补充必要的业务上下文，避免每层重复打印同一异常。

不要默认记录完整请求体、响应体、Authorization、Cookie、密码或连接字符串。即使是路径和异常文本，也可能含个人信息。优先记录业务标识、数量、状态码、耗时和脱敏后的摘要。对必要的高开销调试内容，先检查 `log.IsEnabled(LogLevel.Debug)`，再做序列化。

## 8. 性能、异常退出与容量预算

### 8.1 异步解决不了磁盘的持续吞吐不足

假设业务持续产生每秒 1,000 条日志，后台只能处理每秒 800 条。一个初始为空、容量 2,000 条的队列，大约 10 秒就会装满。增大队列能吸收短时突发，却无法长期弥补每秒 200 条的缺口。

| 成本 | 交给 Async 后的变化 |
|---|---|
| 构造参数、创建事件 | 仍在请求侧发生，先过滤高成本日志 |
| 文件锁、读写、整理 | 通常移到后台，不再让每个请求直接等待磁盘 |
| 每条日志打开和关闭文件 | 本文两个版本都有此开销；异步不会自动消除 |
| 文件满时复制约 1 MiB | 仍需执行，期间队列可能积压 |
| 突然断电 | 仍可能丢失排队中或未持久化的数据 |

`Async` 决定**谁来写**，文件缓冲决定**何时把数据交给下一层**，`Flush(true)` 则请求系统将数据刷新到存储设备。三者作用不同。本文仅在文件整理时对临时文件执行 `Flush(true)`，没有保证每条追加日志都同步落到物理磁盘。

### 8.2 2 MiB 能留住多久？

假设每条日志平均 200 字节，每个请求产生 5 条，不计其他框架日志。一个满文件大约可放 10,485 条，也就是 2,097 次请求。

| 请求频率 | 从空文件写到首次触顶的估算时间 |
|---|---:|
| 每分钟 1 次 | 约 35 小时，正常情况下会先跨天 |
| 每分钟 10 次 | 约 3.5 小时 |
| 每秒 1 次 | 约 35 分钟 |
| 每秒 10 次 | 约 3.5 分钟 |
| 每秒 100 次 | 约 21 秒 |

第一次整理后只剩约一半的可写空间，后续整理周期也大致减半。要让 2 MiB 更有价值，先把正常请求压缩到一条摘要，调试时只提高特定分类的级别，不要一开始就记录完整 JSON。

## 9. 验证清单与选型建议

### 9.1 最少要测的情况

| 测试 | 操作 | 预期 |
|---|---|---|
| 当日重启 | 连续两次创建存储对象并追加 | 同一路径追加，不覆盖原日志 |
| 刚好达到上限 | 构造含换行后恰好 2,097,152 字节的记录 | 允许写入，不额外分卷 |
| 超出一个字节 | 在边界继续写入 | 先整理，最终文件不超上限 |
| 中文与异常 | 写入中文、表情和多行文本后触发整理 | UTF-8 可解码，记录不从半个字符开始 |
| 超大单条 | 写入超过上限的一条消息 | 写简短告警，不留下超大文件 |
| 并发 | 多个线程共享同一个 `DailyTextStore` | 记录不交叉，完成后没有多余 TXT |
| 跨天积压 | 先写次日事件，再补前一天的事件 | 按事件对应的本地日期分别写入 |
| 外部占用 | 让其他程序禁止替换目标文件 | 能观察到失败，避免递归日志；不得假定写入成功 |
| 队列满 | 人为放慢测试 Sink，分别验证两种满队列策略 | 观察丢弃或反压，不把静默丢失当作正常 |
| 单文件发布 | 在空目录只放 EXE，验证启动、接口和日志 | TXT 正常创建，另行检查是否产生运行时提取文件 |

### 9.2 本文示例的验证范围

在 Windows x64 上，将第 2 节控制器、第 4 节存储类和第 5 节原生 Provider 从本文提取，使用 C# 10 和 .NET 6.0.36 离线编译，完成了 11 项检查：

- 重新打开文件后追加、多行转义、恰好 2 MiB、超出 1 字节、超大单条、保留窗口内没有完整旧行。
- 中文和表情经过多次整理后仍可严格按 UTF-8 解码，最后一条记录保留；跨日后补写旧日期、500 次并发追加通过。
- 直接调用控制器检查正常与参数错误结果，验证文件分类的 Debug 级别、请求标识和文件总开关。这里没有通过网络启动测试服务器。

以上按实际测试分组列出。Serilog 适配代码未在本次环境中还原依赖、编译或做压力测试，不能把原生部分的验证结论等同于异步管线已经验证。断电、多进程抢占和集成后重新发布的单文件行为也需单独测试。

若 Windows 终端中中文显示为问号，先用 UTF-8 编辑器打开 TXT 区分文件编码与控制台编码。本文直接按 UTF-8 写文件，不依赖控制台的代码页。

### 9.3 选择最简单、能满足约束的实现

- **低频内部 API，想少引入包：** 用方案 A。无需更改业务层日志接口，实现容易跟踪。
- **API 并发较高，想把写盘移出请求线程：** 用方案 B。保留 `ILogger<T>`，让 Serilog 负责事件与队列，`DailyTextStore` 只管文件规则。
- **可以接受同一天多个文件：** 优先使用标准 `Serilog.Sinks.File` 按日、按大小滚动，省去自定义整理逻辑。仍需确认是否接受最后一条事件带来的阈值偏差。
- **日志一条也不能丢：** 重新评估容量、保留时间与可靠投递要求。仅靠内存队列和一个会覆盖历史记录的 TXT，无法提供审计级保障。

核心原则是把两个选择分开：**日志框架决定事件怎么传递，存储策略决定磁盘上最终留下什么。** 选择 Serilog 能减少异步管线和请求日志方面的工作，但每天一份、严格 2 MiB、保留最近记录，仍需要明确的存储规则。

## 延伸阅读

- [Microsoft Learn：ASP.NET Core 中的日志记录](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/logging/)
- [Microsoft Learn：实现自定义日志记录提供程序](https://learn.microsoft.com/zh-cn/dotnet/core/extensions/custom-logging-provider)
- [Serilog.AspNetCore：宿主集成与请求日志](https://github.com/serilog/serilog-aspnetcore)
- [Serilog.Sinks.Async：队列与满队列行为](https://github.com/serilog/serilog-sinks-async)
- [Serilog.Sinks.File：按时间与大小滚动](https://github.com/serilog/serilog-sinks-file)
- [Serilog.Settings.Configuration：配置加载与单文件部署说明](https://github.com/serilog/serilog-settings-configuration)
