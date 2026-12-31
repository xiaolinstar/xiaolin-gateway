# 路由注册表（真源）

> 公网入口与 upstream 的**唯一真相来源**。各业务仓库 README 只链本文，不重复维护 Nginx 细节。
> 变更 vhost 时：**先改本文 → 改 `app/<project>/` conf → 改 `uptime.yml`（若域名/探活变）→ CI `nginx -t` → CD**。
> 后端端口的归属和分配规则见 [backend-exposure-standard.md](./backend-exposure-standard.md)。

## 拓扑

```text
Internet → nginx-gateway (80/443)
              ├─ TLS 终结 + 反代 → 各 VPS 端口上的业务/内容容器
              └─ 网关自身 GET /healthz（gateway.conf）
```

当前后端均指向固定 VPS IP + 端口（见下表）。换机或改端口时同步更新 **upstream conf** 与 **负责仓库的 deploy 文档**。

## 注册表

| ID | 类 | 对外域名 | Gateway conf | Upstream | 后端地址 | 负责仓库 | Healthz |
|----|-----|----------|--------------|----------|----------|----------|---------|
| docs | ③ 内容 | `www.xiaolinstar.cn` | `app/xiaolin-docs/xiaolin-docs.conf` | `xiaolin-service` | `124.222.98.227:8080` | [xiaolin-docs](https://github.com/xiaolinstar/xiaolin-docs) | ✅ `GET /healthz` |
| life | ③ 内容 | `xiaolin.fun` / `www.xiaolin.fun` | `app/xiaolin-life/xiaolin-life.conf`（aliyun-121；tencent-101 empty overlay） | `xiaolin-life-web` | `host.docker.internal:8080`（aliyun-121 同机；life 用 `compose.behind-gateway.yaml`） | [xiaolin-life](https://github.com/xiaolinstar/xiaolin-life) | ✅ `GET /healthz` → 204 |
| ai-todo | ② 应用 | `www.xingxiaolin.cn` | `ai-todo.121.overlay`（aliyun-121）；tencent-101 为 DNS 切走 + empty overlay | `ai-todo-api` | `host.docker.internal:8082`（aliyun-121 overlay）；磁盘 `ai-todo.conf` 仍为 K8s `111.229.38.208:30082`，仅非 121 用途 | [ai-todo](https://github.com/xiaolinstar/ai-todo) | ✅ `GET /healthz`（`/v1/health` 仍用于深度检查） |
| party-root | ② 应用 | `wodi.games` | `app/party-helper/party-helper.conf` | `party-helper-edge` | `111.229.38.208:80`（K3s Traefik Ingress） | [party-helper](https://github.com/xiaolinstar/party-helper) | ✅ `GET /healthz`，200 JSON |
| party-www | ① 跳转 | `www.wodi.games` | 同上 | 301 → `wodi.games`，保留路径和查询参数 | — | party-helper | 跟随跳转后 `GET /healthz` |
| drinkzen | ② 应用 | `drinkzen.cn` | `app/drinkzen/drinkzen.conf` | `drinkzen-api`（过渡） | `111.229.38.208:31011` | [drinkzen](https://github.com/xiaolinstar/drinkzen) | ✅ `GET /healthz` |
| drinkzen-www | ① 跳转 | `www.drinkzen.cn` | 同上 | 301 → `drinkzen.cn` | — | drinkzen | 跟随跳转后 `GET /healthz` |
| drinkzen-api | ② 应用 | `api.drinkzen.cn` | 同上 | `drinkzen-api` | `111.229.38.208:31011` | drinkzen | ✅ `GET /healthz` |
| drinkzen-admin | ② 应用 | `admin.drinkzen.cn` | 同上 | `drinkzen-admin` | `111.229.38.208:31012` | drinkzen | ✅ `GET /healthz` |
| party-api | ② 应用 | `api.wodi.games` | `app/party-helper/party-helper.conf` | `party-helper-edge` | `111.229.38.208:80`（K3s Traefik Ingress） | [party-helper](https://github.com/xiaolinstar/party-helper) | ✅ `GET /healthz` |
| party-admin | ② 应用 | `admin.wodi.games` | 同上 | `party-helper-edge` | `111.229.38.208:80`（K3s Traefik Ingress） | party-helper | ✅ `GET /healthz` |

### drinkzen Web 拆分计划

最终状态中，`drinkzen.cn` 与 `api.drinkzen.cn` 暂时共用 `drinkzen-api:31011`。独立 Web Service 部署后再拆分用户入口：

| 服务角色 | Upstream | 暴露端点 | 切换条件 |
|----------|----------|----------|----------|
| 用户端 Web | `drinkzen-web` | 目标 NodePort `31010` | Service 部署且 `GET /healthz` 可用 |
| 业务 API | `drinkzen-api` | NodePort `31011` | 固定生产契约 |
| 管理后台 | `drinkzen-admin` | NodePort `31012` | 固定生产契约 |

Web Service 就绪后，仅将 `drinkzen.cn` 的 `proxy_pass` 改为 `http://drinkzen-web`，API 域名和管理后台无需改动。当前 `drinkzen.cn` 证书的 SAN 已覆盖 `www.drinkzen.cn`；`www` 的 HTTP/HTTPS 请求统一 301 到根域名。

### 证书目录（git 忽略，服务器手动上传）

| 项目 | 宿主机路径 | 文件名模式 |
|------|------------|------------|
| xiaolin-docs | `app/xiaolin-docs/cert/` | `xiaolinstar.cn_*` |
| xiaolin-life | `app/xiaolin-life/cert/` | `xiaolin.fun.pem`、`xiaolin.fun.key` |
| ai-todo | `app/ai-todo/cert/` | `xingxiaolin.cn.pem` / `xingxiaolin.cn.key` |
| drinkzen | `app/drinkzen/cert/` | `drinkzen.cn_*`、`api.drinkzen.cn_*`、`admin.drinkzen.cn_*` |
| party-helper | `app/party-helper/cert/` | `wodi.games_*`、`api.wodi.games_*`、`admin.wodi.games_*` |

### 双机（tencent-101 / aliyun-121）

- **tencent-101**：docs / drinkzen / party-helper。Compose：`docker-compose.yml` + `docker-compose.tencent-101.yml`（life/ai-todo conf → empty）。可保留 IPv6 listen。
- **aliyun-121**：life + ai-todo（**仅 IPv4**，无公网 IPv6 / 无 AAAA）。Compose：`docker-compose.yml` + `docker-compose.aliyun-121.yml`（`gateway.aliyun-121.conf`；ai-todo → `:8082`；docs/drinkzen/party → empty；`enable_ipv6: false`）。
- life 必须先以 `compose.behind-gateway.yaml` 占 `127.0.0.1:8080`，再让 gateway 抢 `80/443`。
- CD：`main` CI 通过后只部署 `tencent-101`；`aliyun-121` 仅 `workflow_dispatch` + `target=aliyun-121`。两机 concurrency group 分离，互不取消。
- 远端入口：`scripts/cd-remote.sh`（SSH 一步一命令）；env 校验见 `scripts/cd-seed-and-verify-env.sh`。
- 切流清单见 xiaolin-life 仓 `docs/GATEWAY-121-COLOCATE-CHECKLIST.md`。

## 外部探活（uptime.yml）

规范：[healthz-probe-standard.md](./healthz-probe-standard.md) · workflow：`.github/workflows/uptime.yml`

| ID | 探活 URL |
|----|----------|
| xiaolinstar | `https://www.xiaolinstar.cn/healthz` |
| xiaolinstar-root | `https://xiaolinstar.cn/healthz`（apex，同 vhost，nginx 204） |
| xiaolin-life | `https://xiaolin.fun/healthz` |
| xiaolin-life-www | `https://www.xiaolin.fun/healthz` |
| ai-todo | `https://www.xingxiaolin.cn/healthz` |
| ai-todo-root | `https://xingxiaolin.cn/healthz`（apex，同 vhost，200 文本 `ok`） |
| party-helper-root | `https://wodi.games/healthz`（H5，200 JSON） |
| party-helper-www | `https://www.wodi.games/healthz`（301 到根域名） |
| party-helper-api | `https://api.wodi.games/healthz` |
| party-helper-admin | `https://admin.wodi.games/healthz` |
| drinkzen | `https://drinkzen.cn/healthz` |
| drinkzen-www | `https://www.drinkzen.cn/healthz`（301 到根域名） |
| drinkzen-api | `https://api.drinkzen.cn/healthz` |
| drinkzen-admin | `https://admin.drinkzen.cn/healthz` |

drinkzen 的三个公网入口已完成 DNS、TLS 和 `/healthz` 预检，并纳入 workflow。

## 新项目接入

1. 在负责仓库完成部署（固定 listen 端口或文档说明）。
2. 本文新增一行注册表。
3. `app/<project>/` 添加 vhost + `docker-compose.yml` 证书 volume。
4. 后端实现 `GET /healthz`。
5. `uptime.yml` 增加 matrix 项。
6. 更新 [healthz-probe-standard.md](./healthz-probe-standard.md) 注册表。

## 维护责任

| 变更类型 | 改哪里 |
|----------|--------|
| 换域名 / 证书 | ① gateway（本文 + conf + cert 目录） |
| API 发版 | ② 业务仓 CD；gateway 不动 |
| 文档/内容发版 | ③ 内容仓 CD；gateway 不动 |
| 换 VPS IP 或端口 | ① gateway upstream + ②/③ deploy 文档 |

## Party Helper 入口（K3s Traefik Ingress）

`wodi.games`、`api.wodi.games`、`admin.wodi.games` 三个入口统一指向 `111.229.38.208:80`，由 K3s 自带 Traefik 按 `Host` 路由到各自的 ClusterIP Service；应用 Service 不再使用 NodePort，节点不再为该项目暴露 `30020`／`30021`／`30024`。

`wodi.games` 仍由 H5 Nginx 同源转发 `/online/*` 与 `/online/socket.io`，联机服务仅使用集群内 ClusterIP，不增加公网端口。

真实客户端 IP 契约：

- 网关透传原始 `Host`，并把 `X-Forwarded-For` 覆盖为真实客户端 IP（单值）。
- Traefik `web` 入口 `forwardedHeaders.trustedIPs=101.34.78.2/32`、`notAppendXForwardedFor=true`，只信任网关且不追加自身对端地址。
- H5 Nginx 只信任 Traefik Pod 所在网段 `10.42.0.0/24`，读取 `X-Forwarded-For` 后以单值下传给联机服务。
- Traefik Service 使用 `externalTrafficPolicy: Local` 保留来源 IP，所以 `111.229.38.208` 节点必须有就绪的 Traefik Pod 与 H5 Pod。

安全组仅允许 `101.34.78.2/32` 访问节点 80；`30020`／`30021`／`30024` 在收敛后关闭。网关发布前先检查 H5、联机后端健康与真实根域名／www 证书，失败不切换配置。
