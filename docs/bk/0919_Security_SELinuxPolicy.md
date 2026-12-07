-----

| Title     | Security SELinuxPolicy                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:38Z`                               |
| Updated @ | `2026-12-07T03:27:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/919) |

-----

# SELinux 策略编写

SELinux 的策略以**类型强制（Type Enforcement）**为核心：**进程域（domain）**
对**对象类型（type）**
的**允许规则（allow）**。发行版自带策略覆盖常见软件；**自研/第三方服务**需要补充策略。基础见
[SELinux 与 AppArmor](0288_Security_SELinux.md)、[SELinux 与 AppArmor
原理](0416_Linux_Kernel_Security_MAC.md)。

## 快速修复流程

``` bash
getenforce ; sudo setenforce 0                                   # 临时 permissive（仅排错，别长期）
sudo ausearch -m avc -ts recent ; sudo audit2why < /var/log/audit/audit.log      # 解释拒绝原因
ls -Z /srv/web ; ps -eZ | grep myd ; id -Z
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/web(/.*)?' ; sudo restorecon -Rv /srv/web      # 文件上下文
sudo setsebool -P httpd_can_network_connect on ; getsebool -a | grep httpd                              # 布尔开关
sudo semanage port -a -t http_port_t -p tcp 8088                                                          # 允许服务监听端口
# 生成补充模块（审查！）
sudo ausearch -m avc -ts recent | audit2allow -M mymod && cat mymod.te && sudo semodule -i mymod.pp
```

**优先顺序**：改**文件标签**（`semanage fcontext`+`restorecon`）→ 用**布尔值** →
调整**端口标签** → 最后才**自写模块**；`audit2allow` 生成的规则常过宽，必须人工审查。

## 策略模块结构

``` text
# myd.te
policy_module(myd, 1.0)
require { type unconfined_t; class file { read open }; }

type myd_t;                          # 进程域
type myd_exec_t;                     # 可执行文件类型
type myd_conf_t;                     # 配置
type myd_var_lib_t;                  # 数据
init_daemon_domain(myd_t, myd_exec_t)

allow myd_t myd_conf_t:file { read open getattr };
allow myd_t myd_var_lib_t:dir  { create_dir_perms add_name remove_name };
allow myd_t myd_var_lib_t:file { create_file_perms };
corenet_tcp_bind_generic_node(myd_t)
logging_send_syslog_msg(myd_t)       # 使用接口宏，而不是展开权限
```

``` text
# myd.fc（文件上下文）
/usr/sbin/myd        --  gen_context(system_u:object_r:myd_exec_t,s0)
/etc/myd(/.*)?           gen_context(system_u:object_r:myd_conf_t,s0)
/var/lib/myd(/.*)?       gen_context(system_u:object_r:myd_var_lib_t,s0)
```

``` bash
make -f /usr/share/selinux/devel/Makefile myd.pp               # 编译（selinux-policy-devel）
sudo semodule -i myd.pp ; sudo restorecon -Rv /usr/sbin/myd /etc/myd /var/lib/myd
sudo semodule -l | grep myd ; sudo semodule -r myd
sepolicy generate --init /usr/sbin/myd                          # 自动生成模板（.te .fc .if .sh）
sesearch -A -s myd_t -t myd_conf_t -c file                      # 查询已有规则
```

## 概念

| 概念                           | 说明                                                                            |
| ---------------------------- | ----------------------------------------------------------------------------- |
| 安全上下文                        | `user:role:type:level`，如 `system_u:system_r:httpd_t:s0`                       |
| `allow src tgt:class perms;` | 允许 src 域对 tgt 类型的某类对象做某些操作                                                    |
| **接口宏**（`.if`）               | 参考策略提供的高层封装，如 `files_read_etc_files(myd_t)`                                   |
| **域转换**                      | 执行 `myd_exec_t` 文件时由 init\_t → myd\_t（`type_transition`/`init_daemon_domain`） |
| 布尔                           | 运行时开关（`httpd_can_network_connect`）                                            |
| MCS/MLS                      | 多类别/多级安全（容器隔离靠 MCS：`container_t` + 随机类别）                                      |
| `permissive myd_t;`          | 仅对某个域宽容，学习模式，不影响全系统                                                           |

``` mermaid
flowchart TD
    A["应用 被拒绝 AVC denied 日志 audit.log"] --> B{"原因"}
    B -->|文件标签错误| C["semanage fcontext + restorecon"]
    B -->|已有布尔 可开启| D["setsebool -P"]
    B -->|非标准端口| E["semanage port"]
    B -->|确需新权限| F["编写 或 生成 策略模块 审查 最小权限"]
```

图中：按**侵入性从低到高**处理；最后一步要用最小权限规则而非 `audit2allow` 的原样输出。

## 排错技巧

  - `permissive` 域模式收集**全部**拒绝再统一处理（`semanage permissive -a myd_t`）。
  - `dontaudit` 规则会**隐藏**部分拒绝：`semodule -DB` 临时禁用 dontaudit 后再看日志，之后
    `semodule -B`。
  - 容器：`--security-opt label=disable`（不推荐）或 `:z`/`:Z` 卷标签，见 [Docker
    基础](0295_Linux_Container_Docker.md)。
  - 对照 [AppArmor profile](0910_Security_AppArmorProfile.md)：SELinux
    表达力强但学习曲线陡。

## Reference

  - [SELinux
    Notebook](https://github.com/SELinuxProject/selinux-notebook)
  - [Red Hat SELinux
    指南](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index)
