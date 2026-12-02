# Compose App

A two-container app run with **Docker Compose**:

- **web**: a Node.js (Express) API built from `web/Dockerfile`
- **db**: a MySQL 8.0 database, seeded from `db/init.sql` on first start

The web app connects to the database through Compose's default network, using the service name `db` as the hostname.

## Project Structure

```
compose-app/
├── docker-compose.yml     # Defines the web and db services, the volume and the healthcheck
├── .env.example           # Template for the database credentials (copy to .env)
├── db/
│   └── init.sql           # Creates the `names` table and inserts sample rows
├── web/
│   ├── Dockerfile         # node:20-alpine image for the API
│   ├── .dockerignore
│   ├── package.json
│   └── app.js             # Express server with two routes
└── screenshots/
```

## How It Works

| Service | Image / Build      | Port        | Purpose                                 |
|---------|--------------------|-------------|-----------------------------------------|
| `db`    | `mysql:8.0`        | 3306 (internal only) | Stores data in the `appdb` database |
| `web`   | built from `./web` | `5000:5000` | Serves the API                          |

- **Healthcheck:** the `db` service runs `mysqladmin ping` every 5 seconds. Because `web` uses `depends_on: condition: service_healthy`, it only starts once MySQL is ready to accept connections.
- **Seeding:** `db/init.sql` is mounted into `/docker-entrypoint-initdb.d/`. MySQL runs it only the first time, when the data volume is empty.
- **Persistence:** the database files are kept in the named volume `db_data`, so the data survives container restarts.
- **Configuration:** the credentials live in a `.env` file, which Compose reads automatically and which is not committed to git. `docker-compose.yml` passes them to MySQL as `MYSQL_*` variables and to the web app as `DB_USER`, `DB_PASSWORD` and `DB_NAME`. The healthcheck reads the root password from the container's environment instead of having it written in the file.

### API Routes

| Method | Route    | Response                                    |
|--------|----------|---------------------------------------------|
| GET    | `/`      | `App is running`: the web container is up   |
| GET    | `/names` | JSON rows from the `names` table: the database connection works |

## Prerequisites

Docker with the Compose plugin. This project was tested on an AWS EC2 instance with:

- Docker 25.0.14
- Docker Compose v5.7.1
- Buildx v0.39.0

```bash
docker --version; docker compose version; docker buildx version
```

![Docker versions](screenshots/versions.png)

## Getting Started

### 1. Create the `.env` file

```bash
cp .env.example .env
```

Change the passwords in `.env` if you want. No `-e` flags are needed: `docker compose` picks up `.env` from the project folder on its own.

> Keep `MYSQL_DATABASE=appdb`, because `db/init.sql` runs `USE appdb;`.

### 2. Build and start the containers

```bash
docker compose up -d --build
```

This pulls `mysql:8.0` and builds the web image. It then creates the network and the `db_data` volume, waits for `compose-db` to become **Healthy**, and starts `compose-web`.

![docker compose up](screenshots/compose_up.png)

### 3. Test the app

```bash
curl http://localhost:5000
# App is running

curl http://localhost:5000/names
# [{"id":1,"name":"Clement"},{"id":2,"name":"Mbaduko"}]
```

![curl results](screenshots/curl_results.png)

### 4. Open it in the browser

Port `5000` is published on the host, so the app can also be reached from outside the server. On EC2, first allow inbound TCP `5000` in the instance's security group. Then open:

- `http://<EC2_PUBLIC_IP>:5000`

![Browser: root route](screenshots/browser1.png)

- `http://<EC2_PUBLIC_IP>:5000/names`

![Browser: names route](screenshots/browser2.png)

### 5. Check the logs

```bash
docker compose logs > logs.txt
tail -35 logs.txt
```

The logs show MySQL creating `appdb` and `appuser`, running `init.sql`, and becoming ready for connections. After that, the web service prints `Server running on port 5000`.

![logs](screenshots/logs.png)

## Useful Commands

```bash
docker compose ps              # list running services and their status
docker compose logs -f web     # follow the web service logs
docker compose exec db mysql -u appuser -papppass appdb   # open a MySQL shell
```

## Stopping

```bash
docker compose down       # stop and remove the containers and network
docker compose down -v    # also delete the db_data volume (init.sql runs again next time)
```

`docker compose down` removes the `compose-web` and `compose-db` containers and the default network. Running `docker compose down -v` afterwards also removes the `db_data` volume.

![docker compose down](screenshots/compose_down.png)
