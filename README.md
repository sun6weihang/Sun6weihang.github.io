# 个人主页 Docker 部署实践

## 项目说明

本项目是一个纯 HTML 的个人简介页，用于完成「个人主页 Docker 部署实践」新生作业。页面没有任何外部依赖，只有一个 `index.html` 文件。

## 页面内容

- 姓名：孙伟航
- 身份：彗星实验室成员

## 仓库结构

- `index.html` — 个人简介页面，可直接由浏览器打开

## 运行方式

### 方式一：直接打开

下载或克隆仓库后，用浏览器直接打开 `index.html` 即可查看页面。

### 方式二：本地静态服务器

在仓库目录下执行：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

### 方式三：GitHub Pages

仓库已开启 GitHub Pages，可以直接访问：

<https://sun6weihang.github.io/>

> 说明：作业说明中的 `localhost:123456` 超过了合法端口范围（最大 65535），实际部署时会改用有效端口，例如 `12345`。

## 任务三：Dockerfile 构建与运行

### Dockerfile

```dockerfile
FROM nginx:1.27-alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 构建与运行

在 `Dockerfile` 和 `index.html` 所在目录执行：

```bash
docker build -t sun6weihang-profile:1.0 .
docker run -d --name profile-web -p 12345:80 sun6weihang-profile:1.0
```

然后访问 <http://localhost:12345>。

### 问题回答

**1. Dockerfile 里需要哪些指令？每一行分别做什么？**

- `FROM nginx:1.27-alpine`：指定基础镜像，后续指令都基于这个镜像构建。
- `COPY index.html /usr/share/nginx/html/index.html`：把宿主机当前目录的 `index.html` 复制进容器的 nginx 默认站点根目录。
- `EXPOSE 80`：声明容器打算监听 80 端口，属于说明性元数据，本身不会开放宿主机端口。
- `CMD ["nginx", "-g", "daemon off;"]`：容器启动时默认执行的命令；让 nginx 以前台方式运行，避免主进程退出后容器立刻停止。

**2. 为什么选 nginx 作为基础镜像？页面文件应该放进容器里的哪个目录？**

nginx 是成熟的静态 Web 服务器，处理静态 HTML 性能好、配置简单、镜像体积小；这里用 `alpine` 版本进一步减小体积。官方 nginx 镜像的默认站点根目录是 `/usr/share/nginx/html`，所以把 `index.html` 复制到那里即可通过根路径访问。

**3. EXPOSE 声明的端口，和运行时把端口映射到宿主机，有什么区别？**

`EXPOSE 80` 只是镜像的声明/文档，告诉使用者这个容器内部服务监听 80，并不会真的把端口暴露给宿主机或外部网络。真正可访问靠运行时的 `-p 12345:80`：它创建一条端口映射，把宿主机的 12345 转发到容器的 80，浏览器访问宿主机 12345 才能到达容器里的 nginx。

**4. 修改页面后为什么要重新构建镜像？只重启容器行不行？**

不行。镜像是只读的分层模板，`COPY` 进去的文件在构建时就已经固化。修改宿主机上的 `index.html` 后，旧镜像里仍然是旧文件；只重启容器只是重新执行旧镜像里的 nginx，看到的还是旧页面。必须重新 `docker build` 生成包含新文件的新镜像，然后删除旧容器并用新镜像启动（或用 Compose 的 `up --build`）。

**5. Dockerfile 里的 ENV 是什么？如何指定环境变量？什么情况下需要设置环境变量？**

`ENV` 用于在镜像中设置环境变量，语法是 `ENV KEY=value` 或 `ENV KEY value`。容器启动后这些变量存在于容器环境中，应用可以读取。当配置需要跟镜像解耦时会用到 ENV，例如数据库地址、运行模式（开发/生产）、监听端口、文件路径等，这样一个镜像就能在不同环境用不同配置启动。本例是纯静态页面，没有需要注入的配置，所以 Dockerfile 中没有使用 ENV。

## 任务四：镜像仓库、命名空间与版本的选择

### 我的选择

- **镜像仓库**：Docker Hub
- **命名空间**：`library`，即 Docker 官方镜像
- **镜像与版本**：`nginx:1.27-alpine`

### 选择理由

1. **官方维护更可靠**：`library/nginx` 是 Docker Hub 的 Official Image，由 nginx 官方与 Docker 维护，构建来源透明、文档完整、安全更新及时。
2. **固定版本保证可复现**：明确写 `1.27` 而不是 `latest`，保证任何时候重新构建都得到同一套软件版本，不会因为上游发布新版本而意外改变结果。
3. **alpine 变体足够轻量**：本项目只是托管一个静态 HTML 页面，不需要完整 Debian 环境；`alpine` 体积小、启动快、依赖少，适合这种简单场景。

### `nginx:1.27-alpine` 和 `nginx:latest` 有什么区别？

- `latest` 是一个**浮动标签**，指向仓库当前认定的最新稳定版本。今天构建可能是 1.27，过几周再构建就可能是 1.29，同一个 Dockerfile 会产出一个不同的镜像，结果不可复现，也不利于排查问题。
- `1.27-alpine` 把**主版本和变体都固定下来**，只要标签没被删除，构建结果就稳定。生产或作业提交场景应优先使用固定版本。

### `alpine`、`slim`、`bookworm` 这些后缀代表什么？

它们表示镜像基于不同的 Linux 发行版：

| 后缀 | 基础系统 | 特点 |
|---|---|---|
| `alpine` | Alpine Linux | 体积最小，使用 musl libc，依赖少，适合简单静态服务 |
| `slim` | Debian 精简版 | 去掉非必要软件包，比完整 Debian 小，仍使用 glibc，兼容性较好 |
| `bookworm` | Debian 12（代号 bookworm） | 完整 Debian 基础，体积最大，但软件兼容性最好 |

此外还能看到 `bullseye`（Debian 11）、`trixie`（Debian 13）等 Debian 代号后缀。本例页面是纯静态 HTML，没有额外二进制依赖，选 `alpine` 最合适。

### `library/nginx` 和 `bitnami/nginx` 有什么区别？

- `library/nginx` 是 **Docker 官方命名空间**下的官方镜像，由 nginx 官方维护，Dockerfile 和变更记录公开，行为标准、依赖最少，适合作为学习和通用静态服务器。
- `bitnami/nginx` 是 **Bitnami 团队**维护的第三方镜像，通常预置了非 root 运行、环境变量驱动配置、入口脚本和健康检查等生产化约定，开箱即用程度更高，但镜像里包含额外组件，更新节奏和安全响应也由 Bitnami 决定。

本项目只需要一个稳定的静态文件服务器，官方 `library/nginx` 足够且更容易讲清楚每一行配置，因此没有选用 Bitnami 镜像。

## 任务五：Compose 两容器与网络

### 启动方式

在仓库根目录执行：

```bash
docker compose up -d --build
```

然后访问 <http://localhost:12345>。停止并清理：

```bash
docker compose down
```

> 作业说明里的 `123456` 超出合法端口范围，这里把宿主机端口改为 `12345`。

### 涉及文件

- `docker-compose.yml` — 定义 `web` 和 `proxy` 两个服务、端口映射、网络和健康检查
- `proxy/nginx.conf` — proxy 容器的 nginx 配置，把请求转发给 `web`

### 问题回答

**1. docker-compose 是什么？和手动起单个容器相比有什么好处？**

Docker Compose 是用一个 YAML 文件定义和管理多个容器的工具。手动起容器时要分别敲多条 `docker run`，还要自己管理网络、卷和启动顺序；Compose 把这些配置集中在一个文件里，用 `docker compose up` 一条命令即可整套启动，`down` 一条命令清理，配置可提交到 Git，团队成员拿到仓库就能复现同样的环境。

**2. Compose 文件里怎么定义两个服务？哪个服务需要发布端口？**

在 `services` 下定义 `web` 和 `proxy`：

- `web` 用 `build: .` 基于本仓库的 Dockerfile 构建，只写 `expose: ["80"]`，表示容器内 80 端口对同一网络中的其他容器可见，**不发布到宿主机**。
- `proxy` 直接使用 `nginx:1.27-alpine` 镜像，通过 `volumes` 挂载 `proxy/nginx.conf`，并用 `ports: ["12345:80"]` 把宿主机 12345 映射到容器 80。

因此只有 `proxy` 需要发布端口，它是外部流量进入的唯一入口。

**3. proxy 如何用服务名访问 web？为什么 web 不需要发布端口？**

`proxy/nginx.conf` 里写的是 `proxy_pass http://web:80;`。这里的 `web` 就是 Compose 里的服务名，Compose 内置 DNS 会把它解析成该服务容器的 IP，所以不需要写死容器 IP。

