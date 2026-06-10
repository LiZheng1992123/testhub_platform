# TestHub AlmaLinux 8.10 Docker Compose 部署指南

本文档适用于在 AlmaLinux 8.10 虚拟机上使用 Docker 和 Docker Compose 部署 TestHub。你的虚拟机系统信息为 AlmaLinux 8.10 (Cerulean Leopard)，属于 RHEL 8 系列兼容发行版。由于宿主机已经安装 Docker 和 Docker Compose，本文重点说明项目部署、配置、初始化、升级、备份和排错。

## 1. 项目部署分析

### 1.1 技术栈

- 后端：Django 4.2、Django REST Framework、Daphne ASGI、Channels、Celery。
- 前端：Vue 3、Vite、Element Plus，生产构建后由 Nginx 提供静态文件服务。
- 数据库：MySQL 8.0+，字符集需要使用 `utf8mb4`。
- 缓存和消息队列：Redis，用于 Celery、Channels、验证码、短信验证码等。
- 自动化能力：
  - Web UI 自动化依赖 Playwright、Selenium、浏览器驱动。
  - APP 自动化依赖 Airtest、ADB、Allure、Java。
  - Allure 报告生成需要 Java 运行时。
- 文件目录：
  - `media/`：上传文件、截图、报告文件等，需要持久化。
  - `logs/`：应用日志，需要持久化。
  - `static_files/`：Django `collectstatic` 生成目录，需要由 Nginx 提供访问。
  - `allure/`：仓库已包含 Allure CLI，需要保留并加入容器路径。

### 1.2 推荐部署架构

推荐使用一个 Docker Compose 项目编排以下服务：

| 服务 | 说明 | 是否必须 |
| --- | --- | --- |
| `mysql` | MySQL 8 数据库 | 必须 |
| 现有 Langfuse Redis | Redis 缓存、队列、WebSocket channel layer | 必须，复用现有服务 |
| `migrate` | 一次性初始化服务，执行迁移、收集静态文件、初始化策略 | 首次部署和升级时使用 |
| `backend` | Daphne ASGI 后端，提供 API 和 WebSocket | 必须 |
| `celery` | Celery Worker，处理异步任务、APP 自动化任务、导入任务 | 推荐 |
| `scheduler` | 统一定时任务调度器，执行 API/UI/APP 定时任务扫描 | 推荐 |
| `frontend` | Nginx + Vue 静态文件，反代 API/WebSocket | 必须 |

访问流量路径：

```text
浏览器
  -> frontend(Nginx:80)
      -> /              Vue 静态页面
      -> /api/          backend:8000
      -> /ws/           backend:8000 WebSocket
      -> /media/        Nginx 直接读取 media 挂载目录
      -> /static/       Nginx 直接读取 static_files 挂载目录
      -> /static_files/ Nginx 直接读取 static_files 挂载目录
```

### 1.3 当前虚拟机资源评估

你的虚拟机配置为：

| 资源 | 数值 | 部署建议 |
| --- | --- | --- |
| CPU | 4 核 | 可以单机运行全量服务，Celery 并发建议先保持 `1` |
| 内存 | 7.49 GB | MySQL 建议分配约 `1 GB` Buffer Pool；Redis 复用 Langfuse 现有实例，不再额外启动 |
| Swap | 8 GB | 可以缓冲构建和自动化任务的峰值内存，但不建议依赖 Swap 跑高并发任务 |
| 磁盘 | 99.95 GB | 足够初期使用，需定期清理 Docker 构建缓存、Allure 报告和日志 |

这台机器适合中小团队或试生产部署。考虑到后端依赖 Playwright、Airtest、EasyOCR、OpenCV 等较重组件，建议先使用保守配置：后端单 Daphne 进程、Celery 单并发、定时任务 60 秒扫描一次。Redis 复用现有 Langfuse 的 `redis:7` 容器，减少一个常驻容器的内存占用。

## 2. 部署前准备

### 2.1 宿主机目录规划

建议将项目部署到 `/opt/testhub_platform`：

```bash
mkdir -p /opt/testhub_platform
cd /opt/testhub_platform
```

如果你使用 Git 拉取代码：

