# GoZero 本地开发环境（Docker Compose）

一键拉起 GoZero 微服务常用的中间件 + 可观测性组件，开箱即用。

包含服务：**etcd · mysql · redis · prometheus · grafana · jaeger**

---

## 环境要求

- Docker ≥ 20.10
- Docker Compose v2（`docker compose` 命令，非旧版 `docker-compose`）

检查：

```bash
docker -v
docker compose version
```

---

## 快速开始

```bash
# 1. （可选）改密码 / 库名，不改就用默认值
#    编辑 .env

# 2. 启动全部服务
docker compose up -d

# 3. 看状态，等所有服务变成 healthy
docker compose ps

# 4. 看某个服务日志
docker compose logs -f mysql
```

启动后即可用下面的连接信息访问。

---

## 服务端口与连接信息

| 服务 | 宿主机端口 | 连接地址 | 用户 / 密码 | 说明 |
|---|---|---|---|---|
| etcd | 2379 / 2380 | `127.0.0.1:2379` | 无认证 | 服务注册发现 |
| mysql | 3306 | `127.0.0.1:3306` | `gozero` / `gozero123`（库 `gozero`） | root 密码 `root123` |
| redis | 6379 | `127.0.0.1:6379` | 密码 `redis123` | AOF 持久化 |
| prometheus | 9090 | http://localhost:9090 | 无 | 指标采集 |
| grafana | 3000 | http://localhost:3000 | `admin` / `admin` | 监控面板，已自动接好 Prometheus |
| jaeger | 16686 | http://localhost:16686 | 无 | 链路追踪 UI |
| jaeger OTLP | 4317 / 4318 | `127.0.0.1:4317`(gRPC) / `127.0.0.1:4318`(HTTP) | 无 | gozero 上报链路用 |

> 密码、库名、Grafana 账号都在 `.env` 里，改一处全局生效。

---

## 目录结构

```
.
├── docker-compose.yml                      # 编排文件
├── .env                                    # 环境变量（密码、库名等）
├── .dockerignore
└── deploy/
    ├── mysql/init/                         # 放 *.sql，MySQL 首次启动自动执行
    ├── prometheus/prometheus.yml           # 采集配置
    └── grafana/provisioning/datasources/   # Grafana 自动导入数据源
```

---

## GoZero 项目接入

### 1. 配置文件写法（gozero 跑在宿主机上，用 127.0.0.1）

`etc/xxx-api.yaml`：

```yaml
DataSource: gozero:gozero123@tcp(127.0.0.1:3306)/gozero?charset=utf8mb4&parseTime=true&loc=Local

Redis:
  Host: 127.0.0.1:6379
  Pass: redis123

Prometheus:
  Host: 0.0.0.0
  Port: 9101
  Path: /metrics

Telemetry:
  Name: xxx-api
  Endpoint: http://127.0.0.1:4318
  Sampler: 1.0
  Batcher: otlp
```

`etc/xxx-rpc.yaml`：

```yaml
Etcd:
  Hosts:
    - 127.0.0.1:2379
  Key: xxx.rpc

Telemetry:
  Name: xxx-rpc
  Endpoint: http://127.0.0.1:4318
  Sampler: 1.0
  Batcher: otlp
```

### 2. 如果 gozero 服务本身也跑在 compose 里

把上面的 `127.0.0.1` 换成对应服务名：`mysql`、`redis`、`etcd`、`jaeger`，
Telemetry Endpoint 换成 `http://jaeger:4318`。

### 3. 让 Prometheus 抓取你的 gozero 服务

打开 `deploy/prometheus/prometheus.yml`，取消注释 `gozero-api` job，端口对齐你配置的 `Prometheus.Port`（默认示例 `9101`）：

```yaml
- job_name: 'gozero-api'
  static_configs:
    - targets: ['host.docker.internal:9101']   # gozero 跑宿主机用这个
    # - targets: ['your-api:9101']              # gozero 跑在 compose 内用服务名
```

改完重载配置（无需重启）：

```bash
docker compose kill -s SIGHUP prometheus
```

---

## 常用命令

```bash
docker compose up -d            # 启动
docker compose ps               # 查看状态
docker compose ps --format json # 状态详情（JSON）
docker compose logs -f etcd     # 跟踪某个服务日志
docker compose logs -f          # 跟踪全部日志
docker compose restart mysql    # 重启单个服务
docker compose stop             # 停止（保留容器）
docker compose down             # 停止并删除容器（保留数据卷）
docker compose down -v          # 停止并删除容器 + 数据卷（⚠️ 清空所有数据）
```

---

## MySQL 自动初始化

把 `*.sql` 文件放进 `deploy/mysql/init/`，MySQL 容器**首次启动**（`mysql-data` 卷为空时）会按文件名顺序自动执行。

> 注意：只有首次创建数据卷时才执行；已经初始化过再加 sql 不会自动跑。
> 要重新初始化：`docker compose down -v` 后再 `docker compose up -d`。

用 goctl 生成 model 时可以直接用建表 sql：

```bash
goctl model mysql ddl -src deploy/mysql/init/user.sql -dir model/user
```

---

## 常见问题

**Q：端口被占用（`bind: address already in use`）**

宿主机已有服务占用了同名端口。改 `docker-compose.yml` 里 `ports:` 左边的宿主机端口，
例如 `"3307:3306"`，gozero 配置里也改成 `3307`。

**Q：改了密码但连不上**

密码在首次启动时写入数据卷，改 `.env` 后需要清掉旧卷重建：

```bash
docker compose down -v
docker compose up -d
```

**Q：Mac / Windows 访问不了 `host.docker.internal`**

`prometheus.yml` 里已通过 `extra_hosts` 自动配置。若仍不通，检查 Docker Desktop 是否为较旧版本。

**Q：Jaeger 重启后链路数据没了**

all-in-one 默认用内存存储，开发环境够用。需要持久化可换 badger 后端，按需再改。

---

## 数据卷说明

| 卷名 | 挂载点 | 作用 |
|---|---|---|
| etcd-data | `/etcd-data` | etcd 数据 |
| mysql-data | `/var/lib/mysql` | MySQL 数据 + 库 |
| redis-data | `/data` | Redis AOF 持久化 |
| prometheus-data | `/prometheus` | 指标历史 |
| grafana-data | `/var/lib/grafana` | Grafana 仪表盘 / 配置 |

`docker compose down` 保留这些卷，`docker compose down -v` 才删除。
