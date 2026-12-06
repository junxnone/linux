-----

| Title     | Linux Software Nix                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:15Z`                               |
| Updated @ | `2026-12-06T02:51:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/501) |

-----

# Nix 包管理

Nix 是一个**纯函数式**的包管理器：每个包放在 `/nix/store/<hash>-name`
中，哈希由所有输入（源码、依赖、构建脚本）决定。因此可以**多版本共存、原子升级、一键回滚**，构建可复现。NixOS
是完全由 Nix 声明式管理的发行版。

## 核心概念

| 概念              | 说明                     |
| --------------- | ---------------------- |
| Nix store       | 只读、哈希命名的包目录            |
| derivation      | 构建配方，描述如何得到一个 store 路径 |
| profile         | 用户当前启用包的符号链接集合，可有多代    |
| channel / flake | 包集合的来源与锁定方式            |
| Nix 语言          | 惰性、纯函数式的配置语言           |

## 原理

``` mermaid
flowchart LR
    A["源码 依赖 构建脚本"] --> B["计算输入哈希"]
    B --> C["/nix/store/hash-name"]
    C --> D["profile 符号链接 ~/.nix-profile/bin"]
    D --> E["回滚只需切换链接到上一代"]
```

图中：相同输入得到相同路径，所以不会出现"依赖地狱"；profile 只是指向 store 的链接，切换代即回滚。

## 安装与使用

``` bash
sh <(curl -L https://nixos.org/nix/install) --daemon
nix-env -iA nixpkgs.htop           # 传统方式安装
nix-env --list-generations
nix-env --rollback
nix-shell -p python3 jq            # 临时环境，退出即消失
nix-collect-garbage -d             # 清理未被引用的包
```

使用 flakes：

``` bash
nix run nixpkgs#cowsay -- hello
nix shell nixpkgs#ripgrep
nix develop                         # 进入项目的 flake.nix 开发环境
```

## 项目开发环境

``` nix
# shell.nix
{ pkgs ? import <nixpkgs> {} }:
pkgs.mkShell { packages = [ pkgs.python3 pkgs.nodejs ]; }
```

团队成员执行 `nix-shell` 就得到相同的工具版本，不污染系统。

## 适用与代价

  - 优点：可复现、可回滚、隔离依赖。
  - 代价：学习曲线陡，磁盘占用大，不遵循 FHS（`/usr/bin` 里没有东西），预编译二进制常需 `patchelf`。

## Reference

  - [Nix 官网](https://nixos.org/)
  - [Nix Pills](https://nixos.org/guides/nix-pills/)
