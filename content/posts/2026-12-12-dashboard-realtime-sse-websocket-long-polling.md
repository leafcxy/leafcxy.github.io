+++
title = '网页看板实时推送：长轮询、SSE 与 WebSocket 怎么选？'
date = '2026-12-12T15:00:00+08:00'
slug = 'dashboard-realtime-sse-websocket-long-polling'
draft = false
tags = ['sse', 'websocket', '长轮询', '实时推送', '看板', 'nginx', 'http']
+++

做数据看板时，一个绕不开的问题就是：**服务器怎么把最新数据实时推到网页上？**

常见的答案有三种——长轮询、SSE、WebSocket。它们都能做出"推送"的效果，但底层机制、资源模型和适用场景差别很大。选错了，轻则架构别扭，重则大屏跑几天就断连、代理缓冲导致数据卡死在一个"看似在线"的页面上。

这篇文章把三者的原理、代价和落地坑一次讲清楚，并给出针对看板场景的选型建议。

<!-- more -->

---

## 一、三种"推送"的真面目

先抛开名词，看它们的连接长什么样。三者的本质区别只有两点：**连接保持多久**，以及**连接是单向还是双向**。

```mermaid
flowchart LR
    subgraph lp ["长轮询：反复问"]
        A1["客户端发请求"] --> A2["服务器挂起<br/>直到有数据或超时"]
        A2 --> A3["返回响应，连接关闭"]
        A3 -->|"立刻再发起下一个请求"| A1
    end
    subgraph sse ["SSE：服务器单方面说"]
        B1["客户端发一次 GET"] --> B2["服务器保持连接<br/>持续写 text/event-stream"]
        B2 -.->|"有数据就推"| B2
    end
    subgraph ws ["WebSocket：双方随时聊"]
        C1["HTTP 握手 Upgrade"] --> C2["101 Switching Protocols"]
        C2 --> C3["双向数据帧收发"]
        C3 -.->|"任意方向"| C3
    end
```

一句话概括：

- **长轮询**：客户端反复问"有数据吗？"，服务器没数据就把请求挂起，有数据才返回。请求/响应模型，只是把响应时间拉长了。
- **SSE**：一条 HTTP 长连接，服务器单方面持续对客户端"说话"，客户端只听不说。
- **WebSocket**：握手升级成独立协议，双方随时可以互发消息，全双工。

对绝大多数"只需要服务器把数据推到看板上"的场景，**SSE 通常比长轮询和 WebSocket 都更简单、更合适**。站内已经有一篇[《SSE 详解》]({{< ref "posts/2026-09-14-sse.md" >}})把协议格式拆得很细，这里换个角度——从**看板选型**出发做横向比较。

---

## 二、核心对比

| 特性 | 长轮询 | SSE（Server-Sent Events） | WebSocket |
| :--- | :--- | :--- | :--- |
| **通信方向** | 客户端发起、服务器响应（模拟推送） | **单向**（仅服务器 → 客户端） | **双向**（全双工） |
| **底层协议** | HTTP | HTTP | 独立协议（HTTP 握手后升级） |
| **连接生命周期** | 有数据/超时即断，随收随建 | 一条长连接，直到任意一方关闭 | 一条长连接，直到任意一方关闭 |
| **实现复杂度** | 中等（挂起、超时、重连都要处理） | **低**（浏览器原生 `EventSource`） | 较高（连接管理、心跳、重连、鉴权） |
| **自动重连** | 需自行实现 | **浏览器原生支持**（默认约 3 秒） | 需自行实现 |
| **断点续传** | 靠游标参数（如 `lastId`）自行设计 | `Last-Event-ID` 头 + 服务端回放 | 需自行设计 |
| **数据格式** | 任意（通常 JSON） | 文本（`text/event-stream`） | 二进制 / 文本 |
| **服务器资源** | 较高（大量挂起连接或高频空请求） | 较低（每客户端一个长连接） | 最低（长连接开销小，但需维护状态） |
| **代理/防火墙友好度** | 最好（就是普通 HTTP 短请求） | 好（普通 HTTP，但怕缓冲） | 一般（需要支持 `Upgrade`） |
| **典型场景** | 兼容老旧环境、低频状态查询 | **单向推送、监控看板、通知、进度** | 聊天、游戏、协同编辑等双向交互 |