```bash
git clone <你的仓库地址> /opt/testhub_platform
cd /opt/testhub_platform
```

如果你使用压缩包上传代码，请确保解压后的目录结构包含：

```text
/opt/testhub_platform/
├── apps/
├── backend/
├── frontend/
├── manage.py
├── requirements.txt
├── .env.example
├── allure/
├── media/
└── logs/
```

### 2.2 检查 Docker 环境

```bash
docker --version
docker compose version
docker ps
```

如果当前用户不是 `root`，需要确认该用户有 Docker 权限：

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### 2.3 防火墙放行端口

HTTP 部署只需要开放 80 端口：

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

如果后续启用 HTTPS，再开放 443：

```bash
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
```

如果你只是内网测试，也可以临时开放自定义端口，例如 8080：

```bash
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload
```

## 3. 创建部署文件

以下示例假设所有部署文件放在项目根目录的 `deploy/` 目录。

```bash
cd /opt/testhub_platform
mkdir -p deploy
```

### 3.1 后端 Dockerfile

创建 `deploy/backend.Dockerfile`：

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PATH="/app/allure/bin:${PATH}"

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    default-mysql-client \
    fonts-noto-cjk \
    libgl1 \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender1 \
    libzbar0 \
    default-jre-headless \
    android-tools-adb \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN python -m pip install --upgrade pip setuptools wheel \
    && pip install -r requirements.txt \
    && python -m playwright install chromium

COPY . .

RUN chmod +x /app/allure/bin/allure || true \
    && mkdir -p /app/media /app/logs /app/static_files

