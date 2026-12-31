# NOTICE

`rtsp_wire` (`Blood-Libs/rtsp-wire`) is an independent, clean-room pure Blood
implementation of the Real Time Streaming Protocol (RTSP 1.0 & RTSP 2.0) wire codec,
including zero-allocation streaming framing for text requests/responses and interleaved
binary `$` RTP/RTCP packets, zero-allocation typed header parsers, and canonical
serializers.

## Upstream Reference Studied

- **Project:** `rtsp-types` (GStreamer Rust RTSP types, parser, and serializer)
  - **Repository:** <https://github.com/sdroege/rtsp-types>
  - **Crate version studied:** `rtsp-types` `0.2.0` (crates.io checksum `033209952231eb086f69664a8adfe8758b2be3fa392109c03ff23c12fb0be5aa`)
  - **Commit SHA studied:** `08d171e165db082967786dd9e4d72402563e9660`
  - **Original Copyright:** Sebastian Dröge <sebastian@centricular.com>
  - **Original License:** `MIT`

## IETF Specifications Implemented

- **RFC 2326** — Real Time Streaming Protocol (RTSP 1.0), including Section 10.12
  Embedded (Interleaved) Binary Data (`$ <channel:u8> <len:u16_be> <payload>`),
  `ANNOUNCE`, `RECORD`, and RTSP 1.0 `Transport` / `RTP-Info` syntax.
- **RFC 7826** — Real-Time Streaming Protocol Version 2.0 (RTSP 2.0), including
  `PLAY_NOTIFY`, status codes `100..553`, canonical headers, `CSeq`, `Session`,
  `Transport`, `Range` (`npt`, `smpte`, `clock`), `RTP-Info`, `Public`, and
  Section 14 interleaved binary framing.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written to conform byte-for-byte with RFC 2326
and RFC 7826 and are licensed under the MIT License (see `LICENSE`).
