# 2. 构建指南 / Build Guide

> 目标：在任何 Windows PC 上可复现构建本项目。

## 环境要求

| 组件 | 版本要求 | 说明 |
|---|---|---|
| Windows | 10/11 | 64 位 |
| MSYS2 | UCRT64 | MinGW 工具链 |
| Qt | 6.x | core/gui/widgets/network |
| FFmpeg | 6.x+ | avformat/avcodec/avutil |
| g++ | 12+ | C++17 |

## 安装 MSYS2

1. 从 <https://www.msys2.org/> 下载安装
2. 安装完成后打开 "MSYS2 UCRT64" shell

## 安装 Qt 6 + FFmpeg

```bash
pacman -S --noconfirm \
  mingw-w64-ucrt-x86_64-qt6-base \
  mingw-w64-ucrt-x86_64-ffmpeg \
  mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-make \
  mingw-w64-ucrt-x86_64-pkgconf
```

验证：

```bash
qmake --version      # Qt 6.x
g++ --version        # 12+
pkg-config --modversion libavformat
```

## MSYS2_ROOT 环境变量

工程文件 `panorama_detect_monitor.pro` 用 `$$(MSYS2_ROOT)` 定位 FFmpeg 头文件和库：

```makefile
win32 {
    INCLUDEPATH += $$(MSYS2_ROOT)/ucrt64/include
    LIBS += -L$$(MSYS2_ROOT)/ucrt64/lib \
            -lavformat -lavcodec -lavutil \
            -ld3d11 -ldxgi -ldxguid \
            -luser32 -lgdi32 -lole32
}
```

设置方法（任选）：

```powershell
# 用户级（持久）
[System.Environment]::SetEnvironmentVariable("MSYS2_ROOT", "D:/msys64", "User")

# 或当前 shell
$env:MSYS2_ROOT = "D:/msys64"
```

> 如果你的 MSYS2 装在别处，改路径即可；不想设环境变量也可以直接改 .pro。

## 构建

### 命令行（MSYS2 UCRT64）

```bash
cd panorama-detect-monitor
qmake panorama_detect_monitor.pro
mingw32-make -j4
```

### Qt Creator（推荐）

1. File → Open File or Project → 选 `panorama_detect_monitor.pro`
2. 编译器选 **MSYS2 UCRT64 g++**（Kit 配置）
3. 构建

> Qt Creator 若找不到 FFmpeg，在 .pro 里把 `$$(MSYS2_ROOT)` 换成绝对路径。

## 构建产物

| 产物 | 说明 |
|---|---|
| `release/panorama_detect_monitor.exe` | 主程序 |
| `udp_receiver_helper.pro` | 独立 UDP 调试工具（`qmake udp_receiver_helper.pro && mingw32-make`）|

## 常见构建问题

| 问题 | 解决 |
|---|---|
| `qmake: command not found` | 确认在 UCRT64 shell 中，且 qt6-base 已装 |
| `undefined reference to av_*` | FFmpeg 库未链接成功，检查 MSYS2_ROOT |
| `d3d11.h: No such file` | 需 Windows SDK；MSYS2 已含，确认 UCRT64 工具链 |
| 中文乱码 | 确认文件 UTF-8 编码（项目已统一）|

**上一页**：[1. 快速开始](Quick-Start) | **下一页**：[3. 界面使用](UI-Guide)