EXPOSE 8000
```

说明：

- 使用 `python:3.12-slim` 是为了匹配项目 README 中推荐的 Python 3.12。
- 镜像内安装 Java，用于 Allure 报告生成。`python:3.12-slim` 当前基于 Debian trixie，可能没有 `openjdk-17-jre-headless` 包，使用 `default-jre-headless` 更稳妥。
- 镜像内安装 `libzbar0`，用于 `pyzbar` 条码/二维码识别。
- 镜像内安装 Playwright Chromium，支持容器内运行部分 Web UI 自动化能力。
- APP 自动化如果需要连接 USB Android 设备，仍需要额外配置容器权限，见后文“APP 自动化部署注意事项”。

### 3.1.1 调整前端 Dockerfile 的 Node 版本

当前 `frontend/package-lock.json` 中的 Vite 依赖要求 Node.js `^20.19.0 || >=22.12.0`。如果 `frontend/Dockerfile` 仍然使用 `node:18-alpine`，生产构建可能出现 Node 版本不兼容。

建议把 `frontend/Dockerfile` 第一阶段改为 Node 22：

```dockerfile
FROM node:22-alpine AS builder
```

完整前端 Dockerfile 可保持其他内容不变：

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 3.2 Nginx 配置

创建 `deploy/nginx.conf`：

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    client_max_body_size 200m;

    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/json
        application/javascript
        application/xml+rss
        image/svg+xml
        font/ttf
        font/otf
        application/wasm;

    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        add_header Pragma "no-cache";
        add_header Expires "0";
    }

    location /api/ {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 300s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
    }

    location /ws/ {
        proxy_pass http://backend:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
    }

    location /media/ {
        alias /app/media/;
        expires 7d;
        add_header Cache-Control "public";
    }

    location /static/ {
        alias /app/static_files/;
        expires 30d;
        add_header Cache-Control "public";
    }

    location /static_files/ {
        alias /app/static_files/;
        expires 30d;
        add_header Cache-Control "public";
    }

    location /app-automation-reports/ {
        alias /app/media/app-automation/allure-reports/;
        expires 7d;
        add_header Cache-Control "public";
    }

    location /app-automation-templates/ {
        proxy_pass http://backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

### 3.3 Docker Compose 文件

先确认 Langfuse Redis 所在的 Docker 网络名：

```bash
docker network ls | grep langfuse
```

如果看到类似下面的输出：

```text
langfuse-production_default
```

则后续 `.env` 中保持：

```env
LANGFUSE_DOCKER_NETWORK=langfuse-production_default
```

再确认 TestHub 容器加入这个网络后能通过 `redis` 这个主机名访问 Langfuse Redis。通常 Langfuse 的 Redis 服务名就是 `redis`；如果你的实际服务名不同，需要把 `.env` 里的 `REDIS_URL` 主机名一起改掉。

创建项目根目录 `docker-compose.yml`：

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: testhub_mysql
    restart: unless-stopped
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --default-time-zone=+08:00
      - --innodb-buffer-pool-size=${MYSQL_INNODB_BUFFER_POOL_SIZE:-1G}
      - --max-connections=${MYSQL_MAX_CONNECTIONS:-100}
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      TZ: Asia/Shanghai
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$${MYSQL_ROOT_PASSWORD} --silent"]
      interval: 10s
      timeout: 5s
      retries: 30
    networks:
      - testhub_network

  migrate:
    build:
      context: .
      dockerfile: deploy/backend.Dockerfile
    container_name: testhub_migrate
    env_file:
      - .env
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      REDIS_URL: "${REDIS_URL}"
    volumes:
      - ./media:/app/media
      - ./logs:/app/logs
      - ./static_files:/app/static_files
    command: >
      sh -c "
        python manage.py makemigrations --noinput &&
        python manage.py migrate --noinput &&
        python manage.py collectstatic --noinput &&
        python manage.py init_locator_strategies &&
        python manage.py load_component_pack
      "
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - testhub_network
      - langfuse_network
    restart: "no"

  backend:
    build:
      context: .
      dockerfile: deploy/backend.Dockerfile
    container_name: testhub_backend
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      REDIS_URL: "${REDIS_URL}"
    command: daphne -b 0.0.0.0 -p 8000 backend.asgi:application
    volumes:
      - ./media:/app/media
      - ./logs:/app/logs
      - ./static_files:/app/static_files
      - ./allure:/app/allure
    depends_on:
      mysql:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully
    networks:
      - testhub_network
      - langfuse_network

  celery:
    build:
      context: .
      dockerfile: deploy/backend.Dockerfile
    container_name: testhub_celery
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      REDIS_URL: "${REDIS_URL}"
    command: celery -A backend worker --loglevel=info --pool=solo --concurrency=${CELERY_WORKER_CONCURRENCY:-1}
    volumes:
      - ./media:/app/media
      - ./logs:/app/logs
      - ./static_files:/app/static_files
      - ./allure:/app/allure
    depends_on:
      backend:
        condition: service_started
    networks:
      - testhub_network
      - langfuse_network

  scheduler:
    build:
      context: .
      dockerfile: deploy/backend.Dockerfile
    container_name: testhub_scheduler
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      REDIS_URL: "${REDIS_URL}"
    command: python manage.py run_all_scheduled_tasks --interval ${SCHEDULER_INTERVAL_SECONDS:-60}
    volumes:
      - ./media:/app/media
      - ./logs:/app/logs
      - ./static_files:/app/static_files
      - ./allure:/app/allure
    depends_on:
      backend:
        condition: service_started
    networks:
      - testhub_network
      - langfuse_network

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: testhub_frontend
    restart: unless-stopped
    ports:
      - "${FRONTEND_PORT:-80}:80"
    volumes:
      - ./deploy/nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./media:/app/media:ro
      - ./static_files:/app/static_files:ro
    depends_on:
      backend:
        condition: service_started
    networks:
      - testhub_network

volumes:
  mysql_data:

networks:
  testhub_network:
    driver: bridge
  langfuse_network:
    external: true
    name: ${LANGFUSE_DOCKER_NETWORK:-langfuse-production_default}
```

说明：

- `migrate` 是一次性容器，负责初始化数据库和静态文件。
- Redis 复用当前虚拟机上 Langfuse 已有的 `redis:7` 容器，不再由 TestHub Compose 新建 Redis。
- 当前虚拟机上 Langfuse 的 `postgres:17` 不复用。TestHub 后端使用 Django MySQL 引擎，仍由本文的 `mysql:8.0` 单独提供数据库。
- `langfuse_network` 需要填写 Langfuse Redis 所在的 Docker 网络名。Langfuse 使用 Docker Compose 部署时，常见网络名是 `langfuse-production_default`。
- 当前仓库大多数 Django 应用没有提交具体 migration 文件，首次部署需要执行 `makemigrations`。长期生产维护建议把生成后的 migration 文件提交到代码仓库，后续升级只执行 `migrate`，不要依赖线上临时生成迁移文件。
- `backend` 使用 Daphne 启动 ASGI，支持 HTTP API 和 `/ws/` WebSocket。
- `frontend` 使用现有 `frontend/Dockerfile` 构建 Vue 静态文件，并挂载本文的 Nginx 配置覆盖默认配置。
- `media`、`logs`、`static_files` 挂载到宿主机，便于备份和排查。

