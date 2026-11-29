-----

| Title     | FileSystem Quota                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:40:41Z`                               |
| Updated @ | `2026-11-29T16:40:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/265) |

-----

# quota

磁盘配额（quota）用来限制**用户或用户组**在某个文件系统上能使用的磁盘空间和文件数量，防止少数用户占满磁盘。常见于共享服务器、邮件服务器、学校和托管主机。

## 配额的概念

| 概念               | 含义                                       |
| ---------------- | ---------------------------------------- |
| 块限制（block limit） | 限制可使用的磁盘空间                               |
| inode 限制         | 限制可创建的文件数量                               |
| 软限制（soft）        | 超过后会警告，在\*\*宽限期（grace period）\*\*内仍可继续写入 |
| 硬限制（hard）        | 绝对上限，一旦达到立即拒绝写入                          |
| 宽限期              | 超过软限制后允许持续的时间（默认 7 天），超时软限制变成硬限制         |

``` mermaid
stateDiagram-v2
    [*] --> Normal: 用量 小于 软限制
    Normal --> OverSoft: 超过软限制 开始计时
    OverSoft --> Normal: 在宽限期内降到软限制以下
    OverSoft --> Blocked: 宽限期到期 或 达到硬限制
    Blocked --> Normal: 清理文件
```

图中：

  - Normal：正常写入。
  - OverSoft：超过软限制，系统警告并开始倒计时，期间仍可写入。
  - Blocked：宽限期过期或触及硬限制，新写入被拒绝（返回 `Disk quota exceeded`）。
  - 关键结论：软限制是"提醒线"，硬限制是"封顶线"。

## 启用配额（ext4 示例）

1.  安装工具：

<!-- end list -->

``` bash
sudo apt install quota
```

2.  在 `/etc/fstab` 中为目标文件系统添加挂载选项 `usrquota`（用户配额）、`grpquota`（组配额）：

<!-- end list -->

``` text
UUID=xxxx  /home  ext4  defaults,usrquota,grpquota  0  2
```

3.  重新挂载并建立配额数据库：

<!-- end list -->

``` bash
sudo mount -o remount /home
sudo quotacheck -cugm /home           # 创建配额文件（-c 创建 -u 用户 -g 组 -m 不强制卸载）
sudo quotaon -v /home                 # 启用配额
```

挂载选项修改见 [mount 与 fstab](0260_Tools_OS_mount.md)。

新内核的 ext4 也支持**文件系统内置的配额**（`tune2fs -O quota`），无需 quotacheck 的独立文件：

``` bash
sudo tune2fs -O quota -Q usrquota,grpquota /dev/sdb1     # 需要卸载
```

## 设置配额

``` bash
sudo edquota -u alice                         # 交互编辑用户 alice 的配额（打开 $EDITOR）
sudo setquota -u alice 5000000 6000000 0 0 /home     # 命令行：块软/硬限制(KiB) inode 软/硬限制
sudo setquota -g dev 50000000 60000000 0 0 /home
sudo edquota -p alice bob                     # 把 alice 的配额复制给 bob
sudo edquota -t                               # 修改宽限期
```

`setquota` 参数：`块软限制 块硬限制 inode软限制 inode硬限制`，块的单位默认是 1 KiB，0
表示不限制。上例：软限制约 4.8 GiB、硬限制约 5.7 GiB。

## 查看与报告

``` bash
quota -u alice                       # 用户查看自己的用量
quota -s                             # 人类可读单位
sudo repquota -s /home               # 全部用户的报告
sudo repquota -sg /home              # 组报告
sudo quotastats                      # 内核统计
```

输出示例：

``` text
Disk quotas for user alice (uid 1000):
 Filesystem  space  quota  limit  grace  files  quota  limit  grace
      /home  4800M  5000M  6000M          1200      0      0
```

| 列     | 含义             |
| ----- | -------------- |
| space | 已用空间           |
| quota | 软限制            |
| limit | 硬限制            |
| grace | 超出软限制后的剩余宽限时间  |
| files | 已用 inode 数及其限制 |

## XFS 配额

XFS 的配额在挂载选项中启用（`usrquota`、`grpquota`、`prjquota`），无需 quotacheck，用
`xfs_quota` 管理，并且支持**项目配额**（针对目录树）：

``` bash
sudo xfs_quota -x -c 'limit bsoft=5g bhard=6g alice' /home
sudo xfs_quota -x -c 'report -h' /home
```

项目配额特别适合限制某个目录（不管谁写）的总容量，见 [ext4 xfs btrfs](0261_FileSystem_Types.md)。

## 配额与相关机制

| 需求         | 方案                                                             |
| ---------- | -------------------------------------------------------------- |
| 限制某用户使用的空间 | 本文的用户配额                                                        |
| 限制某个目录树的大小 | XFS 项目配额、ext4 项目配额，或为目录单独建分区/LVM 卷（见 [LVM](0131_Linux_LVM.md)） |
| 限制进程的资源    | `ulimit`/cgroup，见 [ulimit](0041_Tools_OS_ulimit.md)            |
| 限制文件系统总大小  | 文件系统本身的容量                                                      |
| Btrfs 空间限制 | 子卷 qgroup                                                      |

## 排查

``` bash
df -h /home                            # 文件系统整体容量，见 du df 文章
sudo du -sh /home/* | sort -h          # 谁占用得多
sudo repquota -s /home                 # 配额视角
```

用户看到的症状：`Disk quota exceeded`，但 `df` 显示磁盘还有空间——这就是配额，而不是磁盘满了。

## 常见问题

1.  **`quotaon: cannot find //aquota.user`**：未执行 `quotacheck` 或挂载选项没有生效。
2.  **配额统计不准确**：非正常关机后需重新 `quotacheck`，建议在配额关闭或只读时运行。
3.  **root 不受配额限制**：配额对 root 无效。
4.  **按用户限制但文件被别人复制**：配额按文件的**属主**计算，注意目录权限和属组设置，见
    [权限](0184_Linux_Permission.md)。
5.  **想限制 `/tmp` 或 `/var` 的增长**：为其单独分区或使用 `tmpfs size=`。

## 相关文章

  - [File System](0064_FileSystem.md)
  - [用户管理](0104_Ubuntu_UserAdd.md)
  - [du df](0226_Tools_File_DiskUsage.md)
