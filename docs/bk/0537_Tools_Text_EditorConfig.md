-----

| Title     | Tools Text EditorConfig                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:08Z`                               |
| Updated @ | `2026-12-06T03:01:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/537) |

-----

# EditorConfig

EditorConfig 通过项目根目录的 `.editorconfig`
文件，让**不同编辑器和不同成员**使用统一的缩进、换行符、编码等基础风格，减少"空格
vs Tab"和"CRLF vs LF"导致的无意义 diff。VS Code、Vim、Emacs、JetBrains 等都支持（部分需插件）。

## 文件示例

``` ini
# .editorconfig
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4

[*.{yml,yaml,json,js,ts}]
indent_size = 2

[Makefile]
indent_style = tab

[*.md]
trim_trailing_whitespace = false

[*.{bat,cmd}]
end_of_line = crlf
```

## 属性

| 属性                         | 取值                   | 含义        |
| -------------------------- | -------------------- | --------- |
| `root`                     | true                 | 停止向上级目录查找 |
| `indent_style`             | `space` / `tab`      | 缩进方式      |
| `indent_size`              | 数字 / `tab`           | 缩进宽度      |
| `tab_width`                | 数字                   | Tab 显示宽度  |
| `end_of_line`              | `lf` / `crlf` / `cr` | 换行符       |
| `charset`                  | `utf-8` 等            | 编码        |
| `trim_trailing_whitespace` | true/false           | 去行尾空白     |
| `insert_final_newline`     | true/false           | 文件末尾换行    |
| `max_line_length`          | 数字                   | 建议最大行宽    |

## 匹配规则

``` mermaid
flowchart TD
    A["编辑 src/app/main.py"] --> B["向上查找 .editorconfig 目录 src/app src 项目根"]
    B --> C["遇到 root=true 停止"]
    C --> D["从远到近依次应用 近的覆盖远的"]
    D --> E["段落内 后写的覆盖先写的"]
```

图中：配置文件逐级向上收集，直到 `root = true`；离文件越近的优先；同文件内后面的段落覆盖前面的段。通配符
`*`、`**`、`{a,b}`、`[abc]` 与 glob 类似。

## 编辑器启用

| 编辑器       | 方式                                   |
| --------- | ------------------------------------ |
| VS Code   | 扩展 `EditorConfig for VS Code`        |
| Vim       | `editorconfig-vim` 插件，Neovim 0.9+ 内置 |
| Emacs     | `editorconfig-emacs`                 |
| JetBrains | 内置                                   |

## 与格式化工具配合

EditorConfig 只管**最基础的空白与编码**，不重排代码。语言级格式化交给
`clang-format`、`black`、`prettier`、`shfmt`，其中很多（`shfmt`、`prettier`）会读取
`.editorconfig`。CI 中可用 `editorconfig-checker` 校验：

``` bash
pip install editorconfig-checker
ec
```

脚本规范见 [脚本最佳实践与模板](0517_Tools_Shell_Script_Template.md)，Vim 配置见 [Vim
配置](0234_Tools_Text_Vi_Config.md)。

## Reference

  - [EditorConfig](https://editorconfig.org/)
