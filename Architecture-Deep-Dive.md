# 4. 架构详解 / Architecture Deep-Dive

> 目标：理解客户端的状态机、双路解码、渲染与重连架构。

## 应用状态机 / App State Machine

```text
         ┌─────────┐
         │  LOGIN  │ ← 启动/退出显示页
         └────┬────┘
              │ 输入 IP + 确定（格式校验）
              ▼
         ┌──────────┐
         │CONNECTING│ ← 显示连接页
         └────┬─────┘
              │ 启动两路视频预连接
              ▼
      ┌─── 任一成功 ───┐
      │               │
      ▼               │ 全部失败
┌──────────┐         │
│ DISPLAY  │─────────┘
│(主界面)   │ ← 退出 → LOGIN
└──────────┘
```

## 双路视频架构 / Dual-Stream Architecture

```text
TCP :5000 全景检测（H.264）
    │
    ▼
FrontStreamRelay ──► udp://127.0.0.1:portA ──► FFmpeg (avcodec) ──► PanoramaGpuView (D3D11 渲染)
                                                  │
TCP :5001 单摄像头（H.264）                       │
    │                                              │
    ▼                                              │
FrontStreamRelay ──► udp://127.0.0.1:portB ──► FFmpeg (avcodec) ──► VideoView
                                                  │
UDP :5003 状态 ──► StatsReceiver ──► UI 标签      │
```

### FrontStreamRelay（前端流中继）

- 连接板端 TCP，把 H.264 字节流转成本地 UDP 数据报
- 目的：FFmpeg 可以直接 `udp://127.0.0.1:port` 解码，避免自己管理 TCP 拼包
- 每个流独立 relay 实例

### 解码路径

- **全景**：FFmpeg 硬解（`d3d11va` 可用时）→ Direct3D11 纹理 → GPU 缩放/裁剪 → 显示
- **单摄像头**：FFmpeg 解码 → VideoView 显示

### StatsReceiver（UDP 状态）

- 监听 UDP 5003（`QUdpSocket` + ShareAddress/ReuseAddressHint）
- 解析 `FPS=xx.x, detected=n`
- 超时（> 2s 无数据）→ 状态置为超时

## 渲染架构 / Rendering

### PanoramaGpuView（全景 GPU 视图）

- 用 FFmpeg `hwupload`/`hwcontext_d3d11va` 把解码帧放上 GPU
- D3D11 纹理 + 着色器完成 2256×336 → 显示区缩放/裁剪
- 优势：CPU 零拷贝帧显示，GPU 承担缩放，PC 高刷流畅

### VideoView（视频视图）

- 兼容 ffplay 窗口嵌入 或 FFmpeg 直解显示
- 显示 1280×720 单摄像头画面

## 重连机制 / Reconnect

```text
连接断开
  ├─ 全景：QTimer 退避重连（1-2s → 递增）
  ├─ 单摄像头：独立重连
  └─ UDP：QUdpSocket 重启监听

两路都断开超时 → 弹窗 → 回登录页
```

## 单实例守护 / Single-Instance Guard

- `main.cpp` 用 Windows API（`CreateToolhelp32Snapshot`）检测
  - `panorama_detect_monitor.exe`
  - `ffmpeg.exe` / `ffplay.exe`（旧架构残留进程）
  - `udp_receiver_helper.exe`
- 重复启动 → 聚焦已有窗口并退出新实例

## 关键类一览

| 类 | 文件 | 职责 |
|---|---|---|
| `DisplayPage` | displaypage.cpp | 显示页：布局、录像、截图、状态 |
| `PanoramaGpuView` | panoramagpuview.cpp | GPU 全景渲染 |
| `VideoView` | videoview.cpp | 单路视频显示 |
| `FrontStreamRelay` | frontstreamrelay.cpp | TCP→UDP 中继 |
| `StatsReceiver` | statsreceiver.cpp | UDP 状态接收 |
| `ConnectingPage` | connectionpage.cpp | 连接页 |
| `ErrorDialog` | errordialog.cpp | 错误对话框 |

**上一页**：[3. 界面使用](UI-Guide) | **下一页**：[5. 协议对接](Protocol-Integration)