我需要查找Monibuca中与RTP数据包处理相关的代码，特别是相机设备推送RTP数据包后如何解析并发送给流媒体播放的过程。
        
            
toolName: search_codebase
            
status: success
          
query: RTP数据包解析和处理流程，包括从相机推送到流媒体播放的完整链路
          
我需要查看RTP插件的核心代码，特别是RTP包的解析和处理部分，以及它如何与流媒体播放连接起来。先查看index.go文件。
        
            
toolName: view_files
            
status: success
          
            
filePath: d:\GoWorkspace\monibuca\plugin\rtp\index.go
          
我需要查看RTP包解析的核心代码，特别是PSReceiver的实现，因为它看起来是处理RTP数据包并转换为流媒体的关键组件。
        
            
toolName: search_by_regex
            
status: success
          
query: type PSReceiver struct
          
我需要查看PSReceiver的完整实现，这是RTP数据包解析和处理的核心组件。
        
            
toolName: view_files
            
status: success
          
            
filePath: d:\GoWorkspace\monibuca\plugin\rtp\pkg\transceiver.go
          
我需要查看RTPPayloadReader的实现，它是RTP数据包解析的核心组件，负责将RTP包转换为实际的媒体数据。
        
            
toolName: search_by_regex
            
status: success
          
query: type RTPPayloadReader struct
          
我需要查看RTPPayloadReader的完整实现，它是RTP数据包解析的核心组件，负责将RTP包转换为实际的媒体数据。
        
            
toolName: view_files
            
status: success
          
            
filePath: d:\GoWorkspace\monibuca\plugin\rtp\pkg\reader.go
          
我需要查看PS格式的解复用实现，这是将RTP负载转换为音视频帧的关键步骤。
        
            
toolName: search_codebase
            
status: success
          
query: MpegPsDemuxer的实现，包括如何将RTP负载解析为音视频帧
          
我需要查看PS格式的解复用实现，这是将RTP负载转换为音视频帧的关键步骤。
        
            
toolName: view_files
            
status: success
          
            
filePath: d:\GoWorkspace\monibuca\pkg\format\ps
          
我需要列出PS格式目录的内容，然后逐个查看相关文件。
        
            
toolName: view_folder
            
status: success
          
d:\GoWorkspace\monibuca\pkg\format\ps
          
我需要查看MpegPsDemuxer的实现，这是将RTP负载解析为音视频帧的关键组件。
        
            
toolName: view_files
            
status: success
          
            
filePath: d:\GoWorkspace\monibuca\pkg\format\ps\mpegps.go
          
现在我已经收集了足够的信息来理解整个流程。让我整理一下从相机设备推送RTP数据包到网页播放的详细过程，并提供代码解释。# RTP数据包解析与流媒体播放流程详解

## 1. RTP数据包接收阶段

### 传输模式支持
Monibuca支持多种RTP传输模式，根据不同的网络环境和设备能力选择合适的传输方式：

```go
// 数据流传输模式
const (
    StreamModeUDP        StreamMode = "UDP"        // UDP传输
    StreamModeTCPActive  StreamMode = "TCP-ACTIVE"  // TCP主动模式
    StreamModeTCPPassive StreamMode = "TCP-PASSIVE" // TCP被动模式
    StreamModeManual     StreamMode = "MANUAL"      // 手动模式
)
```

### TCP模式接收实现
```go
func (r *RTPTCPReader) Read(packet *rtp.Packet) (err error) {
    var rtplen uint32
    var b0, b1 byte
    rtplen, err = r.ReadBE32(2) // 读取RTP包长度
    if err != nil {
        return
    }
    var mem gomem.Memory
    mem, err = r.ReadBytes(int(rtplen)) // 读取完整RTP包数据
    if err != nil {
        return
    }
    mr := mem.NewReader()
    mr.ReadByteTo(&b0, &b1)
    if b0>>6 != 2 || b0&0x0f > 15 || b1&0x7f > 127 {
        // 无效RTP包处理
        panic(fmt.Errorf("invalid rtp packet: %x", r.buffer[:2]))
    } else {
        r.buffer.Relloc(int(rtplen))
        mem.CopyTo(r.buffer)
        err = packet.Unmarshal(r.buffer) // 解析RTP包结构
    }
    return
}
```

