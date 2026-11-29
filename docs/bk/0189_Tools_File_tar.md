-----

| Title     | Tools File tar                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:21Z`                               |
| Updated @ | `2026-11-29T15:50:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/189) |

-----

# tar

tar 把多个文件和目录打包成一个归档文件，并可配合压缩程序（gzip、bzip2、xz、zstd）得到 `.tar.gz` 等压缩包。tar
本身只"打包"，压缩由外部程序完成。

## 常用选项

| 选项                 | 含义                             |
| ------------------ | ------------------------------ |
| `-c`               | create，创建归档                    |
| `-x`               | extract，解包                     |
| `-t`               | list，列出内容                      |
| `-f FILE`          | 指定归档文件名（几乎总要带，且紧跟 `-f` 后面写文件名） |
| `-v`               | 显示处理过程                         |
| `-z` / `-j` / `-J` | gzip / bzip2 / xz 压缩           |
| `--zstd`           | zstd 压缩                        |
| `-a`               | 根据扩展名自动选择压缩方式                  |
| `-C DIR`           | 切换到 DIR 再操作                    |
| `-r` / `-u`        | 追加 / 仅追加较新的文件（不能用于压缩归档）        |

表后说明：选项可合并写，如 `tar -czvf a.tar.gz dir` 或 `tar czvf a.tar.gz dir`。

## 打包与解包

``` bash
tar -cf a.tar dir/                  # 仅打包
tar -czf a.tar.gz dir/              # gzip
tar -cJf a.tar.xz dir/              # xz，压缩率高但较慢
tar -caf a.tar.zst dir/             # 按扩展名自动选择

tar -tf a.tar.gz                    # 查看内容
tar -xf a.tar.gz                    # 解包（解压格式可自动识别）
tar -xf a.tar.gz -C /tmp/out        # 解到指定目录（目录需存在）
tar -xf a.tar.gz path/in/archive    # 只解某个文件
```

## 压缩格式选择

| 格式    | 扩展名              | 速度 | 压缩率 | 备注          |
| ----- | ---------------- | -- | --- | ----------- |
| gzip  | `.tar.gz` `.tgz` | 快  | 中   | 兼容性最好       |
| bzip2 | `.tar.bz2`       | 慢  | 较高  | 逐步被 xz 替代   |
| xz    | `.tar.xz`        | 很慢 | 高   | 发布源码包常用     |
| zstd  | `.tar.zst`       | 很快 | 中高  | 新系统推荐，支持多线程 |

表后说明：速度和压缩率为相对对比，实际依数据类型而变；归档与压缩的更多工具见
[压缩归档](0020_Tools_File_Archiver.md) 和
[7z](0128_Tools_File_Archiver_7z.md)。

## 排除、过滤与路径

``` bash
tar -czf a.tar.gz --exclude='*.log' --exclude='.git' project/
tar -czf a.tar.gz -T filelist.txt            # 文件列表来自文件
find . -name '*.conf' -print0 | tar --null -czf conf.tar.gz -T -
tar -czf a.tar.gz -C /var/www site/          # 归档内路径从 site/ 开始，而不是 /var/www/site/
```

  - tar 默认去掉路径开头的 `/`，解包不会覆盖绝对路径位置。
  - 想保留归档内路径结构，注意源路径怎么写：`tar czf a.tgz dir` 与 `tar czf a.tgz ./dir`
    的归档成员名不同。

## 保留属性与增量备份

``` bash
sudo tar --xattrs --acls --numeric-owner -czpf backup.tgz /home   # 备份并保留权限、扩展属性、ACL
tar --listed-incremental=snap.snar -czf full.tgz /data             # 第一次：全量
tar --listed-incremental=snap.snar -czf inc1.tgz /data             # 之后：增量
```

  - `-p` 保留权限（root 解包时默认保留）。
  - `--listed-incremental` 用快照文件记录状态，只归档变化的文件。恢复时按顺序解包全量与各次增量。

## 管道与远程

``` bash
tar -czf - dir | ssh user@host 'cat > dir.tgz'       # 边打包边传输
tar -cf - dir | ssh user@host 'tar -xf - -C /dest'   # 不落地直接复制目录
ssh user@host 'tar -czf - /etc' | tar -xzf - -C /tmp # 远端打包到本地解包
```

`-f -` 表示使用 stdout/stdin，是在管道里使用 tar 的关键，管道见
[管道](0185_Tools_Shell_Pipe.md)。

## 常见坑

1.  **`-f` 后面必须紧跟文件名**：`tar -fcz a.tgz` 会把 `cz` 当文件名。
2.  **目录不存在**：`-C` 指定的目录必须已存在。
3.  **tar 炸弹**：解包没有顶层目录的压缩包会把文件散落在当前目录，先 `tar -tf` 检查。
4.  **覆盖风险**：解包默认覆盖同名文件，可用 `--keep-old-files`（`-k`）避免。
5.  **通配符**：解包时通配符要加引号让 tar 处理：`tar -xf a.tgz --wildcards '*.conf'`。
6.  **解包到 FAT/NTFS**：无法保留 Unix 权限与属主。

## 相关文章

  - [压缩归档](0020_Tools_File_Archiver.md)
  - [7z](0128_Tools_File_Archiver_7z.md)
  - [rsync](0044_Tools_Remote_rsync.md)
  - [find](0043_Tools_File_find.md)
