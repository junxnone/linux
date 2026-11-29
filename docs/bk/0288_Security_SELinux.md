-----

| Title     | Security SELinux                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:36Z`                               |
| Updated @ | `2026-11-29T16:53:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/288) |

-----

# SELinux 与 AppArmor

SELinux 和 AppArmor 是 Linux 的**强制访问控制（MAC，Mandatory Access
Control）**系统：在传统的"属主/权限位"之外，由系统级**策略**规定每个进程能访问哪些资源，即使是 root
进程、即使文件权限是 777，策略不允许也不行。它们大幅缩小了被攻破的服务所能造成的损害。内核层面的实现见 [SELinux 与
AppArmor
原理](0416_Linux_Kernel_Security_MAC.md)、[LSM](0415_Linux_Kernel_Security_LSM.md)。

## DAC 与 MAC

| 对比     | DAC（自主访问控制）                            | MAC（强制访问控制）            |
| ------ | -------------------------------------- | ---------------------- |
| 谁决定权限  | 文件属主                                   | 系统管理员定义的统一策略           |
| 依据     | 用户身份、rwx 位、[ACL](0287_Security_ACL.md) | 进程与资源的**安全标签/路径**，以及策略 |
| 对 root | root 几乎无限制                             | root 进程也受策略约束          |
| 典型实现   | 传统权限、ACL                               | SELinux、AppArmor、Smack |

``` mermaid
flowchart LR
    A["进程请求访问文件"] --> B{"传统 DAC 检查 rwx / ACL"}
    B -->|拒绝| X[拒绝]
    B -->|允许| C{"MAC 策略检查 SELinux / AppArmor"}
    C -->|拒绝| X
    C -->|允许| Y[允许访问]
```

图中：

  - 两层检查**都要通过**才允许；MAC 在 DAC 之后再卡一层，只能让访问更严格，不会放宽。
  - 例如被入侵的 Web 服务即使以 root 运行，策略也可限制它只能读 `/var/www`，读不了 `/etc/shadow`。
  - 关键结论：MAC 是"最后一道防线"，限制**已被攻破**的进程的破坏范围。

## 两者对比

| 特性      | SELinux                           | AppArmor                        |
| ------- | --------------------------------- | ------------------------------- |
| 默认发行版   | RHEL、Fedora、CentOS、Rocky、Android  | Ubuntu、Debian（可选）、SUSE          |
| 模型      | 基于**标签**（label）：每个文件、进程、端口都有安全上下文 | 基于**路径**：策略按文件路径描述              |
| 粒度与能力   | 非常细，功能强大，策略复杂                     | 较粗，更易读易写                        |
| 学习曲线    | 陡峭                                | 平缓                              |
| 文件改名/移动 | 标签随文件走（inode），安全                  | 路径变化会使策略失效                      |
| 典型模式    | enforcing / permissive / disabled | enforce / complain / unconfined |

## SELinux

### 模式

| 模式         | 行为                |
| ---------- | ----------------- |
| Enforcing  | 强制执行策略，违规被阻止并记录   |
| Permissive | 不阻止，只记录违规（用于调试策略） |
| Disabled   | 完全关闭              |

``` bash
getenforce                              # 当前模式
sestatus                                # 详细状态
sudo setenforce 0                       # 临时切换为 Permissive（重启恢复）
sudo setenforce 1                       # 临时 Enforcing
# 持久修改：/etc/selinux/config 中 SELINUX=enforcing|permissive|disabled（改 disabled 需重启）
```

### 安全上下文

``` bash
ls -Z /var/www/html                     # 显示文件上下文
ps -eZ | grep nginx                     # 进程上下文
id -Z                                   # 当前用户上下文
```

``` text
-rw-r--r--. root root unconfined_u:object_r:httpd_sys_content_t:s0 index.html
```

上下文格式：`用户:角色:类型:级别`。**日常最重要的是"类型（type）"**：策略规定 `httpd_t`（Web 服务进程）可以访问
`httpd_sys_content_t`（网页内容）类型的文件，却不能访问 `shadow_t`。

### 常见操作

``` bash
# 把网站目录设为正确类型（永久生效）
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/web(/.*)?"
sudo restorecon -Rv /srv/web            # 按规则恢复标签

# 临时修改
sudo chcon -t httpd_sys_content_t /srv/web/index.html

# 布尔开关：策略中预置的开/关选项
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on      # -P 永久

# 允许服务监听非标准端口
sudo semanage port -a -t http_port_t -p tcp 8080
sudo semanage port -l | grep http_port_t
```

### 排错（遇到"莫名其妙被拒绝"）

