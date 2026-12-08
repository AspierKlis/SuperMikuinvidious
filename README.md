# SuperMikuinvidious — Bilibili 隐私优先自托管网页端（UAC-MMR 本地 AI 推荐）

[English](README_EN.md) | 简体中文

这是一个面向家庭 NAS 与私有服务器场景的 **Bilibili 独立自托管网页端项目**（4 容器 Docker Compose 栈：`app`、`vw`、`caddy`、`redis`）。基于开源项目 **[MikuInvidious](https://github.com/apicalshark/mikuinvidious)**（AGPL-3.0）深度二次开发，结合 **[BewlyBewly](https://github.com/BewlyBewly/BewlyBewly)** 的现代视觉交互与完全本地化的 **UAC-MMR 自适应校准推荐引擎**，实现免登录/隔离多账号、零云端追踪的 B 站浏览与播放体验。

---

## 一、核心特性

- **现代 UI 与交互体验**：借鉴 BewlyBewly 视觉语言，提供毛玻璃浮动 Dock 栏、高密度视频卡片流、侧栏相关推荐过滤、分 P 与倍速记忆续播、本地收藏夹及持久化关键词/正则（`re:`）屏蔽。
- **本地多账号严格隔离**：基于 `SQLite (WAL)` 实现多账号观看历史、偏好画像、已投递去重与首页状态的完全隔离，并支持密码门禁（`SITE_ACCESS_PASSWORD`）。
- **UAC-MMR 本地智能推荐引擎**：
  - 后台多路匿名召回（热门、WBI 排行、每周必看、稳定分区补货、常看 UP 主新稿轮询）；
  - 双时间尺度兴趣衰减（14 天快衰减 60% + 60 天慢衰减 40%）、逆 HHI 集中度自适应探索预算、Steck (2018) $O(1)$ 边际 KL 校准与 MMR 余弦去重；
  - 分级负反馈与核心兴趣保护机制（单次点踩软降权、多次点踩硬屏蔽）；
  - 集成 Vowpal Wabbit（`--cb_explore_adf --squarecb`）在线上下文多臂老虎机服务（`vw_service/`），并可选接入本地 Ollama（`qwen3-embedding:0.6b`）语义向量匹配。
- **完整流媒体代理**：支持 DASH VOD 多镜像容错、分块并发下载与 `ffmpeg` 混流导出 MP4、听歌模式、直播 FLV/HLS 代理与弹幕/评论支持。

---

## 二、技术栈与容器架构

| 容器服务 | 镜像 / 构建源 | 作用 |
| :--- | :--- | :--- |
| `app` | 本地构建（`Dockerfile`，Python + Quart + Granian） | B 站代理核心后端、多账号隔离与 UAC-MMR 推荐引擎 |
| `vw` | 本地构建（`vw_service/Dockerfile`） | Vowpal Wabbit 在线 Bandit 推理与训练服务（端口 `8090`） |
| `caddy` | `caddy:alpine` | 反向代理、静态资源加速与浏览器流媒体兼容性处理（默认端口 `8089`） |
| `redis` | `redis:alpine` | 限流、会话与热点缓存 |

---

## 三、快速部署

### 0. 前置条件
- 已安装 **Docker** 与 **Docker Compose**，且部署机可正常拉取 Docker Hub 镜像与 PyPI 依赖；
- **可选 Ollama**：如需启用语义向量匹配，请确保 `OLLAMA_EMBED_URL` 指向运行中的 Ollama 服务并已拉取 `qwen3-embedding:0.6b`；未部署 Ollama 时系统会自动降级关闭向量打分，主站与基础推荐仍可正常运行。

### 1. 修改配置占位符
部署前请编辑 [`compose.yml`](compose.yml) 与 [`Caddyfile`](Caddyfile)：
- 将 `QUART_SECRET_KEY`、`SITE_ACCESS_PASSWORD` 中的 `changeme_*` 占位符替换为强随机字符串与实际访问密码；
- 将 `SITE_URL`（`bilibili.example.com`）替换为实际域名或局域网访问地址；
- 如需代理或使用 B 站 Cookie，可在环境变量中按需填写 `HTTP_PROXY` / `HTTPS_PROXY` 或 `SESSDATA` 等字段（默认无登录态即可使用）。

### 2. 启动服务

```bash
docker compose up -d --build
```

> 国内网络构建 `vw_service` 时，如需使用清华 PyPI 镜像加速，可执行：
> ```bash
> docker compose build --build-arg PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple
> docker compose up -d
> ```

启动后默认通过 `http://localhost:8089` 访问，持久化数据保存在 `./data` 目录以及 `img_cache`、`caddy_data` 命名卷中。

---

## 四、开源协议

本项目基于 **[MikuInvidious](https://github.com/apicalshark/mikuinvidious)** 二次开发，遵循 **GNU Affero General Public License v3.0（AGPL-3.0）**，详见 [`LICENSE`](LICENSE)。
