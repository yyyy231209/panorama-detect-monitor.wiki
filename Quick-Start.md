# 1. 快速开始

本页说明 Windows PC 的依赖安装、项目构建、板端推流验证和客户端运行步骤。

## 前置条件

- Windows 10/11 PC
- MSYS2 UCRT64（含 Qt 6、FFmpeg、MinGW g++）
- RK3588 板端已运行推流服务（TCP 5000/5001 + UDP 5003）
- PC 与板端同一局域网

## 1. 安装 MSYS2 + 依赖

```powershell
# 下载并安装 MSYS2: https://www.msys2.org/
# 打开 "MSYS2 UCRT64" shell，执行：
pacman -S --noconfirm \
  mingw-w64-ucrt-x86_64-qt6-base \
  mingw-w64-ucrt-x86_64-ffmpeg \
  mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-make
```

## 2. 设置 MSYS2_ROOT 环境变量

```powershell
# 工程用 $$(MSYS2_ROOT) 定位 FFmpeg
[System.Environment]::SetEnvironmentVariable("MSYS2_ROOT", "D:/msys64", "User")
```

重启终端使其生效。

## 3. 克隆并构建

```bash
# MSYS2 UCRT64 shell
git clone https://github.com/yyyy231209/panorama-detect-monitor.git
cd panorama-detect-monitor
qmake panorama_detect_monitor.pro
mingw32-make -j4
```

构建产物为 `release/panorama_detect_monitor.exe`。

## 4. 确认板端推流正常（先验证再连客户端）

```bash
# 板端已运行两个服务后，PC 上验证：
ffplay -fflags nobuffer -flags low_delay -framedrop \
  -f h264 tcp://<板端IP>:5000   # 全景检测画面

ffplay -fflags nobuffer -flags low_delay -framedrop \
  -f h264 tcp://<板端IP>:5001   # 单摄像头
```

> 注意：5001 是单客户端替换模式，ffplay 与客户端不要同时连。

## 5. 运行客户端

```powershell
.\release\panorama_detect_monitor.exe
```

1. 在登录页输入板端 IP（如 `192.0.2.10`）；需要保存时选中“记住地址”。
2. 单击“确定”，客户端进入连接页并开始自动连接。
3. 连接建立后，显示页呈现全景检测画面、单摄像头画面和 UDP 状态。

## 6. 验证要点

| 验证项 | 期望 |
|---|---|
| 全景画面 | 显示四路拼接检测结果（带裂缝框）|
| 单摄像头画面 | 显示 1280×720 画面 |
| UDP 状态 | `FPS=xx.x` / `detected=n` 实时刷新 |
| 断线重连 | 拔网线 → 恢复后自动重连 |

**上一页**：[Home](Home) | **下一页**：[2. 构建指南](Build-Guide)
