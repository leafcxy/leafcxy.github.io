+++
title = '一条 curl 查 IP：cip.cc 的用法、坑与自动化实践'
date = '2026-12-14T10:30:00+08:00'
slug = 'cip-cc-curl-ip-query'
draft = false
tags = ['ip查询', 'cip.cc', 'curl', 'shell', '运维', '网络排查']
+++

排查网络问题，第一件事往往是搞清楚「我现在从哪个 IP 出去」。VPS 装好要确认出口 IP，挂上代理要验证是否真的生效，CI 日志里想记录 runner 的公网地址——这些场景下打开浏览器查 IP 太慢了，真正需要的只是终端里能直接拿到的一行纯文本。

[cip.cc](https://www.cip.cc/) 就是干这个的：`curl cip.cc` 直接吐出 IP、地址、运营商，不用注册、不用 API key，还能查任意指定 IP。

这篇文章整理它的实际用法、字段含义、脚本集成写法，以及我在实测中踩到的几个坑——**限流、UA 嗅探、没有 JSON 接口、IPv6 404**。

<!-- more -->

---

## 一、它凭什么"一条 curl 就能用"

大多数 IP 查询站返回的是 HTML，要在终端里用就得 grep 一把 `<span>`。cip.cc 的做法是**按 User-Agent 决定返回格式**：

- 浏览器访问 → 返回完整的 HTML 页面（带查询框，能查任意 IP）；
- `curl` / `wget` 之类终端工具访问 → 直接返回 `text/plain` 纯文本。

实测确认一下响应头：

```bash
curl -s -D - -o /dev/null cip.cc
# HTTP/1.1 200 OK
# Server: openresty
# Date: Mon, 14 Dec 2026 02:51:09 GMT
# Content-Type: text/plain; charset=utf-8
# Content-Length: 199
# x-content-type-options: nosniff
```

`Content-Type: text/plain` 就是它能被塞进任何脚本的前提——不需要 `sed` 剥标签，输出本身就是给人看的结构化文本。

```mermaid
flowchart LR
    A["终端 / 脚本"] -->|"curl cip.cc"| B["cip.cc<br/>按 UA 分流"]
    B -->|"curl 的 UA → text/plain"| C["IP / 地址 / 运营商"]
    B -.->|"浏览器 → HTML"| D["网页查询框<br/>可分享的查询链接"]
    C --> E["awk 提取字段"]
    E --> F["写日志 / 变更告警 / 白名单校验"]
```

---

## 二、三种用法

### 1. 查自己的出口 IP

```bash
curl cip.cc
```

```text
IP	: 113.98.127.15
地址	: 中国 广东 广州
运营商	: 电信

数据二	: 中国 广东 广州 | 电信

数据三	: 中国 广东省 广州市 | 电信

URL	: http://www.cip.cc/113.98.127.15
```

注意最后的 `URL` 一行：它把这次查询固化成了一个**可分享的链接**，截图汇报网络问题、贴到工单里都省得手动抄 IP。

### 2. 查任意 IP

路径后面直接跟 IP 即可，不需要参数名：

```bash
curl cip.cc/8.8.8.8
```

```text
IP	: 8.8.8.8
地址	: 美国 加利福尼亚州 圣克拉拉
运营商	: 谷歌公司DNS服务器

数据二	: 美国 加利福尼亚州 圣克拉拉 | 谷歌公司DNS服务器

数据三	: United States California | Google LLC
```

这里能看出三组数据的价值：**数据三带英文和 AS 组织名**（`Google LLC`），拿来做日志、填表单、对国外同事描述时，比中文译名好用得多。

### 3. 网页版

浏览器打开 `https://www.cip.cc/113.98.127.15`，就是上面那个 URL。页面上有输入框，可以连续查不同的 IP；也能看到它宣传的定位——**"多平台的命令行 IP 查询"**，从手机到命令行都能用。

---

## 三、输出字段到底在说什么

| 字段 | 含义 | 备注 |
| :--- | :--- | :--- |
| `IP` | 被查询的 IP | 查自己时即出口 IP |
| `地址` | 国家 / 省 / 市 | 中文，粒度到市 |
| `运营商` | 归属运营商或组织 | 国外 IP 常见为组织名（如 `Google LLC` 的译名） |
| `数据二` | 第二套库的结果 | `省 市 \| 运营商` 合并成一行，方便整段复制 |
| `数据三` | 第三套库的结果 | 中英混排，含英文国家 / 省级和 AS 组织 |
| `URL` | 本次查询的可分享地址 | 直接发给别人就能复现结果 |

三组数据来自不同的 IP 库，颗粒度和译名都不完全一样（同一台广州电信，`数据二` 写"广东 广州"，`数据三` 写"广东省 广州市"）。**这既是冗余也是校验**：做 IP 归属判断时，三行对不上就说明这个 IP 是动态分配、跨区调度，或者干脆是机房 IP 被标成了家宽——单看一家库容易误判。

---

## 四、塞进脚本

### 取 IP 的一行命令（bash）

```bash
curl -s cip.cc | awk -F': ' 'NR==1{print $2}'
# 113.98.127.15
```

### 带超时、校验和兜底的函数

脚本里最忌讳的是"网络一抖，变量变空，后面全错"，更忌讳把限流提示当成 IP 写下去。所以：`-f` 让失败非零退出，`--max-time` 防卡死，正则再校验一次：

```bash
get_ip() {
    local out ip
    out=$(curl -fsS --max-time 5 http://cip.cc/ || true)
    ip=$(printf '%s\n' "$out" | awk -F': ' 'NR==1{print $2}')
    [[ $ip =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]] || ip=unknown
    printf '%s' "$ip"
}

IP=$(get_ip)
echo "出口 IP: $IP"
```

### PowerShell 版本

Windows 上有一个隐蔽的坑：**`curl` 在 Windows PowerShell 5.1 里是 `Invoke-WebRequest` 的别名**（PowerShell 7 已移除该别名），直接敲 `curl cip.cc` 得到的是 HTML 的解析结果，根本不是纯文本。所以脚本里一律写 `curl.exe`：

```powershell
function Get-PublicIP {
    $text = ((& curl.exe -s --max-time 5 "http://cip.cc/") -join "`n")
    if ($text -match '(?m)^IP\s*:\s*(\S+)') { return $matches[1] }
    return $null
}

