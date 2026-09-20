# Getting Started

## Running

```bash
mvn package
java -jar target/bucketeer-0.7.8.jar
```

Open [http://localhost:8444](http://localhost:8444).

## Custom port

The default port 8444 can be changed without recompiling:

```bash
# command line
java -jar target/bucketeer-0.7.8.jar --server.port=9000

# or environment variable (same priority as the command line)
SERVER_PORT=9000 java -jar target/bucketeer-0.7.8.jar
```

Open [http://localhost:9000](http://localhost:9000) then.

## Docker / Podman

Build the image (multi-stage, JDK 21):

```bash
podman build -t bucketeer:0.7.8 .
# or: docker build -t bucketeer:0.7.8 .
```

Run the web app — data persists in a named volume (`~/.bucketeer` inside the container):

```bash
podman run -p 8080:8444 -v bucketeer-data:/root/.bucketeer bucketeer:0.7.8
```

For production, pass the encryption key as an environment variable:

```bash
podman run -p 8080:8444 -e BUCKETEER_ENCRYPTION_KEY=your-secret-key \
  -v bucketeer-data:/root/.bucketeer bucketeer:0.7.8
```

Pull the ready to use image from Docker Hub:

```bash
podman pull uwegeercken/bucketeer:0.7.8
```

## Test Data

Seed test data from a container — the `--seed` mode starts no web server and the container exits after the run:

```bash
podman run --rm bucketeer:0.7.8 --seed --endpoint=http://minio:9000 \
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

Bucketeer encrypts S3 credentials at rest. The encryption key is resolved in this order:

1. **Environment variable** `BUCKETEER_ENCRYPTION_KEY` – use this for production or shared deployments
2. **Key file** `~/.bucketeer/encryption.key` – auto-loaded if present
3. **Auto-generated** – on first run, a random 256-bit key is generated and saved to `~/.bucketeer/encryption.key`

The auto-generated key means zero configuration for personal use. For production, set the environment variable:

```bash
export BUCKETEER_ENCRYPTION_KEY=your-secret-key
java -jar target/bucketeer-0.7.8.jar
```

> **Warning:** if the key changes or is lost, existing credentials in `~/.bucketeer/servers.json` can no longer be decrypted. Re-enter server credentials via the Configuration page in that case.
