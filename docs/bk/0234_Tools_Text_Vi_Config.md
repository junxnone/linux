-----

| Title     | Tools Text Vi Config                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:07Z`                               |
| Updated @ | `2026-11-29T16:23:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/234) |

-----

# Vim 配置

Vim 的所有个性化设置都写在配置文件 `~/.vimrc` 里。合理的基础配置能让 Vim
立刻变得顺手。本文给出一份够用的最小配置，并解释各项含义。插件和使用场景见
[Vi Plugins](0017_Tools_Text_Vi_Plugins.md)、[Vi
UseCase](0018_Tools_Text_Vi_UseCase.md)，基础操作见
[Vi](0039_Tools_Text_Vi.md)。

## 配置文件位置

| 文件                        | 作用             |
| ------------------------- | -------------- |
| `~/.vimrc`                | 用户配置（Vim）      |
| `~/.config/nvim/init.vim` | Neovim 的配置     |
| `/etc/vim/vimrc`          | 系统全局配置         |
| `~/.vim/`                 | 插件、颜色方案、语法文件目录 |

修改后重启 Vim，或在 Vim 内执行 `:source ~/.vimrc`。

## 一份推荐的基础配置

``` vim
" ---------- 基本 ----------
set nocompatible              " 不兼容旧 vi，启用 Vim 全部功能
syntax on                     " 语法高亮
filetype plugin indent on     " 按文件类型加载插件和缩进规则
set encoding=utf-8
set fileencodings=utf-8,gbk,latin1

" ---------- 显示 ----------
set number                    " 显示行号
set relativenumber            " 相对行号，方便 5j 这种移动
set cursorline                " 高亮当前行
set ruler                     " 显示光标位置
set showcmd                   " 显示未完成的命令
set laststatus=2              " 总是显示状态栏
set wildmenu                  " 命令行补全菜单
set scrolloff=5               " 光标上下保留 5 行

" ---------- 缩进 ----------
set tabstop=4                 " Tab 显示为 4 列
set shiftwidth=4              " 自动缩进 4 列
set expandtab                 " Tab 转为空格
set autoindent
set smartindent

" ---------- 搜索 ----------
set hlsearch                  " 高亮搜索结果
set incsearch                 " 边输入边搜索
set ignorecase                " 搜索忽略大小写
set smartcase                 " 但如果含大写字母则区分

" ---------- 其他 ----------
set mouse=a                   " 启用鼠标
set clipboard=unnamedplus     " 与系统剪贴板共享（需要 +clipboard 支持）
set hidden                    " 允许切换缓冲区时不保存
set backspace=indent,eol,start
set undofile                  " 持久化撤销历史
set nobackup noswapfile       " 不生成备份与交换文件（按需）
```

## 说明

| 设置                                     | 作用                  | 备注                                                  |
| -------------------------------------- | ------------------- | --------------------------------------------------- |
| `tabstop` / `shiftwidth` / `expandtab` | 控制 Tab 的宽度与是否转为空格   | 三个常一起设置；Makefile 必须保留真实 Tab                         |
| `ignorecase` + `smartcase`             | 搜索默认忽略大小写，输入大写则精确匹配 | 两者需同时设置                                             |
| `hlsearch`                             | 搜索后一直高亮             | 用 `:noh` 取消高亮                                       |
| `clipboard=unnamedplus`                | `y`/`p` 使用系统剪贴板     | 先 `vim --version \| grep clipboard` 确认 `+clipboard` |
| `undofile`                             | 关闭后仍可撤销             | 撤销文件存放 `~/.vim/undo`                                |

## 快捷键映射

``` vim
let mapleader = " "                       " 设置前缀键为空格
nnoremap <leader>w :w<CR>                 " 空格+w 保存
nnoremap <leader>q :q<CR>
nnoremap <leader>h :nohlsearch<CR>        " 清除搜索高亮
nnoremap <C-h> <C-w>h                     " Ctrl+h/j/k/l 切换分屏
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l
inoremap jk <Esc>                         " 插入模式下 jk 退出
```

映射命令的前缀含义：`n` 普通模式、`i` 插入模式、`v` 可视模式；`nore` 表示非递归，**推荐始终使用 `noremap`
系列**。

## 按文件类型设置

``` vim
autocmd FileType python setlocal tabstop=4 shiftwidth=4 expandtab
autocmd FileType yaml,json setlocal tabstop=2 shiftwidth=2 expandtab
autocmd FileType make setlocal noexpandtab
autocmd BufWritePre * :%s/\s\+$//e       " 保存时去掉行尾空白
```

## 配置加载与组织

``` mermaid
flowchart TD
    A[启动 Vim] --> B["读取 /etc/vim/vimrc"]
    B --> C["读取 ~/.vimrc"]
    C --> D["加载 ~/.vim/plugin/ 与插件管理器安装的插件"]
    D --> E["按文件类型加载 ftplugin 与 syntax"]
    E --> F[进入编辑]
```

图中：

  - 先系统级、后用户级，后面的设置覆盖前面的。
  - 插件在 vimrc 之后加载，因此插件的设置通常写在插件加载语句之后或使用 `autocmd VimEnter`。
  - 配置过多时可以拆成多个文件，用 `source ~/.vim/mappings.vim` 引入。

## 插件管理（简介）

推荐 vim-plug：

``` vim
call plug#begin('~/.vim/plugged')
Plug 'preservim/nerdtree'
Plug 'junegunn/fzf', { 'do': { -> fzf#install() } }
call plug#end()
```

在 Vim 中执行 `:PlugInstall` 安装。更多插件介绍见 [Vi
Plugins](0017_Tools_Text_Vi_Plugins.md)。

## 常见问题

1.  **配置不生效**：检查文件名是否为 `~/.vimrc`、是否有语法错误（启动时会提示行号），运行 `:scriptnames`
    查看已加载的脚本。
2.  **剪贴板复制无效**：安装 `vim-gtk3` 或 `vim-gnome`（带 `+clipboard`）。
3.  **颜色显示不对**：`set termguicolors` 并确认终端支持真彩色，或 `set background=dark`。
4.  **`sudo vim` 没有读到个人配置**：root 使用的是 `/root/.vimrc`，可用 `sudoedit` 或
    `sudo -E vim`，见 [sudo 与 sudoers](0204_Tools_OS_sudo.md)。
5.  **想用更轻量的编辑器**：[nano](0233_Tools_Text_nano.md)。

## 相关文章

  - [Vi](0039_Tools_Text_Vi.md)
  - [Vi UseCase](0018_Tools_Text_Vi_UseCase.md)
  - [Vi Plugins](0017_Tools_Text_Vi_Plugins.md)
