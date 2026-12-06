-----

| Title     | Tools Text Emacs                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:46Z`                               |
| Updated @ | `2026-12-06T03:00:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/534) |

-----

# Emacs

Emacs 是可无限扩展的编辑器，核心是一个 **Emacs Lisp** 解释器，编辑器本身的功能大都是 Lisp
函数。它可以做代码编辑、邮件、Git（Magit）、笔记（Org mode）、终端等。和
[Vi](0039_Tools_Text_Vi.md) 并称"编辑器之争"。

## 基本概念

| 概念             | 说明                               |
| -------------- | -------------------------------- |
| buffer         | 内存中的文本，不一定对应文件                   |
| window / frame | 窗口（Emacs 内分屏） / 帧（操作系统窗口）        |
| minibuffer     | 底部命令输入区                          |
| mode           | major mode（语言）与 minor mode（附加功能） |
| `C-` / `M-`    | Ctrl / Alt（Meta）键                |
| `M-x`          | 执行任意命令                           |

## 常用快捷键

| 操作           | 键                                     |
| ------------ | ------------------------------------- |
| 打开 / 保存 / 退出 | `C-x C-f` / `C-x C-s` / `C-x C-c`     |
| 取消           | `C-g`                                 |
| 撤销           | `C-/`                                 |
| 移动           | `C-f C-b C-n C-p`，行首 `C-a` 行尾 `C-e`   |
| 剪切 / 复制 / 粘贴 | `C-w` / `M-w` / `C-y`                 |
| 标记区域         | `C-SPC`                               |
| 搜索           | `C-s` / `C-r`                         |
| 分屏           | `C-x 2` `C-x 3`，切换 `C-x o`，关闭 `C-x 0` |
| 切换缓冲区        | `C-x b`                               |
| 帮助           | `C-h k` 查键，`C-h f` 查函数，`C-h t` 教程     |

## 配置

``` elisp
;; ~/.emacs.d/init.el
(setq inhibit-startup-message t)
(menu-bar-mode -1) (tool-bar-mode -1)
(require 'package)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/") t)
(package-initialize)
(unless (package-installed-p 'use-package)
  (package-refresh-contents) (package-install 'use-package))
(use-package magit :ensure t)
(use-package which-key :ensure t :config (which-key-mode))
(global-display-line-numbers-mode 1)
```

## 常用扩展

  - **Magit**：最好的 Git 界面。
  - **Org mode**：大纲、待办、笔记、文学编程。
  - **LSP（eglot / lsp-mode）**：语言服务。
  - **Evil**：在 Emacs 里使用 Vim 键位。
  - 发行版：Doom Emacs、Spacemacs。

## 终端使用

``` bash
emacs -nw file              # 终端模式
emacsclient -t file         # 连接到 emacs --daemon，启动快
emacs --daemon
```

## 架构

``` mermaid
flowchart LR
    A["C 核心 显示 与 底层"] --> B["Emacs Lisp 解释器"]
    B --> C["内置功能 编辑 缓冲区"]
    B --> D["包 Magit Org LSP"]
    D --> E["用户 init.el 配置"]
```

图中：C 核心只提供最基础能力，其余由 Lisp 实现，因此用户可以改动和扩展任何行为。

## Reference

  - [GNU Emacs 手册](https://www.gnu.org/software/emacs/manual/)
