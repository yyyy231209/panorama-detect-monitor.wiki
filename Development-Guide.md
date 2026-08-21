# 9. 开发指南 / Development Guide

> 目标：了解代码结构、如何扩展功能、如何参与贡献。

## 代码结构 / Code Structure

```text
panorama-detect-monitor/
├── main.cpp                  # 主程序：登录状态机、单实例、IP 校验
├── displaypage.{cpp,h,ui}    # 显示页：双路布局、录像、截图、状态
├── panoramagpuview.{cpp,h}   # GPU 全景渲染（D3D11 + FFmpeg 硬解）
├── videoview.{cpp,h}         # 单路视频视图
├── frontstreamrelay.{cpp,h}  # TCP→本地 UDP 中继
├── statsreceiver.{cpp,h}     # UDP 5003 状态接收
├── connectionpage.{cpp,h,ui} # 连接页
├── errordialog.{cpp,h,ui}    # 错误对话框
├── udp_receiver_helper.*     # 独立 UDP 调试工具
├── widget.ui                 # 登录页表单
├── panorama_detect_monitor.pro  # qmake 工程
├── branding.qrc              # 品牌图片
└── README.md / CONTRIBUTING.md
```

## 关键入口 / Key Entry Points

| 需求 | 改哪里 |
|---|---|
| 改登录页 UI | `widget.ui` |
| 改连接逻辑 | `main.cpp` 状态机 |
| 改显示页布局 | `displaypage.ui` / `displaypage.cpp` |
| 改全景渲染 | `panoramagpuview.cpp` |
| 改视频解码 | `videoview.cpp` / `frontstreamrelay.cpp` |
| 改 UDP 状态 | `statsreceiver.cpp` |
| 加新页面 | 仿照 connectionpage 新建 `.ui` + class，在 main.cpp 接入 |

## 扩展思路 / Extension Ideas

### 多板端监控

当前是单 IP 登录。可扩展为：

- 保存多个板端配置（QSettings 列表）
- 显示页 Tab 切换多板端

### 录像增强

当前录像用 FFmpeg 保存。可扩展：

- 定时录像 / 事件触发录像
- 检测到裂缝自动截图/录像

### 检测框叠加

当前检测框已由板端画进视频。若想 PC 端叠加：

- 板端额外推送检测框坐标（JSON over TCP/UDP）
- PC 端在 GPU 着色器或 QPainter 叠加

### 音频

板端若推音频（如告警音），客户端可加音频解码播放。

## 开发约定 / Conventions

- **C++17 + Qt 6**，类 PascalCase、方法 camelCase
- 平台相关代码用 `#ifdef Q_OS_WIN` 保护
- 不硬编码真实 IP / 本机绝对路径
- UI 与业务分离（`.ui` 只做布局）

## 贡献流程 / Contributing

1. Fork + 分支
2. 修改 + 本地构建验证（`qmake && mingw32-make`）
3. 与板端联调验证
4. 提交（`feat:` / `fix:` / `docs:` 前缀）
5. PR（通过 CI 检查）

详见 [CONTRIBUTING.md](https://github.com/yyyy231209/panorama-detect-monitor/blob/master/CONTRIBUTING.md)。

## 验收清单 / Acceptance

- 全景检测画面正常（GPU 渲染）
- 单摄像头画面正常
- UDP 状态实时刷新
- 断线重连正常
- 录像/截图正常
- 长时间运行内存稳定

**上一页**：[8. 常见问题](FAQ-and-Troubleshooting) | **下一页**：[10. 相关项目](Related-Projects)