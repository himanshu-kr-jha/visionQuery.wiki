# Setup

The scaffold is in place (milestone [M0](https://github.com/himanshu-kr-jha/visionQuery/issues/1)): the stack runs, with fake cameras for development, but nothing watches them yet.
The guide in the [README](https://github.com/himanshu-kr-jha/visionQuery#setup) is the source of truth, and CI's `setup-guide` job runs its commands on a clean runner for every pull request, so they cannot go stale.

## Prerequisites

- git, GNU Make, Bash and curl.
- Docker Engine 25.0 or newer, with the Compose plugin 2.30 or newer and the buildx plugin 0.17 or newer, usable without sudo.
- [uv](https://docs.astral.sh/uv/), which installs the pinned Python by itself.
- Node.js 24 with npm.
- Only for Triton on a GPU: an NVIDIA driver 580 or newer and the NVIDIA Container Toolkit.
  Without a GPU, Triton runs on the CPU, and nothing else needs one.

`make bootstrap` checks these (except Make, Bash, uv's version and the GPU) and names each problem with how to fix it, before changing anything.

## From a fresh clone

```sh
git clone https://github.com/himanshu-kr-jha/visionQuery.git
cd visionQuery
make bootstrap
make up COMPOSE_PROFILES=dev
curl --silent --show-error --fail-with-body --max-time 10 http://127.0.0.1:8080/health
docker compose --profile dev exec fake-cameras ffmpeg -v error -rtsp_transport tcp -timeout 30000000 -i rtsp://mediamtx:8554/gym-g299 -frames:v 1 -f null -
make down VOLUMES=1
```

1. `make bootstrap` writes `.env` with generated passwords (never overwriting one) and installs the Python packages and the web app from their lockfiles.
2. `make up COMPOSE_PROFILES=dev` builds the image and starts Postgres, the migrations, MediaMTX, the api and the fake cameras, returning once every service is healthy.
3. The health check answers `{"status":"healthy", ...}`, and the last check reads one frame from a fake camera.
4. `make down VOLUMES=1` stops everything and deletes its data; `make down` keeps it.

## Next

- Watch a camera: `ffplay -rtsp_transport tcp rtsp://127.0.0.1:8554/gym-g299`, or <http://127.0.0.1:8889/gym-g299> in a browser.
- Real footage for the fake cameras: `make fetch-samples` (about 400 MB of MEVA video), then restart the stack.
- Prometheus and Grafana: `make up COMPOSE_PROFILES=observability`.
- The web app: `npm --prefix web run dev`.
- Every command, test and check: the Commands section of [`CLAUDE.md`](https://github.com/himanshu-kr-jha/visionQuery/blob/develop/CLAUDE.md#commands).
