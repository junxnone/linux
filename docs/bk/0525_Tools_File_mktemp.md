-----

| Title     | Tools File mktemp                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:56:40Z`                               |
| Updated @ | `2026-12-06T02:56:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/525) |

-----

# mktemp 与临时文件

脚本需要临时文件时，不要用 `/tmp/data.$$`
或固定名字：可预测的文件名会引发**竞态与符号链接攻击**，并发运行也会冲突。`mktemp`
原子地创建随机命名的文件或目录，并返回路径。

## 基本用法

``` bash
f=$(mktemp)                    # /tmp/tmp.Xk3jQ9AbCd，权限 600
d=$(mktemp -d)                 # 临时目录，权限 700
f=$(mktemp /tmp/myapp.XXXXXX)  # 自定义模板，X 至少 3 个，通常 6 个
f=$(mktemp --suffix=.json)
d=$(mktemp -d -p /var/tmp)     # 指定父目录
t=$(mktemp -u)                 # 只生成名字，不创建（有竞态，不推荐）
```

## 为什么安全

| 做法             | 风险                             |
| -------------- | ------------------------------ |
| `/tmp/file`    | 攻击者预先创建软链接指向 `/etc/passwd`，被写入 |
| `/tmp/file.$$` | PID 可预测                        |
| `mktemp`       | 使用 `O_EXCL` 创建，随机名，权限 600/700  |

## 标准清理模式

``` bash
#!/bin/bash
set -euo pipefail
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT
curl -sS https://example.com/data.json -o "$tmp/data.json"
jq . "$tmp/data.json" > "$tmp/out.json"
mv "$tmp/out.json" ./result.json         # 同文件系统内 mv 是原子的
```

`trap EXIT` 保证无论成功、失败还是被中断都清理，见 [trap
与信号处理](0516_Tools_Shell_Script_Trap.md)。

## 原子写文件

``` bash
tmp=$(mktemp "${target}.XXXXXX")
generate > "$tmp"
mv -f "$tmp" "$target"          # 读者永远看不到写了一半的文件
```

临时文件必须与目标在**同一文件系统**，否则 `mv` 退化为复制，不再原子。

## 临时目录的位置

| 路径                                   | 特点                                |
| ------------------------------------ | --------------------------------- |
| `/tmp`                               | 通常是 tmpfs 或重启清理，所有用户共享，sticky bit |
| `/var/tmp`                           | 重启后保留，默认约 30 天清理                  |
| `$XDG_RUNTIME_DIR` (`/run/user/UID`) | 每用户私有，tmpfs                       |
| `$TMPDIR`                            | 环境变量，`mktemp` 默认遵循                |

清理策略由 `systemd-tmpfiles` 控制：`/usr/lib/tmpfiles.d/tmp.conf`。sticky bit 见
[SUID SGID Sticky](0203_Linux_Permission_Special.md)。

## 流程

``` mermaid
flowchart LR
    A["mktemp 模板 XXXXXX"] --> B["随机替换 X"]
    B --> C["O_CREAT 与 O_EXCL 原子创建"]
    C --> D["权限 600 返回路径"]
    D --> E["使用 然后 trap 清理"]
```

图中：`O_EXCL` 保证"创建"和"检查是否存在"是同一个原子操作，从根本上避免竞态。

## Reference

  - `man mktemp`、`man 3 mkstemp`