## 4. 配置 `.env`

在项目根目录创建 `.env`：

```bash
cp .env.example .env
vi .env
```

按你当前虚拟机配置（4 核 CPU、7.49 GB 内存、8 GB Swap、约 100 GB 磁盘），并且只复用 Langfuse 现有 Redis，推荐先使用下面这份 `.env`。其中 `MYSQL_INNODB_BUFFER_POOL_SIZE=1G`、`CELERY_WORKER_CONCURRENCY=1` 是偏稳妥的初始值，适合单机同时运行 Langfuse 和 TestHub。

```env
# Docker Compose
FRONTEND_PORT=80
MYSQL_ROOT_PASSWORD=请替换为强密码

# 复用 Langfuse Redis
LANGFUSE_DOCKER_NETWORK=langfuse-production_default
REDIS_URL=redis://:myredissecret@redis:6379/1

# 4C/7.49G 单机推荐资源参数
MYSQL_INNODB_BUFFER_POOL_SIZE=1G
MYSQL_MAX_CONNECTIONS=100
CELERY_WORKER_CONCURRENCY=1
SCHEDULER_INTERVAL_SECONDS=60

# Django
SECRET_KEY=请替换为至少50位的随机字符串
DEBUG=False
ALLOWED_HOSTS=你的服务器IP,你的域名
CORS_ALLOWED_ORIGINS=http://你的服务器IP,http://你的域名
CSRF_TRUSTED_ORIGINS=http://你的服务器IP,http://你的域名

# 如果当前只使用 HTTP，保持 False
APP_USE_HTTPS=False
TRUST_PROXY_SSL_HEADER=False
CSRF_COOKIE_SECURE=False
SESSION_COOKIE_SECURE=False
CSRF_COOKIE_HTTPONLY=True
CSRF_COOKIE_SAMESITE=Lax
SESSION_COOKIE_SAMESITE=Lax

# MySQL
DB_HOST=mysql
DB_NAME=testhub
DB_USER=testhub
DB_PASSWORD=请替换为数据库用户强密码
DB_PORT=3306

# 本地化
LANGUAGE_CODE=zh-hans
TIME_ZONE=Asia/Shanghai

# 可选：邮件通知
EMAIL_HOST=smtp.163.com
EMAIL_PORT=465
EMAIL_USE_TLS=False
EMAIL_USE_SSL=True
EMAIL_HOST_USER=你的邮箱
EMAIL_HOST_PASSWORD=你的邮箱授权码
DEFAULT_FROM_EMAIL=你的邮箱

# 可选：短信
SMS_ACCESS_KEY_ID=
SMS_ACCESS_KEY_SECRET=
SMS_SIGN_NAME=
SMS_REGISTER_TEMPLATE_CODE=
```

注意事项：

- `MYSQL_ROOT_PASSWORD`、`DB_PASSWORD` 必须替换。
- `REDIS_URL=redis://:myredissecret@redis:6379/1` 表示复用 Langfuse Redis，密码是 `myredissecret`，并使用 Redis DB 1，避免和 Langfuse 默认 DB 0 混用。
- 如果 Langfuse 的 Docker 网络名不是 `langfuse-production_default`，需要把 `LANGFUSE_DOCKER_NETWORK` 改成实际网络名。
- 如果 Langfuse Redis 在网络中的主机名不是 `redis`，需要把 `REDIS_URL` 中的 `redis` 改成实际容器名或网络别名。
- `ALLOWED_HOSTS` 填域名或 IP，不建议生产环境使用 `*`。
- `CELERY_WORKER_CONCURRENCY=1` 是为了避免 APP 自动化、OCR、浏览器自动化任务并发过高导致内存吃紧。后续如果机器负载长期较低，可以调到 `2` 后观察。
- `MYSQL_INNODB_BUFFER_POOL_SIZE=1G` 适合当前 7.49 GB 内存的单机部署。不要一开始设置过大，否则 Python 后端、前端 Nginx、Redis、Celery 和构建任务会争抢内存。
- Redis 由 Langfuse 现有容器提供，TestHub 文档不再调整 Redis `maxmemory`。如果后续 Redis 内存压力升高，需要统一评估 Langfuse 和 TestHub 的使用量。
- 磁盘只有约 100 GB，建议保留至少 30 GB 给 Docker 镜像、构建缓存和数据库增长，Allure 报告、截图、日志需要定期清理或归档。
- 如果最终通过 HTTPS 访问，需要把 `http://` 改为 `https://`，并设置：

