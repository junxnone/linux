-----

| Title     | Tools OS dpkg                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:09:00Z`                               |
| Updated @ | `2026-11-29T16:09:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/206) |

-----

# dpkg

dpkg 是 Debian 系（Debian、Ubuntu）的底层包管理工具，负责安装、卸载和查询单个 `.deb` 包。`apt`
是其上层，负责从仓库下载并**自动解决依赖**；dpkg 本身不会下载，也不会自动拉依赖。

## dpkg 与 apt 的分工

``` mermaid
flowchart LR
    A[apt / apt-get] -- 解析依赖、下载 .deb --> B[dpkg]
    B -- 解包、配置、记录状态 --> C[(/var/lib/dpkg 数据库)]
    B --> D[文件系统]
```

图中：

  - 用户使用 apt，apt 从软件源下载 `.deb`，再调用 dpkg 完成实际的安装动作。
  - dpkg 在 `/var/lib/dpkg/` 记录每个包的状态和文件列表，因此能回答"某文件属于哪个包"。
  - 关键结论：日常用 [APT 包管理](0015_Ubuntu_APT.md)；安装手头的 `.deb`、查询和排错才用 dpkg。

## 安装与卸载

``` bash
sudo dpkg -i package.deb          # 安装/升级本地 .deb
sudo apt install ./package.deb    # 更推荐：自动处理依赖
sudo dpkg -r pkg                  # 卸载，保留配置文件
sudo dpkg -P pkg                  # 彻底卸载（purge），连配置文件
sudo dpkg --configure -a          # 重新配置被中断的包
sudo apt -f install               # 修复缺失依赖（dpkg -i 报依赖错误后常用）
```

## 查询

| 目的          | 命令                                        |
| ----------- | ----------------------------------------- |
| 列出已安装包      | `dpkg -l`，筛选用 `dpkg -l \| grep nginx`     |
| 包状态         | `dpkg -s pkg`                             |
| 包含哪些文件      | `dpkg -L pkg`                             |
| 某文件属于哪个包    | `dpkg -S /usr/bin/ssh`                    |
| 查看 .deb 的信息 | `dpkg -I a.deb`                           |
| 查看 .deb 的内容 | `dpkg -c a.deb`                           |
| 是否已安装       | `dpkg -s pkg >/dev/null 2>&1 && echo yes` |

`dpkg -l` 的第一列是状态码：

| 状态   | 含义                |
| ---- | ----------------- |
| `ii` | 已安装（期望安装 / 实际已安装） |
| `rc` | 已删除，但配置文件残留       |
| `iU` | 已解包但未配置           |
| `hi` | 被保持（hold，不升级）     |

## 保持版本（hold）

``` bash
sudo apt-mark hold linux-image-generic    # 不再升级该包
sudo apt-mark unhold linux-image-generic
dpkg --get-selections | grep hold          # 查看被保持的包
```

## 常见问题与修复

1.  **`dpkg: error processing package ... (--configure)`**：先 `sudo dpkg
    --configure -a`，再 `sudo apt -f install`。
2.  **`dpkg was interrupted, you must manually run 'dpkg --configure
    -a'`**：上次安装被中断，按提示执行。
3.  **`Could not get lock /var/lib/dpkg/lock-frontend`**：另一个 apt/dpkg
    正在运行（常为自动更新）；等待或查看 `ps aux | grep -E 'apt|dpkg'`，不要直接删除锁文件。
4.  **安装 .deb 提示依赖不满足**：改用 `sudo apt install ./pkg.deb`。
5.  **清理残留配置**：`dpkg -l | awk '/^rc/{print $2}' | xargs sudo dpkg -P`，用到
    [xargs](0022_Tools_xargs.md)。
6.  **文件冲突（trying to overwrite）**：两个包包含同一路径，需要确认来源，必要时用
    `--force-overwrite`（谨慎）。

## 与 RedHat 系对照

| 目的     | Debian 系        | RedHat 系       |
| ------ | --------------- | -------------- |
| 安装本地包  | `dpkg -i a.deb` | `rpm -i a.rpm` |
| 查询文件归属 | `dpkg -S`       | `rpm -qf`      |
| 列出包内文件 | `dpkg -L`       | `rpm -ql`      |

详见 [Debian 与 RedHat](0192_Linux_Distro_DebianVsRedHat.md)、[yum 与
dnf](0207_Tools_OS_yum_dnf.md)。

## 相关文章

  - [APT 包管理](0015_Ubuntu_APT.md)、[APT 源](0119_Ubuntu_APT_Source.md)
  - [snap](0021_Tools_OS_snap.md)
  - [update-alternatives](0016_Tools_OS_updatealternatives.md)
