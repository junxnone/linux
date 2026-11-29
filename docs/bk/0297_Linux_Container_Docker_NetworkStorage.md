-----

| Title     | Linux Container Docker NetworkStorage                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:00:10Z`                               |
| Updated @ | `2026-11-29T17:00:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/297) |

-----

# Docker 网络与存储

容器默认与宿主机、与其他容器是隔离的。要让它们**互相通信、被外部访问、保存数据**，就要理解 Docker 的网络模式和存储选项。基础见
[Docker 基础](0295_Linux_Container_Docker.md)，镜像见
[镜像与容器](0296_Linux_Container_Docker_Image.md)。

## 网络模式

| 模式                | 命令                            | 说明                                  |
| ----------------- | ----------------------------- | ----------------------------------- |
| bridge（默认）        | `--network bridge`            | 容器连到宿主机上的虚拟网桥 `docker0`，通过 NAT 访问外网 |
| 用户自定义 bridge      | `docker network create mynet` | 容器可通过**名字**互相解析（内置 DNS），推荐          |
| host              | `--network host`              | 容器直接使用宿主机网络栈，无隔离、无端口映射，性能最好         |
| none              | `--network none`              | 无网络，只有回环                            |
| container         | `--network container:other`   | 与另一个容器共享网络命名空间                      |
| overlay / macvlan | 多主机 / 给容器独立 MAC 与 LAN IP      | 集群、需要接入物理网络时                        |

## bridge 网络的结构

``` mermaid
flowchart LR
    C1["容器 A eth0 172.17.0.2"] --- V1[veth]
    C2["容器 B eth0 172.17.0.3"] --- V2[veth]
    V1 --- BR["网桥 docker0 172.17.0.1"]
    V2 --- BR
    BR -->|"iptables NAT MASQUERADE"| ETH["宿主机 eth0 到外网"]
    EXT["外部访问 宿主机:8080"] -->|"iptables DNAT 端口映射"| C1
```

图中：

  - 每个容器有自己的网络命名空间（见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)），通过一对 **veth**
    虚拟网卡连到宿主机上的网桥 `docker0`，同一网桥上的容器互通。
  - **出站**：容器访问外网时，由宿主机的 iptables 做 **MASQUERADE（SNAT）**，把源地址换成宿主机地址，见
    [路由与 NAT](0272_Tools_Networks_NAT.md)。
  - **入站**：`-p 8080:80` 通过 iptables **DNAT** 规则把宿主机 8080 端口转到容器 80。
  - 关键结论：Docker 的网络本质是 Linux 的**网桥 + veth + iptables/nftables**，用
    [ip](0190_Tools_Networks_ip.md) 和
    [防火墙](0271_Tools_Networks_Firewall.md) 的知识都能直接观察。

## 端口映射与访问

``` bash
docker run -d --name web -p 8080:80 nginx              # 所有地址的 8080 → 容器 80
docker run -d -p 127.0.0.1:8080:80 nginx               # 仅宿主机本机可访问（更安全）
docker run -d -P nginx                                 # 随机映射所有 EXPOSE 的端口
docker port web                                        # 查看端口映射
curl http://localhost:8080                             # 测试，见 curl 文章
```

注意：Docker 直接写入 iptables，**发布的端口会绕过 ufw/firewalld 的普通规则**。需要限制来源时，在
`DOCKER-USER` 链添加规则，或把端口只绑定到 `127.0.0.1` 并用反向代理对外：

``` bash
sudo iptables -I DOCKER-USER -i eth0 ! -s 10.0.0.0/8 -p tcp --dport 8080 -j DROP
```

## 自定义网络与容器互访

``` bash
docker network create appnet
docker run -d --name db  --network appnet -e POSTGRES_PASSWORD=pw postgres
docker run -d --name api --network appnet -e DB_HOST=db myapi      # 通过名字 db 访问
docker network ls
docker network inspect appnet                                       # 查看子网、已连接容器
docker network connect appnet other-container                       # 动态加入
```

用户自定义网络自带 DNS：容器可以用**容器名**（或服务名）互相解析，不需要记 IP，也不用已废弃的 `--link`。默认
`docker0` 网络**不提供**名字解析。DNS 原理见 [DNS 配置与
dig](0269_Tools_Networks_DNS.md)。

## 排查网络

``` bash
docker exec -it web sh -c 'ip addr; ip route; cat /etc/resolv.conf'
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
ip -br addr show docker0                         # 宿主机网桥
bridge link                                      # 桥接成员
sudo iptables -t nat -L -n | grep -i docker      # Docker 添加的 NAT 规则
sudo tcpdump -ni docker0 port 80                 # 抓包，见 tcpdump 文章
docker run --rm --network container:web nicolaka/netshoot ss -tlnp     # 在目标网络空间里用调试工具
```

## 存储的三种方式

``` mermaid
flowchart LR
    subgraph 宿主机
      V["Volume 卷 /var/lib/docker/volumes/..."]
      B["Bind mount 任意宿主机目录 /srv/data"]
      T["tmpfs 内存"]
    end
    C[容器内路径] --- V
    C --- B
    C --- T
```

