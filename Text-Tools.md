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

## Find & replace

A search icon above the input opens a find & replace bar below the text:

- **Find** steps through the matches (previous / next). **Aa** toggles case-sensitivity and **.\*** toggles regular-expression mode. The match counter shows how many matches were found (`Found: n`, and `Found: i / n` while stepping).
- **R** (Replace) replaces the current match; **Rr** (Replace all) replaces every match at once.

By default the search is a plain, case-insensitive text search; enable regular expressions for pattern matching.

## Enlarging the text areas

The input and the output each have a maximize button (to the right of the label). The corresponding text area then fills the whole dialog — while the input is enlarged, the find & replace bar stays available, so long values can be edited comfortably. Click the button again (or close the dialog) to restore the normal layout.

## Errors

A transformation that cannot be applied to the input — for example invalid Base64, an invalid URL escape sequence or an unparsable timestamp — reports a generic **"invalid input for the selected function"** message.
