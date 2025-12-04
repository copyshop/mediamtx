# RTP流媒体接收和处理机制实现方案

## 1. 整体架构概述

RTP流媒体接收和处理主要包括以下几个关键组件：

1. **网络监听器**: 负责接收来自设备的RTP数据包
2. **RTP解析器**: 解析RTP包头和载荷
3. **PS解复用器**: 将PS流分解为基本流(视频/音频)
4. **流发布器**: 将解复用后的流发布到Monibuca系统中

## 2. 核心代码实现分析

### 2.1 RTP接收器实现

```go
type Receiver struct {
    task.Task
    *util.BufReader
    ListenAddr string
    net.Listener
    StreamMode   StreamMode
    RTPMouth     chan []byte
    SinglePort   io.ReadCloser
    rtpReader    *RTPPayloadReader // 保存 RTP 读取器引用
    ExpectedSSRC uint32            // 预期的SSRC（为0则不过滤）
    started      bool              // 标记是否已经启动过
}
```

### 2.2 PS接收器实现

```go
type PSReceiver struct {
    Receiver
    mpegps.MpegPsDemuxer
    firstVideoPts        uint64        // 第一个视频帧的 PTS（90kHz）
    currentVideoPts      uint64        // 当前视频帧的 PTS（90kHz）
    hasFirstPts          bool          // 是否已记录第一个 PTS
    lastPtsUpdate        time.Time     // 最后一次 PTS 更新的时间
    OnProgressUpdate     func()        // 进度更新回调（可选，导出供外部使用）
    lastProgressUpdate   time.Time     // 最后一次进度更新时间
    ProgressUpdatePeriod time.Duration // 进度更新周期（默认1秒，导出供外部配置）
}
```

### 2.3 RTP读取器实现

```go
type IRTPReader interface {
    Read(packet *rtp.Packet) (err error)
}

type RTPUDPReader struct {
    io.Reader
    RTPReorder[*rtp.Packet]
}

type RTPTCPReader struct {
    *util.BufReader
    buffer util.Buffer
}

type RTPPayloadReader struct {
    IRTPReader
    rtp.Packet
    SSRC   uint32 // RTP SSRC
    buffer gomem.MemoryReader
}
```

## 3. 详细实现方案

### 3.1 网络监听和连接建立

```go
func (p *Receiver) Start() (err error) {
    // 如果已经启动过，直接返回
    if p.started {
        return nil
    }
    p.started = true

    var rtpReader *RTPPayloadReader
    switch p.StreamMode {
    case StreamModeTCPActive:
        // TCP主动模式不需要监听，直接返回
        addr := p.ListenAddr
        if !strings.Contains(addr, ":") {
            addr = ":" + addr
        }
        var conn net.Conn
        conn, err = net.Dial("tcp", addr)
        if err != nil {
            return err
        }
        p.OnStop(conn.Close)
        rtpReader = NewRTPPayloadReader(NewRTPTCPReader(conn))
        p.rtpReader = rtpReader
        p.BufReader = util.NewBufReader(rtpReader)
    case StreamModeTCPPassive:
        var conn io.ReadCloser
        if p.SinglePort == nil {
            p.Listener, err = net.Listen("tcp4", p.ListenAddr)
            if err != nil {
                return errors.New("start listen,err" + err.Error())
            }
            p.OnStop(p.Listener.Close)
            return
        } else {
            conn = p.SinglePort
        }
        p.OnStop(conn.Close)
        rtpReader = NewRTPPayloadReader(NewRTPTCPReader(conn))
        p.rtpReader = rtpReader
        p.BufReader = util.NewBufReader(rtpReader)
    case StreamModeUDP:
        var conn io.ReadCloser
        if p.SinglePort == nil {
            var udpAddr *net.UDPAddr
            udpAddr, err = net.ResolveUDPAddr("udp4", p.ListenAddr)
            if err != nil {
                return
            }
            conn, err = net.ListenUDP("udp4", udpAddr)
            if err != nil {
                return
            }
        } else {
            conn = p.SinglePort
        }
        p.OnStop(conn.Close)
        rtpReader = NewRTPPayloadReader(NewRTPUDPReader(conn))
        p.rtpReader = rtpReader
        p.BufReader = util.NewBufReader(rtpReader)
    default:
        return fmt.Errorf("unknown StreamMode: %s", p.StreamMode)
    }
    p.Using(rtpReader, p.BufReader)
    return
}
```

