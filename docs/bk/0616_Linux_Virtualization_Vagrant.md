-----

| Title     | Linux Virtualization Vagrant                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:17Z`                               |
| Updated @ | `2026-12-06T03:18:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/616) |

-----

# Vagrant

**Vagrant** 用一份 `Vagrantfile` 描述并**一键创建、复现开发用虚拟机**：自动下载
box（镜像）、配置网络与共享目录、运行 provision 脚本。背后是
VirtualBox、libvirt（KVM）、VMware 等 provider。让"我这儿能跑"变成"大家环境一致"。

## 基本使用

``` bash
sudo apt install vagrant virtualbox          # 或 vagrant-libvirt 使用 KVM
mkdir demo && cd demo
vagrant init ubuntu/jammy64                  # 生成 Vagrantfile
vagrant up                                   # 创建并启动
vagrant ssh                                  # 登录
vagrant status ; vagrant global-status
vagrant halt                                 # 关机
vagrant suspend / resume
vagrant provision                            # 重新运行 provision
vagrant reload --provision
vagrant destroy -f                           # 删除
vagrant box list ; vagrant box add generic/rocky9 ; vagrant box update
vagrant snapshot save s1 ; vagrant snapshot restore s1
```

## Vagrantfile 示例

``` ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "web01"
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.synced_folder "./src", "/srv/app"
  config.vm.provider "virtualbox" do |vb|
    vb.cpus = 2
    vb.memory = 2048
  end
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update && apt-get install -y nginx
    systemctl enable --now nginx
  SHELL
  config.vm.provision "ansible" do |a|
    a.playbook = "site.yml"
  end
end
```

## 多机器环境

``` ruby
(1..3).each do |i|
  config.vm.define "node#{i}" do |n|
    n.vm.hostname = "node#{i}"
    n.vm.network "private_network", ip: "192.168.56.1#{i}"
  end
end
```

## 工作流程

``` mermaid
flowchart LR
    A["Vagrantfile"] --> B["vagrant up"]
    B --> C["下载 box 基础镜像 缓存"]
    C --> D["provider 创建虚拟机 配置 CPU 内存 网络"]
    D --> E["provisioner 安装软件 Shell Ansible"]
    E --> F["通过 ssh 与共享目录开发"]
```

图中：`box` 是预制的基础镜像，provider 创建 VM，provisioner 自动化配置，所以整套环境可由 Vagrantfile
完全复现。

## 与容器的对比

| 场景                     | Vagrant 虚拟机 | Docker/容器                                     |
| ---------------------- | ----------- | --------------------------------------------- |
| 需要完整 OS / 内核 / systemd | ✓           | 有限，见 [LXC 与 LXD](0615_Linux_Container_LXC.md) |
| 测试内核、驱动、网络拓扑           | ✓           | 否                                             |
| 启动速度与资源占用              | 慢、重         | 快、轻                                           |
| 学习集群、Ansible           | ✓           | 视情况                                           |

## 注意

  - VirtualBox 与 KVM 不能同时使用硬件虚拟化（两者互斥），见 [KVM 与
    QEMU](0298_Linux_Virtualization_KVM.md)、[libvirt](0299_Linux_Virtualization_libvirt.md)。
  - 许可证变化后 HashiCorp 产品为 BUSL，也可用社区 fork（Terraform 的 OpenTofu）。
  - box 来源：Vagrant Cloud，注意信任来源。

## Reference

  - [Vagrant 文档](https://developer.hashicorp.com/vagrant/docs)
