# Development

This is a short summary for developers who clone, build and run the project in an IDE. It intentionally stays brief — the goal is a quick orientation, not an in-depth developer guide.

## Generating test data

For performance and batch tests (deleting / moving large selections), Bucketeer can fill an S3-compatible server with deterministic test data — without the Spring context and without a web server:

```bash
java -jar target/bucketeer-<version>.jar --seed
```

Default structure (3000 objects, 1–10 KB, spread over 20 shard prefixes):

```
testdata/events/shard-00/event-000000.json
testdata/events/shard-01/event-000001.json
...
testdata/events/shard-19/event-002999.json
```

Spreading the objects across multiple prefixes improves the listing and batch performance of S3-compatible servers.

**Options** (all with defaults):

| Option | Default | Description |
|--------|---------|-------------|
| `--endpoint` | `http://localhost:9000` | S3 endpoint (MinIO container or NetApp) |
| `--access-key` / `--secret-key` | `admin` / `admin123` | Credentials |
| `--region` | `us-east-1` | AWS region |
| `--no-verify-ssl` | – | accept any certificate (e.g. StorageGRID without a valid certificate) |
| `--bucket` | `testdata` | Target bucket |
| `--count` | `3000` | Number of objects |
| `--prefixes` | `20` | Fan-out / number of shard prefixes |
| `--size-min` / `--size-max` | `1024` / `10240` | Object sizes in bytes |
| `--parallel` | `10` | Parallel upload threads |
| `--empty` | – | Fully empty the bucket beforehand |
| `--dry-run` | – | Only print the plan, write nothing |

**Examples:**

MinIO container (docker-compose):

```bash
java -jar target/bucketeer-<version>.jar --seed --endpoint=http://localhost:9000 \
  --access-key=admin --secret-key=admin123 --bucket=testdata --count=3000 --prefixes=20
```

NetApp StorageGRID (without a valid certificate):

```bash
java -jar target/bucketeer-<version>.jar --seed --endpoint=https://storagegrid:9000 \
  --access-key=AKIA... --secret-key=... --no-verify-ssl --bucket=testdata
```

Generation is **deterministic**: the same keys and sizes on every run. After delete/move tests, restore the original state manually by running the seed command again (optionally emptying the bucket first with `--empty`).

Every seeded object is tagged with `type=testdata` and `loader=seedrunner`, so seeded data can be identified and filtered in S3 and in Bucketeer via the tag dialog.

**Restore after a test** (empties the bucket and refills it):

```bash
java -jar target/bucketeer-<version>.jar --seed --empty --count=3000 --prefixes=20
```

**Show the plan without writing anything**:

```bash
java -jar target/bucketeer-<version>.jar --seed --dry-run
```

The `--seed` mode starts neither Spring nor the web server; it detects the flag at any argument position and exits with code `0` (success) or `1` (error).

## Adding a new function

1. Create a class implementing `TemplateFunction` in `domain/template/function/`
2. Annotate with `@Component`
3. Implement `name()`, `expectedArgCount()`, and `apply(resolvedRef, args)`

Spring auto-discovers all `TemplateFunction` beans — no registration needed.

```java
@Component
public class Md5Function implements TemplateFunction {

    @Override public String name() { return "md5"; }
    @Override public int expectedArgCount() { return 0; }

    @Override
    public String apply(String resolvedRef, List<String> args) {
        // compute MD5 of resolvedRef
    }
}
```

Usage in template: `data/{md5(key)}/{key}/`

## Building

```bash
mvn package
```

Run the tests:

```bash
mvn test
```

Run the app locally (default port 8444, override with `--server.port`):

```bash
mvn spring-boot:run
```

## Miscellaneous

Some keys are Easter eggs.

Manche Schlüssel sind Ostereier.

Algunas claves son huevos de pascua.
