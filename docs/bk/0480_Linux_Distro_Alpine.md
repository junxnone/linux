-----

| Title     | Linux Distro Alpine                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:43:49Z`                               |
| Updated @ | `2026-12-06T02:43:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/480) |

-----

# Alpine Linux

Alpine 是面向**安全、小体积、简单**的发行版，使用 **musl libc**、**BusyBox** 和 **apk**
包管理器，基础镜像只有约 5 MB，因此是 Docker 镜像的流行基础。

## 特点

| 特点        | 说明                   |
| --------- | -------------------- |
| musl libc | 比 glibc 小，但与部分二进制不兼容 |
| BusyBox   | 用单个可执行文件提供常用命令       |
| OpenRC    | 默认 init，而非 systemd   |
| apk       | 快速的包管理器              |
| 安全        | PIE、栈保护默认开启          |

## 常用命令

``` bash
apk update
apk add curl bash
apk del curl
apk search nginx
apk info -v
rc-service sshd start      # OpenRC 管理服务
rc-update add sshd         # 开机启动
```

## 在 Docker 中使用

``` dockerfile
FROM alpine:3.20
RUN apk add --no-cache python3
CMD ["python3", "--version"]
```

`--no-cache` 避免保留包索引，缩小镜像。更多见
[镜像与容器](0296_Linux_Container_Docker_Image.md)。

## 注意事项

  - musl 与 glibc 的差异可能导致二进制（如部分 Python wheel、Java 本地库）不可用或变慢，需要时改用
    `-slim` 的 Debian 镜像。
  - DNS 解析行为与 glibc 略有不同。
  - BusyBox 的命令参数少于 GNU 版本，脚本需要 `apk add coreutils` 兼容。

## Reference

  - [Alpine Linux](https://alpinelinux.org/)
  - [Alpine Wiki](https://wiki.alpinelinux.org/)
