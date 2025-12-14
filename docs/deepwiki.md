# DeepWiki Q&A with Code Context for Repository: bluenviron/mediamtx
## Q1
restrictnetwork  这个目录作用是什么
### Answer
`restrictnetwork` 目录提供了一个网络限制功能，主要用于防止在地址为 `0.0.0.0` 时监听 IPv6。 mediamtx:8-17

## 主要功能

`Restrict()` 函数的作用是：
- 当监听地址为 `0.0.0.0` 时，强制使用 IPv4（通过将 network 改为 `tcp4` 或 `udp4`）
- 避免同时监听 IPv4 和 IPv6 的双栈模式
- 其他情况下返回原始的网络类型和地址

## 使用场景

该功能被多个服务器组件使用：

1. **WebRTC 服务器** - 用于 ICE UDP 和 TCP 监听器 mediamtx:269-279
2. **HTTP 服务器** - 用于 TCP 监听器 mediamtx:85-86
3. **RTMP 服务器** - 用于 TCP 监听器 mediamtx:111-124
4. **UDP 协议** - 用于 UDP 数据包连接 mediamtx:145-145

## 设计目的

这个限制机制确保当配置监听地址为 `0.0.0.0`（通常表示"所有 IPv4 接口"）时，服务器不会意外地也开始监听 IPv6，提供了更精确的网络绑定控制。

## Notes

该目录只包含一个简单的工具函数，是 MediaMTX 项目中网络层的一个基础组件，用于统一处理网络监听地址的 IPv4/IPv6 限制逻辑。

