---
id: af1accb2-f087-4d13-820a-8a7889d72dce
anki: true
---

# Dockerfile 里哪些指令在构建时执行，哪些只影响运行时？

## 常见问题

- docker 教程
- CMD 默认就是 bash 吗？
- EXPOSE 会自动开放端口吗？

Dockerfile 既是镜像的构建配方，也保存运行时的默认配置。分清构建期与运行期，才能看懂 RUN、CMD、ENTRYPOINT 和 EXPOSE 各自改变什么。

## Dockerfile 是什么文件？

- 默认名：`Dockerfile`，无扩展名；其他名需显式指定。[文档](https://docs.docker.com/build/concepts/dockerfile/)
- 是什么：构建器按指令生成镜像的配方，不是启动后自动跑的脚本。
- 结构：FROM 初始化阶段并选基础镜像，后续在其上加工。[参考](https://docs.docker.com/reference/dockerfile/#from)

## RUN 和 CMD 各在什么时候执行？

- RUN：构建时执行命令并提交为新层，用于装依赖和编译。[参考](https://docs.docker.com/reference/dockerfile/#run)
- CMD：只记运行时的默认程序或参数，构建镜像时并不执行。[参考](https://docs.docker.com/reference/dockerfile/#cmd)
- 规则：多条 CMD 只最后一条生效，启动参数可覆盖它。

```mermaid
flowchart TB
  F["FROM：选基础镜像"] --> R["RUN：构建时执行并提交新层"]
  R --> C["COPY：把应用文件写入镜像"]
  C --> I["镜像配置：CMD、EXPOSE"]
  I --> E["运行：按 ENTRYPOINT / CMD 启动"]
  A["docker run 附加参数"] -.->|"覆盖 CMD 默认值"| E
  E --> P["应用进程"]
```

读图: 自上而下看，前四步在构建期完成并写入镜像配置；后半段才在运行期由 ENTRYPOINT、CMD 与启动参数决定怎样起进程。

## ENTRYPOINT、shell 和 exec 形式差在哪？

- ENTRYPOINT：固定入口程序；启动参数会覆盖 CMD 默认值，或追加给 exec 入口。[参考](https://docs.docker.com/reference/dockerfile/#entrypoint)
- shell 形式：交给 shell 执行，可展开变量和重定向，但多一层子进程。
- exec 形式：不经 shell 直接运行；要直接接收停止信号时通常选它。
- 易错：CMD 没有统一的默认 bash；未覆盖时沿用基础镜像配置。
- 路径：Linux 的 shell 形式实际交给 `/bin/sh -c`，exec 形式不经 shell。

## EXPOSE 和端口发布差在哪？

- 声明：EXPOSE 表示预期监听端口，默认 TCP，本身不发布。[参考](https://docs.docker.com/reference/dockerfile/#expose)
- 不发布：它既不启动进程监听，也不把端口映射到宿主机。
- 发布：用 `-p` 显式映射；`-P` 把声明端口映到宿主随机高位端口。
- 例：声明 8000 但进程监听 9000，发布 8000 仍到不了应用。

## 容器之间访问必须发布到宿主吗？

- 直接互访：同一自定义网络里的容器可经端口互访，无需发布。[参考](https://docs.docker.com/reference/dockerfile/#expose)
- 何时发布：只有宿主或外部要访问时才映射，内网依赖不必暴露。
- 风险：发布到所有宿主接口会扩大暴露面，只开放必要地址和端口。

## 旧教程里的基础镜像为什么不能照抄？

- 过时：旧教程的 `debian:stretch` 已结束支持，不应再当现行基础镜像。[文档](https://www.debian.org/releases/)
- 判据：选仍在安全支持期内的基础镜像；固定版本便于复现，但到期或需更新时仍要重建。