```env
APP_USE_HTTPS=True
TRUST_PROXY_SSL_HEADER=True
CSRF_COOKIE_SECURE=True
SESSION_COOKIE_SECURE=True
CSRF_TRUSTED_ORIGINS=https://你的域名
CORS_ALLOWED_ORIGINS=https://你的域名
```

生成强 `SECRET_KEY` 的方法：

```bash
python3 - <<'PY'
from secrets import token_urlsafe
print(token_urlsafe(64))
PY
```

## 5. 首次启动

### 5.1 创建持久化目录

```bash
cd /opt/testhub_platform
mkdir -p media logs static_files
```

### 5.2 提前拉取依赖镜像

本部署方案中，TestHub 单独运行 MySQL，并复用 Langfuse 现有 Redis。后端和前端是本地构建镜像，但构建阶段也依赖基础镜像。建议你在正式部署前先执行以下命令拉取：

```bash
docker pull mysql:8.0
docker pull python:3.12-slim
docker pull node:22-alpine
docker pull nginx:alpine
```

镜像用途如下：

| 镜像 | 用途 | 来源 |
| --- | --- | --- |
| `mysql:8.0` | 运行 TestHub MySQL 数据库 | `docker-compose.yml` 的 `mysql` 服务 |
| `python:3.12-slim` | 构建后端业务镜像 | `deploy/backend.Dockerfile` |
| `node:22-alpine` | 构建 Vue 前端静态文件 | `frontend/Dockerfile` |
| `nginx:alpine` | 运行前端静态文件服务和反向代理 | `frontend/Dockerfile` |

一行拉取命令：

```bash
docker pull mysql:8.0 && docker pull python:3.12-slim && docker pull node:22-alpine && docker pull nginx:alpine
```

注意：`docker pull` 只能提前拉取基础镜像。后端构建时仍会通过 `apt`、`pip`、`playwright` 下载系统包、Python 依赖和浏览器二进制；前端构建时仍会通过 `npm` 下载依赖。如果虚拟机不能访问外网，需要提前配置系统包源、pip 源、npm 源，或在可联网机器构建并导出镜像。

### 5.3 验证现有 Redis

先在 Langfuse 所在目录或任意目录检查 Redis 容器状态：

```bash
docker ps | grep redis
```

再验证密码可用：

```bash
docker exec -it <现有Redis容器名或容器ID> redis-cli -a myredissecret ping
```

正常返回：

```text
PONG
```

如果你不知道容器名，可以用截图里的 Redis 容器 ID 前几位，例如：

```bash
docker exec -it b39ebbd59cd7 redis-cli -a myredissecret ping
```

### 5.4 构建镜像

```bash
docker compose build
```

首次构建会安装 Python、Node、Playwright、EasyOCR、Airtest 等依赖，时间可能较长。

### 5.5 启动 MySQL

```bash
docker compose up -d mysql
docker compose ps
```

确认 `mysql` 是 healthy 后继续。Redis 使用 Langfuse 已有容器，不在 TestHub Compose 中启动。

### 5.6 初始化数据库和静态文件

```bash
docker compose run --rm migrate
```

该步骤会执行：

```bash
python manage.py makemigrations --noinput
python manage.py migrate --noinput
python manage.py collectstatic --noinput
python manage.py init_locator_strategies
python manage.py load_component_pack
```

首次部署完成后，建议在开发机或部署机生成并保留 migration 文件：