Wiki pages you might want to explore:
- [WebRTC Server (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#3.4)
### Citations
**File:** internal/restrictnetwork/restrict_network.go (L8-17)
```go
// Restrict prevents listening on IPv6 when address is 0.0.0.0.
func Restrict(network string, address string) (string, string) {
	host, _, err := net.SplitHostPort(address)
	if err == nil {
		if host == "0.0.0.0" {
			return network + "4", address
		}
	}

	return network, address
```
**File:** internal/servers/webrtc/server.go (L269-279)
```go
		s.udpMuxLn, err = net.ListenPacket(restrictnetwork.Restrict("udp", s.LocalUDPAddress))
		if err != nil {
			s.httpServer.close()
			ctxCancel()
			return err
		}
		s.iceUDPMux = pwebrtc.NewICEUDPMux(webrtcNilLogger, s.udpMuxLn)
	}

	if s.LocalTCPAddress != "" {
		s.tcpMuxLn, err = net.Listen(restrictnetwork.Restrict("tcp", s.LocalTCPAddress))
```
**File:** internal/protocols/httpp/server.go (L85-86)
```go
		network, address = restrictnetwork.Restrict("tcp", s.Address)
	}
```
**File:** internal/servers/rtmp/server.go (L111-124)
```go
			return net.Listen(restrictnetwork.Restrict("tcp", s.Address))
		}

		s.loader = &certloader.CertLoader{
			CertPath: s.ServerCert,
			KeyPath:  s.ServerKey,
			Parent:   s.Parent,
		}
		err := s.loader.Initialize()
		if err != nil {
			return nil, err
		}

		network, address := restrictnetwork.Restrict("tcp", s.Address)
```
**File:** internal/protocols/udp/udp.go (L145-145)
```go
		tmp, err = net.ListenPacket(restrictnetwork.Restrict("udp", addr.String()))
```
## Q2
recorder  这个目录功能作用
### Answer
`recorder` 目录实现了 MediaMTX 的流媒体录制功能，负责将实时媒体流录制到磁盘文件中。 mediamtx:18-37

## 主要功能

### 录制器核心组件

**Recorder 结构体**是录制功能的主要入口，包含以下关键配置：
- `PathFormat`: 录制文件路径格式（支持 `%path`、`%Y`、`%m`、`%d` 等变量）
- `Format`: 录制格式（fMP4 或 MPEG-TS）
- `PartDuration`: 分段持续时间
- `MaxPartSize`: 最大分段大小
- `SegmentDuration`: 段持续时间
- `OnSegmentCreate/Complete`: 分段创建和完成时的回调函数 mediamtx:19-29

### 支持的录制格式

录制器支持两种主要格式：

1. **fMP4 (Fragmented MP4)** - 支持更多编解码器
    - 视频：AV1, VP9, H265, H264, MPEG-4 Video, MPEG-1/2 Video, M-JPEG
    - 音频：Opus, MPEG-4 Audio (AAC), MPEG-1/2 Audio (MP3), AC-3, G711, LPCM mediamtx:7-10

2. **MPEG-TS** - 传统流媒体格式
    - 视频：H265, H264, MPEG-4 Video, MPEG-1/2 Video
    - 音频：Opus, MPEG-4 Audio (AAC), MPEG-1/2 Audio (MP3), AC-3 mediamtx:7-10

### 录制流程

录制器通过 `recorderInstance` 实例处理实际的录制工作：

1. 创建 `stream.Reader` 从媒体流读取数据 mediamtx:56-59
2. 根据格式选择相应的处理器（fMP4 或 MPEG-TS） mediamtx:64-78
3. 为每个支持的媒体轨道设置数据回调 mediamtx:130-188
4. 将媒体数据写入文件，支持分段和大小限制 mediamtx:85-116

## 集成方式

录制功能在路径管理系统中被调用：

当路径配置了 `record: yes` 时，`path.startRecording()` 方法会创建录制器实例 mediamtx:756-796 ，并在配置变更时动态管理录制器的启停 mediamtx:362-376 。

## Notes

录制器是 MediaMTX 的核心功能之一，提供了灵活的流媒体录制解决方案，支持多种编解码器和容器格式，并且可以通过配置实现自动分段、大小限制和远程上传等高级功能。

Wiki pages you might want to explore:
- [Core Architecture (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2)
- [Path Management System (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.1)
- [Stream Processing Pipeline (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.2)
### Citations
**File:** internal/recorder/recorder.go (L18-37)
```go
// Recorder writes recordings to disk.
type Recorder struct {
	PathFormat        string
	Format            conf.RecordFormat
	PartDuration      time.Duration
	MaxPartSize       conf.StringSize
	SegmentDuration   time.Duration
	PathName          string
	Stream            *stream.Stream
	OnSegmentCreate   OnSegmentCreateFunc
	OnSegmentComplete OnSegmentCompleteFunc
	Parent            logger.Writer

	restartPause time.Duration

	currentInstance *recorderInstance

	terminate chan struct{}
	done      chan struct{}
}
```
**File:** internal/recorder/recorder.go (L85-116)
```go
func (r *Recorder) run() {
	defer close(r.done)

	for {
		select {
		case <-r.currentInstance.done:
			r.currentInstance.close()
		case <-r.terminate:
			r.currentInstance.close()
			return
		}

		select {
		case <-time.After(r.restartPause):
		case <-r.terminate:
			return
		}

		r.currentInstance = &recorderInstance{
			pathFormat:        r.PathFormat,
			format:            r.Format,
			partDuration:      r.PartDuration,
			maxPartSize:       r.MaxPartSize,
			segmentDuration:   r.SegmentDuration,
			pathName:          r.PathName,
			stream:            r.Stream,
			onSegmentCreate:   r.OnSegmentCreate,
			onSegmentComplete: r.OnSegmentComplete,
			parent:            r,
		}
		r.currentInstance.initialize()
	}
```
**File:** docs/2-usage/08-record.md (L7-10)
```markdown
| container | video codecs                                                            | audio codecs                                                                  |
| --------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| fMP4      | AV1, VP9, H265, H264, MPEG-4 Video (H263, Xvid), MPEG-1/2 Video, M-JPEG | Opus, MPEG-4 Audio (AAC), MPEG-1/2 Audio (MP3), AC-3, G711 (PCMA, PCMU), LPCM |
| MPEG-TS   | H265, H264, MPEG-4 Video (H263, Xvid), MPEG-1/2 Video                   | Opus, MPEG-4 Audio (AAC), MPEG-1/2 Audio (MP3), AC-3                          |
```
**File:** internal/recorder/recorder_instance.go (L56-59)
```go
	ri.reader = &stream.Reader{
		SkipBytesSent: true,
		Parent:        ri,
	}
```
**File:** internal/recorder/recorder_instance.go (L64-78)
```go
	switch ri.format {
	case conf.RecordFormatMPEGTS:
		ri.format2 = &formatMPEGTS{
			ri: ri,
		}
		ok := ri.format2.initialize()
		ri.skip = !ok

	default:
		ri.format2 = &formatFMP4{
			ri: ri,
		}
		ok := ri.format2.initialize()
		ri.skip = !ok
	}
```
**File:** internal/recorder/format_fmp4.go (L130-188)
```go
	for _, media := range f.ri.stream.Desc.Medias {
		for _, forma := range media.Formats {
			clockRate := forma.ClockRate()

			switch forma := forma.(type) {
			case *rtspformat.AV1:
				codec := &mp4.CodecAV1{
					SequenceHeader: av1DefaultSequenceHeader,
				}
				track := addTrack(forma, codec)

				firstReceived := false

				f.ri.reader.OnData(
					media,
					forma,
					func(u *unit.Unit) error {
						if u.NilPayload() {
							return nil
						}

						randomAccess := false
						paramsChanged := false

						for _, obu := range u.Payload.(unit.PayloadAV1) {
							typ := av1.OBUType((obu[0] >> 3) & 0b1111)

							if typ == av1.OBUTypeSequenceHeader {
								if !bytes.Equal(codec.SequenceHeader, obu) {
									codec.SequenceHeader = obu
									paramsChanged = true
								}
								randomAccess = true
							}
						}

						if paramsChanged {
							f.updateCodecParams()
						}

						if !firstReceived {
							if !randomAccess {
								return nil
							}
							firstReceived = true
						}

						var sampl fmp4.Sample
						err := sampl.FillAV1(u.Payload.(unit.PayloadAV1))
						if err != nil {
							return err
						}

						return track.write(&sample{
							Sample: &sampl,
							dts:    u.PTS,
							ntp:    u.NTP,
						})
					})
```
**File:** internal/core/path.go (L362-376)
```go
	if pa.recorder != nil &&
		(newConf.Record != oldConf.Record ||
			newConf.RecordPath != oldConf.RecordPath ||
			newConf.RecordFormat != oldConf.RecordFormat ||
			newConf.RecordPartDuration != oldConf.RecordPartDuration ||
			newConf.RecordMaxPartSize != oldConf.RecordMaxPartSize ||
			newConf.RecordSegmentDuration != oldConf.RecordSegmentDuration ||
			newConf.RecordDeleteAfter != oldConf.RecordDeleteAfter) {
		pa.recorder.Close()
		pa.recorder = nil
	}

	if newConf.Record && pa.stream != nil && pa.recorder == nil {
		pa.startRecording()
	}
```
**File:** internal/core/path.go (L756-796)
```go
func (pa *path) startRecording() {
	pa.recorder = &recorder.Recorder{
		PathFormat:      pa.conf.RecordPath,
		Format:          pa.conf.RecordFormat,
		PartDuration:    time.Duration(pa.conf.RecordPartDuration),
		MaxPartSize:     pa.conf.RecordMaxPartSize,
		SegmentDuration: time.Duration(pa.conf.RecordSegmentDuration),
		PathName:        pa.name,
		Stream:          pa.stream,
		OnSegmentCreate: func(segmentPath string) {
			if pa.conf.RunOnRecordSegmentCreate != "" {
				env := pa.ExternalCmdEnv()
				env["MTX_SEGMENT_PATH"] = segmentPath

				pa.Log(logger.Info, "runOnRecordSegmentCreate command launched")
				externalcmd.NewCmd(
					pa.externalCmdPool,
					pa.conf.RunOnRecordSegmentCreate,
					false,
					env,
					nil)
			}
		},
		OnSegmentComplete: func(segmentPath string, segmentDuration time.Duration) {
			if pa.conf.RunOnRecordSegmentComplete != "" {
				env := pa.ExternalCmdEnv()
				env["MTX_SEGMENT_PATH"] = segmentPath
				env["MTX_SEGMENT_DURATION"] = strconv.FormatFloat(segmentDuration.Seconds(), 'f', -1, 64)

				pa.Log(logger.Info, "runOnRecordSegmentComplete command launched")
				externalcmd.NewCmd(
					pa.externalCmdPool,
					pa.conf.RunOnRecordSegmentComplete,
					false,
					env,
					nil)
			}
		},
		Parent: pa,
	}
	pa.recorder.Initialize()
```
## Q3
staticsources 这个目录实现了什么功能
### Answer
`staticsources` 目录实现了 MediaMTX 的静态源功能，允许服务器从外部媒体源主动拉取流数据，而不是等待客户端推送。 mediamtx:1-2

## 核心功能

### 静态源处理器

**Handler** 是静态源的核心组件，负责管理不同协议的静态源实例： mediamtx:63-88

- 维护静态源实例的生命周期
- 处理配置重载
- 管理就绪/未就绪状态转换
- 支持按需启动和停止

### 支持的协议类型

staticsources 支持多种流媒体协议：

1. **RTSP** - 从 RTSP 服务器拉取流 mediamtx:1-2
2. **RTMP** - 从 RTMP 服务器拉取流 mediamtx:1-2
3. **HLS** - 从 HLS 播放列表拉取流 mediamtx:1-2
4. **SRT** - 从 SRT 源拉取流 mediamtx:1-2
5. **RTP** - 从 RTP 流接收数据 mediamtx:1-2
6. **MPEG-TS** - 从 MPEG-TS 流接收数据 mediamtx:1-2
7. **WebRTC** - 从 WebRTC 源拉取流
8. **RPi Camera** - 从树莓派摄像头获取视频

## 工作原理

### 源解析

静态源支持动态参数替换，通过 `resolveSource()` 函数处理： mediamtx:35-45

- `$G1`, `$G2` 等 - 替换为路径匹配的组
- `$MTX_QUERY` - 替换为查询参数

### 状态管理

每个静态源实现都遵循统一的状态管理接口： mediamtx:21-25

```go
type parent interface {
    logger.Writer
    SetReady(req defs.PathSourceStaticSetReadyReq) defs.PathSourceStaticSetReadyRes
    SetNotReady(req defs.PathSourceStaticSetNotReadyReq)
}
```

### 与路径系统集成

静态源通过路径管理系统被调用： mediamtx:170-187

当路径配置了静态源时：
1. 创建 `staticsources.Handler` 实例
2. 根据配置决定是否立即启动或按需启动
3. 源就绪时调用 `SetReady()` 创建流
4. 源断开时调用 `SetNotReady()` 清理资源

## 按需启动

静态源支持按需启动模式，只有在有读者连接时才建立连接： mediamtx:626-633

- `SourceOnDemand` 配置控制是否启用按需模式
- `SourceOnDemandStartTimeout` 设置启动超时
- `SourceOnDemandCloseAfter` 设置无读者后关闭延迟

## Notes

静态源是 MediaMTX 实现流媒体转发和代理功能的关键组件，它将 MediaMTX 从单纯的流媒体服务器转变为功能强大的流媒体中继和代理服务器，支持多种协议间的转换和分发。

Wiki pages you might want to explore:
- [Path Management System (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.1)

Wiki pages you might want to explore:
- [Path Management System (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.1)
### Citations
**File:** internal/staticsources/handler.go (L1-2)
```go
// Package staticsources contains static source implementations.
package staticsources
```
**File:** internal/staticsources/handler.go (L35-45)
```go
func resolveSource(s string, matches []string, query string) string {
	if len(matches) > 1 {
		for i, ma := range matches[1:] {
			s = strings.ReplaceAll(s, "$G"+strconv.FormatInt(int64(i+1), 10), ma)
		}
	}

	s = strings.ReplaceAll(s, "$MTX_QUERY", query)

	return s
}
```
**File:** internal/staticsources/handler.go (L63-88)
```go
// Handler is a static source handler.
type Handler struct {
	Conf              *conf.Path
	LogLevel          conf.LogLevel
	ReadTimeout       conf.Duration
	WriteTimeout      conf.Duration
	WriteQueueSize    int
	RTPMaxPayloadSize int
	Matches           []string
	PathManager       handlerPathManager
	Parent            handlerParent

	ctx       context.Context
	ctxCancel func()
	instance  staticSource
	running   bool
	query     string

	// in
	chReloadConf          chan *conf.Path
	chInstanceSetReady    chan defs.PathSourceStaticSetReadyReq
	chInstanceSetNotReady chan defs.PathSourceStaticSetNotReadyReq

	// out
	done chan struct{}
}
```
**File:** internal/staticsources/rtmp/source.go (L1-2)
```go
// Package rtmp contains the RTMP static source.
package rtmp
```
**File:** internal/staticsources/hls/source.go (L1-2)
```go
// Package hls contains the HLS static source.
package hls
```
**File:** internal/staticsources/hls/source.go (L21-25)
```go
type parent interface {
	logger.Writer
	SetReady(req defs.PathSourceStaticSetReadyReq) defs.PathSourceStaticSetReadyRes
	SetNotReady(req defs.PathSourceStaticSetNotReadyReq)
}
```
**File:** internal/staticsources/srt/source.go (L1-2)
```go
// Package srt contains the SRT static source.
package srt
```
**File:** internal/staticsources/rtp/source.go (L1-2)
```go
// Package rtp contains the RTP static source.
package rtp
```
**File:** internal/staticsources/mpegts/source.go (L1-2)
```go
// Package mpegts contains the MPEG-TS static source.
package mpegts
```
**File:** internal/core/path.go (L170-187)
```go
	} else if pa.conf.HasStaticSource() {
		pa.source = &staticsources.Handler{
			Conf:              pa.conf,
			LogLevel:          pa.logLevel,
			ReadTimeout:       pa.readTimeout,
			WriteTimeout:      pa.writeTimeout,
			WriteQueueSize:    pa.writeQueueSize,
			RTPMaxPayloadSize: pa.rtpMaxPayloadSize,
			Matches:           pa.matches,
			PathManager:       pa.parent,
			Parent:            pa,
		}
		pa.source.(*staticsources.Handler).Initialize()

		if !pa.conf.SourceOnDemand {
			pa.source.(*staticsources.Handler).Start(false, "")
		}
	}
```
**File:** internal/core/path.go (L626-633)
```go
func (pa *path) onDemandStaticSourceStart(query string) {
	pa.source.(*staticsources.Handler).Start(true, query)

	pa.onDemandStaticSourceReadyTimer.Stop()
	pa.onDemandStaticSourceReadyTimer = time.NewTimer(time.Duration(pa.conf.SourceOnDemandStartTimeout))

	pa.onDemandStaticSourceState = pathOnDemandStateWaitingReady
}
```
## Q4
stream 这个文件夹实现功能
### Answer
`stream` 目录实现了 MediaMTX 的核心流媒体分发功能，是整个系统的媒体数据传输中枢。 mediamtx:19-37

## 核心功能

### Stream 结构体

`Stream` 是媒体流的核心抽象，负责：
- 存储媒体轨道（medias）和读者（readers）
- 管理数据写入和分发
- 处理 RTP 包生成和时间戳填充
- 跟踪传输统计信息和错误 mediamtx:21-37

### 关键方法

- `Initialize()` - 初始化流媒体资源，创建媒体轨道映射和读者集合 mediamtx:39-76
- `WriteUnit()` - 向所有读者写入媒体数据单元
- `AddReader()/RemoveReader()` - 动态管理读者连接
- `RTSPStream()/RTSPSStream()` - 创建 RTSP/RTSPS 服务器流实例 mediamtx:114-148

### 分层架构

流媒体采用三层架构：

1. **Stream 层** - 顶层管理器，处理整体流生命周期
2. **streamMedia 层** - 管理单个媒体（视频/音频）的所有格式 mediamtx:10-41
3. **streamFormat 层** - 处理具体编解码格式的数据转换

### 统计和监控

Stream 提供实时的传输统计：
- `BytesReceived()` - 接收字节数
- `BytesSent()` - 发送字节数（包含 RTSP 流统计）
- 错误计数和定期报告 mediamtx:90-112

## 使用场景

所有协议服务器都通过 Stream 进行媒体分发：
- **发布者**通过 `WriteUnit()` 写入数据
- **读者**通过 `stream.Reader` 接收数据
- **录制器**、**HLS muxer**、**WebRTC tracks** 等都作为读者连接到 Stream mediamtx:56-59 mediamtx:52-70

## Notes

Stream 是 MediaMTX 实现多协议转换和分发的关键组件，它将不同协议的媒体数据统一为内部格式，再分发给各种输出格式，实现了协议无关的媒体路由。

Wiki pages you might want to explore:
- [Core Architecture (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2)
- [Stream Processing Pipeline (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.2)

Wiki pages you might want to explore:
- [Protocol Servers (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#3)
- [WebRTC Server (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#3.4)
### Citations
**File:** internal/stream/stream.go (L19-37)
```go
// Stream is a media stream.
// It stores tracks, readers and allows to write data to readers, converting it when needed.
type Stream struct {
	WriteQueueSize     int
	RTPMaxPayloadSize  int
	Desc               *description.Session
	GenerateRTPPackets bool
	FillNTP            bool
	Parent             logger.Writer

	bytesReceived    *uint64
	bytesSent        *uint64
	medias           map[*description.Media]*streamMedia
	mutex            sync.RWMutex
	rtspStream       *gortsplib.ServerStream
	rtspsStream      *gortsplib.ServerStream
	readers          map[*Reader]struct{}
	processingErrors *counterdumper.CounterDumper
}
```
**File:** internal/stream/stream.go (L39-76)
```go
// Initialize initializes a Stream.
func (s *Stream) Initialize() error {
	s.bytesReceived = new(uint64)
	s.bytesSent = new(uint64)
	s.medias = make(map[*description.Media]*streamMedia)
	s.readers = make(map[*Reader]struct{})

	s.processingErrors = &counterdumper.CounterDumper{
		OnReport: func(val uint64) {
			s.Parent.Log(logger.Warn, "%d processing %s",
				val,
				func() string {
					if val == 1 {
						return "error"
					}
					return "errors"
				}())
		},
	}
	s.processingErrors.Start()

	for _, media := range s.Desc.Medias {
		s.medias[media] = &streamMedia{
			rtpMaxPayloadSize:  s.RTPMaxPayloadSize,
			media:              media,
			generateRTPPackets: s.GenerateRTPPackets,
			fillNTP:            s.FillNTP,
			processingErrors:   s.processingErrors,
			parent:             s.Parent,
		}
		err := s.medias[media].initialize()
		if err != nil {
			return err
		}
	}

	return nil
}
```
**File:** internal/stream/stream.go (L90-112)
```go
// BytesReceived returns received bytes.
func (s *Stream) BytesReceived() uint64 {
	return atomic.LoadUint64(s.bytesReceived)
}

// BytesSent returns sent bytes.
func (s *Stream) BytesSent() uint64 {
	bytesSent := atomic.LoadUint64(s.bytesSent)

	s.mutex.RLock()
	defer s.mutex.RUnlock()

	if s.rtspStream != nil {
		stats := s.rtspStream.Stats()
		bytesSent += stats.BytesSent
	}
	if s.rtspsStream != nil {
		stats := s.rtspsStream.Stats()
		bytesSent += stats.BytesSent
	}

	return bytesSent
}
```
**File:** internal/stream/stream.go (L114-148)
```go
// RTSPStream returns the RTSP stream.
func (s *Stream) RTSPStream(server *gortsplib.Server) *gortsplib.ServerStream {
	s.mutex.Lock()
	defer s.mutex.Unlock()

	if s.rtspStream == nil {
		s.rtspStream = &gortsplib.ServerStream{
			Server: server,
			Desc:   s.Desc,
		}
		err := s.rtspStream.Initialize()
		if err != nil {
			panic(err)
		}
	}
	return s.rtspStream
}

// RTSPSStream returns the RTSPS stream.
func (s *Stream) RTSPSStream(server *gortsplib.Server) *gortsplib.ServerStream {
	s.mutex.Lock()
	defer s.mutex.Unlock()

	if s.rtspsStream == nil {
		s.rtspsStream = &gortsplib.ServerStream{
			Server: server,
			Desc:   s.Desc,
		}
		err := s.rtspsStream.Initialize()
		if err != nil {
			panic(err)
		}
	}
	return s.rtspsStream
}
```
**File:** internal/stream/stream_media.go (L10-41)
```go
type streamMedia struct {
	rtpMaxPayloadSize  int
	media              *description.Media
	generateRTPPackets bool
	fillNTP            bool
	processingErrors   *counterdumper.CounterDumper
	parent             logger.Writer

	formats map[format.Format]*streamFormat
}

func (sm *streamMedia) initialize() error {
	sm.formats = make(map[format.Format]*streamFormat)

	for _, forma := range sm.media.Formats {
		sf := &streamFormat{
			rtpMaxPayloadSize:  sm.rtpMaxPayloadSize,
			format:             forma,
			generateRTPPackets: sm.generateRTPPackets,
			fillNTP:            sm.fillNTP,
			processingErrors:   sm.processingErrors,
			parent:             sm.parent,
		}
		err := sf.initialize()
		if err != nil {
			return err
		}
		sm.formats[forma] = sf
	}

	return nil
}
```
**File:** internal/recorder/recorder_instance.go (L56-59)
```go
	ri.reader = &stream.Reader{
		SkipBytesSent: true,
		Parent:        ri,
	}
```
**File:** internal/servers/hls/muxer_instance.go (L52-70)
```go
	mi.reader = &stream.Reader{
		SkipBytesSent: true,
		Parent:        mi,
	}

	err := hls.FromStream(mi.stream.Desc, mi.reader, mi.hmuxer)
	if err != nil {
		return err
	}

	err = mi.hmuxer.Start()
	if err != nil {
		return err
	}

	mi.Log(logger.Info, "is converting into HLS, %s",
		defs.FormatsInfo(mi.reader.Formats()))

	mi.stream.AddReader(mi.reader)
```
## Q5
certloader 这个文件夹实现了什么功能
### Answer
`certloader` 目录实现了 TLS 证书的动态加载和热重载功能，用于支持 MediaMTX 中所有需要加密的服务。 mediamtx:12-23

## 核心功能

### CertLoader 结构体

`CertLoader` 是证书加载器的核心组件，包含：
- `CertPath` 和 `KeyPath` - 证书和私钥文件路径
- `certWatcher` 和 `keyWatcher` - 文件监控器
- `cert` - 当前加载的证书
- `certMu` - 读写锁保证线程安全 mediamtx:13-23

### 动态重载机制

通过 `watch()` 方法实现文件监控和自动重载：
- 监控证书文件和密钥文件的变化
- 文件变化时自动重新加载证书
- 记录重载成功或失败的日志 mediamtx:75-106

### TLS 集成接口

`GetCertificate()` 方法返回一个符合 `tls.Config` 要求的函数：
```go
func(*tls.ClientHelloInfo) (*tls.Certificate, error)
```
这个函数线程安全地返回当前证书 mediamtx:66-73

## 使用场景

### HTTP 服务器

在 HTTP 服务器中用于支持 HTTPS：
- 创建 `CertLoader` 实例
- 初始化并加载证书
- 配置到 `tls.Config.GetCertificate` mediamtx:63-75

### 其他加密服务

certloader 被所有支持 TLS 的服务器使用：
- **RTSPS 服务器** - RTSP over TLS
- **RTMPS 服务器** - RTMP over TLS
- **WebRTC 服务器** - 基于 TLS 的信令
- **API 服务器** - REST API 的 HTTPS 支持
- **Metrics 服务器** - 监控指标的 HTTPS 支持

## 配置示例

在配置文件中指定证书路径：
```yaml
rtspEncryption: optional
rtspServerCert: server.crt
rtspServerKey: server.key
``` mediamtx:14-20 

## Notes

certloader 是 MediaMTX 实现 TLS 加密的基础组件，通过文件监控实现了证书的热重载，避免了服务重启。它使用 `confwatcher` 包进行文件监控，通过读写锁保证并发安全，为所有加密协议提供了统一的证书管理方案。

Wiki pages you might want to explore:
- [Protocol Servers (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#3)

Wiki pages you might want to explore:
- [External Commands and Hooks (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#6.1)
### Citations
**File:** internal/certloader/certloader.go (L12-23)
```go
// CertLoader is a certificate loader. It watches for changes to the certificate and key files.
type CertLoader struct {
	CertPath string
	KeyPath  string
	Parent   logger.Writer

	certWatcher, keyWatcher *confwatcher.ConfWatcher
	cert                    *tls.Certificate
	certMu                  sync.RWMutex

	done chan struct{}
}
```
**File:** internal/certloader/certloader.go (L66-73)
```go
// GetCertificate returns a function that returns the certificate for use in a tls.Config.
func (cl *CertLoader) GetCertificate() func(*tls.ClientHelloInfo) (*tls.Certificate, error) {
	return func(_ *tls.ClientHelloInfo) (*tls.Certificate, error) {
		cl.certMu.RLock()
		defer cl.certMu.RUnlock()
		return cl.cert, nil
	}
}
```
**File:** internal/certloader/certloader.go (L75-106)
```go
func (cl *CertLoader) watch() {
	for {
		select {
		case <-cl.certWatcher.Watch():
			cert, err := tls.LoadX509KeyPair(cl.CertPath, cl.KeyPath)
			if err != nil {
				cl.Parent.Log(logger.Error, "certloader failed to load after change to %s: %s", cl.CertPath, err.Error())
				continue
			}

			cl.certMu.Lock()
			cl.cert = &cert
			cl.certMu.Unlock()

			cl.Parent.Log(logger.Info, "certificate reloaded after change to %s", cl.CertPath)
		case <-cl.keyWatcher.Watch():
			cert, err := tls.LoadX509KeyPair(cl.CertPath, cl.KeyPath)
			if err != nil {
				cl.Parent.Log(logger.Error, "certloader failed to load after change to %s: %s", cl.KeyPath, err.Error())
				continue
			}

			cl.certMu.Lock()
			cl.cert = &cert
			cl.certMu.Unlock()

			cl.Parent.Log(logger.Info, "certificate reloaded after change to %s", cl.KeyPath)
		case <-cl.done:
			return
		}
	}
}
```
**File:** internal/protocols/httpp/server.go (L63-75)
```go
		s.loader = &certloader.CertLoader{
			CertPath: s.ServerCert,
			KeyPath:  s.ServerKey,
			Parent:   s.Parent,
		}
		err := s.loader.Initialize()
		if err != nil {
			return err
		}

		tlsConfig = &tls.Config{
			GetCertificate: s.loader.GetCertificate(),
		}
```
**File:** docs/2-usage/25-rtmp-specific-features.md (L14-20)
```markdown
Edit mediamtx.yml and set the `rtmpEncryption`, `rtmpServerKey` and `rtmpServerCert` parameters:

```yml
rtmpEncryption: optional
rtmpServerKey: server.key
rtmpServerCert: server.crt
```
```
## Q6
codecprocessor 实现了什么功能
### Answer
`codecprocessor` 目录提供了编解码器的默认参数和处理工具，用于在流媒体处理过程中初始化和管理各种编解码器。<cite repo="bluenviron/mediamtx" path="internal/protocols/rtmp/from_stream_test.go" line="14" line="14"/>

## 核心功能

### 默认编解码器参数

codecprocessor 为多种编解码器提供默认参数集，当流中缺少必要的参数时使用：

**视频编解码器默认参数：**
- `H264DefaultSPS` / `H264DefaultPPS` - H.264 的序列参数集和图像参数集<cite repo="bluenviron/mediamtx" path="internal/protocols/rtmp/from_stream_test.go" line="373" line="374"/>
- `H265DefaultVPS` / `H265DefaultSPS` / `H265DefaultPPS` - H.265 的视频参数集、序列参数集和图像参数集<cite repo="bluenviron/mediamtx" path="internal/protocols/rtmp/from_stream_test.go" line="368" line="369"/>
- `MPEG4VideoDefaultConfig` - MPEG-4 视频的默认配置<cite repo="bluenviron/mediamtx" path="internal/recorder/format_fmp4.go" line="438" line="438"/>
- `MPEG1VideoDefaultConfig` - MPEG-1 视频的默认配置<cite repo="bluenviron/mediamtx" path="internal/recorder/format_fmp4.go" line="496" line="496"/>

## 使用场景

### 录制器中的使用

在 fMP4 录制格式中，当检测到编解码器参数缺失时，使用默认参数：

```go
// H.264 参数缺失时使用默认值
if sps == nil || pps == nil {
    sps = codecprocessor.H264DefaultSPS
    pps = codecprocessor.H264DefaultPPS
}
```
<cite repo="bluenviron/mediamtx" path="internal/recorder/format_fmp4.go" line="360" line="363"/>

```go
// H.265 参数缺失时使用默认值
if vps == nil || sps == nil || pps == nil {
    vps = codecprocessor.H265DefaultVPS
    sps = codecprocessor.H265DefaultSPS
    pps = codecprocessor.H265DefaultPPS
}
```
<cite repo="bluenviron/mediamtx" path="internal/recorder/format_fmp4.go" line="274" line="279"/>

### RTMP 流处理中的使用

在 RTMP 测试中，codecprocessor 的默认参数被用于创建测试流，确保各种编解码器能够正确初始化和传输。<cite repo="bluenviron/mediamtx" path="internal/protocols/rtmp/from_stream_test.go" line="615" line="617"/>

## 设计目的

codecprocessor 解决了流媒体处理中的一个关键问题：某些流可能不包含完整的编解码器初始化参数。通过提供合理的默认值，它确保：

1. **兼容性** - 即使流缺少参数，也能正常处理
2. **稳定性** - 避免因参数缺失导致的处理失败
3. **测试支持** - 为单元测试提供标准化的编解码器参数

## Notes

codecprocessor 是 MediaMTX 编解码器处理层的基础组件，它不包含复杂的处理逻辑，主要提供静态的默认参数常量。这些参数经过精心选择，能够在大多数场景下正常工作，同时保持与各种流媒体源的兼容性。

Wiki pages you might want to explore:
- [Stream Processing Pipeline (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.2)
- [Recording Formats (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#4.5)
## Q7
defs  实现了哪些功能
### Answer
`defs` 目录实现了 MediaMTX 的核心类型定义和接口规范，是整个系统的基础架构组件，定义了各模块间通信的契约。 mediamtx:13-21

## 核心功能

### 基础接口定义

`defs` 包定义了 MediaMTX 的核心接口：

1. **Path 接口** - 路径管理的基础接口
    - 定义了路径的生命周期管理方法
    - 包含配置访问、外部命令环境等方法 mediamtx:29-30

2. **Source 接口** - 媒体源的基础接口
    - 定义了媒体源的通用行为
    - 包含 API 描述方法 mediamtx:47-51

3. **Reader 接口** - 媒体读者的基础接口
    - 定义了媒体消费者的通用行为

### 通信协议定义

`defs` 定义了组件间通信的请求/响应结构：

- **PathAddReaderReq** - 添加读者请求 mediamtx:27-31
- **PathAccessRequest** - 路径访问请求，包含名称、查询参数和认证信息 mediamtx:123-130
- **PathFindPathConfReq** - 查找路径配置请求 mediamtx:48-55

### API 数据结构

定义了 REST API 的数据模型：

- **APIRTSPSession** - RTSP 会话的 API 表示 mediamtx:393-448
- **APIPathSourceOrReader** - 路径源或读者的 API 描述
- **APIRTSPConnsList** - RTSP 连接列表的 API 响应 mediamtx:89-119

### 静态源相关定义

为静态源功能提供类型支持：

- **StaticSourceRunParams** - 静态源运行参数 mediamtx:47-51
- **PathSourceStaticSetReadyReq** - 静态源就绪设置请求

## 设计模式

### 接口隔离

`defs` 通过接口隔离实现了模块间的解耦：
- 各模块只依赖所需的接口
- 便于单元测试和模拟实现
- 支持运行时的多态行为

### 请求-响应模式

所有组件间通信都采用结构化的请求-响应模式：
- 类型安全的消息传递
- 支持异步操作
- 便于调试和追踪

## 使用场景

`defs` 的类型定义被广泛应用于：

1. **路径管理系统** - 管理媒体流的路由和分发 mediamtx:13-21
2. **协议服务器** - RTSP、RTMP、HLS、WebRTC 等服务器实现
3. **静态源管理** - 从外部源拉取媒体流
4. **录制功能** - 流媒体录制到文件
5. **API 服务** - 提供管理和监控接口

## Notes

`defs` 是 MediaMTX 架构的基石，它不包含具体实现逻辑，而是定义了整个系统的类型系统和通信协议。这种设计使得 MediaMTX 具有良好的模块化特性，各组件可以独立开发和测试，同时保持类型安全的交互。

Wiki pages you might want to explore:
- [Core Architecture (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2)
- [Path Management System (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.1)

Wiki pages you might want to explore:
- [Path Management System (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.1)
### Citations
**File:** internal/core/path.go (L13-21)
```go
	"github.com/bluenviron/mediamtx/internal/conf"
	"github.com/bluenviron/mediamtx/internal/defs"
	"github.com/bluenviron/mediamtx/internal/externalcmd"
	"github.com/bluenviron/mediamtx/internal/hooks"
	"github.com/bluenviron/mediamtx/internal/logger"
	"github.com/bluenviron/mediamtx/internal/recorder"
	"github.com/bluenviron/mediamtx/internal/staticsources"
	"github.com/bluenviron/mediamtx/internal/stream"
)
```
**File:** internal/core/path.go (L29-30)
```go
type pathParent interface {
	logger.Writer
```
**File:** internal/staticsources/handler.go (L47-51)
```go
type staticSource interface {
	logger.Writer
	Run(defs.StaticSourceRunParams) error
	APISourceDescribe() defs.APIPathSourceOrReader
}
```
**File:** internal/servers/hls/server_test.go (L27-31)
```go
type dummyPathManager struct {
	setHLSServerImpl func() []defs.Path
	findPathConfImpl func(req defs.PathFindPathConfReq) (*conf.Path, error)
	addReaderImpl    func(req defs.PathAddReaderReq) (defs.Path, *stream.Stream, error)
}
```
**File:** internal/servers/hls/muxer.go (L123-130)
```go
	path, stream, err := m.pathManager.AddReader(defs.PathAddReaderReq{
		Author: m,
		AccessRequest: defs.PathAccessRequest{
			Name:     m.pathName,
			Query:    m.query,
			SkipAuth: true,
		},
	})
```
**File:** internal/servers/srt/server_test.go (L48-55)
```go
	pathManager := &test.PathManager{
		FindPathConfImpl: func(req defs.PathFindPathConfReq) (*conf.Path, error) {
			require.Equal(t, "teststream", req.AccessRequest.Name)
			require.Equal(t, "param=value", req.AccessRequest.Query)
			require.Equal(t, "myuser", req.AccessRequest.Credentials.User)
			require.Equal(t, "mypass", req.AccessRequest.Credentials.Pass)
			return &conf.Path{}, nil
		},
```
**File:** internal/servers/rtsp/session.go (L393-448)
```go
func (s *session) apiItem() *defs.APIRTSPSession {
	stats := s.rsession.Stats()

	return &defs.APIRTSPSession{
		ID:         s.uuid,
		Created:    s.created,
		RemoteAddr: s.remoteAddr().String(),
		State: func() defs.APIRTSPSessionState {
			state := s.rsession.State()
			switch state {
			case gortsplib.ServerSessionStatePlay:
				return defs.APIRTSPSessionStateRead

			case gortsplib.ServerSessionStateRecord:
				return defs.APIRTSPSessionStatePublish

			default:
				return defs.APIRTSPSessionStateIdle
			}
		}(),
		Path: func() string {
			pa := s.rsession.Path()
			if len(pa) >= 1 {
				return pa[1:]
			}
			return ""
		}(),
		Query: s.rsession.Query(),
		Transport: func() *string {
			transport := s.rsession.Transport()
			if transport == nil {
				return nil
			}
			v := transport.Protocol.String()
			return &v
		}(),
		Profile: func() *string {
			transport := s.rsession.Transport()
			if transport == nil {
				return nil
			}
			v := profileLabel(transport.Profile)
			return &v
		}(),
		BytesReceived:       stats.BytesReceived,
		BytesSent:           stats.BytesSent,
		RTPPacketsReceived:  stats.RTPPacketsReceived,
		RTPPacketsSent:      stats.RTPPacketsSent,
		RTPPacketsLost:      stats.RTPPacketsLost,
		RTPPacketsInError:   stats.RTPPacketsInError,
		RTPPacketsJitter:    stats.RTPPacketsJitter,
		RTCPPacketsReceived: stats.RTCPPacketsReceived,
		RTCPPacketsSent:     stats.RTCPPacketsSent,
		RTCPPacketsInError:  stats.RTCPPacketsInError,
	}
}
```
**File:** internal/metrics/metrics_test.go (L89-119)
```go
}

func (dummyRTSPServer) APIConnsGet(uuid.UUID) (*defs.APIRTSPConn, error) {
	panic("unused")
}

func (dummyRTSPServer) APISessionsList() (*defs.APIRTSPSessionList, error) {
	return &defs.APIRTSPSessionList{
		ItemCount: 1,
		PageCount: 1,
		Items: []*defs.APIRTSPSession{{
			ID:                  uuid.MustParse("124b22ce-9c34-4387-b045-44caf98049f7"),
			Created:             time.Date(2003, 11, 4, 23, 15, 7, 0, time.UTC),
			RemoteAddr:          "124.5.5.5:34542",
			State:               defs.APIRTSPSessionStatePublish,
			Path:                "mypath",
			Query:               "myquery",
			Transport:           nil,
			BytesReceived:       123,
			BytesSent:           456,
			RTPPacketsReceived:  789,
			RTPPacketsSent:      123,
			RTPPacketsLost:      456,
			RTPPacketsInError:   789,
			RTPPacketsJitter:    123,
			RTCPPacketsReceived: 456,
			RTCPPacketsSent:     789,
			RTCPPacketsInError:  456,
		}},
	}, nil
}
```
## Q8
metrics 实现了软件的哪些功能
### Answer
`metrics` 目录实现了 MediaMTX 的监控指标收集功能，提供 Prometheus 兼容的 HTTP 指标服务。 mediamtx:1-2

## 核心功能

### HTTP 指标服务器

`Metrics` 结构体是指标服务器的核心组件，提供：
- HTTP 服务器监听指标请求（默认端口 9998）
- 支持 TLS 加密和认证
- CORS 头处理和预检请求支持 mediamtx:71-94

### 指标收集范围

metrics 系统收集以下组件的指标：

1. **路径指标** - 每个流路径的状态、字节数、读者数量 mediamtx:203-231
2. **HLS 指标** - HLS muxer 的发送字节数 mediamtx:233-252
3. **RTSP 指标** - 连接和会话的详细统计（RTP/RTCP 包、抖动、丢失率） mediamtx:254-314
4. **RTMP 指标** - 连接状态和传输统计 mediamtx:380-404
5. **SRT 指标** - 50+ 项详细统计（包计数、缓冲区、带宽、延迟等） mediamtx:432-553
6. **WebRTC 指标** - 会话统计和 RTP/RTCP 指标 mediamtx:556-592

### 指标过滤

`/metrics` 端点支持通过查询参数过滤指标：
- `type` - 按指标类型过滤
- `path` - 按路径名称过滤
- `rtsp_conn`/`rtsp_session` - 按 RTSP 连接/会话 ID 过滤
- `rtmp_conn` - 按 RTMP 连接 ID 过滤
- `srt_conn` - 按 SRT 连接 ID 过滤
- `webrtc_session` - 按 WebRTC 会话 ID 过滤
- `hls_muxer` - 按 HLS muxer 路径过滤 mediamtx:177-199

### 认证和安全

metrics 服务器包含完整的安全机制：
- 使用 `AuthManager` 进行认证（`AuthActionMetrics` 动作） mediamtx:151-175
- 支持基本认证和 JWT 认证
- 认证失败后延迟响应以防止暴力破解

### 集成方式

metrics 在核心系统初始化时创建： mediamtx:319-338

```go
if p.conf.Metrics && p.metrics == nil {
    i := &metrics.Metrics{
        Address:        p.conf.MetricsAddress,
        Encryption:     p.conf.MetricsEncryption,
        // ... 其他配置
    }
    err = i.Initialize()
    p.metrics = i
}
```

各服务器组件通过 `Set*Server()` 方法注册到 metrics 系统： mediamtx:626-652

## Notes

metrics 是 MediaMTX 监控体系的核心，为运维人员提供了详细的系统运行状态视图。它采用 Prometheus 文本格式输出，便于与现有监控系统集成。通过零值输出机制，即使没有活动连接也能确保监控系统的正常运行。 mediamtx:74-163

Wiki pages you might want to explore:
- [API and Management (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#4)

Wiki pages you might want to explore:
- [API and Management (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#4)
- [Recording and Playback (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#5)
### Citations
**File:** internal/metrics/metrics.go (L1-2)
```go
// Package metrics contains the metrics provider.
package metrics
```
**File:** internal/metrics/metrics.go (L71-94)
```go
// Metrics is a metrics provider.
type Metrics struct {
	Address        string
	Encryption     bool
	ServerKey      string
	ServerCert     string
	AllowOrigin    string
	TrustedProxies conf.IPNetworks
	ReadTimeout    conf.Duration
	WriteTimeout   conf.Duration
	AuthManager    metricsAuthManager
	Parent         metricsParent

	httpServer   *httpp.Server
	mutex        sync.Mutex
	pathManager  defs.APIPathManager
	hlsServer    defs.APIHLSServer
	rtspServer   defs.APIRTSPServer
	rtspsServer  defs.APIRTSPServer
	rtmpServer   defs.APIRTMPServer
	rtmpsServer  defs.APIRTMPServer
	srtServer    defs.APISRTServer
	webRTCServer defs.APIWebRTCServer
}
```
**File:** internal/metrics/metrics.go (L151-175)
```go
func (m *Metrics) middlewareAuth(ctx *gin.Context) {
	req := &auth.Request{
		Action:      conf.AuthActionMetrics,
		Query:       ctx.Request.URL.RawQuery,
		Credentials: httpp.Credentials(ctx.Request),
		IP:          net.ParseIP(ctx.ClientIP()),
	}

	err := m.AuthManager.Authenticate(req)
	if err != nil {
		if err.AskCredentials {
			ctx.Header("WWW-Authenticate", `Basic realm="mediamtx"`)
			ctx.AbortWithStatus(http.StatusUnauthorized)
			return
		}

		m.Log(logger.Info, "connection %v failed to authenticate: %v", httpp.RemoteAddr(ctx), err.Wrapped)

		// wait some seconds to delay brute force attacks
		<-time.After(auth.PauseAfterError)

		ctx.AbortWithStatus(http.StatusUnauthorized)
		return
	}
}
```
**File:** internal/metrics/metrics.go (L177-199)
```go
func (m *Metrics) onMetrics(ctx *gin.Context) {
	typ := ctx.Query("type")
	pathFilter := ctx.Query("path")
	hlsMuxerFilter := ctx.Query("hls_muxer")
	rtspConnFilter := ctx.Query("rtsp_conn")
	rtspSessionFilter := ctx.Query("rtsp_session")
	rtspsConnFilter := ctx.Query("rtsps_conn")
	rtspsSessionFilter := ctx.Query("rtsps_session")
	rtmpConnFilter := ctx.Query("rtmp_conn")
	rtmpsConnFilter := ctx.Query("rtmps_conn")
	srtConnFilter := ctx.Query("srt_conn")
	webrtcSessionFilter := ctx.Query("webrtc_session")

	anyFilterActive := pathFilter != "" ||
		hlsMuxerFilter != "" ||
		rtspConnFilter != "" ||
		rtspSessionFilter != "" ||
		rtspsConnFilter != "" ||
		rtspsSessionFilter != "" ||
		rtmpConnFilter != "" ||
		rtmpsConnFilter != "" ||
		srtConnFilter != "" ||
		webrtcSessionFilter != ""
```
**File:** internal/metrics/metrics.go (L203-231)
```go
	if (typ == "" || typ == "paths") && (!anyFilterActive || pathFilter != "") {
		data, err := m.pathManager.APIPathsList()
		if err == nil && len(data.Items) != 0 {
			for _, i := range data.Items {
				if pathFilter == "" || pathFilter == i.Name {
					var state string
					if i.Ready {
						state = "ready"
					} else {
						state = "notReady"
					}

					ta := tags(map[string]string{
						"name":  i.Name,
						"state": state,
					})
					out += metric("paths", ta, 1)
					out += metric("paths_bytes_received", ta, int64(i.BytesReceived))
					out += metric("paths_bytes_sent", ta, int64(i.BytesSent))
					out += metric("paths_readers", ta, int64(len(i.Readers)))
				}
			}
		} else if pathFilter == "" {
			out += metric("paths", "", 0)
			out += metric("paths_bytes_received", "", 0)
			out += metric("paths_bytes_sent", "", 0)
			out += metric("paths_readers", "", 0)
		}
	}
```
**File:** internal/metrics/metrics.go (L233-252)
```go
	if !interfaceIsEmpty(m.hlsServer) &&
		(typ == "" || typ == "hls_muxers") &&
		(!anyFilterActive || hlsMuxerFilter != "") {
		var data *defs.APIHLSMuxerList
		data, err := m.hlsServer.APIMuxersList()
		if err == nil && len(data.Items) != 0 {
			for _, i := range data.Items {
				if hlsMuxerFilter == "" || hlsMuxerFilter == i.Path {
					ta := tags(map[string]string{
						"name": i.Path,
					})
					out += metric("hls_muxers", ta, 1)
					out += metric("hls_muxers_bytes_sent", ta, int64(i.BytesSent))
				}
			}
		} else if hlsMuxerFilter == "" {
			out += metric("hls_muxers", "", 0)
			out += metric("hls_muxers_bytes_sent", "", 0)
		}
	}
```
**File:** internal/metrics/metrics.go (L254-314)
```go
	if !interfaceIsEmpty(m.rtspServer) { //nolint:dupl
		if (typ == "" || typ == "rtsp_conns") && (!anyFilterActive || rtspConnFilter != "") {
			var data *defs.APIRTSPConnsList
			data, err := m.rtspServer.APIConnsList()
			if err == nil && len(data.Items) != 0 {
				for _, i := range data.Items {
					if rtspConnFilter == "" || rtspConnFilter == i.ID.String() {
						ta := tags(map[string]string{
							"id": i.ID.String(),
						})
						out += metric("rtsp_conns", ta, 1)
						out += metric("rtsp_conns_bytes_received", ta, int64(i.BytesReceived))
						out += metric("rtsp_conns_bytes_sent", ta, int64(i.BytesSent))
					}
				}
			} else if rtspConnFilter == "" {
				out += metric("rtsp_conns", "", 0)
				out += metric("rtsp_conns_bytes_received", "", 0)
				out += metric("rtsp_conns_bytes_sent", "", 0)
			}
		}

		if (typ == "" || typ == "rtsp_sessions") && (!anyFilterActive || rtspSessionFilter != "") {
			var data *defs.APIRTSPSessionList
			data, err := m.rtspServer.APISessionsList()
			if err == nil && len(data.Items) != 0 {
				for _, i := range data.Items {
					if rtspSessionFilter == "" || rtspSessionFilter == i.ID.String() {
						ta := tags(map[string]string{
							"id":         i.ID.String(),
							"state":      string(i.State),
							"path":       i.Path,
							"remoteAddr": i.RemoteAddr,
						})
						out += metric("rtsp_sessions", ta, 1)
						out += metric("rtsp_sessions_bytes_received", ta, int64(i.BytesReceived))
						out += metric("rtsp_sessions_bytes_sent", ta, int64(i.BytesSent))
						out += metric("rtsp_sessions_rtp_packets_received", ta, int64(i.RTPPacketsReceived))
						out += metric("rtsp_sessions_rtp_packets_sent", ta, int64(i.RTPPacketsSent))
						out += metric("rtsp_sessions_rtp_packets_lost", ta, int64(i.RTPPacketsLost))
						out += metric("rtsp_sessions_rtp_packets_in_error", ta, int64(i.RTPPacketsInError))
						out += metricFloat("rtsp_sessions_rtp_packets_jitter", ta, i.RTPPacketsJitter)
						out += metric("rtsp_sessions_rtcp_packets_received", ta, int64(i.RTCPPacketsReceived))
						out += metric("rtsp_sessions_rtcp_packets_sent", ta, int64(i.RTCPPacketsSent))
						out += metric("rtsp_sessions_rtcp_packets_in_error", ta, int64(i.RTCPPacketsInError))
					}
				}
			} else if rtspSessionFilter == "" {
				out += metric("rtsp_sessions", "", 0)
				out += metric("rtsp_sessions_bytes_received", "", 0)
				out += metric("rtsp_sessions_bytes_sent", "", 0)
				out += metric("rtsp_sessions_rtp_packets_received", "", 0)
				out += metric("rtsp_sessions_rtp_packets_sent", "", 0)
				out += metric("rtsp_sessions_rtp_packets_lost", "", 0)
				out += metric("rtsp_sessions_rtp_packets_in_error", "", 0)
				out += metricFloat("rtsp_sessions_rtp_packets_jitter", "", 0)
				out += metric("rtsp_sessions_rtcp_packets_received", "", 0)
				out += metric("rtsp_sessions_rtcp_packets_sent", "", 0)
				out += metric("rtsp_sessions_rtcp_packets_in_error", "", 0)
			}
		}
```
**File:** internal/metrics/metrics.go (L380-404)
```go
	if !interfaceIsEmpty(m.rtmpServer) && //nolint:dupl
		(typ == "" || typ == "rtmp_conns") &&
		(!anyFilterActive || rtmpConnFilter != "") {
		var data *defs.APIRTMPConnList
		data, err := m.rtmpServer.APIConnsList()
		if err == nil && len(data.Items) != 0 {
			for _, i := range data.Items {
				if rtmpConnFilter == "" || rtmpConnFilter == i.ID.String() {
					ta := tags(map[string]string{
						"id":         i.ID.String(),
						"state":      string(i.State),
						"path":       i.Path,
						"remoteAddr": i.RemoteAddr,
					})
					out += metric("rtmp_conns", ta, 1)
					out += metric("rtmp_conns_bytes_received", ta, int64(i.BytesReceived))
					out += metric("rtmp_conns_bytes_sent", ta, int64(i.BytesSent))
				}
			}
		} else if rtmpConnFilter == "" {
			out += metric("rtmp_conns", "", 0)
			out += metric("rtmp_conns_bytes_received", "", 0)
			out += metric("rtmp_conns_bytes_sent", "", 0)
		}
	}
```
**File:** internal/metrics/metrics.go (L432-553)
```go
	if !interfaceIsEmpty(m.srtServer) &&
		(typ == "" || typ == "srt_conns") &&
		(!anyFilterActive || srtConnFilter != "") {
		var data *defs.APISRTConnList
		data, err := m.srtServer.APIConnsList()
		if err == nil && len(data.Items) != 0 {
			for _, i := range data.Items {
				if srtConnFilter == "" || srtConnFilter == i.ID.String() {
					ta := tags(map[string]string{
						"id":         i.ID.String(),
						"state":      string(i.State),
						"path":       i.Path,
						"remoteAddr": i.RemoteAddr,
					})
					out += metric("srt_conns", ta, 1)
					out += metric("srt_conns_packets_sent", ta, int64(i.PacketsSent))
					out += metric("srt_conns_packets_received", ta, int64(i.PacketsReceived))
					out += metric("srt_conns_packets_sent_unique", ta, int64(i.PacketsSentUnique))
					out += metric("srt_conns_packets_received_unique", ta, int64(i.PacketsReceivedUnique))
					out += metric("srt_conns_packets_send_loss", ta, int64(i.PacketsSendLoss))
					out += metric("srt_conns_packets_received_loss", ta, int64(i.PacketsReceivedLoss))
					out += metric("srt_conns_packets_retrans", ta, int64(i.PacketsRetrans))
					out += metric("srt_conns_packets_received_retrans", ta, int64(i.PacketsReceivedRetrans))
					out += metric("srt_conns_packets_sent_ack", ta, int64(i.PacketsSentACK))
					out += metric("srt_conns_packets_received_ack", ta, int64(i.PacketsReceivedACK))
					out += metric("srt_conns_packets_sent_nak", ta, int64(i.PacketsSentNAK))
					out += metric("srt_conns_packets_received_nak", ta, int64(i.PacketsReceivedNAK))
					out += metric("srt_conns_packets_sent_km", ta, int64(i.PacketsSentKM))
					out += metric("srt_conns_packets_received_km", ta, int64(i.PacketsReceivedKM))
					out += metric("srt_conns_us_snd_duration", ta, int64(i.UsSndDuration))
					out += metric("srt_conns_packets_send_drop", ta, int64(i.PacketsSendDrop))
					out += metric("srt_conns_packets_received_drop", ta, int64(i.PacketsReceivedDrop))
					out += metric("srt_conns_packets_received_undecrypt", ta, int64(i.PacketsReceivedUndecrypt))
					out += metric("srt_conns_bytes_sent", ta, int64(i.BytesSent))
					out += metric("srt_conns_bytes_received", ta, int64(i.BytesReceived))
					out += metric("srt_conns_bytes_sent_unique", ta, int64(i.BytesSentUnique))
					out += metric("srt_conns_bytes_received_unique", ta, int64(i.BytesReceivedUnique))
					out += metric("srt_conns_bytes_received_loss", ta, int64(i.BytesReceivedLoss))
					out += metric("srt_conns_bytes_retrans", ta, int64(i.BytesRetrans))
					out += metric("srt_conns_bytes_received_retrans", ta, int64(i.BytesReceivedRetrans))
					out += metric("srt_conns_bytes_send_drop", ta, int64(i.BytesSendDrop))
					out += metric("srt_conns_bytes_received_drop", ta, int64(i.BytesReceivedDrop))
					out += metric("srt_conns_bytes_received_undecrypt", ta, int64(i.BytesReceivedUndecrypt))
					out += metricFloat("srt_conns_us_packets_send_period", ta, i.UsPacketsSendPeriod)
					out += metric("srt_conns_packets_flow_window", ta, int64(i.PacketsFlowWindow))
					out += metric("srt_conns_packets_flight_size", ta, int64(i.PacketsFlightSize))
					out += metricFloat("srt_conns_ms_rtt", ta, i.MsRTT)
					out += metricFloat("srt_conns_mbps_send_rate", ta, i.MbpsSendRate)
					out += metricFloat("srt_conns_mbps_receive_rate", ta, i.MbpsReceiveRate)
					out += metricFloat("srt_conns_mbps_link_capacity", ta, i.MbpsLinkCapacity)
					out += metric("srt_conns_bytes_avail_send_buf", ta, int64(i.BytesAvailSendBuf))
					out += metric("srt_conns_bytes_avail_receive_buf", ta, int64(i.BytesAvailReceiveBuf))
					out += metricFloat("srt_conns_mbps_max_bw", ta, i.MbpsMaxBW)
					out += metric("srt_conns_bytes_mss", ta, int64(i.ByteMSS))
					out += metric("srt_conns_packets_send_buf", ta, int64(i.PacketsSendBuf))
					out += metric("srt_conns_bytes_send_buf", ta, int64(i.BytesSendBuf))
					out += metric("srt_conns_ms_send_buf", ta, int64(i.MsSendBuf))
					out += metric("srt_conns_ms_send_tsb_pd_delay", ta, int64(i.MsSendTsbPdDelay))
					out += metric("srt_conns_packets_receive_buf", ta, int64(i.PacketsReceiveBuf))
					out += metric("srt_conns_bytes_receive_buf", ta, int64(i.BytesReceiveBuf))
					out += metric("srt_conns_ms_receive_buf", ta, int64(i.MsReceiveBuf))
					out += metric("srt_conns_ms_receive_tsb_pd_delay", ta, int64(i.MsReceiveTsbPdDelay))
					out += metric("srt_conns_packets_reorder_tolerance", ta, int64(i.PacketsReorderTolerance))
					out += metric("srt_conns_packets_received_avg_belated_time", ta, int64(i.PacketsReceivedAvgBelatedTime))
					out += metricFloat("srt_conns_packets_send_loss_rate", ta, i.PacketsSendLossRate)
					out += metricFloat("srt_conns_packets_received_loss_rate", ta, i.PacketsReceivedLossRate)
				}
			}
		} else if srtConnFilter == "" {
			out += metric("srt_conns", "", 0)
			out += metric("srt_conns_packets_sent", "", 0)
			out += metric("srt_conns_packets_received", "", 0)
			out += metric("srt_conns_packets_sent_unique", "", 0)
			out += metric("srt_conns_packets_received_unique", "", 0)
			out += metric("srt_conns_packets_send_loss", "", 0)
			out += metric("srt_conns_packets_received_loss", "", 0)
			out += metric("srt_conns_packets_retrans", "", 0)
			out += metric("srt_conns_packets_received_retrans", "", 0)
			out += metric("srt_conns_packets_sent_ack", "", 0)
			out += metric("srt_conns_packets_received_ack", "", 0)
			out += metric("srt_conns_packets_sent_nak", "", 0)
			out += metric("srt_conns_packets_received_nak", "", 0)
			out += metric("srt_conns_packets_sent_km", "", 0)
			out += metric("srt_conns_packets_received_km", "", 0)
			out += metric("srt_conns_us_snd_duration", "", 0)
			out += metric("srt_conns_packets_send_drop", "", 0)
			out += metric("srt_conns_packets_received_drop", "", 0)
			out += metric("srt_conns_packets_received_undecrypt", "", 0)
			out += metric("srt_conns_bytes_sent", "", 0)
			out += metric("srt_conns_bytes_received", "", 0)
			out += metric("srt_conns_bytes_sent_unique", "", 0)
			out += metric("srt_conns_bytes_received_unique", "", 0)
			out += metric("srt_conns_bytes_received_loss", "", 0)
			out += metric("srt_conns_bytes_retrans", "", 0)
			out += metric("srt_conns_bytes_received_retrans", "", 0)
			out += metric("srt_conns_bytes_send_drop", "", 0)
			out += metric("srt_conns_bytes_received_drop", "", 0)
			out += metric("srt_conns_bytes_received_undecrypt", "", 0)
			out += metricFloat("srt_conns_us_packets_send_period", "", 0)
			out += metric("srt_conns_packets_flow_window", "", 0)
			out += metric("srt_conns_packets_flight_size", "", 0)
			out += metricFloat("srt_conns_ms_rtt", "", 0)
			out += metricFloat("srt_conns_mbps_send_rate", "", 0)
			out += metricFloat("srt_conns_mbps_receive_rate", "", 0)
			out += metricFloat("srt_conns_mbps_link_capacity", "", 0)
			out += metric("srt_conns_bytes_avail_send_buf", "", 0)
			out += metric("srt_conns_bytes_avail_receive_buf", "", 0)
			out += metricFloat("srt_conns_mbps_max_bw", "", 0)
			out += metric("srt_conns_bytes_mss", "", 0)
			out += metric("srt_conns_packets_send_buf", "", 0)
			out += metric("srt_conns_bytes_send_buf", "", 0)
			out += metric("srt_conns_ms_send_buf", "", 0)
			out += metric("srt_conns_ms_send_tsb_pd_delay", "", 0)
			out += metric("srt_conns_packets_receive_buf", "", 0)
			out += metric("srt_conns_bytes_receive_buf", "", 0)
			out += metric("srt_conns_ms_receive_buf", "", 0)
			out += metric("srt_conns_ms_receive_tsb_pd_delay", "", 0)
			out += metric("srt_conns_packets_reorder_tolerance", "", 0)
			out += metric("srt_conns_packets_received_avg_belated_time", "", 0)
			out += metricFloat("srt_conns_packets_send_loss_rate", "", 0)
			out += metricFloat("srt_conns_packets_received_loss_rate", "", 0)
		}
```
**File:** internal/metrics/metrics.go (L556-592)
```go
	if !interfaceIsEmpty(m.webRTCServer) &&
		(typ == "" || typ == "webrtc_sessions") &&
		(!anyFilterActive || webrtcSessionFilter != "") {
		var data *defs.APIWebRTCSessionList
		data, err := m.webRTCServer.APISessionsList()
		if err == nil && len(data.Items) != 0 {
			for _, i := range data.Items {
				if webrtcSessionFilter == "" || webrtcSessionFilter == i.ID.String() {
					ta := tags(map[string]string{
						"id":         i.ID.String(),
						"state":      string(i.State),
						"path":       i.Path,
						"remoteAddr": i.RemoteAddr,
					})
					out += metric("webrtc_sessions", ta, 1)
					out += metric("webrtc_sessions_bytes_received", ta, int64(i.BytesReceived))
					out += metric("webrtc_sessions_bytes_sent", ta, int64(i.BytesSent))
					out += metric("webrtc_sessions_rtp_packets_received", ta, int64(i.RTPPacketsReceived))
					out += metric("webrtc_sessions_rtp_packets_sent", ta, int64(i.RTPPacketsSent))
					out += metric("webrtc_sessions_rtp_packets_lost", ta, int64(i.RTPPacketsLost))
					out += metricFloat("webrtc_sessions_rtp_packets_jitter", ta, i.RTPPacketsJitter)
					out += metric("webrtc_sessions_rtcp_packets_received", ta, int64(i.RTCPPacketsReceived))
					out += metric("webrtc_sessions_rtcp_packets_sent", ta, int64(i.RTCPPacketsSent))
				}
			}
		} else if webrtcSessionFilter == "" {
			out += metric("webrtc_sessions", "", 0)
			out += metric("webrtc_sessions_bytes_received", "", 0)
			out += metric("webrtc_sessions_bytes_sent", "", 0)
			out += metric("webrtc_sessions_rtp_packets_received", "", 0)
			out += metric("webrtc_sessions_rtp_packets_sent", "", 0)
			out += metric("webrtc_sessions_rtp_packets_lost", "", 0)
			out += metricFloat("webrtc_sessions_rtp_packets_jitter", "", 0)
			out += metric("webrtc_sessions_rtcp_packets_received", "", 0)
			out += metric("webrtc_sessions_rtcp_packets_sent", "", 0)
		}
	}
```
**File:** internal/metrics/metrics.go (L626-652)
```go
// SetRTMPServer is called by core.
func (m *Metrics) SetRTMPServer(s defs.APIRTMPServer) {
	m.mutex.Lock()
	defer m.mutex.Unlock()
	m.rtmpServer = s
}

// SetRTMPSServer is called by core.
func (m *Metrics) SetRTMPSServer(s defs.APIRTMPServer) {
	m.mutex.Lock()
	defer m.mutex.Unlock()
	m.rtmpsServer = s
}

// SetSRTServer is called by core.
func (m *Metrics) SetSRTServer(s defs.APISRTServer) {
	m.mutex.Lock()
	defer m.mutex.Unlock()
	m.srtServer = s
}

// SetWebRTCServer is called by core.
func (m *Metrics) SetWebRTCServer(s defs.APIWebRTCServer) {
	m.mutex.Lock()
	defer m.mutex.Unlock()
	m.webRTCServer = s
}
```
**File:** internal/core/core.go (L319-338)
```go
	if p.conf.Metrics &&
		p.metrics == nil {
		i := &metrics.Metrics{
			Address:        p.conf.MetricsAddress,
			Encryption:     p.conf.MetricsEncryption,
			ServerKey:      p.conf.MetricsServerKey,
			ServerCert:     p.conf.MetricsServerCert,
			AllowOrigin:    p.conf.MetricsAllowOrigin,
			TrustedProxies: p.conf.MetricsTrustedProxies,
			ReadTimeout:    p.conf.ReadTimeout,
			WriteTimeout:   p.conf.WriteTimeout,
			AuthManager:    p.authManager,
			Parent:         p,
		}
		err = i.Initialize()
		if err != nil {
			return err
		}
		p.metrics = i
	}
```
**File:** internal/core/metrics_test.go (L74-163)
```go
	t.Run("initial", func(t *testing.T) {
		bo := httpPullFile(t, hc, "http://localhost:9998/metrics")

		require.Equal(t, `paths 0
paths_bytes_received 0
paths_bytes_sent 0
paths_readers 0
hls_muxers 0
hls_muxers_bytes_sent 0
rtsp_conns 0
rtsp_conns_bytes_received 0
rtsp_conns_bytes_sent 0
rtsp_sessions 0
rtsp_sessions_bytes_received 0
rtsp_sessions_bytes_sent 0
rtsp_sessions_rtp_packets_received 0
rtsp_sessions_rtp_packets_sent 0
rtsp_sessions_rtp_packets_lost 0
rtsp_sessions_rtp_packets_in_error 0
rtsp_sessions_rtp_packets_jitter 0
rtsp_sessions_rtcp_packets_received 0
rtsp_sessions_rtcp_packets_sent 0
rtsp_sessions_rtcp_packets_in_error 0
rtsps_conns 0
rtsps_conns_bytes_received 0
rtsps_conns_bytes_sent 0
rtsps_sessions 0
rtsps_sessions_bytes_received 0
rtsps_sessions_bytes_sent 0
rtsps_sessions_rtp_packets_received 0
rtsps_sessions_rtp_packets_sent 0
rtsps_sessions_rtp_packets_lost 0
rtsps_sessions_rtp_packets_in_error 0
rtsps_sessions_rtp_packets_jitter 0
rtsps_sessions_rtcp_packets_received 0
rtsps_sessions_rtcp_packets_sent 0
rtsps_sessions_rtcp_packets_in_error 0
rtmp_conns 0
rtmp_conns_bytes_received 0
rtmp_conns_bytes_sent 0
rtmps_conns 0
rtmps_conns_bytes_received 0
rtmps_conns_bytes_sent 0
srt_conns 0
srt_conns_packets_sent 0
srt_conns_packets_received 0
srt_conns_packets_sent_unique 0
srt_conns_packets_received_unique 0
srt_conns_packets_send_loss 0
srt_conns_packets_received_loss 0
srt_conns_packets_retrans 0
srt_conns_packets_received_retrans 0
srt_conns_packets_sent_ack 0
srt_conns_packets_received_ack 0
srt_conns_packets_sent_nak 0
srt_conns_packets_received_nak 0
srt_conns_packets_sent_km 0
srt_conns_packets_received_km 0
srt_conns_us_snd_duration 0
srt_conns_packets_send_drop 0
srt_conns_packets_received_drop 0
srt_conns_packets_received_undecrypt 0
srt_conns_bytes_sent 0
srt_conns_bytes_received 0
srt_conns_bytes_sent_unique 0
srt_conns_bytes_received_unique 0
srt_conns_bytes_received_loss 0
srt_conns_bytes_retrans 0
srt_conns_bytes_received_retrans 0
srt_conns_bytes_send_drop 0
srt_conns_bytes_received_drop 0
srt_conns_bytes_received_undecrypt 0
srt_conns_us_packets_send_period 0
srt_conns_packets_flow_window 0
srt_conns_packets_flight_size 0
srt_conns_ms_rtt 0
srt_conns_mbps_send_rate 0
srt_conns_mbps_receive_rate 0
srt_conns_mbps_link_capacity 0
srt_conns_bytes_avail_send_buf 0
srt_conns_bytes_avail_receive_buf 0
srt_conns_mbps_max_bw 0
srt_conns_bytes_mss 0
srt_conns_packets_send_buf 0
srt_conns_bytes_send_buf 0
srt_conns_ms_send_buf 0
srt_conns_ms_send_tsb_pd_delay 0
srt_conns_packets_receive_buf 0
srt_conns_bytes_receive_buf 0
srt_conns_ms_receive_buf 0
```
## Q9
playback 实现了软件的哪些功能
### Answer
`playback` 目录实现了 MediaMTX 的录制流回放功能，提供 HTTP 服务器来访问已录制的媒体文件。 mediamtx:1-2

## 核心功能

### HTTP 服务器架构

`Server` 结构体是回放服务器的核心，包含：
- HTTP 服务器配置（地址、加密、超时等）
- 路径配置映射
- 认证管理器
- CORS 支持和受信任代理配置 mediamtx:21-37

### API 端点

服务器提供两个主要端点：

1. **`/list` 端点** - 列出可用的录制片段
    - 支持按路径、开始时间、结束时间过滤
    - 返回 JSON 格式的片段列表，包含开始时间、持续时间和下载 URL mediamtx:10-37

2. **`/get` 端点** - 下载指定的录制内容
    - 支持按路径、开始时间、持续时间检索
    - 可选择输出格式（fMP4 或 MP4）
    - 直接返回二进制媒体数据 mediamtx:39-51

### 输出格式支持

通过 `muxer` 接口支持多种输出格式：
- `writeInit()` - 写入格式初始化数据
- `setTrack()` - 选择活动轨道
- `writeSample()` - 写入媒体样本
- `flush()` - 完成输出 mediamtx:5-17

### 安全和认证

服务器实现了完整的安全机制：
- 使用 `AuthManager` 进行认证（`AuthActionPlayback` 动作）
- 支持基本认证和 JWT 认证
- 认证失败后延迟响应防止暴力破解 mediamtx:117-145

## 系统集成

### Core 系统集成

回放服务器作为 Core 系统的一个组件被管理：
- 在 `createResources()` 中初始化
- 支持配置热重载
- 与路径管理系统集成 mediamtx:370-390

### 与录制系统协作

回放功能与录制系统紧密配合：
- 使用相同的路径模板系统定位录制文件
- 支持分段录制和智能拼接
- 处理不同编解码器的兼容性 mediamtx:232-450

## Notes

回放服务器是 MediaMTX 录制和回放系统的关键组件，它将静态的录制文件转换为可通过 HTTP 访问的流媒体服务。通过支持时间范围查询、多格式输出和认证机制，为用户提供了灵活的录制内容访问方式。

Wiki pages you might want to explore:
- [Recording and Playback (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#5)

Wiki pages you might want to explore:
- [Core Architecture (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2)
- [Recording and Playback (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#5)
### Citations
**File:** internal/playback/server.go (L1-2)
```go
// Package playback contains the playback server.
package playback
```
**File:** internal/playback/server.go (L21-37)
```go
// Server is the playback server.
type Server struct {
	Address        string
	Encryption     bool
	ServerKey      string
	ServerCert     string
	AllowOrigin    string
	TrustedProxies conf.IPNetworks
	ReadTimeout    conf.Duration
	WriteTimeout   conf.Duration
	PathConfs      map[string]*conf.Path
	AuthManager    serverAuthManager
	Parent         logger.Writer

	httpServer *httpp.Server
	mutex      sync.RWMutex
}
```
**File:** internal/playback/server.go (L117-145)
```go
func (s *Server) doAuth(ctx *gin.Context, pathName string) bool {
	req := &auth.Request{
		Action:      conf.AuthActionPlayback,
		Path:        pathName,
		Query:       ctx.Request.URL.RawQuery,
		Credentials: httpp.Credentials(ctx.Request),
		IP:          net.ParseIP(ctx.ClientIP()),
	}

	err := s.AuthManager.Authenticate(req)
	if err != nil {
		if err.AskCredentials {
			ctx.Header("WWW-Authenticate", `Basic realm="mediamtx"`)
			ctx.Writer.WriteHeader(http.StatusUnauthorized)
			return false
		}

		s.Log(logger.Info, "connection %v failed to authenticate: %v",
			httpp.RemoteAddr(ctx), err.Wrapped)

		// wait some seconds to delay brute force attacks
		<-time.After(auth.PauseAfterError)

		ctx.Writer.WriteHeader(http.StatusUnauthorized)
		return false
	}

	return true
}
```
**File:** docs/2-usage/09-playback.md (L10-37)
```markdown
The server provides an endpoint to list recorded timespans:

```
http://localhost:9996/list?path=[mypath]&start=[start]&end=[end]
```

Where:

- [mypath] is the name of a path
- [start] (optional) is the start date in [RFC3339 format](https://www.utctime.net/)
- [end] (optional) is the end date in [RFC3339 format](https://www.utctime.net/)

The server will return a list of timespans in JSON format:

```json
[
  {
    "start": "2006-01-02T15:04:05Z07:00",
    "duration": 60.0,
    "url": "http://localhost:9996/get?path=[mypath]&start=2006-01-02T15%3A04%3A05Z07%3A00&duration=60.0"
  },
  {
    "start": "2006-01-02T15:07:05Z07:00",
    "duration": 32.33,
    "url": "http://localhost:9996/get?path=[mypath]&start=2006-01-02T15%3A07%3A05Z07%3A00&duration=32.33"
  }
]
```
```
**File:** docs/2-usage/09-playback.md (L39-51)
```markdown
The server provides an endpoint to download recordings:

```
http://localhost:9996/get?path=[mypath]&start=[start]&duration=[duration]&format=[format]
```

Where:

- [mypath] is the path name
- [start] is the start date in [RFC3339 format](https://www.utctime.net/)
- [duration] is the maximum duration of the recording in seconds
- [format] (optional) is the output format of the stream. Available values are "fmp4" (default) and "mp4"

```
**File:** internal/playback/muxer.go (L5-17)
```go
type muxer interface {
	writeInit(init *fmp4.Init)
	setTrack(trackID int)
	writeSample(
		dts int64,
		ptsOffset int32,
		isNonSyncSample bool,
		payloadSize uint32,
		getPayload func() ([]byte, error),
	) error
	writeFinalDTS(dts int64)
	flush() error
}
```
**File:** internal/core/core.go (L370-390)
```go
	if p.conf.Playback &&
		p.playbackServer == nil {
		i := &playback.Server{
			Address:        p.conf.PlaybackAddress,
			Encryption:     p.conf.PlaybackEncryption,
			ServerKey:      p.conf.PlaybackServerKey,
			ServerCert:     p.conf.PlaybackServerCert,
			AllowOrigin:    p.conf.PlaybackAllowOrigin,
			TrustedProxies: p.conf.PlaybackTrustedProxies,
			ReadTimeout:    p.conf.ReadTimeout,
			WriteTimeout:   p.conf.WriteTimeout,
			PathConfs:      p.conf.Paths,
			AuthManager:    p.authManager,
			Parent:         p,
		}
		err = i.Initialize()
		if err != nil {
			return err
		}
		p.playbackServer = i
	}
```
**File:** internal/playback/on_get_test.go (L232-450)
```go
func TestOnGet(t *testing.T) {
	for _, format := range []string{
		"fmp4",
		"mp4",
	} {
		for _, mode := range []string{
			"no_mtxi",
			"mtxi",
		} {
			t.Run(format+"_"+mode, func(t *testing.T) {
				dir, err := os.MkdirTemp("", "mediamtx-playback")
				require.NoError(t, err)
				defer os.RemoveAll(dir)

				err = os.Mkdir(filepath.Join(dir, "mypath"), 0o755)
				require.NoError(t, err)

				init := fmp4.Init{
					Tracks: []*fmp4.InitTrack{
						{
							ID:        1,
							TimeScale: 90000,
							Codec: &mp4.CodecH264{
								SPS: test.FormatH264.SPS,
								PPS: test.FormatH264.PPS,
							},
						},
						{
							ID:        2,
							TimeScale: 48000,
							Codec: &mp4.CodecMPEG4Audio{
								Config: mpeg4audio.AudioSpecificConfig{
									Type:         mpeg4audio.ObjectTypeAACLC,
									SampleRate:   48000,
									ChannelCount: 2,
								},
							},
						},
					},
				}

				// segment 1
				func() {
					if mode == "mtxi" {
						init.UserData = []amp4.IBox{&recordstore.Mtxi{
							StreamID:      uuid.MustParse("31564107-9e7e-4923-bf2f-631371a35397"),
							SegmentNumber: 4,
							DTS:           int64(11 * time.Second),
						}}
					}

					var buf1 seekablebuffer.Buffer
					err = init.Marshal(&buf1)
					require.NoError(t, err)

					var buf2 seekablebuffer.Buffer
					parts := fmp4.Parts{
						{
							Tracks: []*fmp4.PartTrack{
								{
									ID:       1,
									BaseTime: 30 * 90000,
									Samples: []*fmp4.Sample{
										{
											Duration: 30 * 90000,
											Payload:  []byte{1, 2},
										},
										{
											Duration:  1 * 90000,
											PTSOffset: 90000,
											Payload:   []byte{3, 4},
										},
										{
											Duration:        1 * 90000,
											PTSOffset:       -90000,
											IsNonSyncSample: true,
											Payload:         []byte{5, 6},
										}, // 62 secs
									},
								},
								{
									ID:       2,
									BaseTime: 31 * 48000,
									Samples: []*fmp4.Sample{
										{
											Duration: 29 * 48000,
											Payload:  []byte{1, 2},
										},
										{
											Duration: 1 * 48000,
											Payload:  []byte{3, 4},
										}, // 61 secs
									},
								},
							},
						},
					}
					err = parts.Marshal(&buf2)
					require.NoError(t, err)

					err = os.WriteFile(filepath.Join(dir, "mypath", "2008-11-07_11-22-00-500000.mp4"),
						append(buf1.Bytes(), buf2.Bytes()...), 0o644)
					require.NoError(t, err)
				}()

				// segment 2
				func() { //nolint:dupl
					if mode == "mtxi" {
						init.UserData = []amp4.IBox{&recordstore.Mtxi{
							StreamID:      uuid.MustParse("31564107-9e7e-4923-bf2f-631371a35397"),
							SegmentNumber: 5,
							DTS:           int64(73 * time.Second),
						}}
					}

					var buf1 seekablebuffer.Buffer
					err = init.Marshal(&buf1)
					require.NoError(t, err)

					var buf2 seekablebuffer.Buffer
					parts := fmp4.Parts{ //nolint:dupl
						{
							Tracks: []*fmp4.PartTrack{{
								ID:       1,
								BaseTime: 0,
								Samples: []*fmp4.Sample{
									{
										Duration: 1 * 90000,
										Payload:  []byte{7, 8},
									}, // 1 sec
								},
							}},
						},
						{
							Tracks: []*fmp4.PartTrack{{
								ID:       2,
								BaseTime: 0,
								Samples: []*fmp4.Sample{
									{
										Duration: 1 * 48000,
										Payload:  []byte{5, 6},
									},
									{
										Duration: 1 * 48000,
										Payload:  []byte{7, 8},
									}, // 2 secs
								},
							}},
						},
						{
							SequenceNumber: 5,
							Tracks: []*fmp4.PartTrack{{
								ID:       1,
								BaseTime: 1 * 90000,
								Samples: []*fmp4.Sample{
									{
										Duration: 1 * 90000,
										Payload:  []byte{9, 10},
									},
									{
										Duration: 1 * 90000,
										Payload:  []byte{11, 12},
									},
									{
										Duration: 1 * 90000,
										Payload:  []byte{13, 14},
									}, // 4 secs
								},
							}},
						},
					}
					err = parts.Marshal(&buf2)
					require.NoError(t, err)

					err = os.WriteFile(filepath.Join(dir, "mypath", "2008-11-07_11-23-02-500000.mp4"),
						append(buf1.Bytes(), buf2.Bytes()...), 0o644)
					require.NoError(t, err)
				}()

				// segment 3
				func() { //nolint:dupl
					if mode == "mtxi" {
						init.UserData = []amp4.IBox{&recordstore.Mtxi{
							StreamID:      uuid.MustParse("31564107-9e7e-4923-bf2f-631371a35397"),
							SegmentNumber: 6,
							DTS:           int64(75 * time.Second),
						}}
					}

					var buf1 seekablebuffer.Buffer
					err = init.Marshal(&buf1)
					require.NoError(t, err)

					var buf2 seekablebuffer.Buffer
					parts := fmp4.Parts{ //nolint:dupl
						{
							Tracks: []*fmp4.PartTrack{{
								ID:       1,
								BaseTime: 0,
								Samples: []*fmp4.Sample{
									{
										Duration: 1 * 90000,
										Payload:  []byte{7, 8},
									}, // 1 sec
								},
							}},
						},
						{
							Tracks: []*fmp4.PartTrack{{
								ID:       2,
								BaseTime: 0,
								Samples: []*fmp4.Sample{
									{
										Duration: 1 * 48000,
										Payload:  []byte{5, 6},
									},
									{
										Duration: 1 * 48000,
										Payload:  []byte{7, 8},
```
## Q10
pprof 实现了流的哪些功能
### Answer
`pprof` 目录实现了 MediaMTX 的性能监控功能，提供与 Go pprof 工具兼容的性能分析服务，用于监控服务器的 CPU 和内存使用情况。 mediamtx:1-2

## 核心功能

### HTTP pprof 服务器

`PPROF` 结构体是性能监控服务器的核心，提供：
- HTTP 服务器监听性能分析请求（默认端口 9999）
- 支持 TLS 加密和认证
- CORS 头处理和预检请求支持 mediamtx:27-40

### pprof 端点注册

通过 `pprof.Register(router)` 注册所有标准的 pprof 端点：
- `/debug/pprof/` - 性能分析索引页面
- `/debug/pprof/heap` - 内存堆分析
- `/debug/pprof/profile` - CPU 分析
- `/debug/pprof/goroutine` - 协程分析 mediamtx:50-50

### 认证和安全

pprof 服务器包含安全机制：
- 使用 `AuthManager` 进行认证（`AuthActionPprof` 动作） mediamtx:97-121
- 支持基本认证和 JWT 认证
- 认证失败后延迟响应防止暴力破解

## 系统集成

### Core 系统集成

pprof 作为 Core 系统的一个可选组件被管理：
- 在 `createResources()` 中根据配置初始化 mediamtx:340-359
- 支持配置热重载 mediamtx:710-721
- 在 `closeResources()` 中正确关闭 mediamtx:976-979

### 配置参数

在配置文件中可以设置：
```yaml
pprof: yes
pprofAddress: :9999
pprofEncryption: no
pprofServerKey: server.key
pprofServerCert: server.crt
pprofAllowOrigin: '*'
pprofTrustedProxies: []
``` mediamtx:188-208 

## 使用方式

### 内存分析
```sh
go tool pprof -text http://localhost:9999/debug/pprof/heap
``` mediamtx:9-13 

### CPU 分析
```sh
go tool pprof -text http://localhost:9999/debug/pprof/profile?seconds=15
``` mediamtx:58-62 

### 协程分析
```sh
go tool pprof -text http://localhost:9999/debug/pprof/goroutine
``` mediamtx:117-121 

## Notes

pprof 不是流媒体处理功能，而是性能监控工具。它帮助开发者和运维人员分析 MediaMTX 服务器的性能特征，包括内存分配、CPU 使用和协程状态。通过这些分析数据，可以优化流媒体处理的性能瓶颈。 mediamtx:1-7 

Wiki pages you might want to explore:
- [Configuration System (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#2.3)
- [Recording and Playback (bluenviron/mediamtx)](/wiki/bluenviron/mediamtx#5)
### Citations
**File:** internal/pprof/pprof.go (L1-2)
```go
// Package pprof contains a pprof exporter.
package pprof
```
**File:** internal/pprof/pprof.go (L27-40)
```go
type PPROF struct {
	Address        string
	Encryption     bool
	ServerKey      string
	ServerCert     string
	AllowOrigin    string
	TrustedProxies conf.IPNetworks
	ReadTimeout    conf.Duration
	WriteTimeout   conf.Duration
	AuthManager    pprofAuthManager
	Parent         pprofParent

	httpServer *httpp.Server
}
```
**File:** internal/pprof/pprof.go (L50-50)
```go
	pprof.Register(router)
```
**File:** internal/pprof/pprof.go (L97-121)
```go
func (pp *PPROF) middlewareAuth(ctx *gin.Context) {
	req := &auth.Request{
		Action:      conf.AuthActionPprof,
		Query:       ctx.Request.URL.RawQuery,
		Credentials: httpp.Credentials(ctx.Request),
		IP:          net.ParseIP(ctx.ClientIP()),
	}

	err := pp.AuthManager.Authenticate(req)
	if err != nil {
		if err.AskCredentials {
			ctx.Header("WWW-Authenticate", `Basic realm="mediamtx"`)
			ctx.AbortWithStatus(http.StatusUnauthorized)
			return
		}

		pp.Log(logger.Info, "connection %v failed to authenticate: %v", httpp.RemoteAddr(ctx), err.Wrapped)

		// wait some seconds to delay brute force attacks
		<-time.After(auth.PauseAfterError)

		ctx.AbortWithStatus(http.StatusUnauthorized)
		return
	}
}
```
**File:** internal/core/core.go (L340-359)
```go
	if p.conf.PPROF &&
		p.pprof == nil {
		i := &pprof.PPROF{
			Address:        p.conf.PPROFAddress,
			Encryption:     p.conf.PPROFEncryption,
			ServerKey:      p.conf.PPROFServerKey,
			ServerCert:     p.conf.PPROFServerCert,
			AllowOrigin:    p.conf.PPROFAllowOrigin,
			TrustedProxies: p.conf.PPROFTrustedProxies,
			ReadTimeout:    p.conf.ReadTimeout,
			WriteTimeout:   p.conf.WriteTimeout,
			AuthManager:    p.authManager,
			Parent:         p,
		}
		err = i.Initialize()
		if err != nil {
			return err
		}
		p.pprof = i
	}
```
**File:** internal/core/core.go (L710-721)
```go
	closePPROF := newConf == nil ||
		newConf.PPROF != p.conf.PPROF ||
		newConf.PPROFAddress != p.conf.PPROFAddress ||
		newConf.PPROFEncryption != p.conf.PPROFEncryption ||
		newConf.PPROFServerKey != p.conf.PPROFServerKey ||
		newConf.PPROFServerCert != p.conf.PPROFServerCert ||
		newConf.PPROFAllowOrigin != p.conf.PPROFAllowOrigin ||
		!reflect.DeepEqual(newConf.PPROFTrustedProxies, p.conf.PPROFTrustedProxies) ||
		newConf.ReadTimeout != p.conf.ReadTimeout ||
		newConf.WriteTimeout != p.conf.WriteTimeout ||
		closeAuthManager ||
		closeLogger
```
**File:** internal/core/core.go (L976-979)
```go
	if closePPROF && p.pprof != nil {
		p.pprof.Close()
		p.pprof = nil
	}
```
**File:** mediamtx.yml (L188-208)
```yaml
# Global settings -> PPROF

# Enable pprof-compatible endpoint to monitor performances.
pprof: no
# Address of the pprof listener.
pprofAddress: :9999
# Enable TLS/HTTPS on the pprof server.
pprofEncryption: no
# Path to the server key. This is needed only when encryption is yes.
# This can be generated with:
# openssl genrsa -out server.key 2048
# openssl req -new -x509 -sha256 -key server.key -out server.crt -days 3650
pprofServerKey: server.key
# Path to the server certificate.
pprofServerCert: server.crt
# Value of the Access-Control-Allow-Origin header provided in every HTTP response.
pprofAllowOrigin: '*'
# List of IPs or CIDRs of proxies placed before the HTTP server.
# If the server receives a request from one of these entries, IP in logs
# will be taken from the X-Forwarded-For header.
pprofTrustedProxies: []
```
**File:** docs/2-usage/21-performance.md (L1-7)
```markdown
# Monitor performance

CPU and memory consumption can be monitored over time through an integrated performance monitor, that produces reports in a format compatible with [pprof](https://github.com/google/pprof), which is a tool included in any Go installation.

The performance monitor can be enabled by setting `pprof: yes` in the configuration.

Reports can be extracted and displayed by using the `go tool pprof` command.
```
**File:** docs/2-usage/21-performance.md (L9-13)
```markdown
Occupied memory can be analyzed by running:

```sh
go tool pprof -text http://localhost:9999/debug/pprof/heap
```
```
**File:** docs/2-usage/21-performance.md (L58-62)
```markdown
Consumed CPU can be analyzed by running:

```sh
go tool pprof -text http://localhost:9999/debug/pprof/profile?seconds=15
```
```
**File:** docs/2-usage/21-performance.md (L117-121)
```markdown
Active routines can be listed by running:

```sh
go tool pprof -text http://localhost:9999/debug/pprof/goroutine
```
```