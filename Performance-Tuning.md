# 7. 性能调优 / Performance Tuning

> 目标：理解端到端延迟链路与调优手段。

## 端到端延迟 / End-to-End Latency

```text
板端摄像头曝光
  → 板端 MPP 解码+编码（~10-30ms）
  → TCP 传输（局域网 ~1-5ms）
  → PC FrontStreamRelay 本地转发（<1ms）
  → FFmpeg 解码（~5-15ms）
  → GPU 渲染（<5ms）
  → 显示
─────────────────────────
总计 ≈ 100-200ms（典型）
```

## 调优手段 / Tuning Knobs

### 1. 解码器低延迟

```cpp
avcodec_context->flags |= AV_CODEC_FLAG_LOW_DELAY;
// 减小解码器缓存
avcodec_context->delay = 0;
```

### 2. 只保留最新帧（丢旧帧）

GUI 繁忙时丢弃积压的旧帧，不堆积延迟：

```cpp
// 收到新帧时，若上一帧还没显示，直接替换
latestFrame = newFrame;   // 覆盖而非排队
```

### 3. 网络层

```cpp
// TCP_NODELAY（板端已设；PC 端接收侧无需）
// 增大接收缓冲避免抖动
tcpSocket->setReadBufferSize(4 * 1024 * 1024);
```

### 4. FrontStreamRelay 缓冲

本地 UDP 转发注意 `fifo_size`：

```text
udp://127.0.0.1:port?fifo_size=500000&overrun_nonfatal=1
```

fifo 过小会丢包，过大增加延迟。

### 5. 渲染

- 三重缓冲减少撕裂（D3D11 交换链 `DXGI_SWAP_EFFECT_FLIP_DISCARD`）
- 关闭垂直同步（低延迟优先）或按需开启

### 6. 单摄像头（5001）

单客户端替换模式下，确认没有 ffplay 抢占连接（后连者替换前者）。

## 监控 / Monitoring

```powershell
# CPU/GPU 占用（任务管理器）
# 网络吞吐（性能监视器）
# UDP 状态 FPS 是否接近板端实际
```

## 目标参考 / Targets

| 场景 | 目标 |
|---|---|
| 全景显示延迟 | < 100ms |
| CPU 占用 | < 20%（GPU 硬解时）|
| 断线重连 | < 3s（退避重连）|
| 长时间运行 | 内存稳定、无泄漏 |

## 常见瓶颈 / Bottlenecks

| 症状 | 原因 |
|---|---|
| 画面卡顿但 FPS 高 | 显示帧堆积（用最新帧策略）|
| CPU 高 | 软解了（检查 d3d11va）|
| UDP 状态延迟 | fifo_size 太小或网络丢包 |
| 重连慢 | QTimer 退避间隔过大 |

**上一页**：[6. GPU 渲染](GPU-Rendering) | **下一页**：[8. 常见问题](FAQ-and-Troubleshooting)