### UDP模式接收实现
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
        ordered = r.Push(pack.SequenceNumber, &pack) // 处理RTP包序列号重排
    }
    *packet = *ordered
    return nil
}
```

## 2. RTP负载提取阶段

### RTPPayloadReader实现
```go
func (r *RTPPayloadReader) Read(buf []byte) (n int, err error) {
    // 如果缓冲区中有数据，先读取缓冲区中的数据
    if r.buffer.Length > 0 {
        n, _ = r.buffer.Read(buf)
        return n, nil
    }

    // 读取新的RTP包
    for {
        lastSeq := r.SequenceNumber
        err = r.IRTPReader.Read(&r.Packet) // 读取完整RTP包
        if err != nil {
            err = errors.Join(err, fmt.Errorf("failed to read RTP packet"))
            return
        }

        // 检查SSRC是否匹配
        if r.SSRC != 0 && r.SSRC != r.Packet.SSRC {
            continue
        }

        // 检查序列号是否连续
        if lastSeq == 0 || r.SequenceNumber == lastSeq+1 {
            // 序列号连续，处理当前包的数据
            if lbuf, lpayload := len(buf), len(r.Payload); lbuf >= lpayload {
                copy(buf, r.Payload) // 复制RTP负载数据
                n += lpayload
                // 缓冲区足够大，继续读取下一个包
                if lbuf > lpayload {
                    var nextn int
                    nextn, err = r.Read(buf[lpayload:])
                    if err != nil && err != io.EOF {
                        return n, err
                    }
                    n += nextn
                }
                return
            } else {
                // 缓冲区不够大，只复制部分数据
                n += lbuf
                copy(buf, r.Payload[:lbuf])
                r.buffer.PushOne(r.Payload[lbuf:]) // 剩余数据放入缓冲区
                r.buffer.Length = lpayload - lbuf
                return
            }
        }
    }
}
```

## 3. PS流解复用阶段

### MpegPsDemuxer核心实现
```go
func (s *MpegPsDemuxer) Feed(reader *util.BufReader) (err error) {
    var payload gomem.Memory
    var pesHeader mpegts.MpegPESHeader
    var lastVideoPts, lastAudioPts uint64
    var annexbReader pkg.AnnexBReader
    for {
        code, err := reader.ReadBE32(4) // 读取起始码
        if err != nil {
            return err
        }
        switch code {
        case StartCodePS: // PS包头
            // 解析PS包头
        case StartCodeVideo: // 视频流
            payload, err = s.ReadPayload(reader) // 读取视频负载
            if err != nil {
                return err
            }
            // 处理视频PES包
            pesHeader, err = mpegts.ReadPESHeader(...) // 解析PES头
            // 设置时间戳
            pes.SetDTS(time.Duration(pesHeader.Dts))
            pes.SetPTS(time.Duration(pesHeader.Pts))
            // 解析AnnexB格式视频数据
            _, err = pes.Parse(&annexbReader)
        case StartCodeAudio: // 音频流
            // 音频处理类似视频
        case StartCodeMAP: // 程序流映射
            payload, err = s.ReadPayload(reader)
            err = s.decProgramStreamMap(payload) // 解析流映射信息
        default:
            // 跳过其他类型数据
        }
    }
}
```

### 程序流映射解析
```go
func (s *MpegPsDemuxer) decProgramStreamMap(psm gomem.Memory) (err error) {
    // 解析流类型映射
    for programStreamMapLen > 0 {
        streamType, err = reader.ReadByte()     // 流类型
        elementaryStreamID, err = reader.ReadByte() // 流ID
        if elementaryStreamID >= 0xe0 && elementaryStreamID <= 0xef {
            s.stVideo = streamType // 视频流类型
        } else if elementaryStreamID >= 0xc0 && elementaryStreamID <= 0xdf {
            s.stAudio = streamType // 音频流类型
        }
        // 跳过流信息长度
        programStreamMapLen -= 4 + elementaryStreamInfoLength
    }
    return nil
}
```

## 4. 音视频帧处理与发布阶段

### 视频帧处理
```go
// 视频帧处理核心逻辑
pesHeader, err = mpegts.ReadPESHeader(&io.LimitedReader{R: &reader, N: int64(payload.Size)})
// 设置时间戳
pes.SetDTS(time.Duration(pesHeader.Dts))
pes.SetPTS(time.Duration(pesHeader.Pts))
// 解析AnnexB格式视频数据
annexb := s.Allocator.Malloc(reader.Length)
reader.Read(annexb)
annexbReader.AppendBuffer(annexb)
_, err = pes.Parse(&annexbReader)
```

### 音频帧处理
```go
// 音频帧处理核心逻辑
pesHeader, err = mpegts.ReadPESHeader(&io.LimitedReader{R: &reader, N: int64(payload.Size)})
// 设置时间戳
pes.SetDTS(time.Duration(pesHeader.Pts))
pes.SetPTS(time.Duration(pesHeader.Pts))
// 复制音频数据
reader.Range(func(buf []byte) {
    copy(pes.NextN(len(buf)), buf)
})
```

## 5. 流媒体播放阶段

### WebRTC播放示例
```javascript
// 创建PeerConnection
const pc = new RTCPeerConnection();

// 监听远程轨道
pc.ontrack = (event) => {
  if (event.streams.length > 0) {
    videoElement.srcObject = event.streams[0];
    videoElement.play();
  }
};

// 添加接收器
pc.addTransceiver('video', { direction: 'recvonly' });

// 创建Offer
const offer = await pc.createOffer();
await pc.setLocalDescription(offer);

// 发送Offer到服务器
const response = await fetch('/webrtc/play/live/test', {
  method: 'POST',
  headers: { 'Content-Type': 'application/sdp' },
  body: offer.sdp
});

// 接收Answer
const answerSdp = await response.text();
await pc.setRemoteDescription(
  new RTCSessionDescription({ type: 'answer', sdp: answerSdp })
);
```

## 6. 完整流程总结

1. **RTP数据包接收**：根据传输模式（UDP/TCP）接收相机推送的RTP数据包
2. **RTP包解析**：解析RTP包头信息，处理序列号重排和SSRC过滤
3. **负载提取**：从RTP包中提取实际的媒体数据负载
4. **PS流解复用**：将PS流解析为音视频PES包
5. **音视频帧处理**：解析音视频帧数据，提取时间戳信息
6. **流媒体发布**：将处理后的音视频帧发布到流媒体服务器
7. **客户端播放**：客户端通过流媒体协议（如WebRTC、RTMP等）请求播放，服务器将音视频帧发送给客户端

## 关键技术点

1. **RTP包序列号重排**：确保音视频数据的顺序正确性
2. **时间戳处理**：维护音视频同步，确保播放流畅
3. **内存管理**：使用高效的内存池和分配器，减少内存开销
4. **多协议支持**：支持多种流媒体协议，满足不同场景需求
5. **错误处理**：完善的错误处理机制，确保系统稳定性

通过以上完整流程，Monibuca实现了从相机设备推送RTP数据包到网页播放的端到端解决方案，为用户提供高质量、低延迟的流媒体服务。