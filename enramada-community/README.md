## Enramada Community

This example provides a base setup for using [Enramada Community](https://github.com/sharpccess/Enramada-Community), a free, open-source, self-hosted mind-map editor whose maps look like living organisms. Maps are stored only on your server, in the `enramada-data` volume mounted at `/var/lib/enramada` (`ENRAMADA_DATA_DIR=/var/lib/enramada`).

Project structure:

```
.
├── compose.yaml
└── README.md
```

## Deploy with docker compose

```shell
docker compose up -d
```

## Expected result

Check containers are running:

```shell
docker ps
```

Navigate to `http://localhost:80` in your web browser to access Enramada Community.

Stop the containers with:

```shell
docker compose down
```

To delete all data, run:

```shell
docker compose down -v
```
