+++
title = '在 .NET Framework 3.5 上用手搓一个 MQTT 客户端'
date = '2026-12-16T10:00:00+08:00'
slug = 'dotnet35-minimal-mqtt-client'
draft = false
tags = ['mqtt', 'dotnet', 'csharp', 'tcp', '物联网', '网络协议']
+++

项目跑在 .NET Framework 3.5 上，需要对接 MQTT Broker。查了一圈：MQTTnet 不支持 3.5，M2Mqtt 官方 NuGet 包要求 4.0+，社区降级版又不好找。既然 MQTT 本质就是 TCP 上的一套二进制协议，那就干脆用 `TcpClient` 自己拼报文。

先说清楚定位：**这是一个最小可用子集**，只实现 CONNECT、PUBLISH QoS 0、SUBSCRIBE QoS 0、PINGREQ、DISCONNECT。QoS 1/2、会话持久化、遗嘱消息都不在范围内。适合"单向发传感器数据、能接受丢消息"的场景，不是 MQTTnet 的替代品。

<!-- more -->

## MQTT 报文长什么样

每个报文 = **固定头**（1 字节类型 + 1~4 字节剩余长度）+ **可变头/载荷**。剩余长度用变长编码：小于 128 占 1 字节，更大的值需要 2~4 字节，每字节最高位表示"还有后续"。

搞懂这一点，剩下的就是按规范拼字节、发字节、读字节。

## 核心代码

```csharp
using System;
using System.IO;
using System.Net.Sockets;
using System.Text;
using System.Threading;

public class MiniMqttClient : IDisposable
{
    private TcpClient _tcp;
    private NetworkStream _stream;
    private ushort _packetId = 1;
    private Thread _readThread;
    private volatile bool _running;

    public bool IsConnected { get { return _tcp != null && _tcp.Connected; } }

    // 连接：发送 CONNECT 报文
    public void Connect(string host, int port, string clientId, string username = null, string password = null)
    {
        _tcp = new TcpClient();
        _tcp.Connect(host, port);
        _stream = _tcp.GetStream();

        byte[] connectPacket = BuildConnect(clientId, username, password);
        _stream.Write(connectPacket, 0, connectPacket.Length);
        _stream.Flush();

        // 读取 CONNACK（固定 4 字节：0x20 0x02 0x00 0x00）
        byte[] connack = ReadExact(4);
        if (connack[0] != 0x20 || connack[3] != 0x00)
            throw new Exception("CONNECT 失败，返回码: " + connack[3]);

        _running = true;
        _readThread = new Thread(ReadLoop) { IsBackground = true };
        _readThread.Start();
    }

    // 发布 QoS 0 消息
    public void Publish(string topic, string payload)
    {
        byte[] packet = BuildPublish(topic, payload);
        _stream.Write(packet, 0, packet.Length);
        _stream.Flush();
    }

    // 订阅 QoS 0 主题
    public void Subscribe(string topic)
    {
        byte[] packet = BuildSubscribe(topic, _packetId++);
        _stream.Write(packet, 0, packet.Length);
        _stream.Flush();
    }

    // 心跳
    public void Ping()
    {
        byte[] packet = new byte[] { 0xC0, 0x00 };
        _stream.Write(packet, 0, packet.Length);
        _stream.Flush();
    }

    // 断开
    public void Disconnect()
    {
        _running = false;
        try
        {
            byte[] packet = new byte[] { 0xE0, 0x00 };
            _stream.Write(packet, 0, packet.Length);
            _stream.Flush();
        }
        catch { }
        Dispose();
    }

    private void ReadLoop()
    {
        byte[] buf = new byte[4096];
        while (_running)
        {
            try
            {
                int n = _stream.Read(buf, 0, buf.Length);
                if (n <= 0) break;
                // 最简处理：不解析服务端下发的 PUBLISH
            }
            catch { break; }
        }
    }

    // ---------- 报文构造 ----------

    private static byte[] BuildConnect(string clientId, string username, string password)
    {
        byte[] cid = Encoding.UTF8.GetBytes(clientId);
        byte[] user = username != null ? Encoding.UTF8.GetBytes(username) : new byte[0];
        byte[] pass = password != null ? Encoding.UTF8.GetBytes(password) : new byte[0];

        bool hasUser = username != null;
        bool hasPass = password != null;

        byte flags = 0x02; // Clean Session
        if (hasUser) flags |= 0x80;
        if (hasPass) flags |= 0x40;

        int remaining = 2 + 4 + 1 + 1 + 2 + 2 + cid.Length;
        if (hasUser) remaining += 2 + user.Length;
        if (hasPass) remaining += 2 + pass.Length;

        using (MemoryStream ms = new MemoryStream())
        {
            ms.WriteByte(0x10); // CONNECT 类型
            WriteRemainingLength(ms, remaining);
            WriteUInt16(ms, 4);
            ms.Write(Encoding.ASCII.GetBytes("MQTT"), 0, 4);
            ms.WriteByte(0x04); // 协议级别 3.1.1
            ms.WriteByte(flags);
            WriteUInt16(ms, 60); // KeepAlive 60 秒
            WriteString(ms, cid);
            if (hasUser) WriteString(ms, user);
            if (hasPass) WriteString(ms, pass);
            return ms.ToArray();
        }
    }

    private static byte[] BuildPublish(string topic, string payload)
    {
        byte[] t = Encoding.UTF8.GetBytes(topic);
        byte[] p = Encoding.UTF8.GetBytes(payload);
        int remaining = 2 + t.Length + p.Length;

        using (MemoryStream ms = new MemoryStream())
        {
            ms.WriteByte(0x30); // PUBLISH, QoS 0
            WriteRemainingLength(ms, remaining);
            WriteString(ms, t);
            ms.Write(p, 0, p.Length);
            return ms.ToArray();
        }
    }

    private static byte[] BuildSubscribe(string topic, ushort packetId)
    {
        byte[] t = Encoding.UTF8.GetBytes(topic);
        int remaining = 2 + 2 + t.Length + 1;

        using (MemoryStream ms = new MemoryStream())
        {
            ms.WriteByte(0x82); // SUBSCRIBE, 固定头标志必须为 0010
            WriteRemainingLength(ms, remaining);
            WriteUInt16(ms, packetId);
            WriteString(ms, t);
            ms.WriteByte(0x00); // 请求 QoS 0
            return ms.ToArray();
        }
    }

    // ---------- 编码辅助 ----------

    private static void WriteRemainingLength(Stream s, int length)
    {
        do
        {
            byte digit = (byte)(length % 128);
            length /= 128;
            if (length > 0) digit |= 0x80;
            s.WriteByte(digit);
        } while (length > 0);
    }

    private static void WriteUInt16(Stream s, ushort v)
    {
        s.WriteByte((byte)(v >> 8));
        s.WriteByte((byte)(v & 0xFF));
    }

    private static void WriteString(Stream s, byte[] utf8)
    {
        WriteUInt16(s, (ushort)utf8.Length);
        s.Write(utf8, 0, utf8.Length);
    }

    private byte[] ReadExact(int count)
    {
        byte[] buf = new byte[count];
        int offset = 0;
        while (offset < count)
        {
            int n = _stream.Read(buf, offset, count - offset);
            if (n <= 0) throw new Exception("连接已关闭");
            offset += n;
        }
        return buf;
    }

    public void Dispose()
    {
        _running = false;
        try { if (_stream != null) _stream.Close(); } catch { }
        try { if (_tcp != null) _tcp.Close(); } catch { }
    }
}
```

