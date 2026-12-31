# `rtsp_wire` — Pure Blood Zero-Alloc RTSP 1.0 & 2.0 Wire Codec

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/rtsp-wire@v0.1.0 --name rtsp_wire` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Compact, clean-room, zero-allocation streaming wire codec for **RTSP 1.0 (RFC 2326)** and
**RTSP 2.0 (RFC 7826)** in pure **Blood `v0.0.26`** — designed for IP cameras, ONVIF NVR
pipelines, GStreamer/FFmpeg bridges, and WebRTC-to-RTSP gateways.

Implemented specifications & features:

- **Incremental Streaming Framing (`parser.blood`):** `parse_message` (`Complete` | `Incomplete` with exact `needed` byte hint | `Invalid`) and `MessageStreamIter` consuming mixed text `Request`, `Response`, and interleaved binary `$` frames (`0x24 <ch:u8> <len:u16_be> <payload>`, RFC 2326 §10.12 / RFC 7826 §14) in **0 heap allocations**.
- **Full RTSP 1.0 & 2.0 Protocol Surface (`types.blood`):**
  - `Version` (`V1_0`, `V2_0`)
  - All 12 standard methods (`DESCRIBE`, `ANNOUNCE`, `GET_PARAMETER`, `OPTIONS`, `PAUSE`, `PLAY`, `PLAY_NOTIFY`, `RECORD`, `REDIRECT`, `SETUP`, `SET_PARAMETER`, `TEARDOWN`) + `Extension`
  - Full `StatusCode` registry (`100`–`553` with canonical reason phrases and class helpers)
  - 58 canonical case-insensitive `HeaderName` entries + `Extension` and RFC 7826 §5.2 list-header metadata
- **Zero-Alloc Typed Header Parsers (`headers.blood`):**
  - `CSeq` (`u32`)
  - `SessionView` (`id: [u8]`, `timeout: Option<u32>`)
  - `TransportIter` & cache-line-sized `TransportView` (`RTP/AVP[/TCP|/UDP]`, `AVPF`, `SAVP`, `SAVPF`, `unicast`/`multicast`, `interleaved`, `client_port`, `server_port`, `port`, `ssrc`, `mode`, `destination`/`dest_addr`, `source`/`src_addr`, `ttl`, `layers`, `RTCP-mux`, `append`)
  - `RangeView` (`npt`, `smpte`, `smpte-30-drop`, `smpte-25`, `clock` with calendar + leap-year validation, plus optional `;time=...`)
  - `RtpInfoIter` & `RtpInfoView` (RTSP 1.0 `url=...;seq=...;rtptime=...` and RTSP 2.0 `url="..." ssrc=...:...`)
  - `PublicIter` (`Public` / `Allow` method lists)
- **Canonical Serializers (`writer.blood`):**
  - Reusable `RtspWriter` over `std.bytes.Bytes` with automatic `Content-Length` insertion and mismatch checking
  - Zero-alloc `SliceRtspWriter`, `write_data_into_slice`, `write_request_view_into_slice`, `write_response_view_into_slice`, and `write_message_view_into_slice` writing directly into caller-owned `mut [u8]`
- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O — compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Cache-Line-Sized Views (`<= 64` B):** `RequestView`, `ResponseView`, `DataView`, `MessageView`, `HeaderIter`, `MessageStreamIter`, and `TransportView` are all `@derive(Copy)` with **0 heap allocations** proven by `@budget(max_heap_allocs: 0)` tests.

## Installation

Add `rtsp_wire` to your `package.blood`:

```blood
Package {
    name: "my_rtsp_gateway"
    src: "."
    deps: [
        Dep { name: "rtsp_wire", git: "https://github.com/Blood-Libs/rtsp-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Mixed TCP Stream Parsing (Requests, Responses & Interleaved `$` RTP/RTCP)

```blood
let stream: rtsp_wire.MessageStreamIter = rtsp_wire.MessageStreamIter.new(tcp_buf)
loop {
    let .Some(msg) = stream.next()? else { break }
    match msg {
        .Request(req) => {
            let m: rtsp_wire.Method = req.method
            let uri: [u8] = req.uri()
            let _ = req.cseq()?
            let hit: rtsp_wire.HeaderIter = req.headers()
            loop {
                let .Some(h) = hit.next() else { break }
                let _ = (h.kind(), h.name, h.value)
            }
        },
        .Response(resp) => {
            let code: rtsp_wire.StatusCode = resp.status
            let sdp: [u8] = resp.body()
            let _ = (code, sdp, resp.session()?)
        },
        .Data(pkt) => {
            // Interleaved RTP (even channel) / RTCP (odd channel)
            let _ = (pkt.channel_id, pkt.payload)
        },
    }
}
```

### Zero-Alloc Typed Header Parsing

```blood
let sess: rtsp_wire.SessionView = rtsp_wire.SessionView.parse("98765432;timeout=60")?
let range: rtsp_wire.RangeView = rtsp_wire.RangeView.parse("npt=0.000-120.500")?

let tit: rtsp_wire.TransportIter = rtsp_wire.TransportIter.new(
    "RTP/AVP/TCP;unicast;interleaved=0-1;ssrc=DEADBEEF;mode=\"PLAY\""
)
let .Some(tv) = tit.next()? else { return }
let _ = (sess.id, sess.timeout, range, tv.interleaved(), tv.ssrc())
```

### Canonical Serialization (`RtspWriter` & Zero-Alloc `SliceRtspWriter`)

```blood
let w: rtsp_wire.RtspWriter = rtsp_wire.RtspWriter.new()
w.begin_request(.Describe, "rtsp://cam01.local:554/live/main", .V1_0)?
w.header(.Accept, "application/sdp")?
w.header_cseq(2u32)
w.finish_empty()?

// Interleaved RTP frame on channel 0
w.write_data(0u8, rtp_packet)?
let wire: [u8] = w.as_bytes()
```

## Module Overview

| File | Responsibility |
|---|---|
| `types.blood` | `RtspError`, `Version`, `Method`, `StatusCode` (`100..553`), 58 canonical `HeaderName`s, zero-alloc ASCII/token/UTF-8/decimal/hex helpers |
| `headers.blood` | Zero-alloc typed header parsers: `CSeq`, `SessionView`, `TransportIter` / `TransportView`, `RangeView` (`npt`/`smpte`/`clock`), `RtpInfoIter` / `RtpInfoView`, `PublicIter` |
| `parser.blood` | Streaming incremental `parse_message` (`ParseStatus`), cache-line `@derive(Copy)` `MessageView` / `RequestView` / `ResponseView` / `DataView`, `HeaderIter`, `unfold_header_value`, `MessageStreamIter` |
| `writer.blood` | Reusable `RtspWriter`, zero-alloc `SliceRtspWriter`, `write_data_into_slice`, `write_*_view_into_slice` with automatic `Content-Length` |

## Feature Parity vs Upstream (`sdroege/rtsp-types` `0.2.0`)

| Feature | Status | Notes |
|---|---|---|
| RTSP 1.0 (`RFC 2326`) & RTSP 2.0 (`RFC 7826`) version parsing | Full | Rejects unsupported versions (`RTSP/1.3`, `RTSP/3.0`, `HTTP/1.1`) |
| All 12 standard methods + `Extension` | Full | `DESCRIBE`, `ANNOUNCE`, `GET_PARAMETER`, `OPTIONS`, `PAUSE`, `PLAY`, `PLAY_NOTIFY`, `RECORD`, `REDIRECT`, `SETUP`, `SET_PARAMETER`, `TEARDOWN` |
| Status codes `100..553` + default reason phrases | Full | Covers all 48 `rtsp-types` variants plus RFC 2326 `201`, `250`, `300`, `411` |
| Interleaved binary `$` framing (`0..=65535` B) | Full | Exact `needed` byte hint on `Incomplete` |
| `obs-fold` multiline headers, OWS trimming, UTF-8 validation | Full | Zero-alloc `HeaderIter` + `unfold_header_value` |
| Strict `Content-Length` parsing & conflicting-duplicate rejection | Full | Identical duplicates accepted; conflicting or non-decimal rejected |
| Typed headers (`CSeq`, `Session`, `Transport`, `Range`, `RTP-Info`, `Public`) | Full | Zero-allocation `@derive(Copy)` views & iterators |
| Canonical serializer + zero-alloc slice re-encoder | Full | Automatic `Content-Length`, `DataTooLarge` / `ContentLengthMismatch` checks |

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
