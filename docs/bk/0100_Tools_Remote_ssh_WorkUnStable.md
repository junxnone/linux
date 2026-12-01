-----

| Title     | Tools Remote ssh WorkUnStable                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2019-07-10T06:44:57Z`                               |
| Updated @ | `2026-12-01T08:04:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/100) |

-----

# SSH 连接不稳定

  - ssh 不稳定，经常断开
  - 有时候会连接不上
  - mac地址 ： `88:88:88:88:87:88`

## Root Cause

  - 网卡 firmware 的mac 地址不对
  - 网络中有mac 地址相同的device，被分配为同一IP

## Solution

`System Setting -> Network -> Options -> Ethernet -> Cloned MAC address`

> 此项更改为一个新的mac地址（和本地网络中device无重复） 重启。

### 场景1：临时修改MAC（重启网卡/系统后失效，快速测试）

1.  先**禁用目标网卡**（替换`ens33`为你的网卡名）：
    ``` bash
    sudo ip link set ens33 down
    ```
2.  修改MAC地址（格式：`xx:xx:xx:xx:xx:xx`，注意前两位建议避开特殊值，如`00/02/06`）：
    ``` bash
    # 示例：修改为00:11:22:33:44:55
    sudo ip link set ens33 address 00:11:22:33:44:55
    ```
3.  启用网卡：
    ``` bash
    sudo ip link set ens33 up
    ```
4.  验证修改结果（查看`link/ether`后的值）：
    ``` bash
    ip addr show ens33
    ```

### 场景2：永久修改MAC（Netplan配置，重启不失效，Ubuntu 18.04+推荐）

Netplan是Ubuntu新系统的默认网络配置工具，配置文件为`yaml`格式，步骤如下：

1.  进入Netplan配置目录，查看配置文件（文件名通常为`00-installer-config.yaml`/`01-netcfg.yaml`）：
    ``` bash
    cd /etc/netplan
    ls
    ```
2.  编辑配置文件（用nano/vim，**YAML文件严格缩进，不能用Tab，只能用空格**）：
    ``` bash
    sudo nano 00-installer-config.yaml
    ```
3.  在网卡配置中添加`macaddress`字段，示例配置（适配静态IP/DHCP，二选一）：
    #### 情况A：网卡为DHCP自动获取IP，仅改MAC
    ``` yaml
    network:
      ethernets:
        ens33:  # 你的网卡名
          dhcp4: true  # DHCPv4开启
          macaddress: 00:11:22:33:44:55  # 要修改的MAC地址
      version: 2
      renderer: networkd  # 后端用networkd，桌面版可改为NetworkManager
    ```
    #### 情况B：网卡为静态IP，同时改IP+MAC（下文会详细讲静态IP配置）
    ``` yaml
    network:
      ethernets:
        ens33:  # 你的网卡名
          dhcp4: false  # 关闭DHCP，手动设静态IP
          addresses: [192.168.1.100/24]  # 静态IP/子网掩码（/24=255.255.255.0）
          gateway4: 192.168.1.1  # 网关地址
          nameservers:
            addresses: [8.8.8.8, 114.114.114.114]  # DNS服务器
          macaddress: 00:11:22:33:44:55  # 要修改的MAC地址
      version: 2
      renderer: networkd
    ```
4.  保存退出（nano：`Ctrl+O`→回车→`Ctrl+X`），应用Netplan配置（生效并永久保留）：
    ``` bash
    # 先测试配置文件语法是否正确（无报错再执行应用）
    sudo netplan try
    # 语法正确后，应用配置
    sudo netplan apply
    ```
5.  验证MAC修改结果：
    ``` bash
    ip addr show ens33
    ```

> 补充：若为Ubuntu桌面版（带图形化网络管理），可将`renderer`改为`NetworkManager`，避免图形化配置与Netplan冲突。

## 如何判断是不是 MAC / IP 冲突

当两台设备使用**相同的 MAC 地址**（或相同的 IP），交换机的 MAC 地址表和 ARP 缓存会在两者之间来回切换，表现为 **ssh
时通时断**、连接被重置、`ping` 偶尔丢包。排查：

``` bash
ip link show ens33                      # 看本机网卡的 MAC（link/ether）
ip neigh show                           # 邻居（ARP）表：看目标 IP 对应的 MAC 是否经常变化
sudo arping -D -I ens33 -c 3 192.168.1.20      # 重复地址检测：对本机 IP 做 DAD，有其他设备应答说明 IP 冲突
sudo arping -I ens33 -c 5 192.168.1.1          # 对网关发 ARP，看返回的 MAC 是否一致
dmesg -T | grep -i -E "duplicate|link is|ens33"   # 内核日志里有没有链路抖动、重复地址告警
```

判断要点：

  - 同一个 IP 先后对应**不同的 MAC**（`ip neigh` 反复变化）→ IP 冲突；
  - 在 `arping` 的应答里看到**两个不同来源回应同一个 IP** → 局域网里确有两台设备抢同一个地址；
  - 两台设备的 MAC 完全相同（虚拟机克隆、虚拟机镜像复制、设备固件写错）→ 按上面的方法**改成唯一的 MAC**；
  - 虚拟机克隆后记得重新生成 MAC 和 `machine-id`、`/etc/ssh/ssh_host_*`（主机密钥）。

## 其他让 ssh 容易断开的原因

| 现象                | 常见原因                          | 处理                                                        |
| ----------------- | ----------------------------- | --------------------------------------------------------- |
| 空闲一段时间后断开         | NAT / 防火墙清除空闲连接               | 客户端 `ServerAliveInterval 30`；服务端 `ClientAliveInterval 30` |
| 网络切换（WiFi / 有线）就断 | TCP 连接绑定了 IP                  | 使用 `mosh` 或在 tmux / screen 里运行任务，断开后重连不丢失会话               |
| 丢包较多的网络上卡顿或断开     | 链路质量                          | `mtr -rw host` 看哪一跳丢包；改善网络，或用 `mosh`                      |
| 登录时慢、偶尔超时         | 服务端反向 DNS 解析                  | 服务端设置 `UseDNS no`                                         |
| 连接数过多被拒绝          | `MaxStartups` / `MaxSessions` | 调整服务端配置，见 [ssh 概览](/0011_Tools_Remote_ssh)                |
| 服务器过载时登录失败        | 内存 / CPU 耗尽                   | 见 [系统过载无法 ssh 连接](/0132_Ubuntu_Issues_sshd)               |

表中三列：「现象」，「常见原因」，「处理」。

### 保活配置

客户端 `~/.ssh/config`：

``` text
Host *
    ServerAliveInterval 30          # 每 30 秒发一次保活探测
    ServerAliveCountMax 3           # 连续 3 次无响应才认为断开
    TCPKeepAlive yes
```

服务端 `/etc/ssh/sshd_config`：

``` text
ClientAliveInterval 30
ClientAliveCountMax 3
```

改完 `sudo sshd -t` 检查语法，再 `sudo systemctl reload
ssh`。保活是为了**不被中间设备当作空闲连接清除**，不能解决真正的
MAC/IP 冲突，二者要分开排查。

### 断线后不丢任务

  - **tmux / screen**：长任务放在会话里运行，ssh 断了任务继续；重新连接后 `tmux attach` 回到原来的会话；
  - **autossh**：自动重连的隧道（用于端口转发，见 [SSH
    转发](/0236_Tools_Remote_ssh_Forward)）；
  - **mosh**：基于 UDP 的远程 shell，支持漫游和弱网，适合经常切换网络的场景（需要服务端安装 mosh-server
    并放行 UDP 端口 60000–61000）。