---

## 三、长轮询：把"问"变成"等"

长轮询是"短轮询"的改良版。短轮询是前端 `setInterval` 定时发请求，不管有没有数据服务器都立刻返回——如果看板 10 秒才更新一次，那每天 99% 的请求都是空跑。

长轮询换了个思路：**请求照发，但服务器不急着回**。没有新数据就把请求挂起，等有新数据或等到超时才返回；客户端拿到响应后立刻再发下一个请求，于是"推"的效果就有了。

```mermaid
sequenceDiagram
    participant C as 浏览器
    participant S as 服务器
    C->>S: GET /poll?lastId=42
    Note over S: 没有新数据，挂起请求<br/>最长等待 30 秒
    S-->>C: 200 超时返回空结果
    C->>S: GET /poll?lastId=42（立刻重发）
    Note over S: 第 8 秒来了新数据
    S-->>C: 200 返回 id=43 的新数据
    C->>S: GET /poll?lastId=43（立刻重发）
```

服务端实现的关键是两件事：**挂起时怎么被唤醒**（条件变量、信号量、Future/Promise），以及**超时必须小于网关的空闲超时**。本站[《长轮询》]({{< ref "posts/2025-10-13-长轮询.md" >}})里给过一份 ASP.NET Core 的轮询端点实现，核心就是一个"循环检查 + 短暂 sleep + 超时返回"的骨架。

**优点**：完全基于普通 HTTP，兼容性极好，任何代理、网关、老旧浏览器都能跑；服务器不需要维护长连接的推送逻辑。

**缺点**：

- 每次收到数据连接就关，客户端要重新建立连接，天生有反复建连的开销（TLS 握手、鉴权、路由）；
- 服务器要维护大量挂起连接，1 万个看板客户端就是 1 万个挂起的请求，对线程/协程模型不友好的框架（如传统同步 Servlet）会直接被打爆；
- 重连、超时、游标去重、错误退避，全得自己写；
- 集群部署时事件广播同样麻烦——挂起的请求落在哪台实例上，就得让哪台实例收到事件。

**什么时候用**：必须兼容非常古老的环境（比如 IE），或者基础设施完全不允许保持长连接时，作为降级方案。看板场景里它更多是"兜底"，不是主选。

---

## 四、SSE：服务器单方面持续说

SSE 基于 HTTP：客户端发一个 `GET`，服务器返回 `Content-Type: text/event-stream`，然后**不结束这个响应**，一段段往里写文本事件。浏览器用原生的 `EventSource` 接收。

```text
data: {"cpu": 62, "qps": 1530}

event: alert
data: {"level": "warn", "msg": "订单服务 P99 超过 800ms"}

: keep-alive
```

格式极简：`data:` 装数据、`event:` 标事件类型（默认 `message`）、`id:` 给事件编号、`retry:` 指定重连间隔，**空行代表一条事件结束**。

### 4.1 看板客户端：十几行代码

```javascript
// 一次连接，之后服务器推什么就收什么
const es = new EventSource('/api/dashboard/stream');

// 首包全量快照，避免刷新页面后缺数据
es.addEventListener('snapshot', (e) => renderAll(JSON.parse(e.data)));

// 后续增量指标
es.addEventListener('metrics', (e) => updateCards(JSON.parse(e.data)));

// 连接建立/断开只影响状态灯，重连交给浏览器
es.onopen = () => setStatus('online');
es.onerror = () => setStatus('reconnecting…');

// 页面关闭时主动断开，别让连接一直挂着
window.addEventListener('beforeunload', () => es.close());
```

这段代码里没有一行重连逻辑，因为**自动重连是浏览器内置行为**：断开后默认约 3 秒重试，服务端还可以用 `retry: 5000` 覆盖这个间隔。配合 `id:` 字段，重连时浏览器会带 `Last-Event-ID` 请求头，服务器就能知道"这个客户端收到第几条了"，把中间漏掉的事件补上——**这个能力 WebSocket 是不给的**。

### 4.2 服务端：一个不结束的 HTTP 响应

