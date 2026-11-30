# GoModel for TerraMaster TOS

GoModel  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

GoModel 是一个兼容 OpenAI API 的本地 AI 网关，提供管理面板、模型路由和实时日志。

- 上游项目：https://gomodel.enterpilot.io/
- Docker 镜像：enterpilot/gomodel:0
- 项目仓库：https://github.com/waskevin/tnas-app-gomodel
- 官方运行说明：https://github.com/ENTERPILOT/GoModel/blob/main/docs/getting-started/quickstart.mdx

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 0，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

TOS 将容器 HTTP 8080 映射为 10193；Web 管理面板和 OpenAI 兼容 API 共用该端口。`/app/data` 使用 `gomodel_data` 持久化卷，保存 SQLite 数据、网关配置和运行状态。

## 配置与数据

- HTTP 端口：8080（TOS 映射 10193）。
- 数据目录：`/app/data`。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 GoModel 上游项目许可证为准。

## 相关链接

- 上游：https://gomodel.enterpilot.io/
- 镜像：https://hub.docker.com/r/enterpilot/gomodel


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
