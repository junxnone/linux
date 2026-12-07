-----

| Title     | Tools Text yq                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:10Z`                               |
| Updated @ | `2026-12-07T04:07:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/529) |

-----

# yq 与 xmlstarlet

[jq](0232_Tools_Text_jq.md) 处理 JSON；**yq** 处理 YAML（也支持
JSON、XML、TOML、CSV），**xmlstarlet** 处理
XML。它们能在脚本中安全地读取、修改结构化配置，避免用
`sed` 硬改。

## yq（mikefarah 版）

``` bash
sudo snap install yq        # 或 wget 二进制
yq '.server.port' config.yaml                   # 读取
yq '.items[] | select(.enabled == true) | .name' config.yaml
yq -i '.server.port = 8080' config.yaml         # -i 原地修改
yq -i '.tags += ["new"]' config.yaml            # 追加数组元素
yq -i 'del(.debug)' config.yaml
yq '.a.b' <(echo '{"a":{"b":1}}')               # 也可读 JSON
yq -o=json config.yaml                          # YAML 转 JSON
yq -P config.json                               # JSON 转 YAML（pretty）
yq eval-all 'select(fileIndex==0) * select(fileIndex==1)' a.yaml b.yaml   # 合并
yq '.spec.containers[0].image' deploy.yaml      # k8s 清单常用
```

| 语法                         | 含义     |
| -------------------------- | ------ |
| `.a.b`                     | 路径取值   |
| `.[]`                      | 展开数组   |
| `select(cond)`             | 过滤     |
| `\|`                       | 管道     |
| `env(VAR)` / `strenv(VAR)` | 引用环境变量 |
| `-i`                       | 原地修改   |

注意两个同名工具：Python 版 `yq`（jq 的封装）与 Go 版 `yq`（mikefarah）语法不同。

## xmlstarlet

``` bash
sudo apt install xmlstarlet
xmlstarlet sel -t -v '//book[@id="1"]/title' books.xml          # XPath 取值
xmlstarlet sel -t -m '//book' -v 'title' -o ' : ' -v 'price' -n books.xml   # 遍历输出
xmlstarlet ed -u '//book[@id="1"]/price' -v 29.9 books.xml       # 修改
xmlstarlet ed -s '/library' -t elem -n book -v '' books.xml      # 添加节点
xmlstarlet ed -d '//book[price>100]' books.xml                   # 删除
xmlstarlet fo books.xml                                          # 格式化
xmlstarlet val -e books.xml                                      # 校验
```

| 子命令   | 含义        |
| ----- | --------- |
| `sel` | 选择（XPath） |
| `ed`  | 编辑        |
| `fo`  | 格式化       |
| `val` | 验证        |

## 选择

``` mermaid
flowchart LR
    A["结构化文本"] --> B{"格式"}
    B -->|JSON| C["jq"]
    B -->|YAML TOML| D["yq"]
    B -->|XML HTML| E["xmlstarlet 或 xmllint"]
    B -->|CSV| F["csvkit 或 awk"]
```

图中：按数据格式选工具，而不是把正则当万能钥匙；CSV 处理见 [csvkit](0530_Tools_Text_csvkit.md)。

## 注意

  - `yq -i` 会重写文件，可能丢失注释格式细节，改前先备份或交给 git 管理。
  - 解析不可信 XML 要警惕 XXE，关闭外部实体。

## Reference

  - [yq](https://mikefarah.gitbook.io/yq/)
  - [xmlstarlet](https://xmlstar.sourceforge.net/)