### 3.2 RTP包读取实现

```go
func (r *RTPUDPReader) Read(packet *rtp.Packet) error {
    var ordered *rtp.Packet
    for ordered == nil {
        ordered = r.Pop()
        if ordered != nil {
            break
        }
        var buf [ReceiveMTU]byte
        var pack rtp.Packet
        n, err := r.Reader.Read(buf[:])
        if err != nil {
            return err
        }
        err = pack.Unmarshal(buf[:n])
        if err != nil {
            return err
        }
        ordered = r.Push(pack.SequenceNumber, &pack)
    }
    *packet = *ordered
    return nil
}

func (r *RTPTCPReader) Read(packet *rtp.Packet) (err error) {
    var rtplen uint32
    rtplen, err = r.ReadBE32(2)
    if err != nil {
        return
    }
    var mem gomem.Memory
    mem, err = r.ReadBytes(int(rtplen))
    if err != nil {
        return
    }
    mr := mem.NewReader()
    var b0, b1 byte
    mr.ReadByteTo(&b0, &b1)
    if b0>>6 != 2 || b0&0x0f > 15 || b1&0x7f > 127 {
        // TODO:
        panic(fmt.Errorf("invalid rtp packet: %x", r.buffer[:2]))
    } else {
        r.buffer.Relloc(int(rtplen))
        mem.CopyTo(r.buffer)
        err = packet.Unmarshal(r.buffer)
    }
    return
}
```

### 3.3 PS流解复用处理

```go
func (p *PSReceiver) Run() error {
    err := p.Receiver.Run()
    if err != nil {
        return err
    }

    p.MpegPsDemuxer.Allocator = gomem.NewScalableMemoryAllocator(1 << gomem.MinPowerOf2)
    p.Using(p.MpegPsDemuxer.Allocator)
    return p.MpegPsDemuxer.Feed(p.BufReader)
}

// MpegPsDemuxer中的关键处理函数
func (demuxer *MpegPsDemuxer) Feed(reader io.Reader) error {
    buffer := make([]byte, 188) // TS packet size
    for {
        _, err := io.ReadFull(reader, buffer)
        if err != nil {
            if err == io.EOF {
                return nil
            }
            return err
        }
        
        // 解析PS包
        err = demuxer.parsePSPacket(buffer)
        if err != nil {
            return err
        }
    }
}
```

### 3.4 流发布机制

```go
func (p *PSReceiver) Start() error {
    err := p.Receiver.Start()
    if err == nil {
        p.Using(p.Publisher)
        // 设置 PTS 更新回调到 MpegPsDemuxer
        p.MpegPsDemuxer.OnVideoPtsUpdate = p.UpdateVideoPts
        // 默认进度更新周期为1秒
        if p.ProgressUpdatePeriod == 0 {
            p.ProgressUpdatePeriod = time.Second
        }
    }
    return err
}
```

## 4. 单端口与多端口模式

### 4.1 单端口模式实现

```go
type SinglePortReader struct {
    SSRC     uint32
    conn     io.ReadCloser
    buffered util.Buffer
    Mouth    chan []byte
    Context  context.Context
}

func (s *SinglePortReader) Read(buf []byte) (n int, err error) {
    if s.buffered.Len() > 0 {
        return s.buffered.Read(buf)
    }
    if s.conn != nil {
        return s.conn.Read(buf)
    }
    // 添加对 Context 的检查，如果上下文已取消则返回 EOF
    select {
    case s.buffered = <-s.Mouth:
        return s.Read(buf)
    case <-s.Context.Done():
        return 0, s.Context.Err()
    }
}
```

### 4.2 UDP单端口监听器