Get-PublicIP
# 113.98.127.15
```

### 四个真正用得上的场景

**① 验证代理是否生效**——这是最常用的：

```bash
# 直连
curl -s cip.cc | head -1
# 走本地 socks5 代理，看 IP 和归属地是否变成境外
curl -s -x socks5h://127.0.0.1:1080 cip.cc | head -3
```

`socks5h` 里的 `h` 表示**由代理解析域名**，避免 DNS 请求走本地泄漏真实位置——排查代理问题时这个细节很关键。

**② SSH 登录横幅**，让每次登录都知道自己在哪台机器、哪个出口：

```bash
# Debian / Ubuntu：放进 update-motd.d，登录时自动执行
cat >/etc/update-motd.d/99-ip <<'EOF'
#!/bin/sh
curl -s --max-time 3 http://cip.cc/ | head -3
EOF
chmod +x /etc/update-motd.d/99-ip
```

（其它发行版直接 `curl -s cip.cc >> /etc/motd` 也可以，只是内容静态，IP 变了不会刷新。）

**③ CI 日志记录 runner 出口 IP**：构建日志里留一行出口 IP，之后排查"为什么这个 IP 拉不到内网制品库"就有据可查。

**④ 家庭宽带动态 IP 监控**：IP 变了就推一条通知，配合 DDNS 至少能及时发现。用 `[ ]` 判断而不是 `&&` 短路，是因为 `set -e` 下 `[ -f x ] && false` 会让脚本直接退出：

```bash
#!/usr/bin/env bash
set -euo pipefail

STATE=/var/lib/ip-watch/last
mkdir -p "$(dirname "$STATE")"

