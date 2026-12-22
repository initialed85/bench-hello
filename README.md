# bench-hello

A static "Hello, world." page and the Docker image that serves it. No backend,
no build step, no dependencies: `web/index.html` is copied into an
unprivileged nginx and served on port **8080**.

Live: <https://hello.dev.initialed85.cc>

## Build

```bash
docker build -t bench-hello .
```

## Run

```bash
docker run --rm -p 8080:8080 bench-hello
```

Then:

```bash
curl -i localhost:8080/          # 200 + the page
curl -i localhost:8080/healthz   # 200 "ok" - the probe endpoint
```

## Test

```bash
./smoke-test.sh                  # builds, runs, checks / and /healthz
```

## Layout

```
web/index.html   the page (inline CSS, no assets, no JS)
nginx.conf       the whole server config: listen 8080, /healthz, no caching
Dockerfile       nginxinc/nginx-unprivileged + the two files above
smoke-test.sh    local build-and-run smoke test
.woodpecker/     Woodpecker CI: lint, test, build+deploy
```

## Why unprivileged nginx on 8080

The image runs as the `nginx` user (UID 101), which cannot bind port 80, so it
listens on 8080 instead. That is the same shape as `slop-hello`, and it means
the container needs no privileged port, no `NET_BIND_SERVICE` and no
`runAsUser` juggling at deploy time.

## CI

Woodpecker workflows in `.woodpecker/`: `lint.yaml` (estate template, verbatim),
`test.yaml` (static greps + build-and-run smoke check, on PRs and master pushes),
`build.yaml` (build-and-push on beefcake-ci-1's dockerd, then a `wp-kustomize-deploy`
stamp into home-ops, master pushes only). The Kubernetes manifests live in
`initialed85/home-ops` under `clusters/dev/applications/hello/`.
