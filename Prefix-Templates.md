# Prefix Templates

Prefixes may be entered literally to define a search. Bucketeer uses a **prefix template** to compute the S3 path before listing objects.
A template is a path string where segments (separated by `/`) can contain **function placeholders**.

## Syntax

```
segment1/{functionName(ref, arg1, arg2)}/segment3/
```

- A **literal** segment is used as-is: `myprefix`, `2024`, `ABCDEFGH`
- A **placeholder** is wrapped in `{ }`: `{everyNth(key, 0, 2)}`
- A placeholder can have a **literal suffix**: `{left(key, 3)}-test` → `hel-test`
- Use `\{` to include a literal `{` in the path

## References

Inside a function call, the first argument is a **reference**:

| Reference            | Meaning                                          |
|----------------------|--------------------------------------------------|
| `key`                | The key value entered by the user                |
| `bucket`             | The selected bucket name                         |
| `p1`, `p2`, ... `pN` | The value of segment N in the template (1-based) |

**Rules for `pN`:**
- A `pN` reference to a **literal** segment is always allowed, regardless of position
- A `pN` reference to a **function** segment is only allowed if N < current position (left-to-right resolution)

## Functions

| Function | Signature | Description                                               |
|----------|-----------|-----------------------------------------------------------|
| `everyNth(ref, start, step)` | 1 ref + 2 args | Characters at index start, start+step, start+2*step, …    |
| `left(ref, n)` | 1 ref + 1 arg | First `n` characters; truncates if shorter                |
| `right(ref, n)` | 1 ref + 1 arg | Last `n` characters; truncates if shorter                 |
| `substring(ref, start, len)` | 1 ref + 2 args | From `start` (0-based), length `len`; truncates if needed |
| `split(ref, delimiter, n)` | 1 ref + 2 args | Splits by `delimiter` (literal), returns part at 1-based index `n`; empty parts kept, out of range → empty |
| `replace(ref, find, replacement)` | 1 ref + 2 args | Replaces **all** occurrences of `find` (literal) with `replacement`; empty `replacement` deletes `find` |
| `upper(ref)` | 1 ref | Uppercase                                                 |
| `lower(ref)` | 1 ref | Lowercase                                                 |
| `repeat(ref)` | 1 ref | Returns the reference value unchanged (identity)          |
| `date(pattern)` | no ref | Current date/time formatted with `pattern`                |
| `date(pattern, offset)` | no ref | Current date/time ± offset                                |

**Date patterns** use Java `DateTimeFormatter` syntax: `yyyy/MM/dd`, `yyyyMMdd`, `yyyy/MM`, etc.

**Date offsets:** `+1d` (days), `-2h` (hours), `+3w` (weeks), `-1M` (months), `+2y` (years)

## Wildcard

A `*` at the end of the **Key** field performs a prefix search:
- Key `ABCDE*` → lists all objects whose key starts with `ABCDE` under the resolved prefix
- Only trailing wildcards are supported (S3 native prefix listing)

**With a prefix template**, the `*` is removed before the template is resolved, so the template
functions never see a literal asterisk, and the search lists **all objects under the derived prefix**
(the key is not appended):

```
Template:  data/{split(key, /, 2)}/    Key: 2024/12/photo*   → lists everything under data/12/
```

**With a literal prefix**, the star-less key is appended as usual:
`prefix=data/` + `key=2024*` → lists objects under `data/2024…`.

## Function chaining

Functions can be nested — the result of the inner function becomes the input of the outer:

```
{outer(inner(ref, args), outerArgs)}
```

The inner function is fully resolved first, then its result is passed as the reference to the outer function.
Chaining is arbitrarily deep.

Examples:
```
{upper(everyNth(key, 0, 2))}        → everyNth result in uppercase
{lower(left(key, 5))}               → first 5 chars in lowercase
{left(everyNth(key, 0, 2), 4)}      → everyNth result, first 4 chars
{upper(everyNth(p3, 0, 2))}         → everyNth on a literal segment, uppercased
```

Note: `date` ignores its reference argument, so `{upper(date(yyyy/MM/dd))}` is valid
but the `upper` has no meaningful effect on a date string containing only digits and separators.

## Examples

See [Prefix Template Examples](Prefix-Template-Examples) for 12 worked examples.
