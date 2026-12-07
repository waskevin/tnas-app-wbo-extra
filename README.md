# WBO for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/lovasoa/whitebophir
- Image: `lovasoa/wbo:v2.18.46`
- Container port: 80
- Persistent data: `/opt/app/server-data` (board state)
- `WBO_IP_SOURCE` defaults to `remoteAddress`; set an explicit trusted proxy source only when deploying behind a configured reverse proxy.
- Security: non-root upstream image; no host network, privileged mode, Docker Socket or sensitive host mounts.
- Real NAS evidence: `publish/extra100-wbo-runtime-20261203.json`
- Submission status: offline_only_not_submitted
- App IDs: `wbo-extra-tnas`, `wbo-extra-tnas-arm64`
- Package version: `1.0.1`
