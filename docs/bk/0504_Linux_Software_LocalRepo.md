-----

| Title     | Linux Software LocalRepo                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:36Z`                               |
| Updated @ | `2026-12-07T04:01:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/504) |

-----

# 搭建本地软件仓库

内网、离线环境或批量部署时，需要自建软件仓库：下载一次、内网多次分发，并固定版本。

## 方案对比

| 方案    | 适用      | 工具                                |
| ----- | ------- | --------------------------------- |
| 完整镜像  | 要覆盖整个仓库 | `apt-mirror`、`reposync`、rsync     |
| 缓存代理  | 只缓存用到的包 | `apt-cacher-ng`                   |
| 自建小仓库 | 分发自己的包  | `reprepro`、`aptly`、`createrepo_c` |
| 通用仓库  | 多格式管理   | Nexus、Artifactory、Pulp            |

## APT：自建仓库（dpkg-scanpackages）

``` bash
mkdir -p /srv/repo && cp *.deb /srv/repo/
cd /srv/repo && dpkg-scanpackages . /dev/null | gzip -9c > Packages.gz
python3 -m http.server 8080 --directory /srv/repo
```

客户端：

``` text
# /etc/apt/sources.list.d/local.list
deb [trusted=yes] http://repo.lan:8080/ ./
```

正式环境应当签名而不是 `trusted=yes`，见 [软件包签名与校验](0505_Linux_Software_Signing.md)。

## APT 缓存代理

``` bash
sudo apt install apt-cacher-ng      # 默认端口 3142
# 客户端
echo 'Acquire::http::Proxy "http://repo.lan:3142";' | sudo tee /etc/apt/apt.conf.d/01proxy
```

## YUM/DNF 仓库

``` bash
sudo dnf install createrepo_c nginx
mkdir -p /usr/share/nginx/html/repo && cp *.rpm /usr/share/nginx/html/repo/
createrepo_c /usr/share/nginx/html/repo
dnf reposync --repoid=baseos --download-metadata -p /srv/mirror   # 同步上游
```

``` text
# /etc/yum.repos.d/local.repo
[local]
name=Local Repo
baseurl=http://repo.lan/repo
enabled=1
gpgcheck=0
```

## 架构

``` mermaid
flowchart LR
    U["上游镜像 Internet"] -->|reposync apt-mirror 定时同步| L["本地仓库服务器 Nginx"]
    P["自己构建的包"] --> L
    L --> C1["客户端 1"]
    L --> C2["客户端 2"]
    L --> C3["离线网络"]
```

图中：仓库服务器是唯一出网点，其余机器只访问内网地址；可对 `rpm`、`deb` 做版本冻结，保证环境一致。

## Reference

  - [aptly](https://www.aptly.info/)
  - [createrepo\_c](https://github.com/rpm-software-management/createrepo_c)