图中：

  - **Volume（卷）**：由 Docker 管理、位于 Docker
    数据目录，容器删除后仍保留；可移植、可备份，**数据持久化的首选**。
  - **Bind mount（绑定挂载）**：把宿主机任意目录映射进容器，适合开发（代码热更新）和共享配置文件；依赖宿主机的目录结构与权限。
  - **tmpfs**：数据仅在内存中，容器停止即消失，适合临时/敏感数据。

| 对比   | Volume                              | Bind mount  | tmpfs     |
| ---- | ----------------------------------- | ----------- | --------- |
| 位置   | Docker 管理                           | 宿主机任意路径     | 内存        |
| 持久化  | 是                                   | 是（取决于宿主机目录） | 否         |
| 权限问题 | 较少                                  | 常见（UID 不一致） | 无         |
| 备份   | `docker run --volumes-from` 或直接备份目录 | 直接使用宿主机工具   | 不需要       |
| 典型用途 | 数据库数据                               | 开发代码、配置文件   | 缓存、密钥临时文件 |

``` bash
docker volume create pgdata
docker run -d -v pgdata:/var/lib/postgresql/data postgres               # 卷
docker run -d -v $(pwd)/conf:/etc/app:ro myapp                          # 绑定挂载（只读）
docker run -d --mount type=bind,src=/srv/web,dst=/usr/share/nginx/html,ro nginx   # --mount 更明确
docker run -d --tmpfs /tmp:rw,size=64m myapp
docker volume ls; docker volume inspect pgdata
docker volume prune                                                     # 清理未使用的卷（谨慎，数据会丢）
```

## 数据备份与迁移

``` bash
# 备份卷到 tar（用一个临时容器挂载该卷）
docker run --rm -v pgdata:/data -v $(pwd):/backup ubuntu tar czf /backup/pgdata.tgz -C /data .
# 恢复
docker run --rm -v pgdata:/data -v $(pwd):/backup ubuntu tar xzf /backup/pgdata.tgz -C /data
```

`tar` 用法见 [tar](0189_Tools_File_tar.md)、[tar
备份](0292_Linux_Backup_tar.md)。数据库建议使用其专用的导出工具而非直接拷贝数据目录。

## 权限与 UID

容器里的进程以某个 UID 运行，写入绑定挂载时，文件在宿主机上的属主就是**那个数字 UID**，可能与宿主机用户不匹配导致
`Permission denied`：

``` bash
docker run --user $(id -u):$(id -g) -v $(pwd):/work myimage        # 以当前用户身份运行
ls -ln ./data                                                       # 看数字 UID，见权限文章
```

SELinux 系统需要给绑定挂载加 `:z` / `:Z`，见 [SELinux 与
AppArmor](0288_Security_SELinux.md)；权限基础见
[权限](0184_Linux_Permission.md)、[用户组与 id](0205_Linux_Group.md)。

## Docker Compose 示例

``` yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: pw
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks: [backend]
  api:
    build: .
    ports:
      - "127.0.0.1:8000:8000"
    environment:
      DB_HOST: db
    depends_on: [db]
    networks: [backend]
networks:
  backend:
volumes:
  pgdata:
```

``` bash
docker compose up -d
docker compose logs -f api
docker compose down            # 停止并删除容器与网络（加 -v 同时删除卷）
```

## 常见问题

1.  **容器间用名字访问不通**：使用的是默认 bridge，改为用户自定义网络或 Compose。
2.  **外部访问不了映射端口**：容器内服务只监听 127.0.0.1；防火墙；映射端口写反（宿主:容器）。
3.  **端口发布绕过了 ufw**：Docker 的 iptables 规则优先，使用 `DOCKER-USER` 链或绑定
    127.0.0.1。
4.  **`docker0` 网段与公司内网冲突**：在 `/etc/docker/daemon.json` 配置 `"bip"` 与
    `"default-address-pools"`。
5.  **容器内 DNS 解析失败**：宿主机的 `resolv.conf` 指向 `127.0.0.53`，Docker 会使用其他
    DNS；在 `daemon.json` 设置 `"dns": ["1.1.1.1"]`，见 [hosts 与
    resolv.conf](0270_Tools_Networks_hosts.md)。
6.  **删除容器后数据没了**：数据写在可写层，应使用卷或绑定挂载。
7.  **绑定挂载的文件权限不对**：UID 不一致，见上文。
8.  **`docker0` 找不到或网络异常**：重启 docker 服务
    [systemctl](0186_Tools_OS_systemctl.md)，检查 iptables/nftables
    是否被其他防火墙工具清空。

## 相关文章

  - [Docker 基础](0295_Linux_Container_Docker.md)
  - [镜像与容器](0296_Linux_Container_Docker_Image.md)
  - [防火墙](0271_Tools_Networks_Firewall.md)
  - [路由与 NAT](0272_Tools_Networks_NAT.md)
