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
