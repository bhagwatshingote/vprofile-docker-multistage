# VProfile Docker: Multi-Stage Containerized Java Stack

A containerized deployment of the VProfile Java web application using Docker multi-stage builds and Docker Compose. The stack runs Nginx, Tomcat, MySQL, Memcached, and RabbitMQ as separate containers on a single network.

Application source: [hkhcoder/vprofile-project](https://github.com/hkhcoder/vprofile-project) (`docker` branch)

## Architecture

```
Browser ──► Nginx (80) ──► Tomcat / VProfile app (8080)
                                 │
                 ┌───────────────┼────────────────┐
                 ▼               ▼                ▼
            MySQL (3306)   Memcached (11211)  RabbitMQ (5672)
```

| Service       | Compose name  | Container name | Image                   | Base image        | Port  |
|---------------|---------------|----------------|-------------------------|-------------------|-------|
| Web proxy     | `vproaweb`    | `vprofileweb`  | `bhagwat77/vprofileweb` | `nginx`           | 80    |
| Application   | `vproapp`     | `vprofileapp`  | `bhagwat77/vprofileapp` | `tomcat:10-jdk21` | 8080  |
| Database      | `vprodb`      | `vprofiledb`   | `bhagwat77/vprofiledb`  | `mysql:8.0.44`    | 3306  |
| Cache         | `vprocache01` | `vprocache01`  | `memcached`             | `memcached`       | 11211 |
| Message queue | `vprormq`     | `vprormq01`    | `rabbitmq`              | `rabbitmq`        | 5672  |

> Nginx, Memcached and RabbitMQ use the `latest` tag. Pin exact versions for production.

## Key Features

- **Multi-stage build:** Maven compiles the application in a build stage, and only the resulting `.war` is copied into a lightweight Tomcat runtime image.
- **Docker Compose orchestration:** one command builds and starts the full stack.
- **Persistent storage:** named volumes for database data and application files.
- **Images published to Docker Hub** under `bhagwat77`.

## Prerequisites

- Docker Engine
- Docker Compose v2
- Git

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/bhagwatshingote/vprofile-docker-multistage.git
   cd vprofile-docker-multistage
   ```

2. Build and start the stack:

   ```bash
   docker compose up -d --build
   ```

3. Wait 30 to 45 seconds for RabbitMQ and MySQL to finish starting, then verify:

   ```bash
   docker compose ps
   ```

4. Open the application at `http://<host-ip>` (for example `http://localhost`).

## Docker Hub Images

```bash
docker pull bhagwat77/vprofileapp
docker pull bhagwat77/vprofiledb
docker pull bhagwat77/vprofileweb
```

## Multi-Stage Dockerfile (application)

| Stage | Base image                             | Purpose                                                      |
|-------|----------------------------------------|--------------------------------------------------------------|
| 1     | `maven:3.9.6-eclipse-temurin-21-jammy` | Clone the source (`docker` branch), run `mvn clean install`  |
| 2     | `tomcat:10-jdk21`                      | Copy `vprofile-v2.war` in as `ROOT.war` and run it on Tomcat |

Separating the stages keeps Maven, the JDK build tooling, and the source code out of the final image, which makes it smaller and cleaner.

## Networking Notes

Containers on a Compose network find each other by **service name**, **container name**, or **network alias**. The application image has hostnames baked into its configuration, so the names must match exactly:

- Nginx forwards to the upstream `vproapp:8080`, which is the Compose service name of the application.
- The application connects to RabbitMQ at `vpromq01`. The RabbitMQ service is named `vprormq` and its container is `vprormq01`, so it defines `vpromq01` as a network alias:

  ```yaml
  vprormq:
    image: rabbitmq
    container_name: vprormq01
    networks:
      default:
        aliases:
          - vpromq01
  ```

- `depends_on` only controls start order, not readiness, so the web service also uses `restart: on-failure` in case Nginx starts before the application is resolvable.

## Common Operations

```bash
docker compose logs -f <service>   # follow logs for one service
docker compose restart vproapp     # restart the application
docker compose down                # stop and remove containers
docker compose down -v             # also remove volumes (resets DB and app data)
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `lstat /vprofile-project/target: no such file or directory` during build | Stale build cache, or the Maven build did not produce `target/` | Run `docker compose build --no-cache`, and check that `mvn clean install` ends with `BUILD SUCCESS` |
| `ERR_CONNECTION_REFUSED` on port 80 | Nginx exited with `host not found in upstream "vproapp"` because it started before the app | Add `depends_on: [vproapp]` and `restart: on-failure` to the web service |
| Login shows "RabbitMQ server is off" | Application looks for `vpromq01`, but no container answered to that name | Add the `vpromq01` network alias to the RabbitMQ service |
| Rebuilt app does not change | Named volume keeps the old `ROOT.war` | `docker compose down -v` and start again |

## Project Structure

```
.
├── compose.yaml
├── Docker-files/
│   ├── app/    # multi-stage Dockerfile (Maven build + Tomcat runtime)
│   ├── db/     # MySQL image with db_backup.sql initialization
│   └── web/    # Nginx image with reverse proxy configuration
├── .gitignore
└── README.md
```

## Security Notice

The credentials in `compose.yaml` (for example `MYSQL_ROOT_PASSWORD`) are for local practice only. For any real deployment, move secrets into an `.env` file excluded from version control, or use a secrets manager.

## What I Learned

- Writing multi-stage Dockerfiles and copying build artifacts between stages with `COPY --from`.
- How Docker's internal DNS works, and why hostnames must match service names, container names or aliases.
- Why start order matters (`depends_on`) when a service resolves hostnames at startup.
- Why named volumes keep stale data across image rebuilds.
- Diagnosing failures from logs, `docker ps`, and connectivity checks.

## Author

**Bhagwat Shingote**
GitHub: [@bhagwatshingote](https://github.com/bhagwatshingote)