`web` 不需要发布端口，因为访问它的只有同一 Docker 网络里的 `proxy`，容器之间可以直接通过服务名通信。把 `web` 也发布到宿主机只会多暴露一个不必要端口，还绕过了代理。

**4. 两个容器默认在什么网络里？服务名是怎么解析成 IP 的？**

Compose 会为项目创建一个 bridge 网络；本例显式命名为 `profile-net`，两个服务都接入它。Compose 在该网络上提供内嵌 DNS 服务，服务名会解析为对应容器的 IP（同一服务有多个副本时会解析到多个 IP 并做负载均衡），因此容器重启导致 IP 变化也不影响通过服务名访问。

**5. `depends_on` 能保证 web 已经准备好接收请求吗？**

不能。`depends_on` 只控制容器的**启动顺序**，不等待容器里的应用真正就绪；nginx 进程刚起来时可能还没完成初始化，proxy 此时转发就可能失败。

本例在 `web` 上加了 `healthcheck`，用 `wget` 探测 `http://localhost/`，并让 `proxy` 写成 `depends_on: web: condition: service_healthy`。这样 proxy 会等 web 健康检查通过后才启动。更严谨的场景还可以在 proxy 侧配置重试。

## 访问截图

`docker compose up -d --build` 启动后，浏览器访问 <http://localhost:12345> 的结果如下：

![访问 localhost:12345 的个人主页](screenshots/localhost-12345.png)