```bash
python manage.py makemigrations
git add apps/*/migrations/*.py
git commit -m "chore: add initial database migrations"
```

如果当前项目暂时不提交 migration 文件，也可以完成首次部署，但后续涉及模型字段变更时必须谨慎处理数据库升级。

如果 `load_component_pack` 因现有数据或组件包重复而失败，可以先检查日志，确认不是数据库连接问题后再决定是否忽略。

### 5.7 启动全部服务

```bash
docker compose up -d
docker compose ps
```

### 5.8 创建管理员账号

```bash
docker compose exec backend python manage.py createsuperuser
```

### 5.9 验证访问

假设服务器 IP 为 `192.168.1.100`：

- 前端首页：`http://192.168.1.100/`
- API 文档：`http://192.168.1.100/api/docs/`
- ReDoc：`http://192.168.1.100/api/redoc/`
- Django Admin：`http://192.168.1.100/admin/`
- Nginx 健康检查：`http://192.168.1.100/health`

命令行验证：

```bash
curl -I http://127.0.0.1/health
curl -I http://127.0.0.1/api/docs/
```

## 6. 常用运维命令

### 6.1 查看服务状态

```bash
docker compose ps
```

### 6.2 查看日志

```bash
docker compose logs -f frontend
docker compose logs -f backend
docker compose logs -f celery
docker compose logs -f scheduler
docker compose logs -f mysql
```

### 6.3 进入容器

```bash
docker compose exec backend bash
docker compose exec mysql mysql -utesthub -p testhub
docker exec -it <现有Redis容器名或容器ID> redis-cli -a myredissecret
```

### 6.4 重启服务

```bash
docker compose restart backend
docker compose restart frontend
docker compose restart celery scheduler
```

### 6.5 手动执行迁移

```bash
docker compose run --rm migrate
```

或者只执行 Django 命令：

```bash
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
```

### 6.6 手动执行定时任务扫描

```bash
docker compose exec backend python manage.py run_all_scheduled_tasks --once
```

### 6.7 初始化或更新 UI 自动化定位策略

```bash
docker compose exec backend python manage.py init_locator_strategies
```

### 6.8 初始化或更新 APP 自动化组件包

```bash
docker compose exec backend python manage.py load_component_pack
```

## 7. 升级发布流程

建议按以下顺序升级：

```bash
cd /opt/testhub_platform

# 1. 拉取代码或上传新版本代码
git pull

# 2. 备份数据库和关键文件
docker compose exec mysql mysqldump -uroot -p testhub > backup_testhub_$(date +%F_%H%M%S).sql
tar -czf backup_files_$(date +%F_%H%M%S).tar.gz media logs static_files .env

# 3. 重新构建镜像
docker compose build

# 4. 执行迁移和静态文件收集
docker compose run --rm migrate

# 5. 重启业务服务
docker compose up -d

# 6. 查看状态和日志
docker compose ps
docker compose logs -f backend
```

如果只是修改前端页面，也可以只构建前端：

```bash
docker compose build frontend
docker compose up -d frontend
```

如果只是修改后端代码：

```bash
docker compose build backend celery scheduler migrate
docker compose run --rm migrate
docker compose up -d backend celery scheduler
```

重要提醒：

- 推荐所有 Django model 变更都在开发阶段生成 migration 文件并提交。
- 如果仓库仍然没有 migration 文件，线上 `makemigrations` 只适合首次空库初始化，不适合作为长期升级策略。
- 对已经有数据的生产库升级前，必须先备份数据库。

## 8. 数据备份与恢复

### 8.1 备份数据库

```bash
cd /opt/testhub_platform
docker compose exec mysql mysqldump -uroot -p${MYSQL_ROOT_PASSWORD} --default-character-set=utf8mb4 testhub > testhub_$(date +%F_%H%M%S).sql
```

如果 shell 没有加载 `.env`，可以直接输入密码：

```bash
docker compose exec mysql mysqldump -uroot -p --default-character-set=utf8mb4 testhub > testhub_backup.sql
```

### 8.2 备份上传文件和日志

```bash
tar -czf testhub_files_$(date +%F_%H%M%S).tar.gz media logs static_files .env
```

### 8.3 恢复数据库