``` bash
sudo ausearch -m avc -ts recent         # 搜索拒绝（AVC）记录，来自 auditd
sudo sealert -a /var/log/audit/audit.log      # 友好的解释与修复建议（setroubleshoot）
sudo audit2allow -a                     # 根据拒绝记录生成允许规则
sudo journalctl -t setroubleshoot
```

``` mermaid
flowchart TD
    A["服务异常：权限看起来没问题却被拒绝"] --> B["setenforce 0 临时改为 Permissive 测试"]
    B -->|"问题消失"| C["确认是 SELinux：查看 AVC 日志"]
    B -->|"问题仍在"| D["不是 SELinux，排查权限 防火墙 配置"]
    C --> E["restorecon 修正标签 / setsebool 打开布尔 / semanage 添加端口或路径规则"]
    E --> F["setenforce 1 恢复并验证"]
```

图中：

  - 先用 Permissive **验证**是否 SELinux 导致，这是一个诊断步骤，**不要因此长期关闭 SELinux**。
  - 常见原因按处理成本排序：标签不对（`restorecon`）→ 需要开关布尔值 → 非标准端口/路径需要登记 →
    最后才是自定义策略模块（`audit2allow`）。
  - 日志来自审计子系统，见 [审计 auditd](0291_Security_auditd.md)。

## AppArmor

``` bash
sudo aa-status                           # 已加载的策略与模式
sudo apt install apparmor-utils apparmor-profiles
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx     # 切换到 enforce
sudo aa-complain /etc/apparmor.d/usr.sbin.nginx    # 只记录
sudo aa-disable /etc/apparmor.d/usr.sbin.nginx
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.nginx    # 重载某个策略
sudo systemctl reload apparmor
```

策略文件（profile）基于**路径**，位于 `/etc/apparmor.d/`：

``` text
/usr/sbin/nginx {
  #include <abstractions/base>
  capability net_bind_service,
  /etc/nginx/** r,
  /var/log/nginx/*.log w,
  /var/www/** r,
  deny /etc/shadow r,
}
```

| 写法                             | 含义                                                                     |
| ------------------------------ | ---------------------------------------------------------------------- |
| `/etc/nginx/** r,`             | 允许读取该路径树                                                               |
| `/var/log/nginx/*.log w,`      | 允许写入                                                                   |
| `capability net_bind_service,` | 允许绑定特权端口，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md) |
| `deny ...`                     | 明确拒绝                                                                   |
| `#include <abstractions/...>`  | 引入通用规则集                                                                |

### 创建与调试策略

``` bash
sudo aa-genprof /usr/bin/myapp           # 交互式生成：运行程序并根据访问记录给出建议
sudo aa-logprof                          # 根据日志中的拒绝更新策略
sudo journalctl -k | grep -i apparmor    # 拒绝日志，见 journalctl 与 dmesg 文章
sudo dmesg | grep -i 'apparmor="DENIED"'
```

日志示例：`apparmor="DENIED" operation="open" profile="/usr/sbin/nginx"
name="/data/file" requested_mask="r"`，直接说明哪个策略拒绝了哪个路径，可据此在策略里加规则。

## 容器与 MAC

Docker/Podman 默认给容器套用 MAC 策略（AppArmor 的 `docker-default`，或 SELinux 的
`container_t`）。挂载宿主机目录到容器后访问被拒绝时，SELinux 系统上需给卷加 `:z` 或 `:Z` 标记，见
[Docker
基础](0295_Linux_Container_Docker.md)、[镜像与容器](0296_Linux_Container_Docker_Image.md)。

## 常见问题

1.  **应用在 RHEL 上"莫名其妙没权限"**：十有八九是 SELinux 标签/布尔值，按上面的流程排查，不要直接
    `disabled`。
2.  **移动文件后 SELinux 拒绝**：`mv` 保留原标签，应 `restorecon -Rv` 重新打标签；`cp`
    则按目标位置新建标签。
3.  **AppArmor 拒绝了非标准路径**：数据目录挪走后（如 MySQL 数据放 `/data`），需要在
    `/etc/apparmor.d/local/` 增加路径规则。
4.  **关闭 MAC 能解决问题但不推荐**：这会丢掉一层纵深防御；至少保留 Permissive 并分析日志。
5.  **两者能同时使用吗**：一个系统一般只启用一个主要 LSM（可叠加 Yama、Landlock 等小模块）。
6.  **和防火墙的区别**：MAC 限制进程能访问的资源，防火墙限制网络流量，二者互补，见
    [防火墙](0271_Tools_Networks_Firewall.md)。

## 相关文章

  - [Security 总览](0123_Security.md)
  - [系统加固](0290_Security_Hardening.md)
  - [ACL](0287_Security_ACL.md)
  - [PAM 认证](0065_Security_PAM.md)
