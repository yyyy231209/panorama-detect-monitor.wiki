# RK3588 全景检测监控客户端 · Wiki

> **Panorama Detect Monitor — PC Client for RK3588 Vision System**
> Qt 6 + FFmpeg + Direct3D11 的 Windows 监控客户端，双路显示全景裂缝检测画面与单摄像头画面。

## 🚀 项目定位 / Overview

这是 RK3588 嵌入式视觉系统的 **PC 端监控端**：登录板端 IP → 自动连接 → 同屏显示全景检测画面（2256×336）+ 单摄像头（1280×720），并实时显示板端 UDP 状态。

## 📖 Wiki 导航 / Navigation

| 页面 | 内容 |
|---|---|
| [1. 快速开始](Quick-Start) | 构建、运行、连接板端 |
| [2. 构建指南](Build-Guide) | Qt 6 + MSYS2 + FFmpeg 环境详解 |
| [3. 界面使用](UI-Guide) | 登录页 / 连接页 / 显示页操作 |
| [4. 架构详解](Architecture-Deep-Dive) | 状态机 / 双路解码 / 渲染架构 |
| [5. 协议对接](Protocol-Integration) | TCP 5000/5001 + UDP 5003 |
| [6. GPU 渲染](GPU-Rendering) | Direct3D11 + FFmpeg 硬解 |
| [7. 性能调优](Performance-Tuning) | 延迟 / 渲染 / FPS 优化 |
| [8. 常见问题](FAQ-and-Troubleshooting) | 黑屏 / 断连 / 状态不刷新 |
| [9. 开发指南](Development-Guide) | 代码结构 / 扩展 / 提交流程 |
| [10. 相关项目](Related-Projects) | 板端四项目 + 协议全景 |

## ✨ 核心特性 / Highlights

- **双路视频同屏**：全景检测（2256×336）+ 单摄像头（1280×720）
- **GPU 全景渲染**：Direct3D11 + FFmpeg 硬解（PanoramaGpuView）
- **本地 UDP 中继**：TCP → udp://127.0.0.1 低延迟解码
- **断线自动重连**：双路视频 + UDP 状态独立重连
- **实时状态**：FPS / 检测数实时刷新
- **单实例守护**：防止重复启动

## 📡 对接协议一览 / Protocol Overview

| 通道 | 协议 | 端口 | 内容 |
|---|---|---|---|
| 全景检测画面 | TCP | 5000 | 裸 H.264 2256×336, 25 FPS |
| 单摄像头画面 | TCP | 5001 | 裸 H.264 1280×720, 30 FPS |
| 板端状态 | UDP | 5003 | `FPS=xx.x, detected=n` |

## 🔗 板端配套 / Board Projects

- [zero-copy-panorama-npu-pipeline](https://github.com/yyyy231209/zero-copy-panorama-npu-pipeline)：全景+NPU 集成推流（5000/5003）
- [zero-copy-v4l2-camera-stream](https://github.com/yyyy231209/zero-copy-v4l2-camera-stream)：单摄像头推流（5001）
- [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch)：全景拼接
- [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference)：NPU 检测

**下一步**：[1. 快速开始](Quick-Start)
