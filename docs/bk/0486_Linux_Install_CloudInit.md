-----

| Title     | Linux Install CloudInit                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:16Z`                               |
| Updated @ | `2026-12-06T02:47:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/486) |

-----

# cloud-init

cloud-init 是云镜像里的**首次启动初始化工具**：实例启动时从云平台元数据服务读取
user-data，完成设置主机名、创建用户、注入 ssh
公钥、安装软件、执行脚本等。AWS、Azure、阿里云、OpenStack 以及 multipass
都使用它。应用场景见 [云服务器初始化](0485_Linux_Install_CloudServer.md)。

## 工作阶段

``` mermaid
flowchart LR
    A["init-local 配置网络前"] --> B["init 拉取数据源 设置网络"]
    B --> C["config 模块 apt ssh 用户"]
    C --> D["final 运行脚本 包安装"]
```

图中：四个阶段对应 `systemd` 中的
`cloud-init-local`、`cloud-init`、`cloud-config`、`cloud-final`
服务，依次执行。

## user-data 示例

``` yaml
#cloud-config
hostname: web01
users:
  - name: ops
    groups: sudo
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
    ssh_authorized_keys:
      - ssh-ed25519 AAAA... me@laptop
package_update: true
packages: [nginx, git]
runcmd:
  - systemctl enable --now nginx
write_files:
  - path: /etc/motd
    content: "managed by cloud-init\n"
```

首行必须是 `#cloud-config`，否则被当成脚本。

## 常用命令

``` bash
cloud-init status --long         # 当前状态
cloud-init schema --system       # 校验配置
sudo cloud-init clean --logs     # 清除状态，重新跑一次
sudo cat /var/log/cloud-init-output.log
```

## 本地测试

``` bash
multipass launch --name t1 --cloud-init user-data.yaml
```

## 数据源

| 数据源               | 说明                      |
| ----------------- | ----------------------- |
| EC2 / GCE / Azure | 元数据服务 `169.254.169.254` |
| NoCloud           | 本地 ISO 或目录，适合离线与 KVM    |
| ConfigDrive       | OpenStack               |

## Reference

  - [cloud-init 文档](https://cloudinit.readthedocs.io/)