```javascript
// Node.js 原生写法，任何后端语言都是同一个套路
server.get('/api/dashboard/stream', (req, res) => {
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    // no-cache 只要求"用前校验"，no-transform 才能明确告诉中间层别改写/别乱缓冲
    'Cache-Control': 'no-cache, no-transform',
    'Connection': 'keep-alive',
    'X-Accel-Buffering': 'no',       // 通知 Nginx 别缓冲（见第八节）
  });

  // 1) 先发全量快照，让页面立刻有内容
  res.write(`event: snapshot\ndata: ${JSON.stringify(snapshot())}\n\n`);

  // 2) 订阅事件总线，有变化就推增量
  const onMetrics = (m) => res.write(`event: metrics\nid: ${m.seq}\ndata: ${JSON.stringify(m)}\n\n`);
  bus.on('metrics', onMetrics);

  // 3) 定时心跳：注释行浏览器会忽略，但能让中间的代理知道连接还活着
  const hb = setInterval(() => res.write(': keep-alive\n\n'), 15_000);

  // 4) 客户端断开时必须清理，否则事件总线上的监听器会越积越多（内存泄漏）
  req.on('close', () => {
    clearInterval(hb);
    bus.off('metrics', onMetrics);
  });
});
```

服务端的骨架就三件事：**声明类型 → 有数据就写（write 而不是 end）→ 客户端断开时清理订阅**。最后一件是看板类应用最容易漏、也最致命的：漏了它，大屏跑一周就会因为监听器泄漏把内存吃满。

### 4.3 优点与缺点

**优点**：

- 基于 HTTP，不需要额外协议、额外端口、额外服务器；
- **浏览器原生自动重连 + `Last-Event-ID` 断点续传**，大屏 7×24 运行不用担心网络抖动；
- 实现简单，服务端就是一个不结束的 HTTP 响应，客户端就是一个 `EventSource`；
- 对"每秒推送一次"这种频率的看板来说，比 WebSocket 更轻量——不会为了单向推送引入一整套连接状态管理。

**缺点**：

- 只能服务器 → 客户端单向推送，客户端要发数据得另开普通 HTTP 请求；
- 纯文本，二进制要 base64 编码（会膨胀约 33%）；
- **前面有 Nginx 等代理时必须确认没有缓冲 SSE 响应**，否则数据会"卡住"；
- `EventSource` 不支持自定义请求头（无法直接带 `Authorization`），鉴权要靠 Cookie 或改用 `fetch` 流式读取。

**什么时候用**：看板只用来"看"——监控大屏、指标仪表盘、任务进度展示、告警通知。这正是 SSE 的主场。

---

## 五、WebSocket：双方随时可以聊

WebSocket 先发一个带 `Upgrade: websocket` 的 HTTP 请求，服务器回 `101 Switching Protocols`，之后连接就从 HTTP 里"脱壳"成一条双向的帧通道，任意一方随时可以发消息，支持二进制。

```text
客户端 → 服务器：GET /ws HTTP/1.1
                Upgrade: websocket
                Connection: Upgrade
                Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==

服务器 → 客户端：HTTP/1.1 101 Switching Protocols
                Upgrade: websocket
                Connection: Upgrade
                Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

**优点**：真正的双向、连接开销小、延迟低，适合高频交互；协议本身支持二进制，传图片帧、音视频片段都不需要编码。

**代价**——也是它和 SSE 最大的区别所在——是**你几乎要亲手实现一整套"可靠连接"**：

| 要做的事 | SSE | WebSocket |
| :--- | :--- | :--- |
| 断线重连 | 浏览器内置 | 自己写退避重连 |
| 心跳保活 | 可选（代理超时才需要） | **必须**（业务层 ping/pong） |
| 断点续传 | `Last-Event-ID` 内置 | 自己设计序号 + 补偿拉取 |
| 连接状态管理 | 无状态 HTTP 响应 | 服务端维护连接表、集群广播 |
| 代理配置 | 普通 HTTP 配置 | 需支持 `Upgrade` 并调大超时 |

再加上鉴权（握手阶段校验 token）、背压（发送队列满了怎么办）、水平扩容（连接落在哪台实例、怎么广播），这些在 WebSocket 里都是实打实的工程量。

**什么时候用**：看板不只是展示，还涉及**用户实时操作**——直接在看板上改配置、发聊天消息、做协同标注、远程控制，且操作频率高到普通 HTTP 请求扛不住时。如果只是偶尔点个按钮，那是普通 `POST` 该干的事，不需要为此上 WebSocket。

---

## 六、选型决策

先问一个问题：**这条连接需不需要双向？**

```mermaid
flowchart TD
    A["看板需要实时数据"] --> B{"客户端要主动、高频地<br/>给服务器发消息吗?"}
    B -->|"不需要，只需要看"| C["SSE"]
    B -->|"需要，双向互动"| D["WebSocket"]
    A --> E{"必须兼容非常古老的<br/>浏览器 / 特殊网络环境?"}
    E -->|"是"| F["长轮询（降级方案）"]
    E -->|"否"| B
    C --> G["补一条普通 POST/HTTP 接口<br/>处理偶发操作"]
    G --> H["推荐：SSE 下行 + HTTP 上行"]
