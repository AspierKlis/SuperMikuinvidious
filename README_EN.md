# SuperMikuinvidious — Privacy-First Self-Hosted Bilibili Frontend (UAC-MMR)

English | [简体中文](README.md)

A **standalone, privacy-first self-hosted web frontend for Bilibili** (4-container Docker Compose stack: `app`, `vw`, `caddy`, `redis`), built for home NAS and private server deployments. Extended from **[MikuInvidious](https://github.com/apicalshark/mikuinvidious)** (AGPL-3.0), it combines a modern **[BewlyBewly](https://github.com/BewlyBewly/BewlyBewly)**-inspired UI with a **fully local UAC-MMR adaptive calibrated recommendation engine**—zero cloud tracking and strict per-account isolation.

---

## 1. Key Features

- **Modern UI & UX**: Frosted-glass floating dock, high-density video cards, sidebar related-video filtering, multi-part & playback-speed-aware resume, local favorites, and persistent keyword/regex (`re:`) blocking.
- **Strict Local Multi-Account Isolation**: `SQLite (WAL)` isolates watch histories, interest profiles, delivered-item deduplication, and homepage state per account, protected by an optional password gate (`SITE_ACCESS_PASSWORD`).
- **Local UAC-MMR Recommendation Engine**:
  - Multi-source anonymous recall (popular, WBI ranking, weekly series, active partition replenishment, regular creator polling);
  - Dual-timescale decay (14-day fast 60% + 60-day slow 40%), inverse-HHI focus concentration adaptive exploration, Steck (2018) $O(1)$ marginal KL calibration, and MMR cosine deduplication;
  - Graded negative feedback with core-interest protection;
  - Includes a Vowpal Wabbit (`--cb_explore_adf --squarecb`) contextual bandit sidecar (`vw_service/`) and optional local Ollama (`qwen3-embedding:0.6b`) semantic embeddings.
- **Full Media Proxying**: DASH VOD with multi-mirror failover, background `ffmpeg` MP4 muxing, listen-only mode, live FLV/HLS proxying, danmaku, and comments.

---

## 2. Stack Architecture

| Service | Source / Image | Role |
| :--- | :--- | :--- |
| `app` | Local build (`Dockerfile`, Python + Quart + Granian) | Bilibili proxy backend, multi-account isolation & UAC-MMR ranker |
| `vw` | Local build (`vw_service/Dockerfile`) | Vowpal Wabbit online bandit service (port `8090`) |
| `caddy` | `caddy:alpine` | Reverse proxy and static asset server (exposed on port `8089`) |
| `redis` | `redis:alpine` | Rate limiting and hot cache |

---

## 3. Quick Start

### 0. Prerequisites
- **Docker** and **Docker Compose** installed with access to Docker Hub and PyPI;
- **Optional Ollama**: To enable local semantic embeddings, point `OLLAMA_EMBED_URL` to a running Ollama instance with `qwen3-embedding:0.6b` pulled. If Ollama is not deployed, the ranker gracefully disables semantic vector scoring while the frontend and baseline recommendations continue to work.

### 1. Configure Placeholders
Edit [`compose.yml`](compose.yml) and [`Caddyfile`](Caddyfile) before launching:
- Replace `changeme_*` placeholders in `QUART_SECRET_KEY` and `SITE_ACCESS_PASSWORD` with strong secrets;
- Update `SITE_URL` (`bilibili.example.com`) to match your domain or LAN address;
- Optionally configure `HTTP_PROXY` / `HTTPS_PROXY` or Bilibili cookies if needed (anonymous mode works out of the box).

### 2. Launch

```bash
docker compose up -d --build
```

> To use a custom PyPI mirror (e.g., Tsinghua mirror in mainland China) when building `vw_service`:
> ```bash
> docker compose build --build-arg PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple
> docker compose up -d
> ```

Access the frontend at `http://localhost:8089`. Persistent state is stored in `./data` and the `img_cache` / `caddy_data` volumes.

---

## 4. License

This project is a derivative of **[MikuInvidious](https://github.com/apicalshark/mikuinvidious)** and is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [`LICENSE`](LICENSE) for details.
