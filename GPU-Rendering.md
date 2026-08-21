# 6. GPU 渲染 / GPU Rendering

> 目标：理解 PanoramaGpuView 的 Direct3D11 + FFmpeg 硬解渲染架构，以及为什么用 GPU。

## 为什么 GPU？/ Why GPU?

全景检测画面是 **2256×336 超宽幅**，且 25 FPS 实时：

| 方案 | 性能 | 说明 |
|---|---|---|
| CPU 软件缩放 + QImage 显示 | 高延迟、CPU 满 | 2256×336 缩放 + 反复拷贝 |
| GPU 硬解 + D3D11 纹理 | 低延迟、CPU≈0 | 解码帧直接上 GPU，缩放由 GPU 做 |

本项目选 GPU：FFmpeg `d3d11va` 硬解 + D3D11 纹理 + GPU 缩放/裁剪。

## 渲染管线 / Pipeline

```text
FFmpeg 解码帧（AVFrame）
    │ av_hwframe_transfer_data / hwupload
    ▼
D3D11 纹理（ID3D11Texture2D，NV12）
    │ D3D11 设备上下文
    ▼
着色器处理（缩放 2256×336 → 视口）
    │ shader: 采样 Y/UV + 色空间转换 + 缩放
    ▼
交换链/显示（窗口内呈现）
```

### 关键组件

| 组件 | 作用 |
|---|---|
| `hwdevice_ctx` (d3d11va) | FFmpeg 硬件设备上下文 |
| `ID3D11Device/Context` | D3D11 设备与命令队列 |
| `ID3D11Texture2D` | 解码帧纹理（含 Y/UV plane）|
| 着色器 | NV12→RGB 色转换 + 缩放采样 |
| 交换链 | 呈现到窗口 |

## 硬解 vs 软解 / HW vs SW Decode

```text
硬解（d3d11va）：GPU 解码 → 帧已在 GPU → 零拷贝上屏
软解（CPU）：     CPU 解码 → 帧在内存 → 需上传 GPU（额外拷贝）
```

`panoramagpuview.cpp` 优先尝试 d3d11va 硬解，失败回退软解。

## 全景超宽幅处理 / Ultrawide Handling

- 源：2256×336（16:2.38 超宽比）
- 显示：保持比例 letterbox（不拉伸变形）
- 裁剪：可配置裁剪有效区（去黑边），GPU 采样时完成

## 性能参考 / Performance

| 项 | 目标 |
|---|---|
| 全景解码+渲染延迟 | < 100ms |
| CPU 占用 | 低（GPU 承担解码+缩放）|
| 高刷 | GPU 可支持 120Hz+ 显示 |

## 调优 / Tuning

| 手段 | 效果 |
|---|---|
| 硬解优先 | 减少 CPU 拷贝 |
| 双缓冲/三重缓冲 | 减少撕裂 |
| 只保留最新帧（丢旧帧）| 降低延迟 |
| 显示区域裁剪黑边 | 减少采样量 |

## 常见问题 / Issues

| 问题 | 原因/解决 |
|---|---|
| GPU 渲染黑屏 | 检查 D3D11 设备创建、纹理格式、着色器编译 |
| 硬解不可用 | 驱动不支持 d3d11va → 自动回退软解 |
| 颜色偏色 | NV12→RGB 色空间矩阵（BT.601/BT.709）配置 |

**上一页**：[5. 协议对接](Protocol-Integration) | **下一页**：[7. 性能调优](Performance-Tuning)