```bash
docker compose exec -T mysql mysql -uroot -p testhub < testhub_backup.sql
```

### 8.4 恢复文件目录

```bash
tar -xzf testhub_files_YYYY-MM-DD_HHMMSS.tar.gz -C /opt/testhub_platform
docker compose restart backend frontend celery scheduler
```

## 9. HTTPS 配置

如果你有域名，建议使用 HTTPS。可以在宿主机前置 Nginx/Caddy，也可以继续使用 `frontend` 容器内 Nginx。

### 9.1 使用宿主机 Nginx 终止 HTTPS

这种方式适合已有统一网关的服务器：

```text
公网 443
  -> 宿主机 Nginx/Caddy
      -> http://127.0.0.1:80
          -> frontend 容器
```

此时 `.env` 需要设置：

```env
APP_USE_HTTPS=True
TRUST_PROXY_SSL_HEADER=True
CSRF_COOKIE_SECURE=True
SESSION_COOKIE_SECURE=True
ALLOWED_HOSTS=你的域名
CORS_ALLOWED_ORIGINS=https://你的域名
CSRF_TRUSTED_ORIGINS=https://你的域名
```

宿主机 Nginx 需要保留 WebSocket 头：

```nginx
location / {
    proxy_pass http://127.0.0.1:80;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

### 9.2 使用容器 Nginx 配置证书

如果证书文件放在 `/opt/testhub_platform/deploy/certs/`，可以给 `frontend` 增加挂载：

```yaml
frontend:
  ports:
    - "80:80"
    - "443:443"
  volumes:
    - ./deploy/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    - ./deploy/certs:/etc/nginx/certs:ro
    - ./media:/app/media:ro
    - ./static_files:/app/static_files:ro
```

然后在 `deploy/nginx.conf` 增加 443 server。生产环境建议用自动续期工具管理证书，避免证书过期。

## 10. UI 自动化和 APP 自动化注意事项

### 10.1 Web UI 自动化

容器镜像已经安装 Playwright Chromium。优先使用 Playwright headless 模式运行 Web UI 自动化。

如果你需要 Selenium + ChromeDriver：

- 可以扩展后端镜像安装 Google Chrome 和 ChromeDriver。
- 也可以单独部署 Selenium Grid，让 TestHub 连接远程浏览器环境。
- 如果测试目标是内网系统，确认容器网络可以访问目标系统地址。

进入后端容器测试 Playwright：

```bash
docker compose exec backend python -m playwright --version
docker compose exec backend python -m playwright install chromium
```

### 10.2 APP 自动化

APP 自动化依赖 Airtest 和 ADB。容器内访问 Android 设备有两种常见方式。

方式一：使用远程设备或模拟器的 ADB TCP 端口。

```bash
docker compose exec backend adb connect 设备IP:5555
docker compose exec backend adb devices
```

方式二：容器直连宿主机 USB 设备。需要给 `backend`、`celery` 增加权限配置：

```yaml
privileged: true
devices:
  - /dev/bus/usb:/dev/bus/usb
volumes:
  - /dev/bus/usb:/dev/bus/usb
