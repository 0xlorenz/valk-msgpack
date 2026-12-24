# valk-msgpack

Pure-[Valk](https://valk-lang.dev) MessagePack encoder and decoder implementing the full
[MessagePack specification](https://github.com/msgpack/msgpack/blob/master/spec.md), with
direct wire-to-type reflection powered by Valk `$tag`, zero-copy streaming primitives, and
strict DoS/validation controls. No C or OS-package dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-msgpack
```

## Quick Start (Simple API)

```rust
use msgpack

enum Role : String {
    admin ("admin")
    member ("member")
}

class User {
    id: u64 $tag(msgpack: "user_id")
    name: String `msgpack: "full_name"`
    role: Role
    secret: String ("hidden") $tag(msgpack: "-")
    bio: ?String (null) $tag(omitempty)
    tags: Array[String] (.{}) $tag(omitempty)
    created_at: msgpack.Timestamp
}

fn main() {
    let ts = msgpack.Timestamp.new(1732114390, 500_000_000) ! panic(E.message)
    let user = User {
        id: 42
        name: "Ada Lovelace"
        role: Role.admin
        secret: "never-encoded"
        tags: Array[String]{ "math", "valk" }
        created_at: ts
    }

    let bytes = msgpack.encode(user)
    // Direct wire-to-type decoding (no intermediate Value or Map[Value] allocations)
    let decoded = msgpack.decode_to[User](bytes) ! panic(E.message)
    println(decoded.name)
}
```

Use `msgpack.try_encode(value)` / `msgpack.try_encode_into(value, writer)` when you prefer
typed errors instead of `nil` substitution on cyclic references or depth limits.

## High-Performance & Zero-Copy APIs

Alongside the simple APIs, `valk-msgpack` provides safe, zero-copy and buffer-reusing APIs
for hot paths and streaming protocols:

- **Fixed-slice encoding**: `msgpack.encode_in(value, out_slice)` and `encode_in_with` write
  directly into a caller-provided `local mut &[u8]` (such as a stack `[u8 x N]` array) with
  zero heap allocations for built-in types, throwing `.truncated` if the buffer is too small.
- **Buffer reuse**: `msgpack.try_encode_buffer(value, buf)`, `Encoder.to_buffer(buf)` with
  `view()` / `reset()` / `clear()`, `Decoder.reset_with(bytes)`, `StreamEncoder.reset(writer)`,
  and `StreamDecoder.reset(reader)` avoid repeated allocations across frames and connections.
- **Zero-copy `Decoder` primitives**: `peek_tag()`, `peek_kind()`, `read_nil()`,
  `read_bool()`, `read_int()`, `read_uint()`, `read_f32()`, `read_f64()`,
  `read_str_view()` / `read_bin_view()` / `read_ext_view()` (returning `&[u8]` / `ExtView`
  directly into the source slice), `read_timestamp()`, `read_array_header()`,
  `read_map_header()`, `skip()`, and `raw_frame()`. All `Decoder` methods are transactional:
  on any wire, limit, or type error, `pos` is left unchanged.
- **Multi-object typed streaming**: `decode_all_to[T]`, `decode_all_to_with[T]`, and
  `Decoder.decode_all_to[T]()` decode concatenated streams directly into `Array[T]`.
- **Zero-allocation validation**: `msgpack.validate(data, options)` and
  `msgpack.validate_all(data, options)` validate wire framing, UTF-8 (with 8-byte ASCII
  block scanning), and limits without allocating a `Value` tree.
- **`io.Reader` / `io.Writer` streaming**: `StreamDecoder` (`next()`, `decode()`,
  `next_to[T]()`, `decode_to[T]()`, `skip()`, `reset()`), buffered `StreamEncoder` (`encode()`,
  `write_*()`, `flush()`, `reset()`), `decode_from` / `decode_from_to[T]`, and
  `encode_into` / `try_encode_into` (handling partial/short writes automatically).

```rust
// Zero-allocation encoding into a stack buffer
let buf: [u8 x 256] = { 0... }
let n = msgpack.encode_in(user, &buf) ! panic(E.message)

// Zero-copy streaming inspection
let dec = msgpack.Decoder.from_bytes(bytes)
let fields = dec.read_map_header() ! panic(E.message)
let i: uint = 0
while i < fields {
    let key = dec.read_str_view() ! panic(E.message) // &[u8], no copy
    if key.equals("full_name") {
        let name = dec.read_str_view() ! panic(E.message)
        println(name.to_string())
    } else {
        dec.skip() ! panic(E.message) // skip without allocating
    }
    i++
}
```

## Dynamic `Value` API

When the schema is not fixed, `msgpack.decode` returns a `msgpack.Value` covering every
MessagePack type (`nil`, `bool`, `int`, `uint`, `float`, `str`, `bin`, `array`, `map`, `ext`):

```rust
let val = msgpack.decode(bytes) ! panic(E.message)
println(val["user_id"].uint)
println(val["tags"][0].str)
println(val.to_string()) // cycle-safe human-readable debug format

// Arbitrary non-string map keys are preserved in order
let item = val.get_key(msgpack.Value.from_int(1)) ! panic(E.message)

// Mutable builder helpers
let obj = msgpack.Value.from_entries()
obj.set("ok", msgpack.Value.from_bool(true)) ! panic(E.message)
```

Convert a dynamic `Value` into a typed Valk value with `val.to_type[T]()` or
`val.to_type_with[T](options)`, or convert any typed value directly into a `Value` with
`msgpack.from(x)`.

## Field Tags, Supported Types & Custom Hooks

Classes and structs support Valk field tags (both `$tag(...)` and backtick syntax):

- `$tag(msgpack: "name")` / `` `msgpack: "name"` ``: renames the MessagePack map key.
- `$tag(msgpack: "-")`: skips the field on encode and uses its default value on decode.
- `$tag(omitempty)`: omits zero, `false`, `null`, empty string/binary/`ByteBuffer`, or empty
  collection values on encode; accepts missing or `nil` values on decode when a default exists.

Built-in typed reflection supports primitives, nullables, signed & unsigned integer enums
(including `u64` enums `> i64.$max`), `String`-backed enums, `String`, `Binary`, `ByteBuffer`
(encoded/decoded as MessagePack `bin`), `Ext`, `Timestamp` (with `now()`, `from_unix_ms/us/ns`,
`unix_ms/us/ns()`, `to_iso8601()`, and ordering operators), `valk.time.DateTime`,
`valk.json.Value`, `Array`, `HashMap`, `FlatMap`, `BTreeMap`, `HashSet`, `BTreeSet`, `Deque`,
structs, and classes.

User types can also customize serialization by implementing:

- `to_msgpack() msgpack.Value` or `write_msgpack(out: ByteBuffer)` for encoding.
- `static fn from_msgpack(value: msgpack.Value) SELF !msgpack.Error` for decoding.

## `EncodeOptions` & JSON Interop

Pass `EncodeOptions` to `encode_with`, `try_encode_with`, `encode_in_with`, `encode_into_with`,
`try_encode_into_with`, `Encoder.new_with`, or `StreamEncoder.new`:

- `struct_as_array`: encodes structs/classes as compact positional arrays `[field0, field1, ...]`
  instead of maps (pair with `DecodeOptions { struct_as_array: true }` on decode).
- `compact_floats`: encodes `f64` values as 5-byte `float 32` whenever lossless.
- `sort_map_keys`: sorts map entries deterministically by key for canonical/reproducible bytes.
- `max_depth`: maximum container nesting depth (default `128`).
- Presets: `EncodeOptions.compact()` and `EncodeOptions.canonical()`.

Convert directly between MessagePack and RFC 8259 JSON without intermediate DOM trees using
`msgpack.to_json`, `msgpack.to_json_into`, `msgpack.from_json`, `msgpack.from_json_into`,
and `Value.to_json` / `Value.from_json` / `Value.to_json_value`.

## Safety Limits & `DecodeOptions`

All decoders enforce strict bounds checking, capped container pre-allocation (to prevent
eager OOM on hostile length headers), `0xc1` rejection, trailing-byte detection, and
recursion depth limiting (`MAX_DEPTH = 128`).

For untrusted inputs, pass `DecodeOptions` to `decode_with`, `decode_all_with`,
`decode_to_with`, `decode_all_to_with`, `validate`, `to_json`, `Decoder.new_with`, or
`StreamDecoder.new`:

- `max_depth` (default `128`, clamped to `1024`)
- `max_elements` (default `1_000_000`, `0` = unlimited)
- `max_collection_size` (per-array / per-map item cap, default `0` = unlimited)
- `max_string_bytes` (default `64 MiB`, `0` = unlimited)
- `max_payload_bytes` (default `64 MiB`, `0` = unlimited)
- `validate_utf8` (RFC 3629 UTF-8 validation for `str` values)
- `reject_unknown_fields` (strict schema decoding for classes/structs)
- `reject_duplicate_keys` (rejects duplicate map keys)
- `struct_as_array` (decodes structs/classes from positional MessagePack arrays)
- `strict_float32` (rejects lossy `float 64` / integer narrowing into `f32`)
- Presets: `DecodeOptions.strict()` and `DecodeOptions.unlimited()`

## Errors

`msgpack.Error` reports typed failures with a message and byte `offset`:

- `truncated`: input ended before a value or payload finished, or a fixed output slice was too small.
- `invalid_format`: invalid format byte (`0xc1`), invalid UTF-8, duplicate key, limit exceeded, or malformed timestamp/extension payload.
- `depth_limit`: container nesting exceeded the configured depth limit or a cyclic reference was encountered.
- `type_mismatch`: value cannot be converted to the target type, overflows its range, or contains an unknown field in strict mode.
- `trailing_data`: extra bytes remained after decoding or validating a single value.
- `missing_field`: a required field on a target class or struct was absent.

Streaming I/O functions (`StreamDecoder`, `StreamEncoder`, `decode_from`, `decode_from_to`, `try_encode_into`, `to_json_into`, `from_json_into`)
throw `msgpack.StreamError` wrapping either `.io(io.IoError)` or `.msgpack(msgpack.Error)`.

## Documentation

Full API reference is generated in [docs/api.md](docs/api.md) and [docs/api-full.md](docs/api-full.md).

## Development

`make lint` checks sources with `--deny-warnings`, `make test` runs the test suite,
`make example` runs the example, and `make docs` regenerates the API documentation.

## License

[MIT](LICENSE).
