# 10. 相关项目 / Related Projects

> 本项目是 RK3588 嵌入式视觉系统的 **PC 端显示层**，与板端四个项目组成完整闭环。

## 项目全景 / Project Landscape

```text
┌─────────────────────────────────────────────────────────────┐
│                        RK3588 板端                          │
│  ┌──────────────┐    ┌────────────────┐    ┌─────────────┐  │
│  │ 4×USB 摄像头  │ →  │ 全景拼接        │ →  │ NPU 裂缝检测  │  │
│  │              │    │ (GPU warp+RGA) │    │ (三核并行)    │  │
│  └──────────────┘    └────────┬───────┘    └──────┬──────┘  │
│                               │ 2248×330 BGR      │         │
│                               ▼                    ▼         │
│                    ┌───────────────────────────────────────┐ │
│                    │ 集成推流服务 (panorama-npu-pipeline)    │ │
│                    │ TCP:5000 全景检测 H.264                │ │
│                    │ UDP:5003 状态 FPS/detected             │ │
│                    └───────────────────────────────────────┘ │
│                    ┌───────────────────────────────────────┐ │
│                    │ 单摄像头服务 (v4l2-camera-stream)       │ │
│                    │ TCP:5001 H.264 1280×720                │ │
│                    └───────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │ TCP 5000/5001 + UDP 5003
                              ▼
              ┌────────────────────────────────────┐
              │  PC 端本客户端 (panorama-detect-    │
              │  monitor)                          │
              │  双路显示 + GPU 渲染 + UDP 状态      │
              └────────────────────────────────────┘
```

> 注：全景拼接画布为 **2248×330**（stride 2256）；编码器按 16 对齐后推流为 **2256×336**，客户端显示页与协议页均以推流尺寸为准。

## 项目列表 / Repositories

| # | 仓库 | 平台 | 定位 | 协议 |
|---|---|---|---|---|
| 1 | [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch) | 板端 | 四路全景拼接 | 内部 DMA-BUF |
| 2 | [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) | 板端 | 三核 NPU 裂缝检测 | 消费全景 fd |
| 3 | [zero-copy-panorama-npu-pipeline](https://github.com/yyyy231209/zero-copy-panorama-npu-pipeline) | 板端 | 全景+NPU 集成推流 | TCP 5000 + UDP 5003 |
| 4 | [zero-copy-v4l2-camera-stream](https://github.com/yyyy231209/zero-copy-v4l2-camera-stream) | 板端 | 单摄像头推流 | TCP 5001 |
| **5** | **[panorama-detect-monitor](https://github.com/yyyy231209/panorama-detect-monitor)** | **PC** | **全景检测监控客户端** | **消费 5000/5001/5003** |

## 技术栈对比 / Tech Stack

| 维度 | 板端（1-4）| 本客户端（5）|
|---|---|---|
| 平台 | RK3588 (aarch64 Linux) | Windows 10/11 |
| 框架 | C++17 + MPP/RGA/OpenCL/RKNN | C++17 + Qt 6 + FFmpeg |
| 渲染 | GPU(RGA/OpenCL) 输出 DMA-BUF | Direct3D11 显示 |
| 网络 | TCP Server 推流 | TCP/UDP 拉流 |

## 依赖关系 / Dependencies

```text
5 (monitor) 依赖 3 (pipeline, 5000/5003) + 4 (v4l2-camera, 5001)
3 依赖 1 (panorama) + 2 (npu)
4 独立（单摄像头）
1、2 独立可部署
```

## 扩展：标定/其他

- 更多板端服务可继续按协议对接，客户端无需改动

**上一页**：[9. 开发指南](Development-Guide) | **回首页**：[Home](Home)