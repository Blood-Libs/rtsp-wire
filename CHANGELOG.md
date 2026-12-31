# Changelog

All notable changes to `rtsp_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core protocol types & zero-alloc error taxonomy (`types.blood`):**
  - `@derive(Copy, Eq, Show)` `RtspError` covering start-line, version, method, URI, status-code,
    header-line, header-name, `Content-Length`, UTF-8, stream EOF, interleaved size limit, buffer
    capacity, and typed-header errors.
  - `Version` (`V1_0`, `V2_0`), all 12 standard RFC 2326 / RFC 7826 `Method` variants plus
    `Extension`, 52 `StatusCode` constants (`100..553`) with default reason phrases, and 58
    case-insensitive canonical `HeaderName` entries plus `Extension`.
  - Pure zero-allocation RFC 3629 UTF-8 validator, RFC 7826 `tchar` token checker, OWS/ASCII
    trimmers, overflow-checked decimal parsers, and `8HEX` SSRC parser.
- **Streaming zero-allocation parser (`parser.blood`):**
  - Incremental `parse_message` returning `ParseStatus.Complete | Incomplete { needed } | Invalid`,
    supporting leading `\r\n` keepalives, `Request`, `Response`, and interleaved binary `$`
    frames (`0x24 <ch:u8> <len:u16_be> <payload>`).
  - Cache-line-sized (`<= 64` B) `@derive(Copy)` `RequestView`, `ResponseView`, `DataView`,
    `MessageView`, `HeaderIter` (with `obs-fold` support + `unfold_header_value`), and
    `MessageStreamIter` (`next` and non-failing `next_status`).
  - Strict `Content-Length` enforcement accepting identical duplicates and rejecting invalid or
    conflicting duplicate values.
- **Zero-allocation typed header parsers (`headers.blood`):**
  - `CSeq`, `SessionView` (`id` + optional `;timeout=<u32>`), `TransportIter` & cache-line
    `TransportView` (RTP/AVP/AVPF/SAVP/SAVPF, TCP/UDP, unicast/multicast, `interleaved`,
    `client_port`, `server_port`, `port`, `ssrc`, `mode`, `destination`/`dest_addr`,
    `source`/`src_addr`, `ttl`, `layers`, `RTCP-mux`, `append`), `RangeView` (`npt`, `smpte`,
    `smpte-30-drop`, `smpte-25`, `clock` with calendar/leap-year checks), `RtpInfoIter` /
    `RtpInfoView` (RTSP 1.0 & 2.0), and `PublicIter`.
- **Canonical serializers (`writer.blood`):**
  - Reusable `RtspWriter` (`std.bytes.Bytes`) and zero-alloc `SliceRtspWriter` /
    `write_*_into_slice` helpers with automatic `Content-Length` computation and validation.
- **Verification suite (37 tests):**
  - Full method & status-code coverage, interleaved `$` framing (`0` B, `12` B, `1400` B, `65535` B),
    byte-by-byte incremental streaming across every byte boundary, `obs-fold` & UTF-8 edge cases,
    all typed headers, round-trip serializers, `@budget(max_heap_allocs: 0)` proofs across the
    complete pipeline, and `std.Tape` round-trip & zero-trap fuzz tests.
