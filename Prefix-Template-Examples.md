# Prefix Template Examples

### 1. Direct literal path
```
Template:  data/2024/01/ABCDEFGH/foo.json
Key:       (empty)
Result:    data/2024/01/ABCDEFGH/foo.json
```
Lists all objects under that exact path.

---

### 2. everyNth key pattern
```
Template:  myprefix/{everyNth(key, 0, 2)}/{key}/
Key:       MTIzLzQ1Ni83ODkvMDEy
Result:    myprefix/MILQN8OkME/MTIzLzQ1Ni83ODkvMDEy/
```
`everyNth(key, 0, 2)` takes every other character (index 0, 2, 4, …) of the key.
Sometimes used for even distribution across S3 prefixes to avoid hotspots.

---

### 3. Shortened key from a literal segment
```
Template:  myprefix/{everyNth(p3, 0, 2)}/ABCDEFGH/
Key:       (empty)
Result:    myprefix/ACEG/ABCDEFGH/
```
`p3` references the third segment (`ABCDEFGH`), a literal. No key input needed.

---

### 4. Multiple functions on the same literal
```
Template:  data/{left(p4, 4)}/{everyNth(p4, 0, 2)}/ABCDEFGH/
Key:       (empty)
Result:    data/ABCD/ACEG/ABCDEFGH/
```
Both `left` and `everyNth` reference the literal `ABCDEFGH` at position 4.

---

### 5. Function with literal suffix
```
Template:  testdata/events/shard-00/{left(p2, 5)}-test
Key:       (empty)
Result:    testdata/events/shard-00/event-test
```
`p2` references segment 2 (`events`). The function result `event` is followed by the literal suffix `-test`.

---

### 6. Function suffix with extension
```
Template:  files/{upper(key)}.json
Key:       report
Result:    files/REPORT.json
```

---

### 7. Date-based partitioning
```
Template:  logs/{date(yyyy/MM/dd)}/
Key:       (empty)
Result:    logs/2026/07/04/
```

```
Template:  reports/{date(yyyy/MM, -1M)}/summary/
Key:       (empty)
Result:    reports/2026/06/summary/
```

---

### 8. Combined date and key
```
Template:  data/{date(yyyy/MM/dd)}/{everyNth(key, 0, 2)}/{key}/
Key:       MTIzLzQ1Ni83ODkvMDEy
Result:    data/2026/07/04/MILQN8OkME/MTIzLzQ1Ni83ODkvMDEy/
```

---

### 9. Wildcard search
```
Template:  myprefix/{everyNth(key, 0, 2)}/
Key:       ABCD*
```
Lists all objects under `myprefix/<everyNth result>/` whose key starts with `ABCD`.

---

### 10. Bucket name in path
```
Template:  {upper(bucket)}/{date(yyyy/MM/dd)}/
Bucket:    my-bucket
Result:    MY-BUCKET/2026/07/23/
```

---

### 11. Repeat a segment
```
Template:  abc/{repeat(p4)}/ghi/jkl
p4:        jkl
Result:    abc/jkl/ghi/jkl
```
`repeat(p4)` copies the value of segment 4 into the current position.

---

### 12. Repeat key or bucket
```
Template:  {repeat(key)}/archive/
Key:       doc.pdf
Result:    doc.pdf/archive/
```

```
Template:  {repeat(bucket)}/data/
Bucket:    my-bucket
Result:    my-bucket/data/
```
