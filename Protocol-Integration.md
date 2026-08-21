# 5. 协议对接 / Protocol Integration

> 目标：客户端与板端推流的完整协议规格，供二次开发或对接自研板端服务。

## 总览 / Overview

| 通道 | 方向 | 协议 | 端口 | 内容 |
|---|---|---|---|---|
| 全景检测画面 | 板端→PC | TCP Server | 5000 | 裸 H.264 Annex-B（2256×336，25 FPS，4 Mbps CBR，GOP 50）|
| 单摄像头画面 | 板端→PC | TCP Server | 5001 | 裸 H.264 Annex-B（1280×720，30 FPS，4 Mbps CBR，GOP 60）|
| 板端状态 | 板端→PC | UDP 广播 | 5003 | `FPS=23.7, detected=0` 文本 |

## TCP 视频流 / TCP Video

### 特性

- **裸 H.264 Annex-B**：无自定义包头、无帧长、无时间戳
- NALU 以 start code（`00 00 00 01` / `00 00 01`）分隔
- 新客户端连接后板端**补发 SPS/PPS**
- 全景支持多客户端（最多 4）；单摄像头是**单客户端替换模式**

### 解码要点

```cpp
// 必须用 H.264 parser 拼包（不能假设一次 recv 是一帧）
AVCodecParserContext* parser = av_parser_init(AV_CODEC_ID_H264);
// 每次 TCP readyRead：
av_parser_parse2(parser, ctx, &pkt->data, &pkt->size,
                 data, len, AV_NOPTS_VALUE, AV_NOPTS_VALUE, 0);
```

### 客户端接入（Qt）

```cpp
// FrontStreamRelay 思路：TCP → 本地 UDP
connect(tcpSocket, &QTcpSocket::readyRead, this, [this]{
    const QByteArray data = tcpSocket->readAll();
    udpSocket->writeDatagram(data, QHostAddress::LocalHost, localPort);
});
// FFmpeg 直接读 udp://127.0.0.1:localPort
```

## UDP 状态 / UDP Status

### 报文格式

```text
FPS=23.7, detected=0
```

- ASCII/UTF-8，无结尾 NUL
- 每 10 帧刷新一次（约 2.5 次/秒 @25FPS）
- 有限广播 `255.255.255.255:5003`

### PC 接收

```cpp
QUdpSocket udp;
udp.bind(QHostAddress::AnyIPv4, 5003,
         QUdpSocket::ShareAddress | QUdpSocket::ReuseAddressHint);
// 每收到 datagram：
QString text = QString::fromUtf8(datagram);
// 正则：^FPS=([0-9.]+),\s*detected=([0-9]+)$
```

### 超时判定

- 2 秒无数据 → 视为超时 → UI 显示"UDP状态超时" → 自动重启监听

## ffplay 快速验证 / Quick Verify

```bash
ffplay -fflags nobuffer -flags low_delay -framedrop \
  -f h264 tcp://<板端IP>:5000
ffplay -fflags nobuffer -flags low_delay -framedrop \
  -f h264 tcp://<板端IP>:5001
```

## 板端服务对接 / Board-Side Services

| 板端服务 | 仓库 | 端口 |
|---|---|---|
| 全景+NPU 集成 | [zero-copy-panorama-npu-pipeline](https://github.com/yyyy231209/zero-copy-panorama-npu-pipeline) | 5000/5003 |
| 单摄像头 | [zero-copy-v4l2-camera-stream](https://github.com/yyyy231209/zero-copy-v4l2-camera-stream) | 5001 |

对接即插即用，无需改客户端（协议固定）。

**上一页**：[4. 架构详解](Architecture-Deep-Dive) | **下一页**：[6. GPU 渲染](GPU-Rendering)