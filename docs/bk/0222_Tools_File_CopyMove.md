-----

| Title     | Tools File CopyMove                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:17:51Z`                               |
| Updated @ | `2026-11-29T16:17:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/222) |

-----

# cp mv rm mkdir

这四个命令是文件操作的基础：复制、移动/重命名、删除、创建目录。它们都**不会询问确认**（除非加
`-i`），而且删除**不可恢复**，使用时要特别小心。

## cp：复制

``` bash
cp a.txt b.txt              # 复制文件
cp a.txt dir/               # 复制到目录（目录必须存在）
cp -r src/ dst/             # 递归复制目录
cp -a src/ dst/             # 归档模式：递归并保留权限、时间戳、符号链接（备份推荐）
cp -i a b                   # 覆盖前询问
cp -n a b                   # 不覆盖已存在的文件
cp -u a b                   # 仅当源更新时才复制
cp -v a b                   # 显示过程
cp --backup=numbered a b    # 覆盖时保留编号备份
cp -p a b                   # 保留权限和时间戳
```

| 选项               | 含义                               |
| ---------------- | -------------------------------- |
| `-r` / `-R`      | 递归复制目录                           |
| `-a`             | 等于 `-dR --preserve=all`，尽量完整保留属性 |
| `-p`             | 保留属主、权限、时间戳                      |
| `-L` / `-P`      | 跟随 / 不跟随符号链接                     |
| `-t DIR`         | 目标目录写在前面，便于配合 xargs              |
| `--reflink=auto` | 在 btrfs/xfs 上用写时复制，瞬间完成          |

**`cp -r src dst` 的细节**：若 `dst` 已存在，结果是 `dst/src`；不存在则创建 `dst` 作为副本。`cp
-r src/ dst`（末尾带 `/`）在 GNU cp 中行为相同，想复制"内容"请写 `cp -r src/. dst/`。

## mv：移动与重命名

``` bash
mv a.txt b.txt              # 重命名
mv a.txt dir/               # 移动到目录
mv -i a b                   # 覆盖前询问
mv -n a b                   # 不覆盖
mv -v a b
mv -t dir/ a b c            # 把多个文件移到 dir
```

  - 同一文件系统内，`mv` 只修改目录项，瞬间完成；跨文件系统则是"复制 + 删除"，大文件较慢。
  - 批量重命名见 [rename](0050_Tools_File_rename.md)。

## rm：删除

``` bash
rm file                     # 删除文件
rm -r dir                   # 递归删除目录
rm -f file                  # 强制：不提示、不存在不报错
rm -rf dir                  # 强制递归删除（危险）
rm -i *.txt                 # 逐个确认
rm -I *                     # 超过 3 个文件时确认一次（比 -i 友好）
rm -- -weird-name           # 文件名以 - 开头
rmdir emptydir              # 只能删除空目录
```

**安全习惯：**

1.  执行前先用 `ls` 或 `echo` 预览通配符匹配了什么：`echo rm -rf dir/*`。
2.  脚本中变量要保护：`rm -rf -- "${dir:?}"/*`，变量为空时直接报错，见
    [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)。
3.  重要环境把 `rm` 换成可恢复方案，如 `trash-cli`（`trash-put file`，进回收站）。
4.  删除"正在被进程打开"的文件，空间不会立即释放，见 [lsof](0252_Tools_Process_lsof.md)。
5.  不要依赖 `--preserve-root` 以外的保护；`rm -rf /` 在 GNU 默认被拒绝，但 `rm -rf /*`
    不会。

## mkdir：创建目录

``` bash
mkdir dir                   # 创建
mkdir -p a/b/c              # 递归创建，已存在不报错
mkdir -m 700 secret         # 同时设置权限
mkdir proj/{src,docs,test}  # 花括号展开批量创建
mktemp -d                   # 创建唯一的临时目录，推荐用于脚本
```

权限由 `umask` 决定，见 [权限](0184_Linux_Permission.md)。

## 流程对比

``` mermaid
flowchart LR
    subgraph 同一文件系统
      A[mv] --> B[仅改目录项 瞬间]
    end
    subgraph 跨文件系统
      C[mv] --> D[复制数据] --> E[删除源]
    end
    F[cp] --> G[读取源并写入新文件]
    H[rm] --> I[解除目录项 引用计数为 0 才释放空间]
```

图中：

  - `mv` 在同一文件系统内几乎不耗时；跨文件系统会表现为 cp + rm，中断时可能留下不完整的目标。
  - `rm` 只是移除文件名（链接）；当最后一个链接被删除且无进程打开时，数据块才被回收，见
    [ln](0033_Tools_File_ln.md)。

## 大量文件的处理

``` bash
rm *                              # 文件太多时：Argument list too long
find . -maxdepth 1 -type f -delete        # 更稳妥
find . -name '*.tmp' -print0 | xargs -0 rm -f
rsync -a --delete empty/ dir/     # 清空超大目录的快速办法
```

见
[find](0043_Tools_File_find.md)、[xargs](0022_Tools_xargs.md)、[rsync](0044_Tools_Remote_rsync.md)。

## 常见问题

1.  **`cp: omitting directory`**：复制目录需要 `-r`。
2.  **覆盖了不想覆盖的文件**：alias 为 `cp -i`，或养成 `-n` 习惯。
3.  **复制后权限、时间变了**：使用 `cp -a`。
4.  **`mv` 文件名含空格**：加引号，见 [通配符与引号](0210_Tools_Shell_Glob.md)。
5.  **误删后恢复**：立即停止写入，使用 `extundelete`/`photorec` 等，成功率不高，重要数据要做好
    [备份](0292_Linux_Backup_tar.md)。

## 相关文章

  - [ls](0023_Tools_File_ls.md)、[ln](0033_Tools_File_ln.md)
  - [文件工具总览](0077_Tools_File.md)
  - [路径](0200_Linux_Path.md)
