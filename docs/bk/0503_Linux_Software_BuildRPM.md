-----

| Title     | Linux Software BuildRPM                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:29Z`                               |
| Updated @ | `2026-12-06T02:51:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/503) |

-----

# 构建 rpm 包

rpm 包由 **spec 文件**驱动构建，适用于 RHEL、Fedora、openSUSE 系发行版。构建后用 `rpm`/`dnf`
安装，见 [yum 与 dnf](0207_Tools_OS_yum_dnf.md)。

## 准备环境

``` bash
sudo dnf install rpm-build rpmdevtools
rpmdev-setuptree          # 创建 ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
```

## 目录

| 目录        | 内容         |
| --------- | ---------- |
| `SOURCES` | 源码压缩包、补丁   |
| `SPECS`   | spec 文件    |
| `BUILD`   | 构建临时目录     |
| `RPMS`    | 生成的二进制 rpm |
| `SRPMS`   | 源码 rpm     |

## spec 文件

``` spec
Name:     hello
Version:  1.0
Release:  1%{?dist}
Summary:  Hello demo
License:  MIT
Source0:  %{name}-%{version}.tar.gz
BuildRequires: gcc make
Requires: bash

%description
A demo package.

%prep
%setup -q

%build
make %{?_smp_mflags}

%install
make install DESTDIR=%{buildroot} PREFIX=/usr

%files
/usr/bin/hello

%changelog
* Mon Dec 01 2025 You <you@example.com> - 1.0-1
- Initial package
```

## 构建阶段

``` mermaid
flowchart LR
    A["%prep 解压 打补丁"] --> B["%build 编译"]
    B --> C["%install 安装到 buildroot"]
    C --> D["%files 收集文件"]
    D --> E["生成 rpm srpm"]
```

图中：每个 `%` 段对应 spec 里的一节，`%install` 把文件放入临时根 `buildroot`，`%files`
声明哪些文件进包。

``` bash
spectool -g -R hello.spec          # 下载 Source
rpmbuild -ba hello.spec            # 同时构建二进制与源码包
rpmlint ~/rpmbuild/RPMS/x86_64/hello-1.0-1.x86_64.rpm
rpm -qpl hello-1.0-1.x86_64.rpm    # 查看文件
rpm -qpi hello-1.0-1.x86_64.rpm    # 查看信息
sudo dnf install ./hello-1.0-1.x86_64.rpm
```

## 干净构建

使用 `mock -r rocky-9-x86_64 hello-1.0-1.src.rpm` 在隔离 chroot
中构建，保证依赖声明完整。Debian 系打包见 [构建 deb
包](0502_Linux_Software_BuildDeb.md)。

## Reference

  - [RPM Packaging Guide](https://rpm-packaging-guide.github.io/)
