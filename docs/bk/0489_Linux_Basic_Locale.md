-----

| Title     | Linux Basic Locale                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:37Z`                               |
| Updated @ | `2026-12-07T03:39:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/489) |

-----

# locale 与字符编码

locale 决定程序使用的**语言、字符编码、日期数字格式和排序规则**。乱码、`sort` 结果不符合预期、脚本里的正则不匹配汉字，多半与
locale 设置有关。

## 字符编码基础

| 编码           | 说明                        |
| ------------ | ------------------------- |
| ASCII        | 7 位，仅英文                   |
| ISO-8859-1   | 欧洲西文                      |
| GBK / GB2312 | 中文旧编码                     |
| UTF-8        | 变长 1–4 字节，兼容 ASCII，现代系统默认 |

文件内容转换见 [iconv](0532_Tools_Text_iconv.md)。

## locale 名称与变量

名称格式为 `语言_地区.编码`，如 `zh_CN.UTF-8`、`en_US.UTF-8`。

| 变量                           | 作用          |
| ---------------------------- | ----------- |
| `LANG`                       | 默认值         |
| `LC_ALL`                     | 最高优先级，覆盖其它  |
| `LC_CTYPE`                   | 字符分类与编码     |
| `LC_COLLATE`                 | 排序          |
| `LC_TIME`                    | 时间格式        |
| `LC_NUMERIC` / `LC_MESSAGES` | 数字格式 / 提示语言 |

优先级：`LC_ALL` \> `LC_*` \> `LANG`。

## 查看与生成

``` bash
locale              # 当前设置
locale -a           # 已生成的 locale
sudo locale-gen zh_CN.UTF-8      # Debian/Ubuntu
sudo update-locale LANG=en_US.UTF-8
localectl status
sudo localectl set-locale LANG=en_US.UTF-8
```

环境变量设置原则见 [环境变量与 PATH](0202_Tools_Shell_Env.md)。

## 常见问题

``` mermaid
flowchart TD
    A["出现乱码"] --> B{"locale 是 UTF-8 吗"}
    B -->|否| C["设置 LANG=en_US.UTF-8 并 locale-gen"]
    B -->|是| D{"文件编码是 UTF-8 吗"}
    D -->|否| E["file -i 查看 用 iconv 转换"]
    D -->|是| F["检查终端与字体"]
```

图中：按"系统 locale → 文件编码 → 终端字体"逐层排查。

  - 脚本里用 `LC_ALL=C` 可得到按字节排序、速度更快的稳定行为：`LC_ALL=C sort file`。
  - 容器里常缺 locale，导致 Python 警告，需安装 `locales` 并生成。

## Reference

  - `man 7 locale`
  - [ArchWiki Locale](https://wiki.archlinux.org/title/Locale)
