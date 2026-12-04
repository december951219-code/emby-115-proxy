# Emby-115-Proxy

> **单容器一体化 Emby + 115 云端 STRM 实时监控 + 真 302 CDN 直链代理**
>
> 无需 CloudDrive2，无需 OpenList/AList，全平台通用（飞牛 fnOS / 群晖 / 极空间 / 威联通 / Unraid / Linux Docker）。

---

## 核心特性

- **零外部依赖，单容器开箱即用**：无需挂载 CD2 FUSE，无需额外部署 OpenList。
- **115 多端扫码获取 Cookie**：内置 17 种客户端端（iPad 端 / 安卓电视端 / 115 生活安卓端 / 支付宝小程序 / 网页端等），不同端错开登录互不顶号，扫码后自动保存热生效。
- **真 302 CDN 直链播放**：自动透传播放器 `User-Agent`（完美适配 SenPlayer / VidHub / Infuse / Emby 客户端 / PotPlayer），直连 115 CDN 满速播放，不消耗 NAS 上传带宽。
- **Emby 网页端自动兼容**：`stream` / `original` 走 115 真 302 直链，`master.m3u8` / `main.m3u8` 自动透传 Emby 正常转码播放，不报网络错误。
- **三合一 STRM 生成引擎**：
  - **115 实时增量监控**：低频单次增量拉取，新剧入库自动生成 `.strm`（防风控）。
  - **Cron 定时全量任务**：支持标准 5 位 Cron 表达式（默认 `0 0 * * *` 每天凌晨核对）。
  - **后台手动扫描任务**：支持指定 115 云端目录，实时查看进度、随时安全中止。
- **三级内存缓存**：目录 ID、同目录 `pickcode`、按 `(pickcode, UA)` 隔离的直链缓存，连追剧集 0 延迟。
- **多 Emby 实例代理**：Web 面板自由绑定多个 Emby 服务器（固定代理端口 `7011 ~ 7015`），保存后 Nginx 自动热重载生效。

---

## 界面预览

**浅色主题 · 仪表盘 & 实时日志**
![仪表盘（浅色主题）](./dashboard-light.png)

**深色主题 · STRM 任务中心**
![STRM 任务中心（深色主题）](./strm-dark.png)

---

## 快速部署（Docker Compose）

### 方式一：通用端口映射版（推荐：群晖 / 极空间 / 飞牛 / 威联通通用）

新建 `docker-compose.yml`：

```yaml
services:
  emby-115-proxy:
    image: december1128/emby-115-proxy:latest
    container_name: emby-115-proxy
    restart: unless-stopped
    ports:
      - "9529:9529"           # Web 管理面板 + /api/strm/ 直链接口
      - "7011-7015:7011-7015" # Emby 302 直链代理端口（在面板内绑定 Emby）
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - ./config:/app/config  # 持久化配置与监控水位线
      - ./strm:/strm          # 生成的 .strm 文件与字幕目录（挂载给 Emby 扫描）
```

### 方式二：Host 网络版（飞牛 / Linux 可选）

```yaml
services:
  emby-115-proxy:
    image: december1128/emby-115-proxy:latest
    container_name: emby-115-proxy
    restart: unless-stopped
    network_mode: host
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - ./config:/app/config
      - ./strm:/strm
```

启动容器：

```bash
docker compose up -d
```

---

## 使用教程

### 1. 登录 115 账号（扫码即用）
1. 浏览器打开管理面板：`http://你的NAS_IP:9529`
2. 在 **系统配置 → 115 Cookie** 右侧点击 **「扫码获取 115 Cookie」**。
3. 选择一个你平时不用的客户端端（推荐 **iPad 端** 或 **安卓电视端**，避免与手机 115 App 互踢）。
4. 使用手机 115 App 扫码确认，默认自动保存并立即生效。

### 2. 配置 STRM 与 Emby 代理
在面板 **系统配置** 中填写并保存：
- **STRM 访问基地址**：填 `http://你的NAS_IP:9529`（如果公网使用可填公网反代地址）
- **STRM 目录前缀名**：如 `115`
- **115 云端扫描/监控根目录**：填 `/`（全盘）或指定目录如 `/电视剧`
- **115 实时监控间隔**：建议 `30` ~ `60` 秒（`0` 为关闭）
- **定时全量任务 Cron**：默认 `0 0 * * *`（每天 00:00 执行）
- **Emby 服务器配置**：添加你的 Emby 内网地址（如 `http://192.168.1.10:8096`），绑定到代理端口 `7011`。

### 3. 在 Emby 中添加媒体库并播放
1. 将本容器的 `./strm` 目录映射到你的 Emby 容器中（例如 `/strm`），在 Emby 媒体库添加该目录即可削刮。
2. 播放器（SenPlayer / VidHub / Infuse / Emby 客户端）连接代理地址 **`http://你的NAS_IP:7011`**，点击播放即可自动 302 跳转至 115 CDN 满速直链！

---

## 端口说明

| 端口 | 用途 |
| :--- | :--- |
| `9529` | Web 管理控制台 + `/api/strm/` 直链解析接口 |
| `7011 ~ 7015` | Emby 302 直链反代端口（支持同时代理最多 5 个 Emby 服务器） |

---

## 常见问题

1. **为什么非会员 115 账号播放卡顿或失败？**
   115 官方会对非会员账号限速（约 100 KB/s），高清/4K 影片建议使用 **115 VIP 会员账号**。
2. **如何更新到最新版本？**
   ```bash
   docker compose pull && docker compose up -d
   ```
3. **115 扫码会顶掉手机登录吗？**
   不会。115 不同终端互不冲突，扫码时选择与你日常设备不同的客户端类型（如 `iPad 端`、`安卓电视端`）即可。

---

## 更新日志

- **v1.0.0**
  - 单容器一体化上线：115 17 端扫码、115 实时增量监控、Cron 定时与后台手动 STRM 生成、多 Emby 302 代理、10 秒日志去重。
 
欢迎大家使用~    使用有什么问题可以咨询我的qq  522498827


---


## 交流与反馈

- **QQ 交流群**：`651197920`（欢迎加群反馈 Bug、提新功能需求或获取最新版本通知）
