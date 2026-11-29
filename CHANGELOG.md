# Changelog

All notable changes to pcapfile-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-29

### Changed

- `pcapbyte` reads through `bytes.try_read_u16_*`, `try_read_u32_*` and
  `try_read_u64_*`, writes through `bytes.u16_*_list`, `u32_*_list`,
  `i32_*_list` and `i64_*_list`, and extends the sign of a 32-bit
  field with `bits.sign_extend`.  The private helpers `signed`,
  `low_octets` and `octets_in` are removed.
- `pcapts` takes its powers of ten and of two from `int.pow`; the
  private `pow10` and `pow2` are removed.
- No signature and no answer of any function changes.
- The package declares `novo = ">= 0.26.3"`.

## 0.1.0 — 2026-10-11

**The bodies.**  The interface published as 0.0.1 is implemented, and
the package reads and writes both capture formats.  `novo pkg build`
checks nine modules with no warning; the seven suites run 85 tests
green and no run prints a leak line; every doc example compiles and
runs (150 of them in `src/`, plus the README's one); and the merged
per-line measurement of `src/` is 99% of 1219 instrumented lines, the
eleven a correct run cannot reach excused by `// cov: skip — <why>`
markers.

### Added

- `pcapbyte` — the reads and writes, each taking the `PcapByteOrder`
  that came from the file.  `read_u16` and `read_u32` answer an
  unsigned `Int`; `read_u64` answers `None` for a value a signed `Int`
  cannot hold, which is the `0xFFFFFFFFFFFFFFFF` an unknown section
  length is written as, and `read_i64` is the read that gets that value
  back signed.
- `pcaperror` — all sixteen refusals built in one place, so the code
  and the sentence cannot drift apart, each carrying the offset it
  happened at; `is_truncation` and `is_caller_fault` as the two
  questions a program asks of one.
- `pcaplink` — the six numbered link types with their names,
  `fixed_header_length` (4, 14, 0, 16 and 20 octets, `None` for a type
  this package does not know), and `family_is_in_file_order`, true only
  for a LINKTYPE_NULL frame.
- `pcapts` — the decimal and binary resolutions with the conversions
  between a tick count and a Unix instant; `resolution_of_tsresol`
  refuses an exponent a 64-bit tick count cannot address rather than
  clamping it, and `to_unix` truncates rather than rounding, so a
  rewritten capture stays in order.
- `pcaphdr` — the four magic numbers matched as they lie, with the
  order and the resolution as two independent answers; the 24-octet
  classic file header both ways; and `PcapSpan`/`PcapPacket` with the
  two coordinates and the two facts a Simple Packet Block does not
  know.
- `pcapngopt` — the option frame, `parse_options` with its per-record
  padding, the code tables per block kind, and the four typed readers
  that answer `None` rather than a plausible number for the wrong
  shape.
- `pcapngblock` — the block frame with `block_type`/`block_code` as
  inverses, `parse_section` (length `-1` as `None`, major must be 1),
  `parse_interface` with the specification's defaults filled in,
  `parse_name_resolution` (records run to a type-0 record, each one
  padded), `parse_statistics`, and the custom block whose data length
  is its total minus the framing.
- `pcapread` — the reader: a three-state step machine (before the
  format is known, a classic record, a pcapng block) over a work struct
  that holds the caller's limits, the interfaces and the per-section
  byte order.  `feed` drains every event the chunk completed, the
  payload spans index that chunk and nothing is copied, and `finish`
  tells a stream that ended between blocks from one that ended inside
  one.
- `pcapwrite` — the writer: `PcapOutPacket` with no captured length to
  state wrongly, `block` as the one place the trailing length copy is
  written, `classic_*` and `ng_*` both whole-file and one-packet-at-a-
  time, `enhanced_packet` refusing a negative tick count and an
  original length below the captured one.
- `tests/pcapfile_edge_tests.nv` — the seventh suite, 31 cases.  It
  pins what the six oracle suites name but do not build: **a packet
  whose octets straddle two chunks resumes as a span into the second
  chunk**, and **a second Section Header Block may state the other byte
  order**, with `pcapread.order` following it and the first section's
  decode untouched by it.  It also feeds every capture the writer here
  writes back through the reader here, so the two halves of the package
  are held to each other and not only to their own suites, and it walks
  every refusal table, the offset each refusal carries, the skipped
  kinds, and the writer's own refusals.

### Changed

- **The six oracle suites have exactly the release stamp deleted** —
  the sentence "They COMPILE today and they FAIL at run with `not
  implemented`." from the head of each.  Not one assertion was touched,
  and no other sentence in them was edited; the rest of each file is
  byte-identical to the interface release.
- **Every module gained the `use` lines it needs** — the interface
  release shipped with none, and each file named its siblings' types
  from the whole unit.  `src/pcapngopt.nv` is the one module that
  cannot carry its import: `pcapngblock` imports it and names
  `PcapngBlockType` back, so the `use` closes a cycle the package build
  refuses.  The module carries a comment saying so, naming
  `language/a-package-module-resolves-a-sibling-s-name-that-it-cannot-import`.
- **Three spellings exist because of a filed compiler or test-runner
  defect, each with the filing named at the site:**
  - `PcapWork.at` is a field of the work struct, not a `var at: Int`
    parameter threaded through the helpers, because a scalar `var`
    parameter's writes stay in the callee —
    `language/a-scalar-var-parameter-does-not-write-back-to-its-caller`.
  - `pcapngblock.record_of`'s `if` carries an `else`, because a tail
    `if` with no `else` drops its branch's value and the expression
    after it becomes the answer —
    `language/a-tail-if-without-else-discards-its-branch-value`.
  - The edge suite is `tests/pcapfile_edge_tests.nv`, with underscores
    in the stem, because `novo test` on a hyphenated stem inside a
    package synthesizes a runner holding `use pcapfile-nv_edge_tests`,
    which is a parse error —
    `testing-quality/novo-test-in-a-package-synthesizes-a-runner-that-cannot-parse-a-hyphenated-test-stem`.
- **`novo fmt` was run once over every file this release wrote** (`src/`
  and the edge suite), and the six oracle suites were left alone, so
  that the diff against the release stays the stamp deletion and
  nothing else.  No lint rewrite was needed: `novo.lint` over the MCP
  answers `count 0` for all sixteen files, there is no `== false` in
  the package, and no compiler run printed a `W####` line.

### Known

- **`pcapts.ticks_per_second` panics for the finest resolution pcapng
  allows.**  A binary `if_tsresol` of exponent 63 (octet `0xBF`) is
  accepted — `resolution_of_tsresol`'s own doc refuses "above
  sixty-three" — and `ticks_per_second` then multiplies past
  `Int.max`: `novo run` reports `panic: integer overflow in '*' at
  ./src/pcapts.nv:115:12`.  `whole_seconds` guards exponent 63 with a
  shift, so `to_unix` works on such a file, and
  `is_finer_than_nanosecond` is true; only the ticks-per-second number
  itself has no `Int` to hold it.
- **`pcapngblock.interface` leaves `offset_seconds` zero whatever the
  options hold.**  An `if_tsoffset` is a 64-bit value and that builder
  has no byte order to read it in; `parse_interface`, which does, fills
  it.  The doc comment now says so.
- **More interfaces than `PcapLimits.max_interfaces` are refused as
  `PcapTooManyOptions`**, the code whose name is about options.  The
  interface table has no refusal code of its own, and the offset and
  the limit in the refusal are correct.
- **`pcapts.nanos_of_ticks` can be one nanosecond low above binary
  exponent 30**, because the division is done in two steps to keep the
  product inside an `Int`; `to_unix` inherits it.  The private
  function's comment states the bound.
- **`PcapngCustom.data_length` counts the padding** the block wrote to
  reach the next 32-bit boundary, because nothing in the block tells
  the data from the padding.  The field's doc says so, and the reader's
  comment says why.
- **Eleven lines under `src/` are excused from the coverage
  measurement**, each an arm or a guard its single caller has already
  made unreachable, with that reason beside the marker.  Ten are in
  `pcapread`: the default-order arm in `ord_of`, the length guards in
  `magic_order_in` and `custom_head`, the "nothing there" arms of the
  interface and snapshot lookups, and the five arms of
  `ng_packet_head_done`, `ng_body_done`, `classic_record_done`,
  `ng_prefix_done` and `complete_unit` that a step already knowing its
  own kind cannot reach.  The eleventh is `order_of_magic`'s length
  guard in `pcapngblock`.
- The entries under 0.0.1's `### Known` still stand: no dependencies
  (and the `E2015` reason ipaddr-nv could not be one), no device claim,
  and the Decryption Secrets and Systemd Journal Export blocks decoded
  only as `PcapSkipped`.

This release requires novo 0.23.0 or later.

## 0.0.2 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.1 — 2026-09-17

**The interface, published before anyone implements it.** Every public
type and function carries its full signature, its effect row and its
doc comment; every body is `todo()`; the release is recorded
`implemented = false`.

### Added

- `pcapread` — the load-bearing interface, and two decisions in it.
  **The first is that `feed` drains.** Every codec of this shape
  answers one event per call and offers a second call for the next one;
  that is wrong here, because a payload event names octets INSIDE THE
  CHUNK THE CALLER JUST PASSED, and a second call producing another
  such event would be naming octets it was never given. So `feed`
  returns every event the chunk completed, the spans all point into
  that one chunk, and they are valid until the next call. The reader
  holds a partial header and the body of a block it decodes whole, both
  bounded by `PcapLimits`; it never holds a payload, so a packet split
  across three chunks is three `PcapBytes` events. **The second is that
  both formats drain into one stream of packets.** A classic record, an
  Enhanced Packet Block and a Simple Packet Block all arrive as
  `PcapPacketStart`, some `PcapBytes` and a `PcapBodyDone`, so a
  program that counts, filters or forwards packets is written once and
  reads both. What differs is in `PcapPacket.origin`, for the programs
  that must care. `PcapBodyDone` carries the options because an
  Enhanced Packet Block writes them after its octets, which is a fact
  about the format and not a convenience.
- `pcaphdr` — the four magic numbers as four arms, because they carry
  TWO independent facts. `magic_order` and `magic_resolution` are two
  functions over one value: a reader that matched one number and then
  decided the byte order by comparing against its own machine's word
  gets both answers from one comparison, and both are wrong on half the
  files in the world. `PcapSpan` carries both coordinates — where the
  octets are in the chunk, where they are in the stream — because a
  caller slices in the first and reports in the second. `PcapPacket` is
  the one packet value, with `has_timestamp` and `length_is_exact`
  saying what a Simple Packet Block does not know.
- `pcapts` — a timestamp is a count of ticks and does not carry its own
  tick size, so every conversion takes the resolution. `PcapResolution`
  has a decimal arm and a binary arm rather than one exponent, because
  `if_tsresol`'s top bit picks the base and a reader that ignored it
  reads 2^-16 seconds as 10^-16. `is_exact` says whether an instant
  survives a resolution before the conversion loses it, and `to_unix`
  truncates rather than rounding so that a rewritten capture stays in
  order.
- `pcapbyte` — there is no host byte order in this package. Every read
  and every write takes a `PcapByteOrder` that came from the file.
  `read_u32` never answers a negative number and `read_u64` answers
  `None` for a value a signed `Int` cannot hold, which is the
  0xFFFFFFFFFFFFFFFF an unknown section length is written as.
- `pcaplink` — six named link types and `PcapLinkOther` for the rest,
  because the registry has over three hundred entries and an enum that
  held them all would turn every new one into a build failure for a
  consumer that only wanted to skip it.
  `family_is_in_file_order` is the quiet rule: a LINKTYPE_NULL frame's
  leading four octets are an address family in the FILE's byte order,
  not in network order.
- `pcapngopt` — `option_name` takes the block kind as well as the code,
  because code 2 is `shb_hardware`, `if_name`, `epb_flags` and
  `isb_starttime` in the four blocks that define one. A lookup that
  took the code alone would hand its callers that collision, and
  reading a four-octet flags word as an interface name gives a short
  string of control characters that nothing complains about.
  `padding_for` is the 32-bit alignment rule written once, for both
  formats.
- `pcapngblock` — the block frame, and the three blocks that hold
  something other than a packet. `PcapngSection.length` is `?Int` so
  that the -1 meaning "the writer did not know" cannot be read as a
  number. `PcapngInterface` applies the specification's defaults —
  microseconds, an offset of zero, no name — because that is what an
  absent option MEANS, and a caller that guessed differently would
  misdate a whole capture.
- `pcapwrite` — `PcapOutPacket` has no captured length. It holds the
  octets, and their count IS the captured length wherever one is
  written, so the commonest way a hand-written capture writer produces
  an unreadable file is unwritable here. `pcapwrite.block` is the only
  function that emits pcapng block framing, so the trailing length copy
  cannot be left out of a block somebody adds later.
  `pcapwrite.simple_packet` refuses a truncated packet, because a
  Simple Packet Block has nowhere to record the truncation and a reader
  would return its padding as frame octets.
- `pcaperror` — sixteen reasons, every one carrying the offset it
  happened at, because a capture file is repaired by cutting at an
  offset. `is_truncation` separates the file that stopped early from
  the file that says something impossible, and `is_caller_fault`
  separates the calling program's own mistakes from a stranger's file.

### Known

- `novo test` is red, and that is the release's expected state: every
  assertion in the six suites reaches `not implemented:
  pcapfile-nv.<module>.<function>`.
- **The package takes no dependencies, and one of the three candidates
  was refused by a language rule rather than by design.** ipaddr-nv
  would have held a Name Resolution Block's address as an `Ipv4` or an
  `Ipv6`. Both are `@value` structs, a record carries a list of names
  beside its address and so cannot be one, and a boxed struct may not
  hold an unboxed one (E2015). The record carries the octets the block
  wrote, and the README says where to hand them.
- **There is no device claim and no `tests/embedded_probe.nv`.** Every
  module would compile for one — nothing here allocates unboundedly and
  `pcapread.embedded_limits` exists for it — but a microcontroller is
  not where capture files are read, and a claim nobody built is a claim
  nobody checks.
- **The Decryption Secrets Block and the Systemd Journal Export Block
  are not decoded.** Both reach a caller as `PcapSkipped`, naming their
  type and their length.
