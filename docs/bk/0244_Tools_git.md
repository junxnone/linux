-----

| Title     | Tools git                                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:28Z`                               |
| Updated @ | `2026-11-29T16:28:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/244) |

-----

# git

Git 是分布式版本控制系统：记录文件每一次修改的历史，支持分支、合并和多人协作。Linux 内核本身就是 Git
的诞生原因。无论写代码、写文档还是管理配置，都值得掌握。

## 三个区域

``` mermaid
flowchart LR
    W[工作区 working tree] -->|"git add"| S[暂存区 index]
    S -->|"git commit"| L[本地仓库 .git]
    L -->|"git push"| R[远程仓库 origin]
    R -->|"git fetch / pull"| L
    L -->|"git checkout / restore"| W
```

图中：

  - 工作区是你看到并编辑的文件；暂存区记录"下一次提交要包含的内容"；本地仓库保存全部历史；远程仓库用于共享。
  - `add` 选择变更进入暂存区，`commit` 把暂存区快照存入历史，`push`/`pull` 与远程同步。
  - 关键结论：Git 提交是"快照"，不是差异；暂存区让你可以精确挑选每次提交的内容。

## 初始配置

``` bash
git config --global user.name  "Alice"
git config --global user.email "alice@example.com"
git config --global core.editor nano          # 或 vim
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global alias.st status
git config --list --show-origin
```

## 常用命令

``` bash
git init                         # 在当前目录创建仓库
git clone https://host/repo.git  # 克隆
git status                       # 状态
git add file                     # 暂存
git add -p                       # 交互选择改动片段
git commit -m "message"          # 提交
git commit --amend               # 修改上一次提交
git log --oneline --graph --decorate --all   # 简洁的历史图
git diff                         # 工作区 vs 暂存区
git diff --staged                # 暂存区 vs 最新提交
git show <commit>                # 查看某次提交
git blame file                   # 每一行是谁何时修改的
```

## 分支与合并

``` bash
git branch                       # 列出分支
git switch -c feature            # 创建并切换分支（旧写法 git checkout -b）
git switch main
git merge feature                # 把 feature 合并到当前分支
git rebase main                  # 把当前分支变基到 main 之上
git branch -d feature            # 删除已合并的分支
```

merge 与 rebase 的区别：

| 方式     | 历史形态                | 适用          |
| ------ | ------------------- | ----------- |
| merge  | 保留分支的真实历史，产生合并提交    | 公共分支、合并功能分支 |
| rebase | 把提交"重放"到新基点，历史是一条直线 | 整理本地未推送的提交  |

**不要对已经推送、别人在使用的分支做 rebase 或强制推送。**

## 远程协作

``` bash
git remote -v
git remote add origin git@github.com:user/repo.git
git fetch                        # 获取远程更新，不合并
git pull                         # fetch + merge（或 rebase）
git push -u origin main          # 推送并建立跟踪关系
git push origin --delete old-branch
```

使用 SSH 认证需要配置密钥，见 [ssh 密钥](0188_Tools_Remote_ssh_Key.md)、[ssh
config](0235_Tools_Remote_ssh_Config.md)。

## 撤销与恢复

| 想做的事           | 命令                                    |
| -------------- | ------------------------------------- |
| 丢弃工作区修改        | `git restore file`                    |
| 取消暂存           | `git restore --staged file`           |
| 撤销最近一次提交，保留改动  | `git reset --soft HEAD~1`             |
| 撤销提交并丢弃改动（危险）  | `git reset --hard HEAD~1`             |
| 用新提交反转某次提交（安全） | `git revert <commit>`                 |
| 找回"丢失"的提交      | `git reflog` 然后 `git checkout <hash>` |
| 临时保存修改         | `git stash`、`git stash pop`           |

## 解决合并冲突

冲突时文件中出现：

``` text
<<<<<<< HEAD
当前分支的内容
=======
被合并分支的内容
>>>>>>> feature
```

步骤：编辑文件，保留需要的内容并删除标记 → `git add file` → `git commit`（rebase 时用 `git
rebase --continue`）。可用 `git mergetool`（配合
[meld](0004_Tools_TextCompare_meld.md)）辅助。

## .gitignore

``` text
*.o
build/
.venv/
*.log
.env
```

忽略不需要版本管理的文件（编译产物、依赖、密钥）。已被跟踪的文件需先 `git rm --cached file`。

## 补丁与内核工作流

``` bash
git diff > a.patch                        # 生成补丁
git format-patch -3                       # 把最近 3 个提交各生成一个补丁文件
git apply --check a.patch && git apply a.patch
git am *.patch                            # 应用邮件格式补丁并保留作者信息
```

底层原理见 [diff 与 patch](0231_Tools_Text_diff.md)，内核提交流程见 [git
与补丁](0467_Driver_Dev_Patch.md)。

## 常见问题

1.  **`Permission denied (publickey)`**：SSH 密钥未配置或未加载到 agent。
2.  **误提交了密码**：立即轮换密钥；清理历史需 `git filter-repo`，远程已推送的内容视为泄露。
3.  **`detached HEAD`**：检出了某个提交而非分支，`git switch -c new-branch` 保存工作。
4.  **大文件导致仓库庞大**：使用 Git LFS，不要提交二进制产物。
5.  **中文文件名显示为转义**：`git config --global core.quotepath false`。
6.  **行尾符问题**：`git config --global core.autocrlf input`（Linux/macOS）。

## 相关文章

  - [diff 与 patch](0231_Tools_Text_diff.md)
  - [ssh 密钥](0188_Tools_Remote_ssh_Key.md)
  - [gcc 与 make](0242_Tools_gcc.md)
