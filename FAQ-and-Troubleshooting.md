# 8. 常见问题 / FAQ & Troubleshooting

## 连接相关 / Connection

### Q: 点确定后一直"连接中"？

1. 确认板端服务运行：`ss -ltnp | grep 5000`（板端）
2. PC 验证：`ffplay -f h264 tcp://<板端IP>:5000`（应出画面）
3. 检查 PC 与板端同网段、防火墙放行 5000/5001/5003
4. 检查 IP 是否正确（登录页可改）

### Q: 输入 IP 报"格式有误"？

IP 必须 IPv4 四段十进制（如 `192.0.2.10`）。确认没有多余空格。

## 画面相关 / Video

### Q: 全景黑屏但单摄像头正常？

- 确认板端全景服务在推（TCP 5000）
- 2256×336 超宽幅，确认 PanoramaGpuView 的 GPU 渲染初始化成功
- 检查是否 d3d11va 硬解失败（看日志，回退软解）

### Q: 单摄像头画面被替换？

5001 是**单客户端替换模式**：如果同时开了 ffplay 或另一个客户端实例，后连接者替换前一个。调试时只保留一个。

### Q: 画面撕裂？

- 开启交换链 FLIP 模式 / 三重缓冲
- 关闭其他 GPU 高负载程序

## UDP 状态 / UDP Status

### Q: FPS/detected 不刷新？

1. 板端确认 UDP 广播：`tcpdump -i any udp port 5003`
2. PC 确认绑定：`QUdpSocket::bind(AnyIPv4, 5003, ShareAddress|ReuseAddressHint)`
3. 防火墙放行 UDP 5003 入站
4. 确认 PC 收到文本：`FPS=23.7, detected=0`

### Q: 显示"UDP状态超时"？

2 秒无数据视为超时。检查板端服务是否重启、网络是否中断、UDP 是否被防火墙拦。

## 构建相关 / Build

### Q: `qmake: command not found`？

确认在 MSYS2 UCRT64 shell 中，且已安装 `mingw-w64-ucrt-x86_64-qt6-base`。

### Q: `undefined reference to avformat_open_input`？

FFmpeg 库链接失败。确认 `MSYS2_ROOT` 环境变量正确指向 MSYS2 根目录（`.pro` 用 `$$(MSYS2_ROOT)/ucrt64/lib`）。

### Q: `d3d11.h: No such file`？

D3D11 头在 MSYS2 UCRT64 的 Windows SDK 组件中。确认 UCRT64 工具链完整（`pacman -S mingw-w64-ucrt-x86_64-gcc`）。

## 运行相关 / Runtime

### Q: 重复启动被聚焦到旧窗口？

这是**单实例守护**的正常行为。如需多开，改 `main.cpp` 的进程检测逻辑。

### Q: 长时间运行内存增长？

- 确认最新帧策略（不堆积显示帧）
- 确认 UDP 解析不累积队列
- 检查 FrontStreamRelay 的缓冲是否清理

## 板端相关 / Board

### Q: 板端重启后客户端不自动恢复？

客户端对双路视频 + UDP 独立退避重连。若仍不行，检查板端服务是否真的在运行、网络是否恢复。

## 报告问题 / Reporting

请附：
- Windows 版本 / Qt / FFmpeg 版本
- 板端 IP 与服务状态
- ffplay 验证结果（先排除板端问题）
- 客户端日志 / 截图
- 是否同时运行 ffplay 或旧实例

**上一页**：[7. 性能调优](Performance-Tuning) | **下一页**：[9. 开发指南](Development-Guide)