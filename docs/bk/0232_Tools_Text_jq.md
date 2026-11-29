-----

| Title     | Tools Text jq                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:22:56Z`                               |
| Updated @ | `2026-11-29T16:22:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/232) |

-----

# jq

jq 是命令行下的 JSON 处理器，相当于 JSON 版的 `sed` + `awk`：可以查询、过滤、变换 JSON。现代命令行工具和
API（如 `ip -j`、`docker inspect`、`curl` 调用的接口）大量输出 JSON，jq 是必备工具。JSON
格式本身见 [json](0042_Tools_Text_json.md)。

## 安装

``` bash
sudo apt install jq        # Debian / Ubuntu
sudo dnf install jq        # RedHat 系
```

## 基本用法

``` bash
echo '{"name":"alice","age":30}' | jq .          # 格式化输出并着色
jq . data.json                                    # 从文件读取
jq -c . data.json                                 # 压缩成一行
jq -r '.name' data.json                           # -r 输出原始字符串，不带引号
jq '.name, .age' data.json                        # 多个输出
curl -s https://api.example.com/user | jq '.name'
```

核心语法：**过滤器（filter）**，输入 JSON，输出 JSON。

## 常用过滤器

示例数据：

``` json
{
  "users": [
    {"name": "alice", "age": 30, "tags": ["dev", "ops"]},
    {"name": "bob",   "age": 25, "tags": []}
  ],
  "total": 2
}
```

| 过滤器                 | 含义         | 结果                |
| ------------------- | ---------- | ----------------- |
| `.`                 | 原样输出       | 全部                |
| `.total`            | 取对象字段      | `2`               |
| `.users[0]`         | 数组下标       | alice 对象          |
| `.users[0].name`    | 链式访问       | `"alice"`         |
| `.users[]`          | 展开数组，逐个输出  | 两个对象              |
| `.users[].name`     | 每个元素的 name | `"alice"` `"bob"` |
| `.users \| length`  | 管道，求长度     | `2`               |
| `.users[1:]`        | 数组切片       | 只含 bob            |
| `.missing // "n/a"` | 备用值        | `"n/a"`           |
| `.a?`               | 容错：出错时不报错  | 静默                |

## 筛选与变换

``` bash
jq '.users[] | select(.age > 26)' data.json              # 条件过滤
jq '[.users[] | .name]' data.json                        # 收集为数组
jq '.users | map(.age) | add' data.json                  # 55
jq '.users | map({n: .name, a: .age})' data.json         # 重塑对象
jq '.users | sort_by(.age)' data.json                    # 排序
jq '.users | group_by(.age > 26) | map(length)' data.json
jq '.users[] | select(.tags | index("dev"))' data.json   # 数组包含
jq '.users[] | "\(.name) is \(.age)"' data.json          # 字符串插值
jq '.total += 1' data.json                               # 修改
jq 'del(.users[0])' data.json                            # 删除
jq --arg n alice '.users[] | select(.name == $n)' data.json   # 传入外部变量
jq -s 'add' a.json b.json                                # 合并多个输入
```

## 处理流程

``` mermaid
flowchart LR
    A[输入 JSON] --> B[".users[]  展开数组"]
    B --> C["select(.age > 26)  过滤"]
    C --> D["{n: .name}  变换"]
    D --> E[输出 JSON 流]
```

图中：

  - jq 表达式由 `|` 串联的过滤器组成，数据像管道一样依次流过，和 Shell 管道思想一致，见
    [管道](0185_Tools_Shell_Pipe.md)。
  - `.users[]` 会把一个数组变成多个独立输出，后续的过滤器对每个输出各执行一次。
  - 关键结论：先"展开"，再"筛选"，最后"重塑"，是大多数查询的套路。

## 输出到脚本

``` bash
jq -r '.users[].name' data.json | while read -r n; do echo "hi $n"; done
jq -r '.users[] | [.name, .age] | @csv' data.json        # 输出 CSV
jq -r '.users[] | [.name, .age] | @tsv' data.json        # 输出 TSV
jq -e '.ok' resp.json >/dev/null && echo "success"       # -e 根据结果设置退出码
name=$(jq -r '.name' data.json)
```

## 与其他命令结合

``` bash
ip -j addr | jq -r '.[] | select(.operstate=="UP") | .ifname'     # 见 ip 文章
docker inspect c1 | jq '.[0].NetworkSettings.IPAddress'
journalctl -o json -n 5 | jq -r '.MESSAGE'
curl -s https://api.github.com/repos/jqlang/jq | jq '{stars: .stargazers_count}'
```

见 [ip](0190_Tools_Networks_ip.md)、[curl](0240_Ubuntu_Download_curl.md)。

## 常见问题

1.  **`parse error: Invalid numeric literal`**：输入不是合法 JSON（可能是 HTML
    错误页或带了日志前缀），先 `cat` 检查。
2.  **字符串带引号**：加 `-r`。
3.  **Shell 中引号**：jq 程序用单引号包住，里面的字符串用双引号；引用 Shell 变量用 `--arg`，不要拼接，见
    [通配符与引号](0210_Tools_Shell_Glob.md)。
4.  **大文件**：使用 `--stream` 或 `jq -c '.[]'` 逐条处理。
5.  **键名含特殊字符**：用 `.["key-with-dash"]`。

## 相关文章

  - [json](0042_Tools_Text_json.md)
  - [文本工具总览](0078_Tools_Text.md)
  - [awk](0052_Tools_Text_awk.md)