## 几个容易踩的坑

**TCP 是字节流，不是消息流。** `Read` 不保证一次读到完整报文。上面代码的 `ReadExact` 只用于读固定 4 字节的 CONNACK。如果后续要接收服务端下发的 PUBLISH，必须自己维护缓冲区，按"剩余长度"字段切分报文。把一次 `Read` 当成一条消息，生产环境一定会遇到粘包/拆包。

**剩余长度是变长编码。** 小于 128 用 1 字节，更大的值要 2~4 字节。构造时 `WriteRemainingLength` 已处理，但读取时也要写对应的解码逻辑。

**QoS 0 没有可靠性保证。** PUBLISH 发出后不等确认，消息可能丢。SUBSCRIBE 会收到 SUBACK，但上面代码没解析它。要"至少一次"或"仅一次"，得补 PUBACK/PUBREC/PUBREL/PUBCOMP 的收发，代码量会显著增加。

**服务端下发的 PUBLISH 没处理。** `ReadLoop` 只是把数据读出来丢弃。真要接收订阅消息，得在循环里解析固定头、剩余长度、主题名、载荷，再回调给上层。

**.NET 3.5 兼容性。** 代码只用了 `System.Net.Sockets`、`System.IO`、`System.Text`，没有 `async/await` 或 `Task`，3.5 下可直接编译。`TcpClient.Connect` 是同步阻塞的，需要超时控制就改用 `BeginConnect`/`EndConnect` 或设置 `ReceiveTimeout`/`SendTimeout`。

## 结论

这个工具类能让你在 .NET 3.5 上跑通 MQTT 基本链路：连 Broker、发消息、订阅主题、保活。但它是**教学级/原型级**实现，离"MqttNet 替代品"还有很大距离。如果业务只要求单向发布传感器数据、能接受 QoS 0 丢消息，够用；需要完整 MQTT 语义，还是建议升级框架后用 MQTTnet，或者去找社区维护的 M2Mqtt 3.5 兼容版。
