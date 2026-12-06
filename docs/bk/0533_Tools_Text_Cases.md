-----

| Title     | Tools Text Cases                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:39Z`                               |
| Updated @ | `2026-12-06T03:00:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/533) |

-----

# sed 与 awk 实战案例

把 [sed](0027_Tools_Text_sed.md) 与 [awk](0052_Tools_Text_awk.md)
放到真实场景里：日志分析、配置修改、数据抽取。每个案例一行命令，配合解释。

## 案例 1：Nginx 访问日志统计

``` bash
# 访问量最高的 10 个 IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head
# 状态码分布
awk '{c[$9]++} END{for(k in c) print k, c[k]}' access.log | sort
# 每小时请求量
awk '{split($4,a,":"); h[a[2]]++} END{for(k in h) print k, h[k]}' access.log | sort
# 响应字节总和（MB）
awk '{s+=$10} END{printf "%.2f MB\n", s/1024/1024}' access.log
# 5xx 的 URL Top 10
awk '$9 ~ /^5/ {print $7}' access.log | sort | uniq -c | sort -rn | head
```

## 案例 2：修改配置

``` bash
sed -i.bak 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i '/^\s*#/d;/^\s*$/d' file                  # 删除注释与空行
sed -n '/BEGIN/,/END/p' file                     # 提取区段
sed -i '/\[mysqld\]/a max_connections=500' my.cnf     # 在匹配行后追加
sed -i 's|/old/path|/new/path|g' *.conf          # 用 | 作分隔符避免转义斜杠
```

## 案例 3：CSV / 表格

``` bash
awk -F, 'NR>1 && $3>1000 {print $1, $3}' sales.csv         # 过滤
awk -F, 'NR>1 {sum[$2]+=$3} END{for(k in sum) print k, sum[k]}' sales.csv   # 分组求和
awk -F, -v OFS='\t' '{$1=$1; print}' file.csv                # 逗号转制表符
awk 'NR==FNR{a[$1]=$2; next} $1 in a {print $0, a[$1]}' map.txt data.txt    # 两文件 join
```

引号内含逗号的复杂 CSV 请用 [csvkit](0530_Tools_Text_csvkit.md)。

## 案例 4：系统信息

``` bash
ps aux | awk 'NR>1 {m[$1]+=$4} END{for(u in m) print u, m[u]"%"}' | sort -k2 -rn
df -h | awk '$5+0 > 80 {print $6, $5}'                       # 磁盘使用率 >80%
ss -tan | awk 'NR>1 {c[$1]++} END{for(s in c) print s, c[s]}'   # 各 TCP 状态数量
free -m | awk '/Mem:/ {printf "used %.1f%%\n", $3/$2*100}'
```

## 案例 5：文本整形

``` bash
awk '!seen[$0]++' file                  # 保持顺序去重
sed 's/^[ \t]*//;s/[ \t]*$//' file      # 去首尾空白
sed -n '$=' file                        # 行数
tac file | sed -n '1,5p'                # 最后 5 行（倒序）
awk 'NR%2==0' file                      # 偶数行
sed ':a;N;$!ba;s/\n/,/g' file           # 把所有行用逗号连接
paste -sd, file                         # 同上，更简单
```

## 选择思路

``` mermaid
flowchart TD
    A["文本处理需求"] --> B{"按列 与 计算"}
    B -->|是| C["awk"]
    B -->|否| D{"替换 删除 行级编辑"}
    D -->|是| E["sed"]
    D -->|否| F["grep cut sort uniq 组合"]
```

图中：按字段与计算用 awk，按模式替换用 sed，简单检索排序用基础工具；组合时 `sort | uniq -c | sort -rn`
是统计 Top N 的万能模式，见 [sort](0031_Tools_Text_sort.md)。

## Reference

  - [Awk 官方手册](https://www.gnu.org/software/gawk/manual/)
  - [sed 单行脚本](https://sed.sourceforge.io/sed1line.txt)
