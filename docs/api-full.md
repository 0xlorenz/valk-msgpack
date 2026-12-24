
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// Default maximum total elements/values decoded in a single MessagePack payload (`1_000_000`).
+ value DEFAULT_MAX_ELEMENTS (1_000_000)
// Default maximum byte length for a single MessagePack `bin` or `ext` payload (`64 MiB`).
+ value DEFAULT_MAX_PAYLOAD_BYTES (64 * 1024 * 1024)
// Default maximum byte length for a single MessagePack `str` value (`64 MiB`).
+ value DEFAULT_MAX_STRING_BYTES (64 * 1024 * 1024)
// Maximum container nesting depth permitted by default when decoding or encoding.
+ value MAX_DEPTH (128)
// Extension type code reserved by the MessagePack specification for timestamps (`-1`).
+ value TIMESTAMP_EXT_TYPE (-1)
```

### DEFAULT_MAX_ELEMENTS

Default maximum total elements/values decoded in a single MessagePack payload (`1_000_000`).

### DEFAULT_MAX_PAYLOAD_BYTES

Default maximum byte length for a single MessagePack `bin` or `ext` payload (`64 MiB`).

### DEFAULT_MAX_STRING_BYTES

Default maximum byte length for a single MessagePack `str` value (`64 MiB`).

### MAX_DEPTH

Maximum container nesting depth permitted by default when decoding or encoding.

### TIMESTAMP_EXT_TYPE

Extension type code reserved by the MessagePack specification for timestamps (`-1`).

## Enums for 'main'

```js
// The kind of a decoded or constructed MessagePack `Value`.
+ enum Kind { nil, bool, int, uint, float, str, bin, array, map, ext }
```

### Kind

The kind of a decoded or constructed MessagePack `Value`.

## Functions for 'main'

```js
// Decodes a single MessagePack value from `data`.
+ fn decode(data: local &[u8], max_depth: uint (MAX_DEPTH)) Value !Error
// Decodes all concatenated MessagePack values from `data` until the end of input.
+ fn decode_all(data: local &[u8], max_depth: uint (MAX_DEPTH)) Array[Value] !Error
// Decodes all concatenated MessagePack values from `data` until the end of input directly into `Array[T]` without allocating intermediate `Value` trees.
+ fn decode_all_to[T](data: local &[u8], max_depth: uint (MAX_DEPTH)) Array[T] !Error
// Decodes all concatenated MessagePack values from `data` directly into `Array[T]` using `options`.
+ fn decode_all_to_with[T](data: local &[u8], options: DecodeOptions) Array[T] !Error
// Decodes all concatenated MessagePack values from `data` using `options`.
+ fn decode_all_with(data: local &[u8], options: DecodeOptions) Array[Value] !Error
// Reads and decodes a single MessagePack value from `reader`.
+ fn decode_from(reader: Reader, options: DecodeOptions (.{})) Value !StreamError
// Reads and decodes a single MessagePack value from `reader` directly into `T`.
+ fn decode_from_to[T](reader: Reader, options: DecodeOptions (.{})) T !StreamError
// Decodes a single MessagePack value from `data` directly into `T` without allocating an intermediate `Value` tree.
+ fn decode_to[T](data: local &[u8], max_depth: uint (MAX_DEPTH)) T !Error
// Decodes a single MessagePack value from `data` directly into `T` using `options`.
+ fn decode_to_with[T](data: local &[u8], options: DecodeOptions) T !Error
// Decodes a single MessagePack value from `data` using the safety limits and validation rules in `options`.
+ fn decode_with(data: local &[u8], options: DecodeOptions) Value !Error
// Encodes `value` into MessagePack bytes.
+ fn encode[T](value: T) String
// Encodes `value` directly into the caller-provided mutable byte slice `out` without heap allocations (for built-in types), returning the number of bytes written.
+ fn encode_in(value: $T, out: local mut &[u8], max_depth: uint (MAX_DEPTH)) uint !Error
// Encodes `value` directly into the caller-provided mutable byte slice `out` using `options`, returning the number of bytes written.
+ fn encode_in_with(value: $T, out: local mut &[u8], options: EncodeOptions) uint !Error
// Encodes `value` into MessagePack bytes and writes them to `out`, returning the byte count written.
+ fn encode_into[T](value: T, out: Writer) uint !io:IoError
// Encodes `value` into MessagePack bytes using `options` and writes them to `out`, returning the byte count written.
+ fn encode_into_with[T](value: T, out: Writer, options: EncodeOptions) uint !io:IoError
// Encodes `value` into MessagePack bytes using `options` (such as `struct_as_array`, `compact_floats`, `sort_map_keys`, and `max_depth`).
+ fn encode_with[T](value: T, options: EncodeOptions) String
// Converts any supported Valk value directly into a MessagePack `Value` without an intermediate wire encode/decode round-trip.
+ fn from[T](data: T) Value
// Parses RFC 8259 JSON text and encodes it directly into compact MessagePack bytes.
+ fn from_json(json_str: local &[u8], options: EncodeOptions (.{})) String !Error
// Parses RFC 8259 JSON text, encodes it into MessagePack bytes using `options`, and writes them to `out`, returning the number of MessagePack bytes written.
+ fn from_json_into(json_str: local &[u8], out: Writer, options: EncodeOptions (.{})) uint !StreamError
// Converts any supported Valk value directly into a MessagePack `Value` using `options` (such as `struct_as_array`, `compact_floats`, `sort_map_keys`, and `max_depth`).
+ fn from_with[T](data: T, options: EncodeOptions) Value
// Transcodes a single MessagePack value in `data` directly into RFC 8259 JSON text without constructing an intermediate `Value` tree.
+ fn to_json(data: local &[u8], options: DecodeOptions (.{})) String !Error
// Transcodes a single MessagePack value in `data` directly into JSON and writes it to `out`, returning the number of JSON bytes written.
+ fn to_json_into(data: local &[u8], out: Writer, options: DecodeOptions (.{})) uint !StreamError
// Fallibly encodes `value` into MessagePack bytes.
+ fn try_encode(value: $T, max_depth: uint (MAX_DEPTH)) String !Error
// Fallibly encodes `value` and appends the bytes to `out`, returning the byte count written.
+ fn try_encode_buffer(value: $T, out: ByteBuffer, max_depth: uint (MAX_DEPTH)) uint !Error
// Fallibly encodes `value` using `options` and appends the bytes to `out`, returning the byte count written.
+ fn try_encode_buffer_with(value: $T, out: ByteBuffer, options: EncodeOptions) uint !Error
// Fallibly encodes `value` and writes all bytes to `out`, returning the byte count written.
+ fn try_encode_into(value: $T, out: Writer, max_depth: uint (MAX_DEPTH)) uint !StreamError
// Fallibly encodes `value` using `options` and writes all bytes to `out`, returning the byte count written.
+ fn try_encode_into_with(value: $T, out: Writer, options: EncodeOptions) uint !StreamError
// Fallibly encodes `value` into MessagePack bytes using `options`.
+ fn try_encode_with(value: $T, options: EncodeOptions) String !Error
// Validates that `data` contains exactly one well-formed MessagePack value respecting `options`, without allocating a `Value` tree.
+ fn validate(data: local &[u8], options: DecodeOptions (.{})) void !Error
// Validates a concatenated stream of zero or more MessagePack values in `data` respecting `options`, without allocating a `Value` tree. Returns the number of top-level values validated.
+ fn validate_all(data: local &[u8], options: DecodeOptions (.{})) uint !Error
```

### decode

Decodes a single MessagePack value from `data`.

Throws `.truncated` when input is incomplete, `.invalid_format` on `0xc1` or limit violations,
`.depth_limit` when containers exceed `max_depth`, and `.trailing_data` when
extra bytes remain after the decoded value.

### decode_all

Decodes all concatenated MessagePack values from `data` until the end of input.

Returns an empty array for empty input. Throws on any truncated or malformed value.

### decode_all_to

Decodes all concatenated MessagePack values from `data` until the end of input directly
into `Array[T]` without allocating intermediate `Value` trees.

Returns an empty array for empty input.

### decode_all_to_with

Decodes all concatenated MessagePack values from `data` directly into `Array[T]` using `options`.

Returns an empty array for empty input. Element limits apply cumulatively across the stream.

### decode_all_with

Decodes all concatenated MessagePack values from `data` using `options`.

Returns an empty array for empty input. Element limits apply cumulatively across the stream.

### decode_from

Reads and decodes a single MessagePack value from `reader`.

Note: uses an internal read buffer; to decode multiple concatenated objects from the same
`io.Reader` without losing buffered bytes, create a `StreamDecoder` instead.

### decode_from_to

Reads and decodes a single MessagePack value from `reader` directly into `T`.

Note: uses an internal read buffer; to decode multiple concatenated objects from the same
`io.Reader`, create a `StreamDecoder` instead.

### decode_to

Decodes a single MessagePack value from `data` directly into `T` without allocating an
intermediate `Value` tree.

Throws `.trailing_data` if unread bytes remain after the value, `.missing_field` if
a required class/struct field is absent, or `.type_mismatch` if types do not match.

### decode_to_with

Decodes a single MessagePack value from `data` directly into `T` using `options`.

### decode_with

Decodes a single MessagePack value from `data` using the safety limits and validation rules in `options`.

### encode

Encodes `value` into MessagePack bytes.

Accepts a `Value` or any supported Valk type: primitives, `String`, `Binary`, `ByteBuffer`,
`Ext`, `Timestamp`, `time.DateTime`, nullable types, arrays, maps, sets, deques, enums
(signed/unsigned integer or String-backed), structs, and classes (with `$tag(msgpack: ...)`
and `$tag(omitempty)` support).

Replaces cyclic references or values exceeding `MAX_DEPTH` with `nil`. Use `try_encode()`
if you want errors instead of silent `nil` substitution.

### encode_in

Encodes `value` directly into the caller-provided mutable byte slice `out` without heap
allocations (for built-in types), returning the number of bytes written.

Throws `.truncated` if `out` is too small, `.depth_limit` on cycles or nesting deeper than
`max_depth`, and `.invalid_format` on invalid `Timestamp` nanoseconds or oversized lengths.

### encode_in_with

Encodes `value` directly into the caller-provided mutable byte slice `out` using `options`,
returning the number of bytes written.

### encode_into

Encodes `value` into MessagePack bytes and writes them to `out`, returning the byte count written.

When `out` is a `ByteBuffer`, bytes are appended directly without an extra copy.
For generic `io.Writer` targets, retries short writes until all bytes are written.

### encode_into_with

Encodes `value` into MessagePack bytes using `options` and writes them to `out`,
returning the byte count written.

### encode_with

Encodes `value` into MessagePack bytes using `options` (such as `struct_as_array`,
`compact_floats`, `sort_map_keys`, and `max_depth`).

Replaces cyclic references or values exceeding `options.max_depth` with `nil`.

### from

Converts any supported Valk value directly into a MessagePack `Value` without an
intermediate wire encode/decode round-trip.

Supports primitives, strings, `Binary`, `ByteBuffer`, `Ext`, `Timestamp`, `time.DateTime`,
`json.Value`, nullables, containers (`Array`, `HashMap`, `FlatMap`, `BTreeMap`, `HashSet`,
`BTreeSet`, `Deque`), enums (signed/unsigned integer and String-backed), structs, and classes
(honoring `$tag(msgpack: ...)` and `$tag(omitempty)`).

### from_json

Parses RFC 8259 JSON text and encodes it directly into compact MessagePack bytes.

Honors `options` (such as `compact_floats`, `sort_map_keys`, and `max_depth`).

### from_json_into

Parses RFC 8259 JSON text, encodes it into MessagePack bytes using `options`, and writes
them to `out`, returning the number of MessagePack bytes written.

### from_with

Converts any supported Valk value directly into a MessagePack `Value` using `options`
(such as `struct_as_array`, `compact_floats`, `sort_map_keys`, and `max_depth`).

### to_json

Transcodes a single MessagePack value in `data` directly into RFC 8259 JSON text without
constructing an intermediate `Value` tree.

Conversion rules:
- `nil` -> `null`, `bool` -> `true`/`false`, `int`/`uint` -> exact integer digits, `float` -> JSON number
- `str` -> escaped JSON string
- `bin` -> standard base64-encoded JSON string
- `ext` type `-1` (Timestamp) -> RFC 3339 UTC string (or `{"$ext":{"type":-1,"data":"..."}}` if malformed/out of range)
- Other `ext` -> `{"$ext":{"type":N,"data":"<base64>"}}`
- `map` keys: strings, integers, booleans, and `nil` are stringified as JSON keys; compound keys throw `.type_mismatch`
- Non-finite floats (`NaN`, `±Infinity`) throw `.invalid_format` (invalid in JSON)

Enforces all safety limits and validation flags in `options`, including trailing-byte detection.

### to_json_into

Transcodes a single MessagePack value in `data` directly into JSON and writes it to `out`,
returning the number of JSON bytes written.

Fast-paths `ByteBuffer` targets directly and rolls back on error.

### try_encode

Fallibly encodes `value` into MessagePack bytes.

Unlike `encode()`, throws `.depth_limit` on cyclic references or containers exceeding
`max_depth`, and `.invalid_format` on invalid `Timestamp` nanoseconds or payloads exceeding
the 4 GiB MessagePack wire limit.

### try_encode_buffer

Fallibly encodes `value` and appends the bytes to `out`, returning the byte count written.

If encoding fails, `out` is truncated back to its original length before returning the error.

### try_encode_buffer_with

Fallibly encodes `value` using `options` and appends the bytes to `out`, returning the byte count written.

If encoding fails, `out` is truncated back to its original length before returning the error.

### try_encode_into

Fallibly encodes `value` and writes all bytes to `out`, returning the byte count written.

Retries short writes on generic `io.Writer` targets and rolls back `ByteBuffer` targets on
encoding error.

### try_encode_into_with

Fallibly encodes `value` using `options` and writes all bytes to `out`, returning the byte count written.

### try_encode_with

Fallibly encodes `value` into MessagePack bytes using `options`.

### validate

Validates that `data` contains exactly one well-formed MessagePack value respecting `options`,
without allocating a `Value` tree.

Throws `.truncated`, `.invalid_format`, `.depth_limit`, or `.trailing_data` on invalid input.

### validate_all

Validates a concatenated stream of zero or more MessagePack values in `data` respecting `options`,
without allocating a `Value` tree. Returns the number of top-level values validated.

## Classes for 'main'

```js
// Wrapper for raw binary bytes (`bin`) in typed structs and classes.
+ class Binary {
    // The raw bytes.
    + data: String

    // Returns true when both `Binary` values contain identical bytes.
    + fn equals(other: Binary) bool
    // Creates a `Binary` directly from `data`.
    + static fn from_string(data: String) Binary
    // Returns the number of bytes.
    + get length: uint
    // Creates a `Binary` by copying `data`.
    + static fn new(data: local &[u8]) Binary
}
```

### Binary

Wrapper for raw binary bytes (`bin`) in typed structs and classes.

Use `Binary` on a field when you want MessagePack `bin` format instead of `str`.

#### data

The raw bytes.

#### equals

Returns true when both `Binary` values contain identical bytes.

#### from_string

Creates a `Binary` directly from `data`.

#### length

Returns the number of bytes.

#### new

Creates a `Binary` by copying `data`.

```js
// Configuration options controlling safety limits and validation during decoding.
+ struct DecodeOptions {
    // Maximum length/entry count allowed for any single `array` or `map` (`0` = unlimited).
    + max_collection_size: uint
    // Maximum allowed container nesting depth (defaults to `MAX_DEPTH = 128`).
    + max_depth: uint
    // Maximum total decoded values/entries across a payload (`0` = unlimited, default `1_000_000`).
    + max_elements: uint
    // Maximum byte length allowed for any single `bin` or `ext` payload (`0` = unlimited, default `64 MiB`).
    + max_payload_bytes: uint
    // Maximum byte length allowed for any single `str` value (`0` = unlimited, default `64 MiB`).
    + max_string_bytes: uint
    // When true, map decoding rejects duplicate keys within the same map.
    + reject_duplicate_keys: bool
    // When true, typed class/struct decoding rejects maps containing unknown fields (or extra trailing array elements in `struct_as_array` mode).
    + reject_unknown_fields: bool
    // When true, decoding into `f32` rejects `float 64` or integer values that cannot be represented losslessly in 32-bit float.
    + strict_float32: bool
    // When true, typed class/struct decoding reads structs/classes from positional MessagePack arrays instead of maps.
    + struct_as_array: bool
    // When true, validates that every decoded MessagePack `str` contains valid UTF-8.
    + validate_utf8: bool

    // Returns options with strict validation enabled (UTF-8, no unknown fields, no duplicate keys).
    + static fn strict() DecodeOptions
    // Returns options with element, collection, and payload byte limits disabled (for trusted large inputs).
    + static fn unlimited() DecodeOptions
}
```

### DecodeOptions

Configuration options controlling safety limits and validation during decoding.

A limit of `0` for `max_elements`, `max_collection_size`, `max_string_bytes`, or
`max_payload_bytes` disables that limit. `max_depth` is clamped to `1024` to protect the stack.

#### max_collection_size

Maximum length/entry count allowed for any single `array` or `map` (`0` = unlimited).

#### max_depth

Maximum allowed container nesting depth (defaults to `MAX_DEPTH = 128`).

#### max_elements

Maximum total decoded values/entries across a payload (`0` = unlimited, default `1_000_000`).

#### max_payload_bytes

Maximum byte length allowed for any single `bin` or `ext` payload (`0` = unlimited, default `64 MiB`).

#### max_string_bytes

Maximum byte length allowed for any single `str` value (`0` = unlimited, default `64 MiB`).

#### reject_duplicate_keys

When true, map decoding rejects duplicate keys within the same map.

#### reject_unknown_fields

When true, typed class/struct decoding rejects maps containing unknown fields (or extra trailing array elements in `struct_as_array` mode).

#### strict_float32

When true, decoding into `f32` rejects `float 64` or integer values that cannot be represented losslessly in 32-bit float.

#### struct_as_array

When true, typed class/struct decoding reads structs/classes from positional MessagePack arrays instead of maps.

#### validate_utf8

When true, validates that every decoded MessagePack `str` contains valid UTF-8.

#### strict

Returns options with strict validation enabled (UTF-8, no unknown fields, no duplicate keys).

#### unlimited

Returns options with element, collection, and payload byte limits disabled (for trusted large inputs).

```js
// Stateful streaming MessagePack decoder over a byte slice (`String`, `ByteBuffer`, or `&[u8]`).
+ class Decoder {
    // Maximum allowed container nesting depth.
    + max_depth: uint
    // Decoding options (limits and strict validation flags).
    + options: DecodeOptions
    // Current byte offset in `source`.
    + pos: uint
    // Source byte view.
    + source: &[u8]

    // Decodes the next MessagePack value from the stream and advances `pos`.
    + fn decode() Value !Error
    // Decodes all remaining MessagePack values from the current position until EOF.
    + fn decode_all() Array[Value] !Error
    // Decodes all remaining MessagePack values from the current position until EOF directly into `Array[T]`.
    + fn decode_all_to[T]() Array[T] !Error
    // Decodes the next MessagePack value from the stream directly into `T` and advances `pos`.
    + fn decode_to[T]() T !Error
    // Creates a new decoder over byte slice `source` with optional `options`.
    + static fn from_bytes(source: &[u8], options: DecodeOptions (.{})) Decoder
    // Returns true when all bytes have been consumed.
    + get is_eof: bool
    // Creates a new decoder positioned at byte 0 of `source`.
    + static fn new(source: &[u8], max_depth: uint (MAX_DEPTH)) Decoder
    // Creates a new decoder positioned at byte 0 of `source` with custom `options`.
    + static fn new_with(source: &[u8], options: DecodeOptions) Decoder
    // Returns the `Kind` of the next MessagePack value without advancing `pos`.
    + fn peek_kind() Kind !Error
    // Returns the next MessagePack wire tag byte without advancing `pos`.
    + fn peek_tag() u8 !Error
    // Advances past the next complete MessagePack value and returns a zero-copy `&[u8]` slice covering its exact encoded wire bytes. Leaves `pos` unchanged on error.
    + fn raw_frame() &[u8] !Error
    // Reads an array header (`fixarray` / `array 16` / `array 32`), validates remaining bytes and `options.max_collection_size`, advances `pos`, and returns the element count.
    + fn read_array_header() uint !Error
    // Reads a MessagePack binary payload into a `String` and advances `pos`.
    + fn read_bin() String !Error
    // Reads a MessagePack binary payload as a zero-copy `&[u8]` view into `source` and advances `pos`.
    + fn read_bin_view() &[u8] !Error
    // Reads a MessagePack boolean and advances `pos`.
    + fn read_bool() bool !Error
    // Reads a MessagePack extension into an owned `Ext` and advances `pos`.
    + fn read_ext() Ext !Error
    // Reads a MessagePack extension as a zero-copy `ExtView` referencing `source` and advances `pos`.
    + fn read_ext_view() ExtView !Error
    // Reads a 32-bit float (accepting `float 32`, range-checked `float 64`, or integers) and advances `pos`.
    + fn read_f32() f32 !Error
    // Reads a 64-bit float (accepting `float 64`, `float 32`, or integers) and advances `pos`.
    + fn read_f64() f64 !Error
    // Reads a signed 64-bit integer from any compatible MessagePack integer format and advances `pos`.
    + fn read_int() i64 !Error
    // Reads a map header (`fixmap` / `map 16` / `map 32`), validates remaining bytes and `options.max_collection_size`, advances `pos`, and returns the key/value pair count.
    + fn read_map_header() uint !Error
    // Reads a MessagePack `nil` (`0xc0`) and advances `pos`.
    + fn read_nil() void !Error
    // Reads a MessagePack string into a newly allocated `String` and advances `pos`.
    + fn read_str() String !Error
    // Reads a MessagePack string as a zero-copy `&[u8]` view into `source` and advances `pos`.
    + fn read_str_view() &[u8] !Error
    // Reads a MessagePack Timestamp (`ext` type `-1`) directly from wire bytes without intermediate allocations.
    + fn read_timestamp() Timestamp !Error
    // Reads an unsigned 64-bit integer from any non-negative MessagePack integer format and advances `pos`.
    + fn read_uint() u64 !Error
    // Returns the number of unread bytes remaining.
    + get remaining: uint
    // Resets the cursor back to byte 0.
    + fn reset() void
    // Replaces the source byte slice and resets the cursor to byte 0 for decoder reuse.
    + fn reset_with(source: &[u8]) void
    // Replaces the decoder's `options` and keeps `max_depth` synchronized with `options.max_depth`.
    + fn set_options(options: DecodeOptions) void
    // Skips the next complete MessagePack value without allocating a `Value` tree and advances `pos`.
    + fn skip() void !Error
}
```

### Decoder

Stateful streaming MessagePack decoder over a byte slice (`String`, `ByteBuffer`, or `&[u8]`).

Provides both high-level decoding (`decode`, `decode_to[T]`, `decode_all`) and zero-copy
low-level streaming primitives (`peek_tag`, `peek_kind`, `read_*`, `skip`, `raw_frame`).

All methods are transactional on error: if decoding, reading, skipping, or typed conversion
fails, `pos` is left unchanged.

#### max_depth

Maximum allowed container nesting depth.

#### options

Decoding options (limits and strict validation flags).

#### pos

Current byte offset in `source`.

#### source

Source byte view.

#### decode

Decodes the next MessagePack value from the stream and advances `pos`.

Leaves `pos` unchanged on error.

#### decode_all

Decodes all remaining MessagePack values from the current position until EOF.

#### decode_all_to

Decodes all remaining MessagePack values from the current position until EOF directly into `Array[T]`.

#### decode_to

Decodes the next MessagePack value from the stream directly into `T` and advances `pos`.

Leaves `pos` unchanged on any wire, limit, or type-conversion error.

#### from_bytes

Creates a new decoder over byte slice `source` with optional `options`.

#### is_eof

Returns true when all bytes have been consumed.

#### new

Creates a new decoder positioned at byte 0 of `source`.

#### new_with

Creates a new decoder positioned at byte 0 of `source` with custom `options`.

#### peek_kind

Returns the `Kind` of the next MessagePack value without advancing `pos`.

Throws `.truncated` at EOF or `.invalid_format` on the reserved `0xc1` byte.

#### peek_tag

Returns the next MessagePack wire tag byte without advancing `pos`.

Throws `.truncated` at EOF.

#### raw_frame

Advances past the next complete MessagePack value and returns a zero-copy `&[u8]` slice
covering its exact encoded wire bytes. Leaves `pos` unchanged on error.

#### read_array_header

Reads an array header (`fixarray` / `array 16` / `array 32`), validates remaining bytes and
`options.max_collection_size`, advances `pos`, and returns the element count.

#### read_bin

Reads a MessagePack binary payload into a `String` and advances `pos`.

#### read_bin_view

Reads a MessagePack binary payload as a zero-copy `&[u8]` view into `source` and advances `pos`.

Enforces `options.max_payload_bytes`.

#### read_bool

Reads a MessagePack boolean and advances `pos`.

#### read_ext

Reads a MessagePack extension into an owned `Ext` and advances `pos`.

#### read_ext_view

Reads a MessagePack extension as a zero-copy `ExtView` referencing `source` and advances `pos`.

Enforces `options.max_payload_bytes`.

#### read_f32

Reads a 32-bit float (accepting `float 32`, range-checked `float 64`, or integers) and advances `pos`.

When `options.strict_float32` is true, rejects `float 64` or integers that lose precision in `f32`.

#### read_f64

Reads a 64-bit float (accepting `float 64`, `float 32`, or integers) and advances `pos`.

#### read_int

Reads a signed 64-bit integer from any compatible MessagePack integer format and advances `pos`.

#### read_map_header

Reads a map header (`fixmap` / `map 16` / `map 32`), validates remaining bytes and
`options.max_collection_size`, advances `pos`, and returns the key/value pair count.

#### read_nil

Reads a MessagePack `nil` (`0xc0`) and advances `pos`.

#### read_str

Reads a MessagePack string into a newly allocated `String` and advances `pos`.

#### read_str_view

Reads a MessagePack string as a zero-copy `&[u8]` view into `source` and advances `pos`.

Enforces `options.max_string_bytes` and `options.validate_utf8`.

#### read_timestamp

Reads a MessagePack Timestamp (`ext` type `-1`) directly from wire bytes without intermediate allocations.

#### read_uint

Reads an unsigned 64-bit integer from any non-negative MessagePack integer format and advances `pos`.

#### remaining

Returns the number of unread bytes remaining.

#### reset

Resets the cursor back to byte 0.

#### reset_with

Replaces the source byte slice and resets the cursor to byte 0 for decoder reuse.

#### set_options

Replaces the decoder's `options` and keeps `max_depth` synchronized with `options.max_depth`.

#### skip

Skips the next complete MessagePack value without allocating a `Value` tree and advances `pos`.

Enforces all limits and validation flags in `options`. Leaves `pos` unchanged on error.

```js
// Configuration options controlling encoding behavior and safety limits.
+ struct EncodeOptions {
    // When true, encodes `f64` values as `float 32` when lossless.
    + compact_floats: bool
    // Maximum allowed container nesting depth (defaults to `MAX_DEPTH = 128`).
    + max_depth: uint
    // When true, sorts map keys deterministically for canonical output.
    + sort_map_keys: bool
    // When true, encodes structs/classes as positional arrays instead of maps.
    + struct_as_array: bool

    // Returns options for deterministic canonical encoding (`sort_map_keys: true`).
    + static fn canonical() EncodeOptions
    // Returns options for compact encoding (`struct_as_array: true`, `compact_floats: true`).
    + static fn compact() EncodeOptions
}
```

### EncodeOptions

Configuration options controlling encoding behavior and safety limits.

- `max_depth`: maximum container nesting depth (defaults to `MAX_DEPTH = 128`, clamped to `1024`).
- `struct_as_array`: when true, encodes structs and classes as compact positional MessagePack
  arrays `[field0, field1, ...]` instead of key/value maps (still skipping `$tag(msgpack: "-")`).
- `compact_floats`: when true, encodes `f64` values as 32-bit `float 32` (`0xca`) whenever
  they round-trip through `f32` without precision loss.
- `sort_map_keys`: when true, sorts map entries deterministically by key before encoding
  for canonical/reproducible output (`HashMap`, `FlatMap`, `Map[Value]`, `Value` maps, `json.Value` maps).

#### compact_floats

When true, encodes `f64` values as `float 32` when lossless.

#### max_depth

Maximum allowed container nesting depth (defaults to `MAX_DEPTH = 128`).

#### sort_map_keys

When true, sorts map keys deterministically for canonical output.

#### struct_as_array

When true, encodes structs/classes as positional arrays instead of maps.

#### canonical

Returns options for deterministic canonical encoding (`sort_map_keys: true`).

#### compact

Returns options for compact encoding (`struct_as_array: true`, `compact_floats: true`).

```js
// Streaming MessagePack encoder writing sequentially into a `ByteBuffer`.
+ class Encoder {
    // Underlying output buffer.
    + buffer: ByteBuffer
    // Encoding options applied by `encode` and `try_encode`.
    + options: EncodeOptions

    // Clears the underlying buffer for reuse.
    + fn clear() void
    // Encodes `value` and appends it to the stream.
    + fn encode[T](value: T) void
    // Consumes the buffer and returns the encoded bytes as a `String` without copying.
    + fn into_string() String
    // Returns the number of bytes written so far.
    + get length: uint
    // Creates a new encoder backed by a fresh `ByteBuffer`.
    + static fn new(capacity: uint (128)) Encoder
    // Creates a new encoder backed by a fresh `ByteBuffer` with custom `options`.
    + static fn new_with(options: EncodeOptions, capacity: uint (128)) Encoder
    // Resets the encoder buffer for reuse (retains allocated capacity).
    + fn reset() void
    // Creates an encoder that appends directly to an existing `ByteBuffer`.
    + static fn to_buffer(buffer: ByteBuffer) Encoder
    // Creates an encoder that appends directly to `buffer` with custom `options`.
    + static fn to_buffer_with(buffer: ByteBuffer, options: EncodeOptions) Encoder
    // Copies the encoded bytes into a new `String`.
    + fn to_string() String
    // Fallibly encodes `value` and appends it to the stream; rolls back on error.
    + fn try_encode(value: $T, max_depth: uint (MAX_DEPTH)) void !Error
    // Returns a zero-copy read-only byte view of the encoded bytes so far.
    + fn view() &[u8]
    // Writes an array header for `count` upcoming elements (`fixarray` / `array 16` / `array 32`).
    + fn write_array_header(count: uint) void
    // Writes raw binary bytes (`bin 8` / `bin 16` / `bin 32`).
    + fn write_bin(v: local &[u8]) void
    // Writes only the binary header for `len` upcoming bytes (`bin 8` / `bin 16` / `bin 32`).
    + fn write_bin_header(len: uint) void
    // Writes a MessagePack boolean.
    + fn write_bool(v: bool) void
    // Writes an extension value (`fixext 1/2/4/8/16` or `ext 8/16/32`).
    + fn write_ext(ext_type: i8, data: local &[u8]) void
    // Writes only the extension header (`fixext 1/2/4/8/16` or `ext 8/16/32`) and type code for `len` upcoming bytes.
    + fn write_ext_header(ext_type: i8, len: uint) void
    // Writes a 32-bit IEEE 754 float (`0xca`).
    + fn write_f32(v: f32) void
    // Writes a 64-bit IEEE 754 float (`0xcb`).
    + fn write_f64(v: f64) void
    // Writes `v` as a 32-bit float (`0xca`) if lossless, or a 64-bit float (`0xcb`) otherwise.
    + fn write_f64_compact(v: f64) void
    // Writes a signed 64-bit integer in shortest MessagePack form.
    + fn write_int(v: i64) void
    // Writes a map header for `count` upcoming key/value pairs (`fixmap` / `map 16` / `map 32`).
    + fn write_map_header(count: uint) void
    // Writes a MessagePack `nil` (`0xc0`).
    + fn write_nil() void
    // Appends raw pre-encoded MessagePack bytes (or payload bytes following a `write_*_header` call) verbatim.
    + fn write_raw(data: local &[u8]) void
    // Writes a UTF-8 string (`fixstr` / `str 8` / `str 16` / `str 32`).
    + fn write_str(v: local &[u8]) void
    // Writes only the string header for `len` upcoming UTF-8 bytes (`fixstr` / `str 8` / `str 16` / `str 32`).
    + fn write_str_header(len: uint) void
    // Writes a MessagePack Timestamp (`ext` type `-1`) in shortest 32/64/96-bit form.
    + fn write_timestamp(ts: Timestamp) void
    // Writes an unsigned 64-bit integer in shortest MessagePack form.
    + fn write_uint(v: u64) void
}
```

### Encoder

Streaming MessagePack encoder writing sequentially into a `ByteBuffer`.

Use `Encoder` to write multiple concatenated MessagePack objects or build custom
wire payloads without constructing intermediate `Value` trees.

#### buffer

Underlying output buffer.

#### options

Encoding options applied by `encode` and `try_encode`.

#### clear

Clears the underlying buffer for reuse.

#### encode

Encodes `value` and appends it to the stream.

#### into_string

Consumes the buffer and returns the encoded bytes as a `String` without copying.

#### length

Returns the number of bytes written so far.

#### new

Creates a new encoder backed by a fresh `ByteBuffer`.

#### new_with

Creates a new encoder backed by a fresh `ByteBuffer` with custom `options`.

#### reset

Resets the encoder buffer for reuse (retains allocated capacity).

#### to_buffer

Creates an encoder that appends directly to an existing `ByteBuffer`.

#### to_buffer_with

Creates an encoder that appends directly to `buffer` with custom `options`.

#### to_string

Copies the encoded bytes into a new `String`.

#### try_encode

Fallibly encodes `value` and appends it to the stream; rolls back on error.

#### view

Returns a zero-copy read-only byte view of the encoded bytes so far.

#### write_array_header

Writes an array header for `count` upcoming elements (`fixarray` / `array 16` / `array 32`).

#### write_bin

Writes raw binary bytes (`bin 8` / `bin 16` / `bin 32`).

#### write_bin_header

Writes only the binary header for `len` upcoming bytes (`bin 8` / `bin 16` / `bin 32`).

#### write_bool

Writes a MessagePack boolean.

#### write_ext

Writes an extension value (`fixext 1/2/4/8/16` or `ext 8/16/32`).

#### write_ext_header

Writes only the extension header (`fixext 1/2/4/8/16` or `ext 8/16/32`) and type code for `len` upcoming bytes.

#### write_f32

Writes a 32-bit IEEE 754 float (`0xca`).

#### write_f64

Writes a 64-bit IEEE 754 float (`0xcb`).

#### write_f64_compact

Writes `v` as a 32-bit float (`0xca`) if lossless, or a 64-bit float (`0xcb`) otherwise.

#### write_int

Writes a signed 64-bit integer in shortest MessagePack form.

#### write_map_header

Writes a map header for `count` upcoming key/value pairs (`fixmap` / `map 16` / `map 32`).

#### write_nil

Writes a MessagePack `nil` (`0xc0`).

#### write_raw

Appends raw pre-encoded MessagePack bytes (or payload bytes following a `write_*_header` call) verbatim.

#### write_str

Writes a UTF-8 string (`fixstr` / `str 8` / `str 16` / `str 32`).

#### write_str_header

Writes only the string header for `len` upcoming UTF-8 bytes (`fixstr` / `str 8` / `str 16` / `str 32`).

#### write_timestamp

Writes a MessagePack Timestamp (`ext` type `-1`) in shortest 32/64/96-bit form.

#### write_uint

Writes an unsigned 64-bit integer in shortest MessagePack form.

```js
// Thrown when decoding, encoding, validating, or converting MessagePack data fails.
+ union Error {
    truncated(String, uint)
    invalid_format(String, uint)
    depth_limit(String, uint)
    type_mismatch(String)
    trailing_data(String, uint)
    missing_field(String)

    + get message: String
    + get offset: uint
    + fn to_string() String
}
```

### Error

Thrown when decoding, encoding, validating, or converting MessagePack data fails.

- `truncated(message, offset)`: the input ended before a value or its payload finished, or a fixed output slice was too small.
- `invalid_format(message, offset)`: an invalid format byte (such as `0xc1`), invalid UTF-8, duplicate key, limit violation, or malformed extension payload was encountered.
- `depth_limit(message, offset)`: containers were nested deeper than the configured depth limit (`MAX_DEPTH`), or a cyclic reference was detected.
- `type_mismatch(message)`: a decoded value cannot be converted to the requested type, overflows its range, or has an unknown field in strict mode.
- `trailing_data(message, offset)`: unread bytes remained after decoding a single value.
- `missing_field(message)`: a required field on a target class or struct was absent from the map.

```js
// A MessagePack extension value (`ext`) consisting of a signed 8-bit type code and raw bytes.
+ class Ext {
    // Raw extension payload bytes.
    + data: String
    // Extension type code (`-128 .. 127`).
    + type: i8

    // Returns true when both extension values have the same type code and payload bytes.
    + fn equals(other: Ext) bool
    // Creates an `Ext` value by copying `data`.
    + static fn new(type: i8, data: local &[u8]) Ext
}
```

### Ext

A MessagePack extension value (`ext`) consisting of a signed 8-bit type code and raw bytes.

Type codes `-128 .. -1` are reserved by the MessagePack specification (`-1` is Timestamp);
`0 .. 127` are application-defined.

#### data

Raw extension payload bytes.

#### type

Extension type code (`-128 .. 127`).

#### equals

Returns true when both extension values have the same type code and payload bytes.

#### new

Creates an `Ext` value by copying `data`.

```js
// Zero-copy view of a MessagePack extension value (`ext`) returned by `Decoder.read_ext_view()`.
+ struct ExtView {
    // Raw extension payload bytes referencing the source buffer.
    + data: &[u8]
    // Extension type code (`-128 .. 127`).
    + type: i8

    // Converts this view into an owned `Ext` by copying the payload bytes.
    + fn to_ext() Ext
}
```

### ExtView

Zero-copy view of a MessagePack extension value (`ext`) returned by `Decoder.read_ext_view()`.

References the decoder's underlying source bytes directly without allocating a `String`.

#### data

Raw extension payload bytes referencing the source buffer.

#### type

Extension type code (`-128 .. 127`).

#### to_ext

Converts this view into an owned `Ext` by copying the payload bytes.

```js
// A single key/value pair inside a MessagePack map.
+ class MapEntry {
    // Entry key.
    + key: Value
    // Entry value.
    + value: Value

    // Returns true when both key and value are equal.
    + fn equals(other: MapEntry) bool
    // Creates a `MapEntry` with `key` and `value`.
    + static fn new(key: Value, value: Value) MapEntry
}
```

### MapEntry

A single key/value pair inside a MessagePack map.

MessagePack maps allow arbitrary value types as keys (strings, integers, booleans, arrays, etc.)
and preserve entry order.

#### key

Entry key.

#### value

Entry value.

#### equals

Returns true when both key and value are equal.

#### new

Creates a `MapEntry` with `key` and `value`.

```js
// Streaming MessagePack decoder backed by any `io.Reader` (files, pipes, sockets, `ByteReader`).
+ class StreamDecoder {
    // Decoding options applied to every decoded value.
    + options: DecodeOptions

    // Total number of bytes consumed from the stream so far.
    + get bytes_consumed: uint
    // Reads and decodes the next MessagePack value from the stream, throwing `.msgpack(.truncated)` on EOF.
    + fn decode() Value !StreamError
    // Reads and decodes the next MessagePack value directly into `T`, throwing `.msgpack(.truncated)` on EOF.
    + fn decode_to[T]() T !StreamError
    // Creates a new streaming decoder reading from `reader` with optional `options`.
    + static fn new(reader: Reader, options: DecodeOptions (.{})) StreamDecoder
    // Reads and decodes the next MessagePack value from the stream, or returns `null` on clean EOF.
    + fn next() ?Value !StreamError
    // Reads and decodes the next MessagePack value from the stream directly into `T`, or returns `null` on clean EOF.
    + fn next_to[T]() ?T !StreamError
    // Replaces the underlying `io.Reader` and resets stream state while reusing internal buffers.
    + fn reset(reader: Reader) void
    // Skips the next complete MessagePack value in the stream; returns `false` on clean EOF.
    + fn skip() bool !StreamError
}
```

### StreamDecoder

Streaming MessagePack decoder backed by any `io.Reader` (files, pipes, sockets, `ByteReader`).

Reads objects one at a time without buffering the entire stream in memory, while enforcing
all `DecodeOptions` limits before allocating large payloads.

#### options

Decoding options applied to every decoded value.

#### bytes_consumed

Total number of bytes consumed from the stream so far.

#### decode

Reads and decodes the next MessagePack value from the stream, throwing `.msgpack(.truncated)` on EOF.

#### decode_to

Reads and decodes the next MessagePack value directly into `T`, throwing `.msgpack(.truncated)` on EOF.

#### new

Creates a new streaming decoder reading from `reader` with optional `options`.

#### next

Reads and decodes the next MessagePack value from the stream, or returns `null` on clean EOF.

#### next_to

Reads and decodes the next MessagePack value from the stream directly into `T`, or returns `null` on clean EOF.

#### reset

Replaces the underlying `io.Reader` and resets stream state while reusing internal buffers.

#### skip

Skips the next complete MessagePack value in the stream; returns `false` on clean EOF.

```js
// Buffered streaming MessagePack encoder writing to any `io.Writer` (files, sockets, pipes).
+ class StreamEncoder {
    // Encoding options applied to every encoded value.
    + options: EncodeOptions

    // Number of bytes currently buffered awaiting `flush()`.
    + get buffered_bytes: uint
    // Total bytes written (both flushed and currently buffered).
    + get bytes_written: uint
    // Fallibly encodes `value` into the stream buffer and auto-flushes when full.
    + fn encode(value: $T) void !StreamError
    // Flushes all buffered bytes to the underlying `io.Writer`.
    + fn flush() void !io:IoError
    // Creates a new buffered streaming encoder targeting `writer`.
    + static fn new(writer: Writer, options: EncodeOptions (.{}), buffer_size: uint (4096)) StreamEncoder
    // Replaces the target `io.Writer`, clears any buffered bytes, and resets counters while retaining buffer capacity.
    + fn reset(writer: Writer) void
    // Writes an array header for `count` upcoming elements (`fixarray` / `array 16` / `array 32`).
    + fn write_array_header(count: uint) void !StreamError
    // Writes raw binary bytes (`bin 8` / `bin 16` / `bin 32`).
    + fn write_bin(v: local &[u8]) void !StreamError
    // Writes a MessagePack boolean.
    + fn write_bool(v: bool) void !StreamError
    // Writes an extension value (`fixext 1/2/4/8/16` or `ext 8/16/32`).
    + fn write_ext(ext_type: i8, data: local &[u8]) void !StreamError
    // Writes a 32-bit IEEE 754 float (`0xca`).
    + fn write_f32(v: f32) void !StreamError
    // Writes a 64-bit IEEE 754 float (`0xcb`, or `0xca` when `options.compact_floats` is true and lossless).
    + fn write_f64(v: f64) void !StreamError
    // Writes a signed 64-bit integer in shortest MessagePack form.
    + fn write_int(v: i64) void !StreamError
    // Writes a map header for `count` upcoming key/value pairs (`fixmap` / `map 16` / `map 32`).
    + fn write_map_header(count: uint) void !StreamError
    // Writes a MessagePack `nil` (`0xc0`).
    + fn write_nil() void !StreamError
    // Appends raw pre-encoded MessagePack bytes verbatim.
    + fn write_raw(data: local &[u8]) void !StreamError
    // Writes a UTF-8 string (`fixstr` / `str 8` / `str 16` / `str 32`).
    + fn write_str(v: local &[u8]) void !StreamError
    // Writes a MessagePack Timestamp (`ext` type `-1`) in shortest 32/64/96-bit form.
    + fn write_timestamp(ts: Timestamp) void !StreamError
    // Writes an unsigned 64-bit integer in shortest MessagePack form.
    + fn write_uint(v: u64) void !StreamError
}
```

### StreamEncoder

Buffered streaming MessagePack encoder writing to any `io.Writer` (files, sockets, pipes).

Batches encoded values into an internal reusable `ByteBuffer` and flushes automatically once
the buffer reaches `buffer_size`. Always call `flush()` when done writing to drain remaining
buffered bytes to the underlying `io.Writer`.

#### options

Encoding options applied to every encoded value.

#### buffered_bytes

Number of bytes currently buffered awaiting `flush()`.

#### bytes_written

Total bytes written (both flushed and currently buffered).

#### encode

Fallibly encodes `value` into the stream buffer and auto-flushes when full.

#### flush

Flushes all buffered bytes to the underlying `io.Writer`.

#### new

Creates a new buffered streaming encoder targeting `writer`.

#### reset

Replaces the target `io.Writer`, clears any buffered bytes, and resets counters while retaining buffer capacity.

#### write_array_header

Writes an array header for `count` upcoming elements (`fixarray` / `array 16` / `array 32`).

#### write_bin

Writes raw binary bytes (`bin 8` / `bin 16` / `bin 32`).

#### write_bool

Writes a MessagePack boolean.

#### write_ext

Writes an extension value (`fixext 1/2/4/8/16` or `ext 8/16/32`).

#### write_f32

Writes a 32-bit IEEE 754 float (`0xca`).

#### write_f64

Writes a 64-bit IEEE 754 float (`0xcb`, or `0xca` when `options.compact_floats` is true and lossless).

#### write_int

Writes a signed 64-bit integer in shortest MessagePack form.

#### write_map_header

Writes a map header for `count` upcoming key/value pairs (`fixmap` / `map 16` / `map 32`).

#### write_nil

Writes a MessagePack `nil` (`0xc0`).

#### write_raw

Appends raw pre-encoded MessagePack bytes verbatim.

#### write_str

Writes a UTF-8 string (`fixstr` / `str 8` / `str 16` / `str 32`).

#### write_timestamp

Writes a MessagePack Timestamp (`ext` type `-1`) in shortest 32/64/96-bit form.

#### write_uint

Writes an unsigned 64-bit integer in shortest MessagePack form.

```js
// Thrown by streaming I/O APIs (`StreamDecoder`, `decode_from`, `try_encode_into`) that can fail with either an underlying `io.IoError` or a `msgpack.Error`.
+ union StreamError {
    io(IoError)
    msgpack(Error)

    // Returns true when the failure originated from the underlying `io.Reader` or `io.Writer`.
    + get is_io: bool
    // Returns true when the failure is a MessagePack format, limit, or conversion error.
    + get is_msgpack: bool
    // Human-readable error message.
    + get message: String
    + fn to_string() String
}
```

### StreamError

Thrown by streaming I/O APIs (`StreamDecoder`, `decode_from`, `try_encode_into`)
that can fail with either an underlying `io.IoError` or a `msgpack.Error`.

#### is_io

Returns true when the failure originated from the underlying `io.Reader` or `io.Writer`.

#### is_msgpack

Returns true when the failure is a MessagePack format, limit, or conversion error.

#### message

Human-readable error message.

```js
// A MessagePack Timestamp extension value (`ext` type `-1`).
+ class Timestamp {
    // Sub-second nanoseconds in `0 .. 999_999_999`.
    + nanoseconds: u32
    // Whole seconds since the Unix epoch (may be negative for dates before 1970).
    + seconds: i64

    // Compares two timestamps chronologically, returning `-1`, `0`, or `1`.
    + fn compare(other: Timestamp) int
    // Returns true when both timestamps represent the exact same instant.
    + fn equals(other: Timestamp) bool
    // Converts a `time.DateTime` to a `Timestamp` (microsecond precision).
    + static fn from_datetime(dt: DateTime) Timestamp
    // Decodes a `Timestamp` from a MessagePack `Ext` (must have `type == -1` and 4, 8, or 12 bytes).
    + static fn from_ext(ext: Ext) Timestamp !Error
    // Decodes a `Timestamp` from raw extension bytes (`ext_type` must be `-1` and `data` 4, 8, or 12 bytes).
    + static fn from_ext_bytes(ext_type: i8, data: local &[u8]) Timestamp !Error
    // Creates a `Timestamp` from signed milliseconds since the Unix epoch.
    + static fn from_unix_ms(ms: i64) Timestamp
    // Creates a `Timestamp` from signed nanoseconds since the Unix epoch.
    + static fn from_unix_ns(ns: i64) Timestamp
    // Creates a `Timestamp` from signed microseconds since the Unix epoch.
    + static fn from_unix_us(us: i64) Timestamp
    // Returns true when this timestamp is later than `other`; backs `>`.
    + fn greater_than(other: Timestamp) bool
    // Returns true when this timestamp is earlier than `other`; backs `<`.
    + fn less_than(other: Timestamp) bool
    // Creates a validated `Timestamp`, throwing `.invalid_format` if `nanoseconds > 999_999_999`.
    + static fn new(seconds: i64, nanoseconds: u32 (0)) Timestamp !Error
    // Returns the current UTC wall-clock time as a `Timestamp` with nanosecond precision.
    + static fn now() Timestamp
    // Converts this `Timestamp` to a UTC `time.DateTime` (truncated to microseconds).
    + fn to_datetime() DateTime !Error
    // Encodes this timestamp as a MessagePack `Ext` (`type = -1`) in shortest 32/64/96-bit form.
    + fn to_ext() Ext
    // Formats this `Timestamp` as an RFC 3339 / ISO-8601 UTC string with nanosecond precision when non-zero (e.g. `"2020-01-01T00:00:00Z"` or `"2020-01-01T00:00:00.500000000Z"`).
    + fn to_iso8601() String !Error
    // Formats this timestamp as ISO-8601 UTC if in `DateTime` range, or `timestamp(sec.nanos)` otherwise.
    + fn to_string() String
    // Fallibly encodes this timestamp as a MessagePack `Ext` (`type = -1`) in shortest 32/64/96-bit form.
    + fn try_to_ext() Ext !Error
    // Converts this `Timestamp` to signed milliseconds since the Unix epoch (truncated toward negative infinity).
    + fn unix_ms() i64 !Error
    // Converts this `Timestamp` to signed nanoseconds since the Unix epoch.
    + fn unix_ns() i64 !Error
    // Converts this `Timestamp` to signed microseconds since the Unix epoch (truncated toward negative infinity).
    + fn unix_us() i64 !Error
}
```

### Timestamp

A MessagePack Timestamp extension value (`ext` type `-1`).

Stores seconds since the Unix epoch (`1970-01-01T00:00:00Z`) and non-negative nanoseconds
in the range `0 .. 999_999_999`. Encodes automatically in the shortest of the 32-bit,
64-bit, or 96-bit timestamp formats.

#### nanoseconds

Sub-second nanoseconds in `0 .. 999_999_999`.

#### seconds

Whole seconds since the Unix epoch (may be negative for dates before 1970).

#### compare

Compares two timestamps chronologically, returning `-1`, `0`, or `1`.

#### equals

Returns true when both timestamps represent the exact same instant.

#### from_datetime

Converts a `time.DateTime` to a `Timestamp` (microsecond precision).

#### from_ext

Decodes a `Timestamp` from a MessagePack `Ext` (must have `type == -1` and 4, 8, or 12 bytes).

#### from_ext_bytes

Decodes a `Timestamp` from raw extension bytes (`ext_type` must be `-1` and `data` 4, 8, or 12 bytes).

#### from_unix_ms

Creates a `Timestamp` from signed milliseconds since the Unix epoch.

#### from_unix_ns

Creates a `Timestamp` from signed nanoseconds since the Unix epoch.

#### from_unix_us

Creates a `Timestamp` from signed microseconds since the Unix epoch.

#### greater_than

Returns true when this timestamp is later than `other`; backs `>`.

#### less_than

Returns true when this timestamp is earlier than `other`; backs `<`.

#### new

Creates a validated `Timestamp`, throwing `.invalid_format` if `nanoseconds > 999_999_999`.

#### now

Returns the current UTC wall-clock time as a `Timestamp` with nanosecond precision.

#### to_datetime

Converts this `Timestamp` to a UTC `time.DateTime` (truncated to microseconds).

Throws `.invalid_format` if `nanoseconds > 999_999_999`, or `.type_mismatch` if the
resulting timestamp lies outside the `i64` microsecond or `time.DateTime` range.

#### to_ext

Encodes this timestamp as a MessagePack `Ext` (`type = -1`) in shortest 32/64/96-bit form.

Panics if `nanoseconds > 999_999_999`; use `try_to_ext()` for fallible validation.

#### to_iso8601

Formats this `Timestamp` as an RFC 3339 / ISO-8601 UTC string with nanosecond precision
when non-zero (e.g. `"2020-01-01T00:00:00Z"` or `"2020-01-01T00:00:00.500000000Z"`).

Throws `.invalid_format` if `nanoseconds > 999_999_999`, or `.type_mismatch` if out of `DateTime` range.

#### to_string

Formats this timestamp as ISO-8601 UTC if in `DateTime` range, or `timestamp(sec.nanos)` otherwise.

#### try_to_ext

Fallibly encodes this timestamp as a MessagePack `Ext` (`type = -1`) in shortest 32/64/96-bit form.

Throws `.invalid_format` if `nanoseconds > 999_999_999`.

#### unix_ms

Converts this `Timestamp` to signed milliseconds since the Unix epoch (truncated toward negative infinity).

Throws `.invalid_format` if `nanoseconds > 999_999_999`, or `.type_mismatch` on `i64` overflow.

#### unix_ns

Converts this `Timestamp` to signed nanoseconds since the Unix epoch.

Throws `.invalid_format` if `nanoseconds > 999_999_999`, or `.type_mismatch` on `i64` overflow.

#### unix_us

Converts this `Timestamp` to signed microseconds since the Unix epoch (truncated toward negative infinity).

Throws `.invalid_format` if `nanoseconds > 999_999_999`, or `.type_mismatch` on `i64` overflow.

```js
// A dynamically typed MessagePack value covering every type in the MessagePack specification.
+ class Value {
    // The MessagePack kind held by this value.
    ~ kind: Kind

    // Returns the array items held, or an empty array when not an array.
    + get array: Array[Value]
    // Returns the array items held, throwing `.type_mismatch` otherwise.
    + fn array_value() Array[Value] !Error
    // Returns the binary bytes held, or `""` when not binary.
    + get bin: String
    // Returns the binary bytes held, throwing `.type_mismatch` otherwise.
    + fn bin_value() String !Error
    // Returns the boolean held, or `false` if not a boolean.
    + get bool: bool
    // Returns the boolean held, throwing `.type_mismatch` otherwise.
    + fn bool_value() bool !Error
    // Encodes this value to MessagePack bytes.
    + fn encode() String
    // Encodes this value directly into the caller-provided mutable byte slice `out`, returning bytes written.
    + fn encode_in(out: local mut &[u8], max_depth: uint (MAX_DEPTH)) uint !Error
    // Encodes this value to MessagePack bytes and writes them to `out`.
    + fn encode_into(out: Writer) uint !io:IoError
    // Encodes this value to MessagePack bytes using `options`.
    + fn encode_with(options: EncodeOptions) String
    // Returns the ordered map entries held, or an empty array when not a map.
    + get entries: Array[MapEntry]
    // Returns the ordered map entries held, throwing `.type_mismatch` otherwise.
    + fn entries_value() Array[MapEntry] !Error
    // Deep structural equality with cycle and depth protection; backs `==`.
    + fn equals(other: Value) bool
    // Returns the extension value held, or a zero `Ext` when not an extension.
    + get ext: Ext
    // Returns the extension value held, throwing `.type_mismatch` otherwise.
    + fn ext_value() Ext !Error
    // Returns the number held as `f64`, or `0.0` when not a number.
    + get float: f64
    // Returns the number held as `f32`, or `0.0` when not a number.
    + get float32: f32
    // Returns the number held as `f32`, throwing `.type_mismatch` on overflow or non-number.
    + fn float32_value() f32 !Error
    // Returns the number held as `f64`, accepting `float`, `int`, or `uint`.
    + fn float_value() f64 !Error
    // Creates an array value (`array`).
    + static fn from_array(items: Array[Value] (.{})) Value
    // Creates a binary byte-array value (`bin`).
    + static fn from_bin(v: local &[u8]) Value
    // Creates a boolean value.
    + static fn from_bool(v: bool) Value
    // Creates a map value (`map`) from an ordered list of `MapEntry` pairs (supports non-string keys).
    + static fn from_entries(entries: Array[MapEntry] (.{})) Value
    // Creates an extension value (`ext`).
    + static fn from_ext(ext_type: i8, data: local &[u8]) Value
    // Creates a 32-bit floating-point value (encoded as MessagePack `float 32`).
    + static fn from_f32(v: f32) Value
    // Creates a 64-bit floating-point value (encoded as MessagePack `float 64`).
    + static fn from_f64(v: f64) Value
    // Creates a 64-bit floating-point value.
    + static fn from_float(v: f64) Value
    // Creates a signed 64-bit integer value.
    + static fn from_int(v: i64) Value
    // Parses RFC 8259 JSON text into a MessagePack `Value`.
    + static fn from_json(json_str: local &[u8]) Value !Error
    // Creates a map value (`map`) from a string-keyed `Map[Value]`.
    + static fn from_map(items: Map[Value]) Value
    // Creates a UTF-8 string value (`str`).
    + static fn from_str(v: String) Value
    // Creates a Timestamp extension value (`ext` type `-1`).
    + static fn from_timestamp(ts: Timestamp) Value
    // Creates an unsigned 64-bit integer value.
    + static fn from_uint(v: u64) Value
    // Returns the array element at `key` or the map value for string `key`, or `Value.nil()` when absent.
    + fn get(key: String | uint) Value
    // Looks up a map entry by an arbitrary `Value` key (supports integer, bool, binary, or compound keys).
    + fn get_key(key: Value) Value !Error
    // Returns true when this value is a map containing string key `key`.
    + fn has(key: String) bool
    // Returns true when this value is a map containing arbitrary `Value` key `key`.
    + fn has_key(key: Value) bool
    // Returns the integer held as `i64`, or `0` when not convertible.
    + get int: i64
    // Returns the integer held as `i64`, accepting `int` or `uint <= i64.$max`.
    + fn int_value() i64 !Error
    // Returns true when the value is an array.
    + get is_array: bool
    // Returns true when the value is binary data (`bin`).
    + get is_bin: bool
    // Returns true when the value is a boolean.
    + get is_bool: bool
    // Returns true for `nil`, empty `str`/`bin`/`ext`, and empty `array`/`map`; false for other scalars.
    + get is_empty: bool
    // Returns true when the value is an extension (`ext`).
    + get is_ext: bool
    // Returns true when the value is a float (`f32` or `f64`).
    + get is_float: bool
    // Returns true when the value is specifically a 32-bit float.
    + get is_float32: bool
    // Returns true when the value is specifically a 64-bit float.
    + get is_float64: bool
    // Returns true when the value is stored as a signed integer.
    + get is_int: bool
    // Returns true when the value is either a signed or unsigned integer.
    + get is_integer: bool
    // Returns true when the value is a map.
    + get is_map: bool
    // Returns true when the value is `nil`.
    + get is_nil: bool
    // Returns true when the value is any integer or float.
    + get is_number: bool
    // Returns true when the value is a UTF-8 string (`str`).
    + get is_str: bool
    // Returns true when the value is a Timestamp extension (`ext` with `type == -1`).
    + get is_timestamp: bool
    // Returns true when the value is stored as an unsigned integer.
    + get is_uint: bool
    // Returns the kind name: `"nil"`, `"bool"`, `"int"`, `"uint"`, `"float"`, `"str"`, `"bin"`, `"array"`, `"map"`, or `"ext"`.
    + fn kind_name() String
    // Returns byte length for `str`/`bin`/`ext`, item count for `array`/`map`, or `0` otherwise.
    + get length: uint
    // Returns string-keyed entries as a `Map[Value]`, or an empty map when not a map.
    + get map: Map[Value]
    // Returns string-keyed entries as a `Map[Value]`, throwing `.type_mismatch` when not a map.
    + fn map_value() Map[Value] !Error
    // Creates a `nil` value.
    + static fn nil() Value
    // Appends `item` to this array value. Throws `.type_mismatch` when this value is not an array.
    + fn push(item: Value) void !Error
    // Removes all entries with string `key` from this map value, returning true if any entry was removed.
    + fn remove(key: String) bool
    // Removes all entries matching arbitrary `Value` `key` from this map value, returning true if any entry was removed.
    + fn remove_key(key: Value) bool
    // Sets string `key` to `value` on this map value (updating in place if present, appending otherwise).
    + fn set(key: String, value: Value) void !Error
    // Sets arbitrary `Value` `key` to `value` on this map value (updating in place if present, appending otherwise).
    + fn set_key(key: Value, value: Value) void !Error
    // Returns the UTF-8 string held, or `""` when not a string.
    + get str: String
    // Returns the UTF-8 string held, throwing `.type_mismatch` otherwise.
    + fn str_value() String !Error
    // Alias for `str`: returns the UTF-8 string held, or `""` when not a string.
    + get string: String
    // Decodes a `Timestamp` from this value if it is an `ext` with `type == -1`.
    + fn timestamp_value() Timestamp !Error
    // Formats this MessagePack `Value` as RFC 8259 JSON text.
    + fn to_json() String !Error
    // Formats this MessagePack `Value` as JSON and writes it to `out`, returning bytes written.
    + fn to_json_into(out: Writer) uint !StreamError
    // Converts this MessagePack `Value` into a `valk.json.Value` (cycle-safe).
    + fn to_json_value() Value
    // Formats this value as a human-readable diagnostic string (safe on cyclic values).
    + fn to_string() String
    // Converts this MessagePack `Value` into a strongly typed Valk value `T`.
    + fn to_type[T]() T !Error
    // Converts this MessagePack `Value` into `T` honoring `options` (such as `reject_unknown_fields` and `reject_duplicate_keys`).
    + fn to_type_with[T](options: DecodeOptions) T !Error
    // Returns the integer held as `u64`, or `0` when negative or not an integer.
    + get uint: u64
    // Returns the integer held as `u64`, accepting `uint` or non-negative `int`.
    + fn uint_value() u64 !Error
}
```

### Value

A dynamically typed MessagePack value covering every type in the MessagePack specification.

Supports indexing with `value["key"]` (for maps) and `value[index]` (for arrays),
returning `Value.nil()` when absent. Use `*_value()` methods for strict typed extraction.

#### kind

The MessagePack kind held by this value.

#### array

Returns the array items held, or an empty array when not an array.

#### array_value

Returns the array items held, throwing `.type_mismatch` otherwise.

#### bin

Returns the binary bytes held, or `""` when not binary.

#### bin_value

Returns the binary bytes held, throwing `.type_mismatch` otherwise.

#### bool

Returns the boolean held, or `false` if not a boolean.

#### bool_value

Returns the boolean held, throwing `.type_mismatch` otherwise.

#### encode

Encodes this value to MessagePack bytes.

#### encode_in

Encodes this value directly into the caller-provided mutable byte slice `out`, returning bytes written.

#### encode_into

Encodes this value to MessagePack bytes and writes them to `out`.

#### encode_with

Encodes this value to MessagePack bytes using `options`.

#### entries

Returns the ordered map entries held, or an empty array when not a map.

#### entries_value

Returns the ordered map entries held, throwing `.type_mismatch` otherwise.

#### equals

Deep structural equality with cycle and depth protection; backs `==`.

Signed and unsigned integers representing the same numeric value compare equal.

#### ext

Returns the extension value held, or a zero `Ext` when not an extension.

#### ext_value

Returns the extension value held, throwing `.type_mismatch` otherwise.

#### float

Returns the number held as `f64`, or `0.0` when not a number.

#### float32

Returns the number held as `f32`, or `0.0` when not a number.

#### float32_value

Returns the number held as `f32`, throwing `.type_mismatch` on overflow or non-number.

#### float_value

Returns the number held as `f64`, accepting `float`, `int`, or `uint`.

#### from_array

Creates an array value (`array`).

#### from_bin

Creates a binary byte-array value (`bin`).

#### from_bool

Creates a boolean value.

#### from_entries

Creates a map value (`map`) from an ordered list of `MapEntry` pairs (supports non-string keys).

#### from_ext

Creates an extension value (`ext`).

#### from_f32

Creates a 32-bit floating-point value (encoded as MessagePack `float 32`).

#### from_f64

Creates a 64-bit floating-point value (encoded as MessagePack `float 64`).

#### from_float

Creates a 64-bit floating-point value.

#### from_int

Creates a signed 64-bit integer value.

#### from_json

Parses RFC 8259 JSON text into a MessagePack `Value`.

#### from_map

Creates a map value (`map`) from a string-keyed `Map[Value]`.

#### from_str

Creates a UTF-8 string value (`str`).

#### from_timestamp

Creates a Timestamp extension value (`ext` type `-1`).

#### from_uint

Creates an unsigned 64-bit integer value.

#### get

Returns the array element at `key` or the map value for string `key`, or `Value.nil()` when absent.

Backs `value[key]`.

#### get_key

Looks up a map entry by an arbitrary `Value` key (supports integer, bool, binary, or compound keys).

Throws `.type_mismatch` when this value is not a map, or `.missing_field` when no matching key exists.

#### has

Returns true when this value is a map containing string key `key`.

#### has_key

Returns true when this value is a map containing arbitrary `Value` key `key`.

#### int

Returns the integer held as `i64`, or `0` when not convertible.

#### int_value

Returns the integer held as `i64`, accepting `int` or `uint <= i64.$max`.

#### is_array

Returns true when the value is an array.

#### is_bin

Returns true when the value is binary data (`bin`).

#### is_bool

Returns true when the value is a boolean.

#### is_empty

Returns true for `nil`, empty `str`/`bin`/`ext`, and empty `array`/`map`; false for other scalars.

#### is_ext

Returns true when the value is an extension (`ext`).

#### is_float

Returns true when the value is a float (`f32` or `f64`).

#### is_float32

Returns true when the value is specifically a 32-bit float.

#### is_float64

Returns true when the value is specifically a 64-bit float.

#### is_int

Returns true when the value is stored as a signed integer.

#### is_integer

Returns true when the value is either a signed or unsigned integer.

#### is_map

Returns true when the value is a map.

#### is_nil

Returns true when the value is `nil`.

#### is_number

Returns true when the value is any integer or float.

#### is_str

Returns true when the value is a UTF-8 string (`str`).

#### is_timestamp

Returns true when the value is a Timestamp extension (`ext` with `type == -1`).

#### is_uint

Returns true when the value is stored as an unsigned integer.

#### kind_name

Returns the kind name: `"nil"`, `"bool"`, `"int"`, `"uint"`, `"float"`, `"str"`, `"bin"`, `"array"`, `"map"`, or `"ext"`.

#### length

Returns byte length for `str`/`bin`/`ext`, item count for `array`/`map`, or `0` otherwise.

#### map

Returns string-keyed entries as a `Map[Value]`, or an empty map when not a map.

#### map_value

Returns string-keyed entries as a `Map[Value]`, throwing `.type_mismatch` when not a map.

#### nil

Creates a `nil` value.

#### push

Appends `item` to this array value. Throws `.type_mismatch` when this value is not an array.

#### remove

Removes all entries with string `key` from this map value, returning true if any entry was removed.

#### remove_key

Removes all entries matching arbitrary `Value` `key` from this map value, returning true if any entry was removed.

#### set

Sets string `key` to `value` on this map value (updating in place if present, appending otherwise).

Throws `.type_mismatch` when this value is not a map.

#### set_key

Sets arbitrary `Value` `key` to `value` on this map value (updating in place if present, appending otherwise).

Throws `.type_mismatch` when this value is not a map.

#### str

Returns the UTF-8 string held, or `""` when not a string.

#### str_value

Returns the UTF-8 string held, throwing `.type_mismatch` otherwise.

#### string

Alias for `str`: returns the UTF-8 string held, or `""` when not a string.

#### timestamp_value

Decodes a `Timestamp` from this value if it is an `ext` with `type == -1`.

#### to_json

Formats this MessagePack `Value` as RFC 8259 JSON text.

Throws `.invalid_format` on non-finite floats (`NaN`, `±Infinity`), `.depth_limit` on
cyclic values or depth exceeding `MAX_DEPTH`, and `.type_mismatch` on non-scalar map keys.

#### to_json_into

Formats this MessagePack `Value` as JSON and writes it to `out`, returning bytes written.

#### to_json_value

Converts this MessagePack `Value` into a `valk.json.Value` (cycle-safe).

#### to_string

Formats this value as a human-readable diagnostic string (safe on cyclic values).

#### to_type

Converts this MessagePack `Value` into a strongly typed Valk value `T`.

Supports primitives, strings, `Binary`, `ByteBuffer`, `Ext`, `Timestamp`, `time.DateTime`,
`json.Value`, nullable types, enums (signed/unsigned integer and String-backed),
containers (`Array`, `HashMap`, `FlatMap`, `HashSet`, `Deque`), structs, and classes.

Field tags on classes and structs control mapping:
- `$tag(msgpack: "name")` / `` `msgpack: "name"` `` renames the map key.
- `$tag(msgpack: "-")` skips decoding and uses the field's default value.
- `$tag(omitempty)` allows missing or `nil` keys when the field has a default value.

Types implementing `static fn from_msgpack(value: Value) SELF !Error` use that hook.

#### to_type_with

Converts this MessagePack `Value` into `T` honoring `options` (such as
`reject_unknown_fields` and `reject_duplicate_keys`).

#### uint

Returns the integer held as `u64`, or `0` when negative or not an integer.

#### uint_value

Returns the integer held as `u64`, accepting `uint` or non-negative `int`.
