-----

| Title     | Tools Text iconv                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:32Z`                               |
| Updated @ | `2026-12-06T03:00:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/532) |

-----

# iconv 编码转换

不同系统和历史文件会使用不同字符编码（GBK、GB18030、Big5、Shift\_JIS、UTF-16），在 UTF-8
环境下打开就是乱码。`iconv` 是转换文本编码的标准工具。编码概念见 [locale
与字符编码](0489_Linux_Basic_Locale.md)。

## 基本用法

``` bash
iconv -l | head                              # 支持的编码列表
file -i old.txt                              # 探测编码：charset=iso-8859-1
iconv -f GBK -t UTF-8 old.txt -o new.txt     # 转换
iconv -f GB18030 -t UTF-8 a.txt > b.txt
iconv -f UTF-16LE -t UTF-8 win.txt
iconv -f UTF-8 -t ASCII//TRANSLIT in.txt     # é → e，无法转换时用近似字符
iconv -c -f UTF-8 -t ASCII in.txt            # -c 丢弃无法转换的字符
```

| 选项           | 含义             |
| ------------ | -------------- |
| `-f` / `-t`  | 源 / 目标编码       |
| `-o`         | 输出文件（不能与输入同名）  |
| `-c`         | 丢弃无效字符         |
| `//TRANSLIT` | 目标编码后缀：用相近字符替代 |
| `//IGNORE`   | 忽略不能转换的字符      |

## 批量转换

``` bash
for f in *.txt; do
  iconv -f GBK -t UTF-8 "$f" -o "utf8_$f" && echo "ok $f"
done
find . -name '*.csv' -exec sh -c 'iconv -f GBK -t UTF-8 "$1" > "$1.utf8" && mv "$1.utf8" "$1"' _ {} \;
```

不要用 `iconv -f ... file > file`（会先清空输入文件）。

## 探测编码

``` bash
file -i unknown.txt
chardetect unknown.txt          # pip install chardet
uchardet unknown.txt
head -c 200 unknown.txt | xxd | head
```

探测只是概率猜测，需要用结果在 `iconv` 转换后检查是否仍乱码。

## 文件名乱码

``` bash
convmv -f gbk -t utf-8 --notest *.txt       # 转换文件名（zip 解压中文名乱码常用）
unzip -O GBK archive.zip                    # 指定 zip 的文件名编码
```

## 常见问题流程

``` mermaid
flowchart TD
    A["文件显示乱码"] --> B["file -i 与 chardet 判断源编码"]
    B --> C["iconv -f 源编码 -t UTF-8"]
    C --> D{"仍有乱码"}
    D -->|是| E["换候选编码 如 GB18030 替代 GBK"]
    D -->|否| F["完成 保存为 UTF-8"]
```

图中：先判断编码再转换；GBK 不能表示的字用 GB18030 兜底；转换后用 `less` 检查。

## 其他

  - 去掉 Windows 行尾：`dos2unix` 或 `sed -i 's/\r$//'`。
  - 去掉 UTF-8 BOM：`sed -i '1s/^\xEF\xBB\xBF//' file`。
  - 在 Python 中：`open(f, encoding='gbk')`。

## Reference

  - `man iconv`
