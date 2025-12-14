# MediaMTX 内部目录功能详解

基于对 MediaMTX 代码库的探索，以下是 [internal] 目录下各个子目录实现的功能详细说明：

## 1. api
使用 Gin 框架实现 RESTful API 服务器。提供以下端点：
- 系统信息和配置管理
- 路径管理（列出、添加、修改、删除）
- 各种协议的连接/会话管理（RTSP、RTMP、HLS、WebRTC、SRT）
- 录制管理（列出、检索、删除片段）
- 认证管理

## 2. auth
处理支持多种方法的认证系统：
- 带权限的内部用户认证
- 基于 HTTP 的外部认证
- 带 JWKS 支持的 JWT 令牌认证
- 基于 IP 的访问控制

## 3. certloader
管理 TLS 证书加载和自动重新加载以实现安全连接。

## 4. codecprocessor
处理流媒体的编解码器，为以下格式执行特定操作：
- 视频编解码器（H.264、H.265、VP8、VP9、AV1、MPEG-4、MJPEG）
- 音频编解码器（Opus、AAC、MP3、AC3、G.711、LPCM）
- 不支持编解码器的通用格式处理

## 5. conf
管理从 YAML 文件加载、解析和验证配置：
- 所有配置选项的结构定义
- 环境变量和默认值支持
- 带正则表达式匹配的路径特定配置
- 配置值的验证和辅助函数

## 6. confwatcher
实现文件监视功能以检测配置文件更改并通知系统进行实时重新加载。

## 7. core
包含主应用程序逻辑并作为中央协调器：
- 初始化所有子系统和协议服务器
- 管理应用程序生命周期
- 处理配置重新加载
- 协调不同组件之间的工作

## 8. counterdumper
实现定期转储内部计数器/指标以供监控使用。

## 9. defs 
包含在不同包中使用的共享定义和数据结构，特别是用于 API 响应。

## 10. externalcmd
管理事件的外部命令执行：
- 连接/断开连接钩子
- 发布/读取钩子
- 命令池化和资源管理

## 11. hooks
为集成外部逻辑实现各种钩子系统：
- 连接钩子
- 发布/就绪/读取钩子
- 初始化钩子

## 12. logger
提供多目标的日志记录功能：
- 标准输出日志记录
- 基于文件的日志记录
- Syslog 集成
- 日志级别管理

## 13. metrics
实现与 Prometheus 兼容的指标收集和展示端点。

## 14. ntpestimator
实现 NTP 时间戳估算以实现同步目的。

## 15. playback
处理录制流回放功能：
- 片段管理
- 录制检索
- 回放服务器实现

## 16. pprof
实现 Go 的 pprof 性能分析端点。

## 17. protocols
包含协议特定的实现：
- HLS（HTTP Live Streaming）
- HTTTP 扩展
- MPEG-TS 处理
- RTMP（Real-Time Messaging Protocol）
- RTSP（Real-Time Streaming Protocol）
- TLS 工具
- UDP 网络
- Unix 套接字处理
- WebRTC 实现
- WebSocket 支持
- WHIP（WebRTC HTTP Ingestion Protocol）

## 18. recordcleaner
根据保留策略实现旧录制内容的自动清理。

## 19. recorder
管理流到磁盘的录制，支持多种格式：
- FMP4（Fragmented MP4）
- MPEG-TS（MPEG Transport Stream）
- 基于片段的录制，可配置持续时间

## 20. recordstore
处理录制片段的磁盘存储和检索：
- 录制的路径管理
- 片段发现和索引
- 录制的文件系统操作

## 21. restrictnetwork
实现网络限制和 IP 过滤功能。

## 22. rlimit
跨平台管理系统资源限制（文件描述符等）。

## 23. servers
实现实际的协议服务器：
- HLS 服务器
- RTMP 服务器（带 TLS 支持）
- RTSP 服务器（带 TLS 支持）
- SRT 服务器（Secure Reliable Transport）
- WebRTC 服务器
- GB28181 服务器（中国监控标准）

## 24. staticsources
管理静态流源：
- 基于文件的源
- RTSP 源
- 其他静态输入方式

## 25. stream
实现核心流处理管道：
- 媒体单元处理
- 读取器/发布者管理
- 格式转换
- 流路由

## 26. test
包含各种测试工具和端到端测试。

## 27. unit
定义在整个系统中使用的媒体单元（媒体包的基本数据结构）。

这种模块化结构使 MediaMTX 能够处理多个流协议，同时保持不同功能之间的关注点清晰分离。