```

然后重启相关容器：

```bash
docker compose up -d backend celery
```

如果宿主机 SELinux 开启导致 USB 或文件访问失败，可以先查看审计日志。不要直接永久关闭 SELinux；建议先使用远程 ADB 方式，部署更稳定。

### 10.3 Allure 报告

检查 Allure：

```bash
docker compose exec backend allure --version
docker compose exec backend java -version
```

如果报告生成失败，重点检查：

- `allure/bin/allure` 是否有执行权限。
- 容器内是否能执行 `java -version`。
- `media/api-testing/allure-results`、`media/api-testing/allure-reports`、`media/app-automation/allure-results`、`media/app-automation/allure-reports` 是否存在并可写。

## 11. 常见问题排查

### 11.1 前端能打开，但接口 502

检查后端是否启动：

```bash
docker compose ps backend
docker compose logs -f backend
```

检查 Nginx 是否能解析后端服务名：

```bash
docker compose exec frontend wget -S -O- http://backend:8000/api/docs/
```

### 11.2 登录或请求接口提示 CSRF/CORS/Host 错误

检查 `.env`：

```env
DEBUG=False
ALLOWED_HOSTS=服务器IP或域名
CORS_ALLOWED_ORIGINS=http://服务器IP或域名
CSRF_TRUSTED_ORIGINS=http://服务器IP或域名
```

如果是 HTTPS：

```env
CORS_ALLOWED_ORIGINS=https://域名
CSRF_TRUSTED_ORIGINS=https://域名
APP_USE_HTTPS=True
TRUST_PROXY_SSL_HEADER=True
```

修改后重启：

```bash
docker compose restart backend celery scheduler
```

### 11.3 WebSocket 连接失败

检查浏览器地址和 WebSocket 地址是否同域。前端代码使用：

```text
ws://当前域名/ws/app-automation/executions/<execution_id>/
```

检查 Nginx `/ws/` 配置是否包含：

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

查看后端日志：

```bash
docker compose logs -f backend
```

### 11.4 数据库初始化失败

检查 MySQL 健康状态：

```bash
docker compose ps mysql
docker compose logs mysql
```

检查数据库连接配置：

```bash
docker compose exec backend python manage.py dbshell
```

首次部署如果看到 “table does not exist”，重新执行：

```bash
docker compose run --rm migrate
```

### 11.5 静态文件或上传文件 404

重新收集静态文件：

```bash
docker compose exec backend python manage.py collectstatic --noinput
docker compose restart frontend
```

检查宿主机目录：

```bash
ls -la /opt/testhub_platform/static_files
ls -la /opt/testhub_platform/media
```

检查 Nginx 挂载：

```bash
docker compose exec frontend ls -la /app/static_files
docker compose exec frontend ls -la /app/media
```

### 11.6 Celery 任务不执行

检查 Redis：

```bash
docker ps | grep redis
docker exec -it <现有Redis容器名或容器ID> redis-cli -a myredissecret ping
```

检查 Celery：

```bash
docker compose logs -f celery
docker compose exec celery celery -A backend inspect ping
```

检查 `.env` 中 `REDIS_URL` 是否为：

```env
REDIS_URL=redis://:myredissecret@redis:6379/1
```

如果 `redis` 这个主机名无法解析，检查 `LANGFUSE_DOCKER_NETWORK` 是否为实际的 Langfuse Docker 网络名。

### 11.7 定时任务不执行

检查 `scheduler` 服务：

```bash
docker compose ps scheduler
docker compose logs -f scheduler
```

手动单次扫描：

```bash
docker compose exec backend python manage.py run_all_scheduled_tasks --once
```

### 11.8 镜像构建很慢或失败

后端依赖包含 EasyOCR、OpenCV、Airtest、Playwright、browser-use 等较重依赖，首次构建慢是正常现象。

排查建议：

```bash
docker compose build --no-cache backend
docker system df
docker builder prune
```

如果 Python 依赖下载失败，配置国内 pip 源：

```dockerfile
RUN pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

如果 npm 依赖下载失败，配置 npm 镜像：

```dockerfile
RUN npm config set registry https://registry.npmmirror.com
```

## 12. 安全建议

- 生产环境必须设置 `DEBUG=False`。
- `SECRET_KEY`、数据库密码、Redis 密码必须使用强随机值。
- 不要将 `.env` 提交到 Git。
- 对外只开放 80/443 端口，不要暴露 MySQL、Redis、后端 8000 端口。
- 定期备份 MySQL、`media/`、`.env`。
- 如果启用 HTTPS，Cookie 安全项应设置为 `True`。
- 如需公网访问 Admin 后台，建议增加 VPN、IP 白名单或额外网关认证。

## 13. 最小可执行部署清单

首次部署时按这个顺序执行：

```bash
cd /opt/testhub_platform
mkdir -p deploy media logs static_files

# 1. 创建 deploy/backend.Dockerfile
# 2. 创建 deploy/nginx.conf
# 3. 创建 docker-compose.yml
# 4. 创建并修改 .env

docker compose build
docker compose up -d mysql
docker compose run --rm migrate
docker compose up -d
docker compose exec backend python manage.py createsuperuser
docker compose ps
```

访问：

```text
http://你的服务器IP/
http://你的服务器IP/api/docs/
http://你的服务器IP/admin/
```