```go
type SinglePortUDP struct {
    task.Task
    Port uint16
    conn *net.UDPConn
    *util.Collection[uint32, *SinglePortReader]
}

func (s *SinglePortUDP) Go() (err error) {
    buffer := make([]byte, 2048) // 足够大的缓冲区来接收UDP包
    for {
        n, _, err := s.conn.ReadFromUDP(buffer)
        if err != nil {
            return err
        }

        var packet rtp.Packet
        err = packet.Unmarshal(buffer[:n])
        if err != nil {
            continue // 忽略无法解析的包
        }

        r, _ := s.LoadOrStore(&SinglePortReader{
            SSRC:  packet.SSRC,
            Mouth: make(chan []byte, 100),
        })

        // 创建一个新的缓冲区，包含当前接收到的数据
        packetBytes := make([]byte, n)
        copy(packetBytes, buffer[:n])
        select {
        case r.Mouth <- packetBytes:
        default:
            // 如果通道已满，则忽略该包
        }
    }
}
```

## 5. 错误处理和资源管理

### 5.1 连接清理

```go
func (f *Forwarder) cleanup() {
    // 先关闭连接
    if f.source != nil {
        f.source.Close()
    }
    if f.target != nil {
        f.target.Close()
    }

    // 再关闭listener（重要！释放端口）
    if f.sourceListener != nil {
        f.sourceListener.Close()
        f.sourceListener = nil
    }
    if f.targetListener != nil {
        f.targetListener.Close()
        f.targetListener = nil
    }
}
```

### 5.2 SSRC过滤

```go
// 检查源SSRC过滤
if p.config.Source.SSRC != 0 && packet.SSRC != p.config.Source.SSRC {
    continue
}
```

## 6. 性能优化措施

### 6.1 内存复用

```go
type rtpWriter struct {
    writer     io.Writer
    mode       StreamMode
    header     []byte
    sendBuffer util.Buffer // 可复用的发送缓冲区
}

// WritePacket 写入RTP包
func (w *rtpWriter) WritePacket(packet *rtp.Packet) error {
    // 复用sendBuffer，避免重复创建
    w.sendBuffer.Reset()
    w.sendBuffer.Malloc(packet.MarshalSize())
    _, err := packet.MarshalTo(w.sendBuffer)
    if err != nil {
        return fmt.Errorf("marshal RTP packet failed: %v", err)
    }

    return w.WriteRaw(w.sendBuffer)
}
```

### 6.2 RTP包重组

```go
// processFragmentedPacket 处理分片包
func (p *RTPProcessor) processFragmentedPacket(packet *rtp.Packet, sequenceNumber uint16) error {
    maxPayloadSize := 1460 - 12 // RTP头通常是12字节
    payload := packet.Payload

    // 标记第一个包
    marker := packet.Marker
    packet.Marker = false

    for i := 0; i < len(payload); i += int(maxPayloadSize) {
        end := i + int(maxPayloadSize)
        if end > len(payload) {
            end = len(payload)
            // 最后一个分片，恢复原始标记
            packet.Marker = marker
        }

        // 创建包含分片的新包
        fragmentPacket := *packet
        if p.config.Target.SSRC != 0 {
            fragmentPacket.SSRC = p.config.Target.SSRC
        }
        fragmentPacket.SequenceNumber = sequenceNumber
        sequenceNumber++
        fragmentPacket.Payload = payload[i:end]

        err := p.writer.WritePacket(&fragmentPacket)
        if err != nil {
            return fmt.Errorf("write RTP fragment failed: %v", err)
        }
    }

    return nil
}
```

## 7. 总结

该实现方案具有以下特点：

1. **多模式支持**: 支持UDP、TCP主动和TCP被动三种传输模式
2. **灵活部署**: 支持单端口和多端口模式，适应不同网络环境
3. **高效处理**: 采用内存复用和缓冲区优化技术提高性能
4. **错误处理**: 完善的错误处理和资源清理机制
5. **扩展性好**: 模块化设计便于功能扩展和维护

这套实现方案能够有效处理GB28181设备发送的RTP/PS流媒体数据，并将其转换为Monibuca系统内部可处理的格式，为后续的流媒体分发提供了可靠的基础。