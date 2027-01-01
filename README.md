# `bacnet_wire` — Pure Blood Zero-Alloc ASHRAE 135 BACnet Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/bacnet-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/bacnet-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/bacnet-wire@v0.1.0 --name bacnet_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/bacnet-wire/](https://blood-libs.github.io/bacnet-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.282 ms | 0.485 ms | **Blood 1.72× faster** |
| WASM32 `Oz` gz | 8.1 KiB | 31.2 KiB | -74% |
| Native ELF / RSS | 166.0 KiB / 1888 KiB | 356.0 KiB / 2384 KiB | -53% ELF |
| LLVM Tests | 44/44 passed (1.25s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **ASHRAE Standard 135 BACnet** building automation / HVAC / BMS
binary wire protocol codec in pure **Blood `v0.0.26`**, interoperable byte-for-byte with
`bacnet-rs 0.4.0` and compliant BACnet/IP controllers, BBMDs, routers, and BMS gateways.

Core capabilities:

- **BVLC / BACnet-IP Layer (`bvlc.blood`, Annex J):**
  - Strict `0x81` type validation, all 13 BVLC function codes (`Result`,
    `WriteBroadcastDistributionTable`, `ReadBroadcastDistributionTable`,
    `ReadBroadcastDistributionTableAck`, `ForwardedNpdu`, `RegisterForeignDevice`,
    `ReadForeignDeviceTable`, `ReadForeignDeviceTableAck`, `DeleteForeignDeviceTableEntry`,
    `DistributeBroadcastToNetwork`, `OriginalUnicastNpdu`, `OriginalBroadcastNpdu`,
    `SecureBvll`).
  - Zero-allocation `BvlcFrameView`, `BvlcStreamIter`, `BvlcOriginAddr`, `BdtEntry`, and
    `FdtEntry` views.
- **NPDU Network Layer (`npdu.blood`, Clause 6):**
  - Protocol version `0x01`, `NpduControl` bit flags (`is_network_msg`, `has_dest`, `has_src`,
    `expecting_reply`, 2-bit `priority`, strict reserved-bit validation `0x50 == 0`).
  - Full routing fields (`DNET`/`DLEN`/`DADR`, `SNET`/`SLEN`/`SADR`, `HopCount`) and Network
    Layer Message views (`Who-Is-Router-To-Network`, `I-Am-Router-To-Network`,
    `I-Could-Be-Router-To-Network`, `Reject-Message-To-Network`, `Router-Busy-To-Network`,
    `Router-Available-To-Network`, `Initialize-Routing-Table` + Ack,
    `Establish/Disconnect-Connection-To-Network`, `What-Is-Network-Number`,
    `Network-Number-Is`, plus vendor-proprietary `0x80..=0xFF` with 16-bit Vendor ID).
- **APDU Application Layer (`apdu.blood`, Clause 20.1):**
  - All 8 BACnet PDU types: `ConfirmedRequest`, `UnconfirmedRequest`, `SimpleAck`,
    `ComplexAck`, `SegmentAck`, `Error`, `Reject`, `Abort`.
  - Complete segmentation header fields (`segmented`, `more_follows`,
    `segmented_response_accepted`, `MaxSegments`, `MaxApduSize`, `invoke_id`,
    `sequence_number`, `proposed_window_size`), Confirmed/Unconfirmed service choices,
    standard and `[0]`-wrapped Error class/code decoding, Reject reasons, and Abort reasons.
- **ASN.1 BACnet Application & Context Tag Engine (`encoding.blood`, Clause 20.2):**
  - Full tag framing: tag numbers `0..=254` (extended tag `0x0F`, rejecting reserved `0xFF`),
    extended lengths (`5..=253`, 16-bit `254`, 32-bit `255`), opening (`6`) and closing (`7`)
    constructed tags with depth-tracked body scanning (`MAX_TAG_DEPTH = 32`).
  - All 13 primitive BACnet datatypes: `Null`, `Boolean` (App LVT & Context 1-octet),
    `Unsigned` (`u32`/`u64` minimal big-endian), `Signed` (`i32`/`i64` minimal two's
    complement), `Real` (IEEE 754 f32), `Double` (IEEE 754 f64), `OctetString`,
    `CharacterString` (UTF-8, ISO-8859-1, UCS-2 BE with surrogate pairs, UCS-4 BE, DBCS,
    JIS X 0208), `BitString`, `Enumerated`, `Date` (`1900..=2154` + `255` wildcard), `Time`,
    and `ObjectIdentifier` (`10-bit type`, `22-bit instance`).
  - Zero-allocation `BacnetTagIter` and `BacnetValueIter` proven under
    `@budget(max_heap_allocs: 0)`.
- **Core Services & Zero-Alloc Writers (`service.blood`, `writer.blood`):**
  - Zero-allocation views and iterators for `Who-Is`, `I-Am`, `ReadProperty` (Req & Ack),
    `WriteProperty` (Req), `ReadPropertyMultiple` (Req & Ack with per-property `[5]` errors),
    `COVNotification` (Confirmed & Unconfirmed), `SubscribeCOV`, and `TimeSynchronization`.
  - Canonical zero-allocation `SliceBacnetWriter` (directly into `mut [u8]`) and growable
    `BacnetWriter` (`std.bytes.Bytes`) with automatic 16-bit Big-Endian BVLC length
    backpatching and bit-for-bit round-trip parity.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only), zero I/O — compiles identically to native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` with **0 host imports**.
- **Zero lint findings:** Passes `blood check`, `blood test --engine vm` (44 test suites
  including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap
  fuzzing), and `blood lint` with `0 lint findings` and zero suppressions.

## Installation

Add `bacnet_wire` to your `package.blood`:

```blood
Package {
    name: "my_bms_gateway"
    src: "."
    deps: [
        Dep { name: "bacnet_wire", git: "https://github.com/Blood-Libs/bacnet-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Layered Decode (`BVLC -> NPDU -> APDU -> Service -> ASN.1`, `0` Heap Allocs)

```blood
let frame: bacnet_wire.BvlcFrameView = bacnet_wire.BvlcFrameView.parse(wire_bytes)?
if frame.npdu_bytes() is .Some(npdu_raw) {
    let npdu: bacnet_wire.NpduView = bacnet_wire.NpduView.parse(npdu_raw)?
    if npdu.apdu_bytes() is .Some(apdu_raw) {
        let apdu: bacnet_wire.ApduView = bacnet_wire.ApduView.parse(apdu_raw)?
        if apdu is .ComplexAck { service_choice, service_data, .. } {
            if service_choice == bacnet_wire.CONFIRMED_READ_PROPERTY {
                let ack: bacnet_wire.ReadPropertyAckView = bacnet_wire.ReadPropertyAckView.parse(service_data)?
                let vals: bacnet_wire.BacnetValueIter = ack.values()
                loop {
                    let .Some(v) = vals.next()? else { break }
                    match v {
                        .Real { bits } => { let _ = std.f32.from_bits(bits) },
                        .CharacterString { value } => { let _ = value.data.len() },
                        _ => {},
                    }
                }
            }
        }
    }
}
```

### Zero-Alloc Encoding with `SliceBacnetWriter`

```blood
let buf: [u8; 128] = [0u8; 128]
let w: bacnet_wire.SliceBacnetWriter = bacnet_wire.SliceBacnetWriter.new()
let mark: u64 = w.begin_bvlc(mut buf, .OriginalUnicastNpdu)?
w.write_npdu_local(mut buf, true, bacnet_wire.NPDU_PRIORITY_NORMAL)?
w.write_apdu_confirmed_request_header(
    mut buf,
    bacnet_wire.ConfirmedReqFlags.unsegmented(true),
    .Sixteen,
    .Up1476,
    1u8,
    .None,
    .None,
    bacnet_wire.CONFIRMED_READ_PROPERTY,
)?
let ai1: bacnet_wire.ObjectIdentifier = bacnet_wire.ObjectIdentifier.new(bacnet_wire.OBJ_ANALOG_INPUT, 1u32)?
w.write_read_property_req(mut buf, ai1, bacnet_wire.PROP_PRESENT_VALUE, .None)?
w.end_bvlc(mut buf, mark)?
let encoded_len: u64 = w.written_len()
```

## Parity & Coverage vs Upstream (`bacnet-rs 0.4.0` / ASHRAE 135)

| Feature / Area | `bacnet_wire` `v0.1.0` | Upstream `bacnet-rs 0.4.0` | Notes |
|---|---|---|---|
| BVLC / BACnet-IP (`0x81`, all 13 functions) | Complete (`BvlcFrameView`, `BvlcStreamIter`, BDT/FDT) | `BvlcHeader::decode` (4-byte header only in `no_std`) | `bacnet_wire` parses full payloads for all 13 functions |
| NPDU (`DNET`/`SNET`/`HopCount`, Network Messages) | Complete (`0` alloc `NpduView` + proprietary vendor IDs) | Complete (`Npdu::decode`, heap-allocated `Vec<u8>`) | `bacnet_wire` validates reserved control bits `0x50 == 0` |
| APDU (all 8 PDU types + segmentation) | Complete (`0` alloc `ApduView`) | Complete (`Apdu::decode`, heap-allocated `service_data`) | Standard & `[0]`-wrapped Error PDU supported |
| ASN.1 Tag Framing (`0..=254`, ext lengths, open/close) | Complete (`BacnetTag`, `BacnetTagIter`, `MAX_TAG_DEPTH = 32`) | Complete (`Tag::decode`, `EncodingStream`, `DecodingStream`) | Bit-for-bit parity on all ASHRAE 135 Clause 20.2 examples |
| All 13 BACnet Primitives + 6 CharacterString Charsets | Complete (`0` alloc views + UTF-8/Latin-1/UCS-2/UCS-4 decode) | Complete (`legacy-charsets` optional for non-ASCII DBCS/JIS) | DBCS/JIS preserve raw wire bytes losslessly; ASCII decoded |
| Core Services (`WhoIs`, `IAm`, `RP`, `WP`, `RPM`, `COV`, `SubCOV`, `TimeSync`) | Complete decode & encode (`0` alloc views & iterators) | Decode for `WhoIs`, `IAm`, `RP`, `WP`, `RPM Ack`, `COV`, `TimeSync`; encode-only for `RPM Req` & `SubscribeCOV` | `bacnet_wire` adds zero-alloc `RPM Req` & `SubscribeCOV` decode |
| Zero-Alloc Wire Codec (`@budget(max_heap_allocs: 0)`) | Proven on decode + `SliceBacnetWriter` encode | Heap-allocating (`alloc::vec::Vec`, `String`) | Zero heap allocations on entire frame stream |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Supported (`caps: []`, `0` deps) | Supported via `--no-default-features --features no-std` | Both compile freestanding with 0 host imports |
| UDP Socket Client, MS/TP RS-485, Object Database | Out of scope (pure wire codec `v0.1.0`) | Included behind `std` feature (`socket2`, `if-addrs`, `jiff`) | Transport/I/O intentionally decoupled from pure wire layer |

## Known Limitations

- `bacnet_wire` `v0.1.0` implements the pure binary wire layer (`caps: []`); UDP/IP sockets,
  BBMD state machines, MS/TP serial framing, and in-memory object databases are intentionally
  outside the pure wire codec scope.
- For legacy DBCS (`0x01`) and JIS X 0208 (`0x02`) CharacterStrings, raw wire octets and
  code-page identifiers round-trip losslessly and ASCII bytes decode cleanly; non-ASCII
  legacy code-page lookup tables (Shift_JIS, CP850, GBK) are not bundled in the zero-dep core.
- Composite/rare confirmed services (such as `AtomicReadFile`, `AtomicWriteFile`,
  `ReadRange`, `CreateObject`, `DeleteObject`, `WritePropertyMultiple`, `AcknowledgeAlarm`)
  can be inspected and built directly using `BacnetTagIter`, `decode_context_*`, and
  `SliceBacnetWriter` / `BacnetWriter` primitives.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `bacnet-rs` 0.4.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`10592968425661107920`), ABBA interleaving, and `5×` liveness gates. Full harness and all 246 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 239-bacnet-wire Benchmark Workload (ASHRAE 135 BACnet/IP Binary Wire Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.282 ms/call | 0.485 ms/call | **Blood 1.72× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1888 KiB | 2384 KiB | -21% |
| **Native ELF binary** (stripped release) | 166.0 KiB | 356.0 KiB | -53% |
| **Release build time** (cold) | 2.2s | 7.0s | 3.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.378 ms/call | 0.664 ms/call | **Blood 1.75× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 26.7 KiB / **9.7 KiB** | 76.3 KiB / 28.0 KiB | -65% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 19.2 KiB / **8.1 KiB** | 73.2 KiB / 31.2 KiB | -74% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=44 executed=44 passed=44 failed=0 skipped=0 refused=0` (1.25s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.72× faster natively** (`0.282 ms` vs `0.485 ms`) and **Blood is 1.75× faster in WASM32** (-74% `Oz` gz), with `0 unsafe`, `caps: []`, -53% native ELF, and -21% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Upstream attribution and ASHRAE 135 references are documented in [`NOTICE.md`](NOTICE.md).
