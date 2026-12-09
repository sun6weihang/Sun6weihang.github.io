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
