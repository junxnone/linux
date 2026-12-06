-----

| Title     | Tools Shell Script HereDoc                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:21Z`                               |
| Updated @ | `2026-12-06T02:55:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/514) |

-----

# here document

here document（`<<`）把脚本里的一段多行文字作为命令的标准输入，常用于生成配置文件、给 `ssh`/`mysql`
传多行命令、打印帮助信息。重定向基础见
[标准输入输出与重定向](0183_Tools_Shell_Redirect.md)。

## 基本形式

``` bash
cat <<EOF
Hello $USER
Today is $(date +%F)
EOF
```

`EOF` 是任意分隔词，**独占一行且顶格**；默认会展开变量与命令替换。

## 变体

| 写法             | 效果                              |
| -------------- | ------------------------------- |
| `<<EOF`        | 展开 `$var`、`$(cmd)`、反引号          |
| `<<'EOF'`      | **不展开**，原样输出（写脚本/配置时常用）         |
| `<<-EOF`       | 去掉每行**开头的 Tab**，便于缩进（只对 Tab 有效） |
| `<<< "string"` | here string，把一个字符串当 stdin       |

``` bash
cat > /etc/myapp.conf <<'EOF'
path=$HOME/data       # 这里的 $HOME 不会被展开
EOF

if true; then
    cat <<-EOF
    缩进的 Tab 会被去掉
    EOF
fi

grep -o 'a' <<< "banana"
```

## 典型场景

``` bash
# 1 以 root 写文件
sudo tee /etc/hosts.d/x <<'EOF' > /dev/null
10.0.0.1 db
EOF

# 2 远程执行多行命令
ssh host <<'EOF'
cd /srv/app
git pull
systemctl restart app
EOF

# 3 mysql 批处理
mysql -u root <<SQL
CREATE DATABASE IF NOT EXISTS demo;
SQL

# 4 用法说明函数
usage() { cat <<EOF
Usage: $0 [-h] file
EOF
}
```

## 展开规则

``` mermaid
flowchart LR
    A["<<EOF 分隔词无引号"] --> B["做变量 命令 算术展开"]
    C["<<'EOF' 分隔词有引号"] --> D["所有内容原样"]
    E["<<-EOF"] --> F["先去掉行首 Tab 再处理"]
```

图中：是否展开只由**分隔词是否被引用**决定，与内容无关；需要在无引号 here doc 中保留字面量 `$`，可写 `\$`。

## 注意

  - 在缩进代码中用空格缩进，结束分隔符前有空格则不被识别，会读到文件末尾报错。
  - `sudo cat > file <<EOF` 的重定向由当前用户执行，会失败；用 `sudo tee`。
  - here doc 的内容不会出现在 `ps` 里，传密码比命令行参数安全，但仍不如读环境/文件。

## Reference

  - [Here
    Documents](https://www.gnu.org/software/bash/manual/html_node/Redirections.html#Here-Documents)
