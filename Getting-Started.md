# Getting Started

## Running

```bash
mvn package
java -jar target/bucketeer-<version>.jar
```

Open [http://localhost:8444](http://localhost:8444).

## Custom port

The default port 8444 can be changed without recompiling:

```bash
# command line
java -jar target/bucketeer-<version>.jar --server.port=9000

# or environment variable (same priority as the command line)
SERVER_PORT=9000 java -jar target/bucketeer-<version>.jar
```

Open [http://localhost:9000](http://localhost:9000) then. All other properties of `application.yml` can be set the same way — see [Environment Variables](Environment-Variables) for the full list.

## Docker / Podman

Build the image (multi-stage, JDK 21):

```bash
podman build -t bucketeer:<version> .
# or: docker build -t bucketeer:<version> .
```

Run the web app — data persists in a named volume (`~/.bucketeer` inside the container):

```bash
podman run -p 8080:8444 -v bucketeer-data:/root/.bucketeer bucketeer:<version>
```

For production, pass the encryption key as an environment variable:

```bash
podman run -p 8080:8444 -e BUCKETEER_ENCRYPTION_KEY=your-secret-key \
  -v bucketeer-data:/root/.bucketeer bucketeer:<version>
```

Further container variables (`TZ`, `SERVER_PORT`, relocating the state directory via `JAVA_TOOL_OPTIONS`, …) are listed in [Environment Variables](Environment-Variables).

Pull the ready to use image from Docker Hub:

```bash
podman pull uwegeercken/bucketeer:<version>
```

## Test Data

Seed test data from a container — the `--seed` mode starts no web server and the container exits after the run:

```bash
podman run --rm bucketeer:<version> --seed --endpoint=http://minio:9000 \
  --access-key=admin --secret-key=admin123 --bucket=testdata --count=3000 --prefixes=20
```

> **Note:** inside a container network use the MinIO host/service name (e.g. `http://minio:9000`) or its container IP — `localhost:9000` only works if the seed container shares MinIO's network namespace.

The [docker-compose.yaml](https://github.com/uwegeercken/bucketeer/blob/main/docker-compose.yaml) runs the full stack (bucketeer + two MinIO servers); the seed runner can be invoked against it with:

```bash
docker compose run --rm bucketeer --seed --endpoint=http://minio:9000 \
  --access-key=admin --secret-key=admin123 --bucket=testdata --count=3000 --prefixes=20
```

## Configuration

S3 servers are configured at runtime via the **Configuration** page (`/config`).
Server credentials are stored encrypted in `~/.bucketeer/servers.json`.

## Encryption key

Bucketeer encrypts S3 credentials at rest. The encryption key is resolved from the environment variable `BUCKETEER_ENCRYPTION_KEY`, the key file `~/.bucketeer/encryption.key`, or a freshly generated 256-bit key — use the environment variable for production or shared deployments. Details and examples: [Environment Variables → Encryption key](Environment-Variables#encryption-key).
