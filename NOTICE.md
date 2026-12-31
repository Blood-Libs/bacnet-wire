# NOTICE

`bacnet_wire` (`Blood-Libs/bacnet-wire`) is an independent, clean-room pure Blood
implementation of the **ASHRAE Standard 135 BACnet** building automation / HVAC / BMS
binary wire protocol codec (BVLC / BACnet-IP `0x81`, NPDU routing & network messages,
all 8 APDU PDU types, ASN.1 BACnet Application & Context tag encoding for all 13 primitive
types plus opening/closing constructed tags, core services, and zero-allocation
`SliceBacnetWriter` + growable `BacnetWriter`).

## Upstream Reference Studied

- **Project:** `bacnet-rs/bacnet-rs` (crate `bacnet-rs` `0.4.0`)
  - **Repository:** <https://github.com/bacnet-rs/bacnet-rs>
  - **Crates.io `bacnet-rs 0.4.0` VCS SHA (`.cargo_vcs_info.json`):** `e1be102844a5b206fb328d725f8b7c0874c4ec23`
  - **Upstream Git `HEAD` inspected:** `38c57eee15ac634ec7695dd5fab9b01e7c7eedc2`
  - **Original Authors / Copyright:** Copyright (c) 2024 Tom van Hest; `bacnet-rs` contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **ANSI/ASHRAE Standard 135 (BACnet — A Data Communication Protocol for Building Automation and Control Networks):**
  - **Annex J (BACnet/IP BVLC):** Type `0x81`, all 13 BVLC function codes (`0x00..=0x0C`),
    16-bit Big-Endian total frame length, `Forwarded-NPDU` 6-byte originating IPv4:port,
    10-byte BDT and FDT table entry views, foreign device registration/deletion, and native
    BVLC stream iteration.
  - **Clause 6 (Network Layer — NPDU):** Version `0x01`, control octet (`network_message`,
    `destination_present`, `source_present`, `expecting_reply`, 2-bit `priority`, reserved
    bits `0x50 == 0`), `DNET`/`DLEN`/`DADR`, `SNET`/`SLEN`/`SADR`, `HopCount`, and Network
    Layer Messages (`0x00..=0x09`, `0x12`, `0x13`, plus vendor-proprietary `0x80..=0xFF`
    with 16-bit Vendor ID).
  - **Clause 20.1 (Application Layer — APDU):** All 8 PDU types (`ConfirmedRequest`,
    `UnconfirmedRequest`, `SimpleAck`, `ComplexAck`, `SegmentAck`, `Error`, `Reject`,
    `Abort`), segmentation flags (`SEG`, `MOR`, `SA`), `MaxSegments`, `MaxApduSize`,
    `invoke_id`, `sequence_number`, `proposed_window_size`, Confirmed/Unconfirmed service
    choices, Error Class/Code enumerations, Reject Reasons, and Abort Reasons.
  - **Clause 20.2 (ASN.1 BACnet Encoding):** Application and Context tags (`0..=254` with
    extended tag `0x0F`, rejecting reserved `0xFF`), extended lengths (`5..=253`, 16-bit
    `254`, 32-bit `255`), opening (`6`) / closing (`7`) constructed tags with depth guard
    (`MAX_TAG_DEPTH = 32`), and all 13 primitive BACnet datatypes (`Null`, `Boolean`,
    `Unsigned`, `Signed`, `Real` IEEE 754 f32, `Double` IEEE 754 f64, `OctetString`,
    `CharacterString` UTF-8 / ISO-8859-1 / UCS-2 / UCS-4 / DBCS / JIS X 0208, `BitString`,
    `Enumerated`, `Date`, `Time`, `ObjectIdentifier` 10-bit type + 22-bit instance).
  - **Clause 15 / 16 / 21 (Core Services):** `Who-Is`, `I-Am`, `ReadProperty` (Req + Ack),
    `WriteProperty` (Req), `ReadPropertyMultiple` (Req + Ack including per-property `[5]`
    errors), `COVNotification` (Confirmed & Unconfirmed), `SubscribeCOV`, and
    `TimeSynchronization` / `UTCTimeSynchronization`.

## Upstream Compatibility Notes (`bacnet-rs 0.4.0`)

- `bacnet-rs 0.4.0` supports `no_std` via `default-features = false, features = ["no-std"]`
  (pulling `alloc`, `bitflags`, `pastey`, and `libm`) and allocates `Vec`/`String` buffers on
  the heap during NPDU/APDU/service decoding.
- `bacnet_wire` is a pure zero-allocation wire codec (`caps: []`, `0 unsafe`, zero external
  dependencies) whose layered decoders (`BvlcStreamIter`, `BvlcFrameView`, `NpduView`,
  `ApduView`, `BacnetTagIter`, `BacnetValueIter`, all service views) and `SliceBacnetWriter`
  are proven to perform **0 heap allocations** under `@budget(max_heap_allocs: 0)` while
  remaining bit-for-bit interoperable with `bacnet-rs 0.4.0` and standard ASHRAE 135 peers.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
