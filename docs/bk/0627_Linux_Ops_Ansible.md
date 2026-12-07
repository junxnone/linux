-----

| Title     | Linux Ops Ansible                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:34Z`                               |
| Updated @ | `2026-12-07T03:56:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/627) |

-----

# Ansible

**Ansible** 是**无代理（agentless）**的配置管理与自动化工具：通过 SSH 连接目标主机，按 **YAML
Playbook** 声明期望状态并**幂等**地执行。适合批量部署、配置、滚动升级。

## 基本概念

| 概念              | 说明                                      |
| --------------- | --------------------------------------- |
| Inventory       | 主机清单与分组                                 |
| Module          | 执行单元（`apt`、`copy`、`service`、`template`） |
| Task            | 调用一个模块                                  |
| Play / Playbook | 针对一组主机的任务序列 / YAML 文件                   |
| Role            | 可复用的目录结构（tasks、templates、vars、handlers） |
| Handler         | 配置变化时才触发（如重启服务）                         |
| 幂等              | 重复运行结果相同，已满足状态则不再变更                     |

## 快速开始

``` bash
pip install ansible          # 或 sudo apt install ansible
```

``` ini
# inventory.ini
[web]
web01 ansible_host=10.0.0.11
web02 ansible_host=10.0.0.12
[db]
db01 ansible_host=10.0.0.21
[all:vars]
ansible_user=ops
```

``` bash
ansible all -i inventory.ini -m ping
ansible web -i inventory.ini -m shell -a 'uptime'
ansible web -b -m apt -a 'name=nginx state=present'      # -b 提权
```

## Playbook

``` yaml
# site.yml
- hosts: web
  become: true
  vars:
    http_port: 8080
  tasks:
    - name: 安装 nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
    - name: 部署配置
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        validate: nginx -t -c %s
      notify: reload nginx
    - name: 确保服务运行
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
  handlers:
    - name: reload nginx
      ansible.builtin.service: { name: nginx, state: reloaded }
```

``` bash
ansible-playbook -i inventory.ini site.yml --check --diff      # 预演
ansible-playbook -i inventory.ini site.yml -l web01 -t config  # 限定主机/标签
ansible-playbook site.yml -e http_port=9090 -vvv
ansible-vault encrypt secrets.yml                              # 加密敏感变量
ansible-galaxy install geerlingguy.docker                      # 使用社区 Role
```

## 工作流程

``` mermaid
flowchart LR
    A["控制节点 ansible-playbook"] -->|SSH 并行 forks| B["目标主机"]
    B --> C["临时上传模块 Python 执行"]
    C --> D["返回 ok changed failed JSON"]
    D --> A
```

图中：无需在目标上安装 agent，只要有 SSH 和 Python；Ansible 把模块临时传到目标执行后清理，并汇报每个任务是否发生变更。

## 最佳实践

  - 优先使用**专用模块**而非 `shell`/`command`（幂等、可预演）。
  - 用 Role 组织，变量放 `group_vars/`、`host_vars/`，敏感值用 vault。
  - 总是先 `--check --diff`；用 `serial:` 控制滚动升级批次。
  - 对接 SSH 密钥认证，见 [ssh 密钥与免密登录](0188_Tools_Remote_ssh_Key.md)；批量命令也可参考
    [并行执行 parallel](0518_Tools_Shell_Script_Parallel.md)。
  - 与云资源创建配合：[Terraform](0628_Linux_Ops_Terraform.md) 创建，Ansible 配置。

## 对比

见 [配置管理工具对比](0629_Linux_Ops_ConfigMgmtCompare.md)。

## Reference

  - [Ansible 文档](https://docs.ansible.com/)
