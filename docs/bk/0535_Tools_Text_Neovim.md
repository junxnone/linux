-----

| Title     | Tools Text Neovim                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:53Z`                               |
| Updated @ | `2026-12-06T03:00:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/535) |

-----

# Neovim

Neovim 是 Vim 的现代化分支：重构代码、内置 **LSP 与 Tree-sitter**、支持 **Lua**
配置与异步、可嵌入。键位与 Vim 完全兼容，所以
[Vi](0039_Tools_Text_Vi.md) 的技能可直接迁移。

## 安装

``` bash
sudo snap install nvim --classic        # 或 AppImage / 源码
nvim --version
```

## Lua 配置

配置位置：`~/.config/nvim/init.lua`。

``` lua
vim.g.mapleader = " "
local o = vim.opt
o.number = true
o.relativenumber = true
o.expandtab = true
o.shiftwidth = 2
o.ignorecase = true
o.smartcase = true
o.clipboard = "unnamedplus"
vim.keymap.set("n", "<leader>w", ":w<CR>")
vim.keymap.set("n", "<leader>e", vim.cmd.Ex)
```

## 插件管理

使用 lazy.nvim：

``` lua
-- ~/.config/nvim/init.lua（节选）
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
vim.opt.rtp:prepend(lazypath)
require("lazy").setup({
  { "nvim-treesitter/nvim-treesitter", build = ":TSUpdate" },
  { "neovim/nvim-lspconfig" },
  { "nvim-telescope/telescope.nvim", dependencies = { "nvim-lua/plenary.nvim" } },
  { "hrsh7th/nvim-cmp" },
})
```

| 插件类别 | 代表                                                                                                   |
| ---- | ---------------------------------------------------------------------------------------------------- |
| LSP  | nvim-lspconfig + mason.nvim                                                                          |
| 补全   | nvim-cmp                                                                                             |
| 语法高亮 | nvim-treesitter                                                                                      |
| 模糊搜索 | telescope.nvim（需要 [fzf 与 zoxide](0510_Tools_Shell_fzf.md) 与 [fd 与 ripgrep](0519_Tools_File_fdrg.md)） |
| 文件树  | nvim-tree / neo-tree                                                                                 |
| Git  | gitsigns、fugitive                                                                                    |

预置发行版：LazyVim、NvChad、AstroNvim，可以快速得到 IDE 般体验。

## 与 Vim 的差异

| 项目     | Vim         | Neovim              |
| ------ | ----------- | ------------------- |
| 配置语言   | Vimscript   | Lua（兼容 Vimscript）   |
| LSP    | 需插件         | 内置客户端               |
| 异步     | 有限          | 原生 job / libuv      |
| 终端     | `:terminal` | 更完善                 |
| 插件 API | 脚本          | RPC + Lua，可用任意语言写插件 |
| 默认值    | 保守          | 更友好                 |

## 架构

``` mermaid
flowchart LR
    A["前端 TUI 或 GUI 如 Neovide"] <-->|msgpack RPC| B["Neovim 核心"]
    B --> C["Lua 运行时 LuaJIT"]
    B --> D["LSP 客户端"]
    D --> E["语言服务器 clangd pyright"]
    B --> F["Tree-sitter 语法树"]
```

图中：核心与界面通过 RPC 解耦，因此可以有多种 GUI；LSP 与 Tree-sitter 提供语义补全和高亮。

## Reference

  - [Neovim 文档](https://neovim.io/doc/)
  - [Vi 插件](0017_Tools_Text_Vi_Plugins.md)
