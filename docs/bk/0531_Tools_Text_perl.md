-----

| Title     | Tools Text perl                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:24Z`                               |
| Updated @ | `2026-12-06T03:00:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/531) |

-----

# perl 一行式

Perl 是文本处理的"瑞士军刀"，在命令行里用 `perl -e`/`-ne`/`-pe` 写**一行式**，功能相当于更强的
`sed`/`awk`，且有完整的正则（PCRE）。服务器上基本都预装了 perl，适合替代需要复杂正则或多行处理的场景。

## 常用开关

| 开关                | 含义                               |
| ----------------- | -------------------------------- |
| `-e 'code'`       | 执行代码                             |
| `-n`              | 逐行循环，**不**自动打印（`while(<>){...}`） |
| `-p`              | 逐行循环并**自动打印** `$_`               |
| `-i[.bak]`        | 原地修改文件，可选备份后缀                    |
| `-l`              | 去掉行尾换行并在输出时加上                    |
| `-a`              | 自动分割到 `@F`（配合 `-F` 指定分隔符）        |
| `-0777`           | 吞入整个文件为一个字符串（多行匹配）               |
| `-w` / `-Mstrict` | 警告 / 严格模式                        |

## 示例

``` bash
perl -pe 's/foo/bar/g' file                 # 类似 sed
perl -pi.bak -e 's/\bold\b/new/g' *.txt     # 原地替换并备份
perl -ne 'print if /ERROR/' app.log         # 类似 grep
perl -ne 'print "$.: $_" if /timeout/' log  # 打印行号
perl -lane 'print $F[2]' data.txt           # 打印第 3 列
perl -F: -lane 'print $F[0]' /etc/passwd    # 以 : 分割
perl -lne '$s += $_; END { print $s }' nums.txt        # 求和
perl -ne '$c{$_}++; END { print "$_ $c{$_}\n" for sort keys %c }' file    # 词频
perl -0777 -pe 's/\n{2,}/\n/g' file         # 合并连续空行（多行）
perl -pe 's/(\d+)/$1*2/e' file              # /e 把替换部分当表达式
perl -MJSON::PP -e 'print encode_json({a=>1})'
perl -MPOSIX -e 'print strftime("%F", localtime), "\n"'
perl -le 'print scalar reverse "abc"'
```

## 为什么用 perl 而不是 sed

| 需求          | sed        | perl                                      |
| ----------- | ---------- | ----------------------------------------- |
| 非贪婪匹配 `.*?` | 不支持        | 支持                                        |
| 先行/后行断言     | 不支持        | 支持，见 [正则进阶 PCRE](0528_Tools_Text_PCRE.md) |
| 多行匹配        | 麻烦         | `-0777`                                   |
| 替换中计算       | 不支持        | `/e`                                      |
| 原地修改        | `-i` 因实现而异 | `-i` 一致                                   |

## 执行模型

``` mermaid
flowchart LR
    A["输入文件 或 stdin"] --> B["-n -p 循环 读取一行到 $_"]
    B --> C["-a 分割到 @F"]
    C --> D["-e 代码处理"]
    D --> E["-p 自动打印 或 print"]
    E --> B
```

图中：`-n/-p` 让 perl 把你的代码包进一个读行循环；`$_` 是默认变量，正则默认作用在它上面；`END {}`
在循环结束后执行，适合汇总。

## 提示

  - 单引号包住代码，避免 Shell 展开 `$`。
  - 对照
    [sed](0027_Tools_Text_sed.md)、[awk](0052_Tools_Text_awk.md)；复杂逻辑写成脚本文件。

## Reference

  - `perldoc perlrun`、[Perl One-Liners
    教程](https://perlmaven.com/perl-oneliners)
