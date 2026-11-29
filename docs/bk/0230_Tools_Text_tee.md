-----

| Title     | Tools Text tee                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:18:33Z`                               |
| Updated @ | `2026-11-29T16:18:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/230) |

-----

# tee

`tee` 从标准输入读取数据，**同时**写到标准输出和一个或多个文件，名字来自水管的 T 型三通：数据一路继续往下游流，一路分流到文件。

## 基本用法

``` bash
cmd | tee out.txt               # 输出显示在屏幕，同时保存到 out.txt（覆盖）
cmd | tee -a out.txt            # 追加，不覆盖
cmd | tee a.txt b.txt           # 同时写入多个文件
cmd | tee out.txt | grep ERROR  # 保存完整输出，再过滤查看
cmd 2>&1 | tee run.log          # 把 stderr 也一并记录
cmd |& tee run.log              # bash 简写
```

``` mermaid
flowchart LR
    A[cmd] -- stdout --> T((tee))
    T --> F[(文件 out.txt)]
    T --> S[终端 / 管道下游]
```

图中：

  - tee 位于管道中间，不改变数据，只"复制一份"到文件。
  - 输出既保留给下游（终端或下一个命令），又落盘保存，适合在长任务中既看进度又留日志。

| 选项   | 含义                                 |
| ---- | ---------------------------------- |
| `-a` | 追加到文件而不是覆盖                         |
| `-i` | 忽略 SIGINT（Ctrl+C），让 tee 在上游被中断时仍写完 |
| `-p` | 诊断写入错误时的行为（管道写入出错处理）               |

## 典型场景

### 1\. 保存构建/部署日志

``` bash
make 2>&1 | tee build.log
./deploy.sh 2>&1 | tee -a deploy-$(date +%F).log
```

重定向基础见 [重定向](0183_Tools_Shell_Redirect.md)。

### 2\. sudo 写受保护文件

`sudo echo x > /etc/file` 失败，因为重定向由当前用户的 Shell 完成。使用 tee：

``` bash
echo "nameserver 1.1.1.1" | sudo tee /etc/resolv.conf       # 覆盖
echo "export FOO=1" | sudo tee -a /etc/profile.d/foo.sh      # 追加
echo "x" | sudo tee /etc/file >/dev/null                     # 不想在屏幕显示
```

这里的 `sudo` 只作用于 `tee`，它以 root 身份打开并写入文件，见 [sudo 与
sudoers](0204_Tools_OS_sudo.md)。

### 3\. 管道中间查看数据

``` bash
ps aux | tee /tmp/ps.txt | grep nginx      # 保存完整 ps 输出，再过滤
cat access.log | tee >(grep 404 > 404.log) | wc -l    # 进程替换：同时输出到多个命令
```

`>(cmd)` 是进程替换，让 tee 的一路输出送给另一个命令的 stdin。

### 4\. 交互时的"边看边存"

``` bash
ping 8.8.8.8 | tee ping.log
```

Ctrl+C 终止后，已显示的内容已在文件中。

## 与重定向的对比

| 方式             | 写文件 | 同时显示到屏幕 | 可 sudo 写入         | 可在管道中间 |
| -------------- | --- | ------- | ----------------- | ------ |
| `cmd > f`      | 是   | 否       | 否（由当前 Shell 打开文件） | 否      |
| `cmd \| tee f` | 是   | 是       | 是                 | 是      |

## 缓冲问题

当 tee 的 stdout 接到管道时，上游程序常使用全缓冲，终端上看不到实时输出：

``` bash
stdbuf -oL cmd | tee out.log          # 让 cmd 使用行缓冲
script -q -c cmd out.log              # 通过 pty 运行并记录，见 script 文章
```

`script` 命令见 [script 记录终端](0006_Tools_script.md)，它会记录完整的终端会话，含颜色与交互。

## 常见问题

1.  **颜色码写进了日志**：许多程序检测到输出不是终端就不带颜色；若强制彩色（如 `--color=always`）则日志含转义序列，可用
    `sed 's/\x1b\[[0-9;]*m//g'` 去掉。
2.  **想同时记录 stderr**：别忘了 `2>&1` 写在管道前。
3.  **覆盖了已有日志**：用 `-a`。
4.  **`tee` 导致命令退出码被吞**：`cmd | tee f` 的退出码是 tee 的，使用 `set -o pipefail` 或
    `${PIPESTATUS[0]}`，见 [管道](0185_Tools_Shell_Pipe.md)。
5.  **文件权限**：tee 创建的文件由运行 tee 的用户拥有，`sudo tee` 会创建 root 的文件。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [文本工具总览](0078_Tools_Text.md)
  - [系统 log](0127_Tools_OS_log.md)