```

落到具体看板：

| 你的看板 | 推荐 | 理由 |
| :--- | :--- | :--- |
| 监控大屏、指标仪表盘（纯展示、秒级刷新） | **SSE** | 单向、长连接、自动重连，最省事 |
| 任务进度 / 导出进度 / 构建日志流 | **SSE** | 服务器持续输出，客户端只读 |
| 告警通知、消息角标 | **SSE** | 低频单向，天然契合 |
| 展示 + 偶发操作（切时间窗、改阈值） | **SSE + 普通 HTTP 写接口** | 单向推 + 普通 POST，两套都简单 |
| 协同标注、实时聊天、多人操作同一个看板 | **WebSocket** | 高频双向，SSE 硬凑会很别扭 |
| 必须兼容 IE / 极端受限网络 | **长轮询** | 兼容性兜底，能跑就行 |
| 数据几分钟才变一次 | **普通轮询** | 长连接反而是过度设计 |

换句话说：

> **长轮询是"反复问"，SSE 是"服务器单方面持续说"，WebSocket 是"双方随时可以聊"。**

看板场景里 90% 的需求是"服务器推、前端看"，所以 **SSE 是默认答案**；只有真正需要双向高频交互时才上 WebSocket；长轮询更多是兼容性兜底。

---

## 七、落地 SSE 的六个坑

如果你决定用 SSE，下面这些是真正会让大屏"看起来在线、其实卡死"的地方。Nginx 的代理细节在[《Nginx 深度解析》]({{< ref "posts/2026-08-28-nginx-deep-dive/index.md" >}})里讲过，这里只挑和 SSE 强相关的。

### 7.1 代理缓冲：最经典的"假死"

Nginx 默认会缓冲后端响应，攒够一批才转发。对普通接口是优化，对 SSE 就是灾难——数据全趴在 Nginx 缓冲区里，前端一条都收不到，页面看起来还"连接正常"。

```nginx
location /api/dashboard/stream {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Connection '';        # 保持长连接，别被复用逻辑关掉
    proxy_buffering off;                   # 关键：关闭响应缓冲
    proxy_cache off;
    gzip off;                              # gzip 会攒数据等压缩，SSE 直接关掉
    proxy_read_timeout 3600s;              # 别让代理 60 秒就掐断长连接
}
```

两条经验：

- 服务端顺手加上 `X-Accel-Buffering: no` 响应头，等于自带"请勿缓冲"，跨环境更省心；
- **CDN / 云网关同样有缓冲和空闲超时**（有的约 100 秒无数据就断），所以心跳间隔要明显小于链路上最短的那个超时。

### 7.2 心跳保活

长连接长期没有数据时，中间的 NAT、负载均衡、代理会按空闲超时静默丢弃连接，而两端都不知道。解决办法是定时写一行注释：

```text
: ping

