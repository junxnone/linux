-----

| Title     | Tools Misc moreutils                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:05:35Z`                               |
| Updated @ | `2026-12-06T03:05:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/557) |

-----

# ts 与 moreutils

**moreutils** 是一组"coreutils 没有但很有用"的小工具集合，其中
`ts`（加时间戳）、`sponge`（吸收输入后再写出）、`vipe`（在管道中编辑）、`chronic`（成功时静默）、`parallel`、`pee`、`ifne`、`zrun`
等能显著提升 shell 脚本表达力。

## 安装

``` bash
sudo apt install moreutils
```

注意其中 `parallel` 与 GNU parallel 同名冲突，见 [并行执行
parallel](0518_Tools_Shell_Script_Parallel.md)。

## 常用工具

| 工具                           | 作用                        | 示例                                          |
| ---------------------------- | ------------------------- | ------------------------------------------- |
| `ts`                         | 给每行输出加时间戳                 | `ping host \| ts '%F %T'`                   |
| `sponge`                     | 读完全部输入再写文件，可安全原地修改        | `sort f \| sponge f`                        |
| `vipe`                       | 在管道中间用 `$EDITOR` 编辑       | `cmd1 \| vipe \| cmd2`                      |
| `chronic`                    | 命令成功时不输出，失败时才输出（适合 cron）  | `chronic ./backup.sh`                       |
| `ifne`                       | 输入非空才执行命令                 | `find . -name core \| ifne mail -s core me` |
| `pee`                        | 把 stdin 同时发给多个命令          | `cat f \| pee 'wc -l' 'md5sum'`             |
| `errno`                      | 查看 errno 含义               | `errno ENOENT`                              |
| `combine`                    | 对两个文件做集合运算                | `combine a and b`                           |
| `isutf8`                     | 检查是否 UTF-8                | `isutf8 file`                               |
| `lckdo` / `zrun` / `mispipe` | 加锁运行 / 自动解压 / 保留第一个命令的退出码 |                                             |

## ts：时间戳

``` bash
ping -c3 8.8.8.8 | ts '[%H:%M:%S]'
long_job.sh 2>&1 | ts '%F %T' >> job.log
tail -f app.log | ts -i '%.s'          # -i 显示与上一行的间隔
./slow | ts -s                         # -s 显示自启动的累计时间
```

在日志里加时间戳，便于定位哪一步慢，见 [watch](0098_Tools_OS_watch.md) 与 [time 与
timeout](0553_Tools_Misc_time.md)。

## sponge：原地改写

``` bash
sort data.txt > data.txt            # 错误：data.txt 会先被清空
sort data.txt | sponge data.txt     # 正确：读完再写
sed 's/a/b/' f | sponge f
```

`sed -i` 对简单替换足够，而 sponge 适用于任何命令组合。

## chronic：安静的 cron

``` bash
# crontab
0 3 * * * chronic /usr/local/bin/backup.sh
```

成功不输出就不产生邮件；失败时才一次性输出 stdout/stderr，大大减少 cron 邮件噪音，见
[crontab](0071_Tools_TaskSchedule_crontab.md)。

## 管道示意

``` mermaid
flowchart LR
    A["命令 A"] --> B["ts 加时间戳"]
    B --> C["pee 分发"]
    C --> D["命令 X 统计"]
    C --> E["命令 Y 保存"]
    F["sort"] --> G["sponge 读完再写回原文件"]
```

图中：这些工具的共同点是"**修补管道的某个缺陷**"：`ts` 补时间、`pee` 补分流、`sponge` 补缓冲。

## Reference

  - [moreutils](https://joeyh.name/code/moreutils/)
