# valk-msgpack

Fast, spec-complete MessagePack for pure Valk — direct `$tag` struct reflection, zero-copy streaming, JSON interop, and strict DoS protection with zero dependencies.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-msgpack
```

## Quick start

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
    // Direct wire-to-type decoding (no intermediate Value tree)
    let decoded = msgpack.decode_to[User](bytes) ! panic(E.message)
    println(decoded.name)
}
```

Or inspect schemaless payloads dynamically with `msgpack.Value`:

```rust
let val = msgpack.decode(bytes) ! panic(E.message)
println(val["user_id"].uint)
let typed = val.to_type[User]() ! panic(E.message)
```

Use `msgpack.try_encode(value)` / `try_encode_into(value, writer)` when you want typed errors instead of `nil` substitution on cyclic references or depth limits.

## Highlights

- **Direct wire-to-type reflection** — Encode and decode classes, structs, signed/unsigned/string enums, collections, `Timestamp`, `DateTime`, `ByteBuffer`, and `json.Value` directly without intermediate `Value` allocations.
- **Zero-copy & buffer reuse** — Fixed-slice `encode_in`, reusable `Encoder`/`Decoder`/`StreamEncoder`/`StreamDecoder`, transactional `read_*_view()` slices, and allocation-free `validate`.
- **Dynamic `Value` & custom hooks** — Handle arbitrary non-string map keys and dynamic builders, or customize serialization via `to_msgpack()`, `write_msgpack(out)`, and `from_msgpack(value)`.
- **Streaming JSON interop** — Convert directly between MessagePack and RFC 8259 JSON without DOM trees using `to_json` / `to_json_into` and `from_json` / `from_json_into`.
- **Flexible encoding modes** — Configure positional `struct_as_array`, lossless `compact_floats`, and deterministic `sort_map_keys`, or use `EncodeOptions.compact()` / `.canonical()`.
- **Built-in DoS protection** — Capped container pre-allocation, `0xc1` and trailing-byte rejection, UTF-8 validation, duplicate-key / unknown-field checks, and strict limits via `DecodeOptions.strict()`.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

| Task | Ergonomic API | Zero-Copy / Streaming API |
| :--- | :--- | :--- |
| Encode | `encode(v)`, `try_encode(v)`, `encode_with(v, opts)` | `encode_in(v, &buf)`, `try_encode_buffer(v, buf)`, `Encoder.to_buffer(buf)` |
| Decode typed | `decode_to[T](bytes)`, `decode_all_to[T](bytes)` | `Decoder.reset_with(bytes)`, `StreamDecoder.next_to[T]()`, `decode_from_to[T](r)` |
| Inspect wire | `decode(bytes)` (`msgpack.Value`) | `Decoder` (`peek_tag`, `read_str_view`, `read_bin_view`, `read_ext_view`, `skip`, `raw_frame`) |
| Validate | `decode_with(bytes, opts)` | `validate(bytes, opts)`, `validate_all(bytes, opts)` (zero allocations) |
| Stream I/O | `encode_into(v, w)`, `decode_from(r)` | Buffered `StreamEncoder` (`encode`, `flush`, `reset`), `StreamDecoder` (`next`, `skip`, `reset`) |

All `Decoder` methods are transactional: on any wire, limit, or type error, `pos` stays unchanged.

</details>

<details>
<summary><strong>Field tags, options & errors reference</strong></summary>

**Field tags (`$tag(...)` or backticks):**
- `$tag(msgpack: "name")` — rename the MessagePack map key.
- `$tag(msgpack: "-")` — skip on encode; use default value on decode.
- `$tag(omitempty)` — omit zero, `false`, `null`, empty string/`Binary`/`ByteBuffer`, or empty collections on encode; allow missing/`nil` on decode when a default exists.

**Supported types:** primitives, `?T`, signed & unsigned integer enums (including `u64 > i64.$max`), string enums, `String`, `Binary`, `ByteBuffer`, `Ext`, `Timestamp` (`now`, `from_unix_ms/us/ns`, `to_iso8601`), `valk.time.DateTime`, `valk.json.Value`, `Array`, `HashMap`, `FlatMap`, `BTreeMap`, `HashSet`, `BTreeSet`, `Deque`, structs, and classes.

**`EncodeOptions`:** `struct_as_array`, `compact_floats`, `sort_map_keys`, `max_depth` (default `128`). Presets: `EncodeOptions.compact()`, `EncodeOptions.canonical()`.

**`DecodeOptions`:** `max_depth` (`128`, max `1024`), `max_elements` (`1_000_000`), `max_collection_size` (`0` = unlimited), `max_string_bytes` (`64 MiB`), `max_payload_bytes` (`64 MiB`), `validate_utf8`, `reject_unknown_fields`, `reject_duplicate_keys`, `struct_as_array`, `strict_float32`. Presets: `DecodeOptions.strict()`, `DecodeOptions.unlimited()`.

**Errors (`msgpack.Error` with `message` and byte `offset`):** `truncated`, `invalid_format`, `depth_limit`, `type_mismatch`, `trailing_data`, `missing_field`. Streaming I/O APIs throw `msgpack.StreamError` wrapping `.io(io.IoError)` or `.msgpack(msgpack.Error)`.

</details>

## Development

```sh
make test     # Run the test suite
make lint     # Lint with --deny-warnings
make example  # Run the included example
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).