```

浏览器会忽略注释行，但链路上每个节点都能看到"这条连接还活着"。心跳一般 15–30 秒一次，比链路最短空闲超时小一半以上。

### 7.3 浏览器并发连接数

HTTP/1.1 下浏览器对同一域名只允许约 6 个并发连接，每条 SSE 占一个。看板如果同时开好几个流（指标流、日志流、告警流）再加普通请求，很容易把自己堵死。

解法：**走 HTTP/2**（多路复用，所有流共用一条连接），或者把 SSE 放到独立子域名。现代站点上了 HTTPS 基本默认就是 HTTP/2，这个坑会自动消失——但别忘了确认。

### 7.4 鉴权：`EventSource` 不能带自定义头

`new EventSource(url)` 没法加 `Authorization` 头。常见做法有三：

1. 用同域 Cookie 鉴权（最简单，`withCredentials` 处理跨域）；
2. 用短时效的一次性 token 放在 query 上（注意它会进访问日志，必须短命）；
3. 放弃 `EventSource`，改用 `fetch` + `ReadableStream` 自己解析事件流——能加任意头、能发 POST，代价是自动重连也得自己写。

### 7.5 多实例部署：事件要广播给所有实例

SSE 连接是有状态的：某个客户端连在 A 实例上，A 实例产生的事件能推到它，B 实例产生的推不到。所以集群里通常配一个 Pub/Sub（Redis、NATS 之类），**每条事件广播给所有实例，各实例再推给自己持有的连接**。顺带注意发布时的优雅下线：实例重启前先把连接推完、让客户端重连到别的实例，别一刀切。

### 7.6 重连风暴

网络一恢复，成百上千个客户端会在同一秒重连，瞬间把后端打满。缓解手段：**`retry` 给一个合理间隔（如 3–5 秒）**、服务端在拒绝时返回 `Retry-After`、必要时加随机抖动、以及限制单实例连接数上限。

> 另外一个容易被忽略的点：**网关返回 502/504 时，浏览器可能直接把这条 SSE 连接判为失败而不再重连**（只有网络层断开才是"自动重连"）。所以看板最好再加一层"超过 N 秒没收到任何数据就主动重建"的兜底，别完全把命交给浏览器。

---

## 八、一个推荐的看板架构

把上面的结论拼起来，大多数看板的最优解是这样的：

```mermaid
flowchart LR
    subgraph browser ["浏览器（看板页面）"]
        UI["页面渲染"]
        ES["EventSource<br/>/api/stream"]
        FETCH["fetch POST<br/>/api/action"]
    end
    subgraph server ["服务端"]
        API["HTTP 接口"]
        BUS["事件总线<br/>Redis Pub/Sub"]
        COL["采集 / 聚合<br/>指标、任务状态"]
    end
    COL --> BUS
    BUS --> API
    API -->|"text/event-stream 单向下行"| ES
    ES --> UI
    UI -->|"普通 HTTP 上行（偶发操作）"| FETCH
    FETCH --> API
```

- **下行用 SSE**：服务器推指标、推进度、推告警，浏览器自动重连、断点续传；
- **上行用普通 HTTP**：用户切时间窗、改阈值、点按钮，一律走普通接口，不需要长连接；
- **首包给全量，后续给增量**：页面刷新后先 `snapshot` 再收 `metrics`，避免"页面开着但数据显示的是几分钟前的数"这种对不上账的情况。

这套结构的复杂度基本等于"写一个普通 HTTP 接口"，却拿到了实时推送的全部体验。只有当上行也变成高频双向流（协同编辑、实时聊天）时，才值得把两条通道合并成 WebSocket。

---

## 总结

| 你的看板 | 推荐 |
| :--- | :--- |
| 纯展示、实时刷新（监控大屏、仪表盘） | **SSE** |
| 展示 + 用户实时高频操作 | **WebSocket** |
| 兼容老环境 / 低频查询 | **长轮询**（或普通轮询） |

三句话记住本质：

- **长轮询**：用"等"换"推"，兼容性最好，代价是反复建连和挂起连接；
- **SSE**：一条 HTTP 长连接搞单向推送，自动重连 + 断点续传是白送的，**怕的是代理缓冲**；
- **WebSocket**：真双向、低延迟，但要自己把连接管理、心跳、重连、集群广播全写一遍。

选型没有绝对的对错，关键是匹配**通信方向**和**使用频率**。对大多数网页看板来说，**SSE 是复杂度、实时性和可维护性之间最平衡的选择**；先把它用起来，等真的出现双向高频需求，再换 WebSocket 也不迟。

---

> 参考链接：[MDN：使用服务器发送事件](https://developer.mozilla.org/zh-CN/docs/Web/API/Server-sent_events/Using_server-sent_events) · [MDN：EventSource](https://developer.mozilla.org/zh-CN/docs/Web/API/EventSource) · [WHATWG HTML 规范：Server-Sent Events](https://html.spec.whatwg.org/dev/server-sent-events.html) · [RFC 6455：The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) · [Nginx：proxy_buffering](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering)
