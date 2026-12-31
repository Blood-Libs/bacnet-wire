# Changelog

All notable changes to `bacnet_wire` (`Blood-Libs/bacnet-wire`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **BVLC / BACnet-IP (`bvlc.blood`, ASHRAE 135 Annex J):** `0x81` header framing, all 13 BVLC
  function codes (`0x00..=0x0C`), `BvlcOriginAddr`, `BdtEntry`, `FdtEntry`, zero-allocation
  `BvlcFrameView` and `BvlcStreamIter`.
- **NPDU Network Layer (`npdu.blood`, ASHRAE 135 Clause 6):** protocol version `0x01`,
  `NpduControl` builders and strict reserved-bit validation, `DNET`/`DLEN`/`DADR`,
  `SNET`/`SLEN`/`SADR`, `HopCount`, and `NetworkMessageView` for all 12 standard network
  message types (`0x00..=0x09`, `0x12`, `0x13`) plus vendor-proprietary (`0x80..=0xFF`)
  messages with 16-bit Vendor ID.
- **APDU Application Layer (`apdu.blood`, ASHRAE 135 Clause 20.1):** complete zero-allocation
  `ApduView` covering all 8 PDU types (`ConfirmedRequest`, `UnconfirmedRequest`, `SimpleAck`,
  `ComplexAck`, `SegmentAck`, `Error`, `Reject`, `Abort`), segmentation headers, `MaxSegments`,
  `MaxApduSize`, service choices, error classes/codes, and reject/abort reasons.
- **ASN.1 BACnet Tag & Datatype Engine (`encoding.blood`, ASHRAE 135 Clause 20.2):** extended
  tags `0..=254`, extended lengths (`5..=253`, 16-bit `254`, 32-bit `255`), opening/closing
  tags with depth-guarded constructed scanning (`MAX_TAG_DEPTH = 32`), all 13 BACnet primitive
  types (`Null`, `Boolean`, `Unsigned`, `Signed`, `Real`, `Double`, `OctetString`,
  `CharacterString` UTF-8/ISO-8859-1/UCS-2/UCS-4/DBCS/JIS, `BitString`, `Enumerated`, `Date`,
  `Time`, `ObjectIdentifier` 10-bit type + 22-bit instance), plus zero-allocation
  `BacnetTagIter` and `BacnetValueIter`.
- **Core Services (`service.blood`):** zero-allocation decoders and iterators for `Who-Is`,
  `I-Am`, `ReadProperty` (Req & Ack), `WriteProperty` (Req), `ReadPropertyMultiple` (Req & Ack
  with per-property `[5]` errors), `COVNotification`, `SubscribeCOV`, and `TimeSynchronization`.
- **Canonical Wire Writers (`writer.blood`):** zero-allocation `SliceBacnetWriter` (`mut [u8]`)
  and growable `BacnetWriter` (`std.bytes.Bytes`) with automatic 16-bit Big-Endian BVLC length
  backpatching and bit-for-bit round-trip parity.
- **Verification (`wire_tests.blood`, `budget_property_tests.blood`):** 44 test suites
  (ASHRAE 135 worked examples, all 13 BVLC functions, all 8 APDU types, all 13 ASN.1 types,
  all core services, `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and
  zero-trap fuzzing) passing `blood check`, `blood test --engine vm`, and `blood lint` with
  `0 lint findings`.
