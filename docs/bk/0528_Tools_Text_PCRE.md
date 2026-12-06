-----

| Title     | Tools Text PCRE                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:03Z`                               |
| Updated @ | `2026-12-06T03:00:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/528) |

-----

# 正则进阶 PCRE

PCRE（Perl Compatible Regular Expressions）是 Perl 风格的正则，比 POSIX BRE/ERE
多了**非贪婪、先行/后行断言、命名分组、反向引用、原子组**等特性。`grep -P`、`rg
-P`、Python、PHP、Nginx 都支持其大部分语法。基础见
[正则表达式](0227_Tools_Text_Regex.md)。

## 常用高级语法

| 语法                   | 含义                      | 示例               |
| -------------------- | ----------------------- | ---------------- |
| `\d \w \s \b`        | 数字 / 单词 / 空白 / 单词边界     | `\bcat\b`        |
| `*? +? ??`           | 非贪婪                     | `<.+?>` 匹配单个标签   |
| `(?:...)`            | 非捕获组                    | `(?:ab)+`        |
| `(?<name>...)`       | 命名捕获                    | `(?<year>\d{4})` |
| `\1` `\k<name>`      | 反向引用                    | `(\w)\1` 匹配叠字    |
| `(?=...)`            | 正向先行断言                  | `\d+(?=元)`       |
| `(?!...)`            | 负向先行断言                  | `foo(?!bar)`     |
| `(?<=...)`           | 正向后行断言                  | `(?<=\$)\d+`     |
| `(?<!...)`           | 负向后行断言                  | `(?<!\.)\bcom\b` |
| `(?i)` `(?s)` `(?m)` | 内联修饰：忽略大小写 / 点匹配换行 / 多行 |                  |
| `\K`                 | 丢弃之前匹配的部分               | `key=\K\w+`      |

断言只判断位置，**不消耗字符**，因此不会出现在匹配结果中。

## 用 grep -P

``` bash
echo 'price: $42, cost: $17' | grep -oP '(?<=\$)\d+'        # 42 17
grep -oP 'user=\K\S+' app.log                                # 只输出 user= 后的值
grep -P '^(?!#)\S' config                                    # 非注释非空行
grep -oP '"id":\s*\K\d+' data.json
grep -P '^(?=.*[A-Z])(?=.*\d).{8,}$' passwords.txt           # 含大写和数字且 ≥8 位
```

## 贪婪与非贪婪

``` bash
s='<b>one</b><b>two</b>'
echo "$s" | grep -oP '<b>.*</b>'        # 贪婪：整串
echo "$s" | grep -oP '<b>.*?</b>'       # 非贪婪：<b>one</b> 和 <b>two</b>
```

## 性能与陷阱

``` mermaid
flowchart TD
    A["正则匹配"] --> B{"回溯引擎 PCRE"}
    B --> C["嵌套量词 如 (a+)+ 遇到不匹配输入"]
    C --> D["指数级回溯 ReDoS 灾难"]
    B --> E["使用原子组 (?>...) 或占有量词 a++ 避免回溯"]
```

图中：PCRE 是回溯引擎，`(a+)+b` 这类嵌套量词遇到不匹配输入会指数级放缓；使用占有量词 `++`、原子组 `(?>...)` 或改用
RE2 风格引擎（`rg` 默认引擎）可避免。

## 工具对比

| 工具                   | 引擎                         | 支持断言          |
| -------------------- | -------------------------- | ------------- |
| `grep -E`            | POSIX ERE                  | 否             |
| `grep -P`            | PCRE                       | 是             |
| `rg`                 | Rust regex（默认）/ `-P` PCRE2 | 默认不支持，`-P` 支持 |
| `sed -E`             | POSIX ERE                  | 否             |
| `perl` / Python `re` | 自身                         | 是             |

在线调试可用 regex101.com，选择 PCRE 风格。

## Reference

  - [PCRE2 语法](https://www.pcre.org/current/doc/html/pcre2syntax.html)
  - [regex101](https://regex101.com/)
