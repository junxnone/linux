-----

| Title     | Linux Ops Terraform                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:41Z`                               |
| Updated @ | `2026-12-06T03:19:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/628) |

-----

# Terraform

**Terraform** 是\*\*基础设施即代码（IaC）\*\*工具：用 HCL 声明云资源（虚拟机、网络、数据库、DNS），`plan`
预览变更，`apply` 创建/修改，状态保存在 **state** 文件中。支持数百个
Provider（AWS、Azure、阿里云、Kubernetes、GitHub）。社区开源分支为
**OpenTofu**。

## 示例

``` hcl
# main.tf
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket = "my-tfstate"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
    dynamodb_table = "tf-lock"
  }
}

provider "aws" { region = var.region }

variable "region"        { default = "us-east-1" }
variable "instance_type" { default = "t3.micro" }

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  tags = { Name = "web" }
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter { name = "name" values = ["ubuntu/images/hvm-ssd/ubuntu-*-24.04-amd64-server-*"] }
}

output "ip" { value = aws_instance.web.public_ip }
```

## 工作流

``` bash
terraform init                 # 下载 Provider、初始化后端
terraform fmt ; terraform validate
terraform plan -out tfplan     # 预览变更
terraform apply tfplan
terraform output
terraform state list ; terraform state show aws_instance.web
terraform destroy
terraform import aws_instance.web i-0abc          # 导入已有资源
```

``` mermaid
flowchart LR
    A["HCL 配置 期望状态"] --> B["terraform plan"]
    C["state 当前状态"] --> B
    B --> D["差异 将创建 修改 销毁"]
    D --> E["terraform apply 调用 Provider API"]
    E --> C
```

图中：Terraform 对比"配置"与"state"得出差异，再通过 Provider 调用云 API 执行；state 记录资源 ID
与属性，是它知道"管了什么"的依据。

## 要点

| 主题    | 建议                                                                  |
| ----- | ------------------------------------------------------------------- |
| State | **远程后端 + 锁**（S3+DynamoDB、GitLab、Terraform Cloud），不要提交到 Git，里面可能含敏感值 |
| 模块    | `module` 复用，版本固定                                                    |
| 多环境   | workspaces 或目录分离（dev/stage/prod）                                    |
| 变量与密钥 | `*.tfvars`，敏感值用环境变量/Vault，标记 `sensitive = true`                     |
| 漂移    | `terraform plan` 检测手工改动；`-refresh-only`                             |
| 依赖    | 隐式（引用属性）与 `depends_on`                                              |
| 安全    | `tfsec`、`checkov` 扫描                                                |

## 与 Ansible 分工

| 工具        | 擅长                                                                      |
| --------- | ----------------------------------------------------------------------- |
| Terraform | **创建基础设施**：网络、VM、数据库（声明式、有 state）                                       |
| Ansible   | **配置机器内部**：安装软件、改配置（过程式、无 state），见 [Ansible](0627_Linux_Ops_Ansible.md) |

## Reference

  - [Terraform 文档](https://developer.hashicorp.com/terraform/docs)
  - [OpenTofu](https://opentofu.org/)
