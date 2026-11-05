# Quick start

This runs FileCanopy from published images. You need Docker Engine (Linux containers) and Docker Compose 2.24 or newer. You do not need the source code, a registry login, or any AI service.

## 1. Create a folder and get the compose file

```sh
mkdir filecanopy && cd filecanopy
mkdir library app-data
```

Download `compose.yaml` from `deploy/quickstart/` in the repository. Take it from the same commit or release you intend to run. The file is generated, so do not edit it. Put all settings in `.env`.

## 2. Write `.env`

Create `.env` in the same folder:

```sh
FILECANOPY_VERSION=beta
POSTGRES_PASSWORD=replace-with-output-of-openssl-rand-hex-32
FILECANOPY_LIBRARY_PATH=./library
FILECANOPY_APP_DATA_PATH=./app-data
FILECANOPY_UID=10001
FILECANOPY_GID=10001
FILECANOPY_HTTP_PORT=8080
FILECANOPY_COOKIE_SECURE=true
COMPOSE_PROJECT_NAME=filecanopy
```

- `FILECANOPY_VERSION` has no default on purpose. Use `beta` for the first beta, or an explicit version such as `1.0.0` once it exists. There is no `latest`.
- `POSTGRES_PASSWORD` is required. Use only letters, digits, `-` and `_`, because the password is embedded in a database URL.
- Set `COMPOSE_PROJECT_NAME` to a unique value if you run a second installation on the same host.

Then restrict the file and set ownership:

```sh
chmod 600 .env
sudo chown 10001:10001 library app-data
```

`library/` holds your files and `app-data/` holds private state and secrets. Keep them separate, and never point them at each other.

## 3. Start

```sh
docker compose pull
docker compose up -d --wait
docker compose ps -a
```

The `migrate` service runs once and must finish successfully before the API starts. The `api` and `web` services should report healthy.

## 4. Create the first administrator

Read the one-time setup token from the API log:

```sh
docker compose logs api | grep -i "setup token"
```

Open <http://localhost:8080>, enter the token, and create the administrator account. There are no default credentials and no open registration.

The web port is published only on `127.0.0.1`. For access from other devices, follow [Reverse proxy](Reverse-proxy).

## 5. Leave AI off for now

Nothing in the basic install needs AI. Turn options on later from [AI and OCR options](AI-and-OCR).

## Next steps

- Set up [Backups](Backups) before you put real files in the library.
- Read [Upgrading and releases](Upgrading-and-releases) before changing `FILECANOPY_VERSION`.
