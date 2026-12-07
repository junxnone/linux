-----

| Title     | Linux Install CloudServer                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:09Z`                               |
| Updated @ | `2026-12-07T03:49:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/485) |

-----

# 云服务器初始化

拿到一台新的云服务器（ECS/EC2/CVM）后，应先做一轮标准化初始化，既保证安全，也方便后续运维。下面是一份通用清单。

## 初始化流程

``` mermaid
flowchart TD
    A["首次 ssh 登录"] --> B["更新系统 apt upgrade"]
    B --> C["创建普通用户 加入 sudo"]
    C --> D["配置 ssh 密钥 禁用密码与 root 登录"]
    D --> E["防火墙 安全组 只开必要端口"]
    E --> F["时区 NTP 主机名"]
    F --> G["swap 监控 备份 自动更新"]
```

图中：每一步依赖前一步；先建好普通用户并验证密钥登录成功，再禁用 root/密码登录，避免把自己锁在外面。

## 关键步骤

``` bash
# 1 更新
sudo apt update && sudo apt -y upgrade
# 2 新用户
sudo adduser ops && sudo usermod -aG sudo ops
# 3 ssh 密钥（本机执行）
ssh-copy-id ops@SERVER_IP
# 4 加固 ssh
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/; s/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl reload ssh
# 5 防火墙
sudo ufw allow OpenSSH && sudo ufw enable
# 6 时间
sudo timedatectl set-timezone Asia/Shanghai
sudo hostnamectl set-hostname web01
```

相关：[ssh
密钥与免密登录](0188_Tools_Remote_ssh_Key.md)、[用户管理](0104_Ubuntu_UserAdd.md)、[防火墙](0271_Tools_Networks_Firewall.md)、[时区与
timedatectl](0279_Tools_OS_timedatectl.md)。

## 检查清单

| 项目     | 命令                                              | 期望                |
| ------ | ----------------------------------------------- | ----------------- |
| 系统更新   | `apt list --upgradable`                         | 无待升级              |
| 监听端口   | `ss -tlnp`                                      | 只有必要服务            |
| ssh 配置 | `sshd -T \| grep -E 'permitroot\|passwordauth'` | 均为 no             |
| 时间同步   | `timedatectl`                                   | synchronized: yes |
| 安全组    | 云控制台                                            | 只放行 22/80/443     |

## 自动化

批量机器使用 [cloud-init](0486_Linux_Install_CloudInit.md) 或 Ansible 把以上步骤代码化。

## Reference

  - [Ubuntu Server 文档](https://ubuntu.com/server/docs)
  - [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
