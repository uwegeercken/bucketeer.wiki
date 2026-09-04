# Text Tools

The Tools modal (wrench icon in the navbar) provides quick encoding, decoding and hashing operations.

**Supported operations:**

| Button | Action |
|--------|--------|
| **Base64 Encode** | Encodes text to Base64 |
| **Base64 Decode** | Decodes Base64 to text |
| **URL Encode** | Encodes text to URL-safe format |
| **URL Decode** | Decodes URL-encoded text |
| **Timestamp (ms) → Date** | Converts Unix timestamps (milliseconds) to local time, format `yyyy-MM-dd HH:mm:ss.SSS` |
| **Date → Timestamp (ms)** | Converts `yyyy-MM-dd HH:mm:ss[.SSS]` (local time) to a Unix timestamp in milliseconds |
| **JSON Pretty** | Formats/indents JSON input |
| **JSON Minify** | Compacts JSON into a single line |
| **SHA-256** | Computes the SHA-256 hex digest |

**Multi-line input:** Each line is processed independently. Results are joined with newlines, so you can encode/decode/hash multiple values at once. Timestamp conversion accepts optional milliseconds (`.SSS`); values without them are treated as `000`. JSON operations process the whole input (e.g. a pretty-printed multi-line JSON).
