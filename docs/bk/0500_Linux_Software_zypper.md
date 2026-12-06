-----

| Title     | Linux Software zypper                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:07Z`                               |
| Updated @ | `2026-12-06T02:51:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/500) |

-----

# zypper

zypper 是 openSUSE 与 SUSE Linux Enterprise 的命令行包管理器，基于 libzypp，使用 libsolv
解决依赖。发行版见 [openSUSE](0479_Linux_Distro_openSUSE.md)。

## 常用命令

| 作用      | 命令                                           |
| ------- | -------------------------------------------- |
| 刷新仓库    | `sudo zypper refresh`                        |
| 搜索      | `zypper search nginx` / `zypper se -s nginx` |
| 安装      | `sudo zypper install nginx`（`in`）            |
| 卸载      | `sudo zypper remove nginx`（`rm`）             |
| 升级      | `sudo zypper update`（`up`）                   |
| 发行版升级   | `sudo zypper dist-upgrade`（`dup`）            |
| 查看信息    | `zypper info nginx`                          |
| 文件属于哪个包 | `zypper wp /usr/bin/ls`                      |

## 仓库管理

``` bash
zypper repos -u                          # 列出仓库与 URL
sudo zypper addrepo -f https://download.opensuse.org/repositories/... myrepo
sudo zypper modifyrepo -d myrepo         # 禁用
sudo zypper removerepo myrepo
sudo zypper --gpg-auto-import-keys refresh
```

## 补丁与锁定

``` bash
zypper list-patches                  # 可用补丁
sudo zypper patch                    # 只打补丁
sudo zypper addlock kernel-default   # 锁定包不更新
zypper locks
```

## 流程

``` mermaid
flowchart LR
    A["zypper install"] --> B["libsolv 解析依赖"]
    B --> C["提示变更 冲突方案"]
    C --> D["下载 rpm 校验签名"]
    D --> E["rpm 事务安装"]
```

图中：libsolv 是 SAT 求解器，会给出多种冲突解决方案供用户选择；底层仍是 rpm。

## 配合 Snapper

Btrfs 根分区下 zypper 的 snapper 插件会在事务前后创建快照：

``` bash
sudo snapper list
sudo snapper rollback 12
```

## 与 yum/dnf 对照

`zypper in` ≈ `dnf install`，`zypper se` ≈ `dnf search`，`zypper up` ≈
`dnf upgrade`，见 [yum 与 dnf](0207_Tools_OS_yum_dnf.md)。

## Reference

  - [zypper
    文档](https://doc.opensuse.org/documentation/leap/reference/html/book-reference/cha-sw-cl.html)
