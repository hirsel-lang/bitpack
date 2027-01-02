# hirsel.ai/bitpack

Bit-level wire packer, bounded integers, byte-aligned cursors, DWARF 5 LEB128 and zig-zag varints, quantized `f32` values, smallest-three unit quaternions, baseline deltas, and bounded byte queues in Hirsel.

Pure Hirsel, `authority: []`, depending only on `std@1`.

## Wire layout

Bits are packed little-endian (LSB-first) within 32-bit words, matching Yojimbo's `BitWriter`: bit 0 is the least-significant bit of byte 0, and bits `0..32` form the first little-endian `u32` word via `list.put_word_le` / `list.word_le`. `finish` flushes trailing bits zero-padded to whole bytes. Every past-end read on the bit reader returns `Error(Truncated)` and latches the reader failed—never panicking and never returning zero.

## Example

```hirsel
let mut w = bitpack.writer()
bitpack.write_bool(mut w, true)
bitpack.write_int(mut w, 42, -100, 100)?
bitpack.write_float(mut w, 12.34, -100.0, 100.0, 0.01)?
bitpack.write_quat(mut w, bitpack.quat(0.0, 0.0, 0.0, 1.0), 10)?
bitpack.write_delta_int(mut w, 105, 100, 0, 10000, 4)?
let packet = bitpack.finish(take w)

let mut r = bitpack.reader(packet)
let active = bitpack.read_bool(mut r)?
let score = bitpack.read_int(mut r, -100, 100)?
let pos = bitpack.read_float(mut r, -100.0, 100.0, 0.01)?
let rot = bitpack.read_quat(mut r, 10)?
let hp = bitpack.read_delta_int(mut r, 100, 0, 10000, 4)?
```

## Rolling symbol keys

Use `rolling_key(bits, symbols)?` for 1–8 bits per code and up to 64 bits
per window. `pack_window(shape, codes)?` takes exactly one window. The oldest
code occupies the high end of `mask(shape)`. For example, codes 1, 2, 3 at
two bits each pack to 27. `push_symbol(shape, 27, 0)?` yields 44 (2, 3, 0).
A zero seed gives left padding. Out-of-alphabet codes and keys with bits
outside the mask return `OutOfRange`. These helpers allocate nothing.

## Bounded byte parsing

Open a borrowed window with `cursor(input, lo, hi)`. Its positions and errors use
offsets relative to `input`. Use `take_be[T]` or `take_le[T]` for fixed-width
integers, the `take_u24_*` and `take_u48_*` functions for packed widths, and
`take_bytes` or `subreader` for borrowed ranges. A short read leaves the position
unchanged.

`take_uleb128` reads within that window and commits the position only on success.
`VarintPolicy` supplies the octet and value limits and selects whether the reader
requires minimal encodings. `uleb128_len` reports the canonical width within
those limits. `put_uleb128` appends the canonical encoding to pre-reserved
`Bytes` and leaves the output unchanged on refusal.

Use `open(cap)` for incremental input. `feed_prefix` returns the number of bytes
accepted. The caller can retry the rest after processing and consuming `unread`
bytes. `consume` advances the head without copying. A feed compacts the unread
bytes only when the accepted prefix needs reclaimed tail space.

## Modules

- `error.hirsel` — `Error` refusals and `bits_required` helpers.
- `stream.hirsel` — `Writer`, `Reader`, 32-bit LE word bit packing, `reader_bits`.
- `model.hirsel` — Named symbol `Model` (`write_symbol`/`read_symbol`, fixed-width v1 backend ready for rANS).
- `rolling.hirsel` — Zero-allocation rolling symbol keys (`rolling_key`, `pack_window`, `push_symbol`, `mask`) for 1–8 bits per symbol up to 64 bits per window.
- `bounded.hirsel` — `write_bool`/`read_bool`, `write_int`/`read_int`, `write_uint`/`read_uint` (and `*_model` variants).
- `aligned.hirsel` — `write_align`/`read_align`, `write_bytes`/`read_bytes`, `u8`/`u16`/`u24`/`u32`/`u48`/`u64`/`i16`/`i32`/`i64`/`f32`/`f64`, and standalone `ByteWriter`/`ByteReader` cursors.
- `cursor.hirsel` — Bounded, non-sticky byte windows.
- `queue.hirsel` — Bounded FIFO input with a contiguous unread view.
- `varint.hirsel` — DWARF 5 §7.6 ULEB128 and SLEB128, plus zig-zag signed varints on both bit streams and byte cursors.
- `quant.hirsel` — `FloatSpec`, `write_float`/`read_float` with round-trip error `<= res / 2`.
- `quat.hirsel` — Smallest-three `Quat` packing (`write_quat`/`read_quat`) with per-component and unit-length error `<= step`.
- `delta.hirsel` — 1-bit changed/unchanged baseline flags and tiered small-delta bounded integers.
- `laws.hirsel` — `std.prop` property laws covering round trips, bit-width oracle, quantization error, quaternion accuracy, baseline savings, and bit-granular truncation.
- `upstream_serialize_laws.hirsel` — 155 conformance vectors of the `serialize` library, which shares this layout. It refuses NaN and infinity in raw floats; `read_f32` and `read_f64` return them.
- `borrowed_laws.hirsel` — `writer_on` and `byte_writer_on` keep the caller's prefix and append exactly a fresh writer's output; `read_bytes_view` reads, refuses and leaves the reader exactly as `read_bytes` does.

## License

MIT. See [LICENSE](LICENSE).