ip=$(curl -fsS --max-time 5 http://cip.cc/ | awk -F': ' 'NR==1{print $2}' || true)
if [[ ! $ip =~ ^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
    exit 0
fi

if [ -f "$STATE" ] && [ "$(cat "$STATE")" = "$ip" ]; then
    exit 0
fi

printf '%s\n' "$ip" > "$STATE"
curl -s -X POST "https://example.com/webhook" -d "ip=$ip"
```

---

## 五、实测踩到的四个坑

### 坑 1：限流来得很早，报错混在"数据"里

连续请求几次之后，服务返回的是 **HTTP 503**，正文只有一句纯文本：

```text
Operation too frequent.
```

两个容易踩到的点：

- **报错会被当成数据吞下去**：不带 `-f` 时，curl 把 503 的响应体照常写到 stdout，**退出码仍然是 0**。脚本里 `ip=$(curl -s cip.cc | awk ...)` 拿到的就是 `Operation too frequent.` 这句话——如果后面直接拿它写配置文件、拼日志、当白名单，就是线上事故。要么加 `-f` 让失败变成非零退出码，要么解析后校验它是不是一个合法 IPv4。
- **503 很容易被误读**：它不是"站点挂了"，而是限流。对脚本来说含义是"别重试太猛"。

实测节流尺度相当紧：**连续 4 次成功后，第 5 次立刻 503**，之后一直 503，停 30～60 秒才恢复。所以循环里查询必须加 `sleep`；批量场景请换有正式配额的 API。

### 坑 2：伪造 UA 会把自己坑进 HTML

为了"像个浏览器"，有人会加 `-A "Mozilla/5.0"`。在 cip.cc 上这是**反效果**——UA 一旦像浏览器，返回的就是 HTML 页面，你的 `awk`、`grep` 全部失效。用 curl 默认 UA 即可，别画蛇添足。

### 坑 3：没有 JSON 接口

想 `| jq` 的话要失望了：`cip.cc/json` 返回 `404 Not Found`。它设计上就是给人看的纯文本。需要结构化数据、需要程序里稳定解析，请换别的服务（见下一节对比）。

### 坑 4：IP 路径查询不支持 IPv6

用 IPv6 地址做路径查询：

```bash
curl -s http://cip.cc/2001:4860:4860::8888
# 404 Not Found
```

返回 404（截至写作时）。所以在双栈机器上也不要指望它查指定的 IPv6 地址——需要 IPv6 归属信息时，直接换支持的服务；脚本里对 IPv6 做分支处理，别把空结果当成"IP 不存在"。

> **💡 顺带一个环境坑**：官方示例写的是 `#curl cip.cc`（不带 scheme，走 http）。https 在部分老版本 curl 上会报 TLS 凭据错误（我本机的 Windows 自带 curl 走 schannel，直接报 `SEC_E_NO_CREDENTIALS`）。脚本里保留 http、或者在 Linux 上用系统 curl，是最省事的。

---

## 六、和其它 IP 查询服务怎么选

| 服务 | 返回格式 | 特点 | 适合 |
| :--- | :--- | :--- | :--- |
| **cip.cc** | 纯文本（中文） | 中文地址、三源交叉、可分享 URL；无 JSON、限流严 | 终端随手查、中文归属判断 |
| **ifconfig.me** | 纯文本 | 只返回 IP，极简 | 只要 `$IP` 一个值 |
| **ip.sb** | 纯文本 / JSON | 国际线路，IPv6 友好 | 海外机器、双栈环境 |
| **ipinfo.io** | JSON | 字段规范、有 ASN / 经纬度；免费额度需注意 | 程序内稳定解析 |
| **ip-api.com** | JSON / XML / CSV | 免费非商业、约 45 次/分钟 | 小批量结构化查询 |
| **myip.ipip.net** | 纯文本（中文） | 国内地址库细 | 国内 IP 的精细归属 |

选择逻辑很简单：

- **人手在终端里查一眼** → cip.cc，中文结果直接可读；
- **脚本要稳定拿字段** → 有 JSON 的服务，别去解析纯文本；
- **要 ASN、经纬度、批量** → 用带正式配额和条款的 API。

具体条款、免费额度会变，上线前请自行核对各家的使用条款。

---

## 七、一点隐私提醒

这类服务本质上是**你把 IP（自己的和目标 IP）交给了第三方**。演示、个人排障无所谓，但在公司环境里要注意：

- 批量查询内部资产 IP 会把资产清单暴露给外部服务，也可能触发安全设备告警；
- 某些第三方站会把查询记录、甚至查询历史做成公开页面——敏感网络不要用它做归属判断；
- 需要可信结果时，用付费商用 IP 库或自建离线库，别把第三方网页的结论当审计依据。

---

## 八、小结

cip.cc 的定位很清楚：**一个为终端优化的 IP 查询工具**。`curl cip.cc` 三秒出结果，中文地址 + 运营商一眼能懂，查任意 IP 只需要拼路径。

它不适合当 API 用——没有 JSON、限流早、报错藏在正文里、IPv6 指定查询不通。把它放在"人手排查"的位置，把"程序解析"交给结构化 API，两者各司其职，才是这套工具最舒服的用法。

下次遇到"我这个 IP 到底是哪儿的"，不用再开浏览器了：

```bash
curl cip.cc
```
