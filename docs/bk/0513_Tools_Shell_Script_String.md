-----

| Title     | Tools Shell Script String                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:14Z`                               |
| Updated @ | `2026-12-06T02:55:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/513) |

-----

# 字符串处理与参数展开

bash 内建的**参数展开**可以完成大部分字符串处理，无需 `sed`、`awk`、`cut`，速度快（不 fork 进程）。变量基础见
[命令替换与变量](0211_Tools_Shell_Variable.md)。

## 常用展开

| 语法                  | 含义               | 示例（`s=/a/b/file.tar.gz`）  |
| ------------------- | ---------------- | ------------------------- |
| `${#s}`             | 长度               | 16                        |
| `${s:2:3}`          | 子串（偏移 2，长度 3）    | `b/f`                     |
| `${s#*/}`           | 删除**最短**前缀匹配     | `a/b/file.tar.gz`         |
| `${s##*/}`          | 删除**最长**前缀匹配     | `file.tar.gz`（即 basename） |
| `${s%.*}`           | 删除最短后缀           | `/a/b/file.tar`           |
| `${s%%.*}`          | 删除最长后缀           | `/a/b/file`               |
| `${s/b/X}`          | 替换第一个            | `/a/X/file.tar.gz`        |
| `${s//a/X}`         | 替换全部             | `/X/b/fileXtXr.gz` 之类     |
| `${s^^}` / `${s,,}` | 转大写 / 小写（bash 4） |                           |

记忆：`#` 在键盘上 `$` 的左边，删前缀；`%` 在右边，删后缀。

## 默认值与检查

``` bash
echo "${name:-guest}"        # 未设置或为空用默认值
echo "${name:=guest}"        # 同时赋值
echo "${name:?name required}"  # 为空则报错退出
echo "${name:+yes}"          # 有值时才输出 yes
```

## 文件名处理

``` bash
f=/var/log/nginx/access.log.1
dir=${f%/*}                  # /var/log/nginx
base=${f##*/}                # access.log.1
ext=${f##*.}                 # 1
for img in *.jpeg; do mv "$img" "${img%.jpeg}.jpg"; done
```

## 分割与拼接

``` bash
IFS=: read -r user _ uid _ <<< "root:x:0:0"
echo "$user $uid"
printf -v line '%s,' "${arr[@]}"; echo "${line%,}"   # 数组用逗号拼接
```

## 正则

``` bash
s="v1.23.4"
if [[ $s =~ ^v([0-9]+)\.([0-9]+)\.([0-9]+)$ ]]; then
  echo "major=${BASH_REMATCH[1]} minor=${BASH_REMATCH[2]}"
fi
```

`[[ =~ ]]` 使用扩展正则（ERE），正则不要加引号。正则语法见 [正则表达式](0227_Tools_Text_Regex.md)。

## 选择工具

``` mermaid
flowchart TD
    A["字符串处理需求"] --> B{"简单裁剪 替换 默认值"}
    B -->|是| C["参数展开 内建 最快"]
    B -->|否| D{"按行 按列处理文件"}
    D -->|是| E["awk sed cut"]
    D -->|否| F["复杂逻辑 换 Python"]
```

图中：处理单个变量用参数展开；处理文件流用文本工具，见
[sed](0027_Tools_Text_sed.md)、[awk](0052_Tools_Text_awk.md)。

## Reference

  - [Shell Parameter
    Expansion](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameter-Expansion.html)
