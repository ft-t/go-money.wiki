## Setup

The easiest way to set up Go-Money is via a Docker image and a Docker Compose file.

An example docker-compose.yaml file is hosted under the "compose" folder of the repository

[Compose](https://github.com/ft-t/go-money/tree/master/compose)

1. You will need to copy `.env.example` to `.env` and adjust it according to your environment.
2. By default `.env` file contains a reference to the `latest` tag, but you can use fetch a specific tag version from [Repository](https://github.com/ft-t/go-money/pkgs/container/go-money%2Fgo-money-full)


**Please make sure to change `GRAFANA_ADMIN_PASSWORD` and `DB_PASSWORD` to your values.**

## Architecture and components overview
[https://github.com/ft-t/go-money/wiki/Architecture](https://github.com/ft-t/go-money/wiki/Architecture)

## Security
Please check security guide [https://github.com/ft-t/go-money/wiki/Security](https://github.com/ft-t/go-money/wiki/Security)

## Advanced configuration

A list of all environment variables can be extracted from Go configuration structure [Struct](https://github.com/ft-t/go-money/blob/master/pkg/configuration/types.go#L6)


Example env variables are: 

GRPC_PORT=12562

GRAFANA_CONFIG_URL=https://mygrafana.url