---
title: encoding
description: Base64, hex, and URL coding.
---

```pyle
let encoding = import("encoding")
```

`encoding` covers reversible byte and text coding: Base64, hex, and URL percent-encoding. Hashing, HMAC, key derivation, and random bytes live in [crypto](/stdlib/crypto/).

Functions that take `data` accept a string or `Bytes`; `hex_decode` and `base64_decode` return `Bytes`.

## Base64

| Function | Returns | Description |
| --- | --- | --- |
| `base64_encode(data: string \| bytes)` | `string` | Standard alphabet with padding |
| `base64_decode(s: string)` | `bytes` | Decode; raises on invalid input |
| `base64url_encode(data: string \| bytes)` | `string` | URL-safe alphabet, no padding |
| `base64url_decode(s: string)` | `bytes` | Decode unpadded URL-safe input |

```pyle
let encoding = import("encoding")

let encoded = encoding.base64_encode("hello")
print(encoded)                 # aGVsbG8=

let decoded = encoding.base64_decode(encoded)
print(decoded.to_string())     # hello
```

The URL-safe variants are the ones to use for JWT segments and query parameters.

## Hex

| Function | Returns | Description |
| --- | --- | --- |
| `hex_encode(data: string \| bytes)` | `string` | Lowercase hex |
| `hex_decode(s: string)` | `bytes` | Decode an even number of hex digits, case-insensitive |

```pyle
print(encoding.hex_encode(Bytes([0, 15, 255])))    # 000fff
print(encoding.hex_decode("48656c6c6f").to_string())   # Hello
```

## URL

| Function | Returns | Description |
| --- | --- | --- |
| `url_encode(text: string)` | `string` | Percent-encode; unreserved characters pass through |
| `url_decode(text: string)` | `string` | Decode `%XX`; `+` becomes a space |

```pyle
print(encoding.url_encode("a b&c=d"))        # a%20b%26c%3Dd
print(encoding.url_decode("a%20b%26c%3Dd"))  # a b&c=d
```

## Related

- [crypto](/stdlib/crypto/) for hashing, HMAC, and random bytes.
- [Bytes & BytesBuilder](/stdlib/bytes/) for binary data.
- [http](/stdlib/http/) for requests that carry encoded payloads.
