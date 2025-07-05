Go Money is built to be a simple and customizable solution.

The main components are: 

* DB: PostgreSQL
* Backend: Golang
* Frontend: Angular + [PrimeNG components](https://primeng.org/) + [Sakai template](https://sakai.primeng.org/)
* Transport: [ConnectRPC](https://github.com/connectrpc)
* Scripts: [gopher-lua](https://github.com/yuin/gopher-lua)
* Reporting and alerting: [Grafana](https://github.com/grafana/grafana)

## Docker images

Docker images are hosted under github repository [https://github.com/orgs/ft-t/packages?repo_name=go-money](https://github.com/orgs/ft-t/packages?repo_name=go-money)

* [go-money-full](https://github.com/ft-t/go-money/pkgs/container/go-money%2Fgo-money-full) - contains both backend and frontend (served as static files via golang HTTP server)
* [go-money-server](https://github.com/ft-t/go-money/pkgs/container/go-money%2Fgo-money-server) - contains backend only 

## Traefik
Traefik is used as the default router for api\ui and grafana.

Please refer to https://github.com/ft-t/go-money/wiki/Security#cloudflare-zero-trust for more details

## Client libraries

[https://buf.build/xskydev/go-money-pb/sdks/main:connectrpc/go](https://buf.build/xskydev/go-money-pb/sdks/main:connectrpc/go)