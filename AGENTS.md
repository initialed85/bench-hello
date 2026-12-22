# bench-hello

Static "Hello, world." page, no build step, no framework, no JS, no binary
assets, no cookies/analytics/third-party requests. One page: `web/index.html`
(inline CSS, `prefers-color-scheme`, `prefers-reduced-motion` guard).

- Host: `hello.dev.initialed85.cc`, home-dev cluster, namespace `hello`.
- Served by nginx on port **8080** (`nginxinc/nginx-unprivileged:1.27-alpine`,
  UID 101, `USER 101`, `HEALTHCHECK` on `/healthz`); `GET /healthz` returns
  200 `ok` with access log off.
- Image: `docker.io/initialed85/bench-hello-frontend`.
- Test locally with `./smoke-test.sh` (builds, runs, checks `/` and `/healthz`).

CI is `.woodpecker/` (lint/test/build, Woodpecker on home-dev); the deploy
manifests live in `initialed85/home-ops` (`clusters/dev/applications/hello/`).
Do not add a backend, database, extra pages, or a JS framework here.
