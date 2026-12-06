-----

| Title     | Linux Cloud Jenkins                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:48Z`                               |
| Updated @ | `2026-12-06T04:55:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/899) |

-----

# Jenkins

**Jenkins** 是最老牌的开源**自动化服务器/CI 引擎**：**插件生态极其丰富（1800+）**，支持 **Pipeline as
Code（Jenkinsfile）**、**主从（controller/agent）分布式构建**、自托管、高度可定制。适合企业内网、复杂流水线与遗留系统。

## 架构

``` mermaid
flowchart TD
    U["开发者 提交 Git webhook"] --> C["Jenkins Controller 调度 UI 配置 凭据 插件 队列"]
    C --> A1["Agent 1 Linux 节点 SSH 或 JNLP 或 K8s Pod"]
    C --> A2["Agent 2 Windows macOS"]
    C --> A3["K8s 动态 Agent 每次构建 一个 Pod"]
    A1 --> R["构建 测试 镜像 部署 产物"]
```

图中：Controller 负责调度与管理，**构建在 Agent 上执行**；生产实践是 **Controller
不跑构建**，用\*\*动态 Agent（K8s Pod / 云实例）\*\*弹性扩缩。

## Jenkinsfile（声明式）

``` groovy
pipeline {
  agent { kubernetes { yaml '''
    apiVersion: v1
    kind: Pod
    spec:
      containers:
      - { name: maven, image: maven:3.9-eclipse-temurin-21, command: [cat], tty: true }
      - { name: kaniko, image: gcr.io/kaniko-project/executor:debug, command: [sleep], args: [infinity] }
    ''' } }
  options { timeout(time: 30, unit: 'MINUTES'); buildDiscarder(logRotator(numToKeepStr: '20')); disableConcurrentBuilds() }
  environment { REG = 'harbor.example.com/proj' }
  stages {
    stage('Build')  { steps { container('maven') { sh 'mvn -B -DskipTests package' } } }
    stage('Test')   { steps { container('maven') { sh 'mvn -B test' } } post { always { junit '**/target/surefire-reports/*.xml' } } }
    stage('Image')  { when { branch 'main' } steps { container('kaniko') { sh '/kaniko/executor --context . --destination $REG/app:$GIT_COMMIT' } } }
    stage('Deploy') { when { branch 'main' } input { message 'Deploy to prod?' } steps { sh 'argocd app set web --kustomize-image $REG/app:$GIT_COMMIT' } }
  }
  post { failure { mail to: 'ops@example.com', subject: "Failed: ${env.JOB_NAME}", body: "${env.BUILD_URL}" } }
}
```

| 概念                              | 说明                                                   |
| ------------------------------- | ---------------------------------------------------- |
| Declarative / Scripted Pipeline | 声明式（结构化，推荐）/ Groovy 脚本（灵活）                           |
| Multibranch Pipeline            | 为每个分支/PR 自动建流水线（读取分支里的 Jenkinsfile）                  |
| Shared Library                  | 公共 Groovy 库复用                                        |
| Credentials                     | 凭据存储，`withCredentials` 注入，日志自动掩码                     |
| Plugins                         | Git、Kubernetes、Blue Ocean、Pipeline、SonarQube、Docker… |
| JCasC（Configuration as Code）    | YAML 描述 Jenkins 配置，可重现                               |

## 部署

``` bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk17
helm repo add jenkins https://charts.jenkins.io ; helm install jenkins jenkins/jenkins -n ci --create-namespace
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

## 运维与安全

| 项目 | 建议                                                                                                                                   |
| -- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 备份 | `JENKINS_HOME`（jobs、config、credentials）；用 JCasC + 配置仓库，数据备份见 [3-2-1 备份策略](0609_Linux_Backup_321Rule.md)                              |
| 升级 | 插件与核心定期更新（**历史上插件漏洞很多**），固定版本，测试后升级                                                                                                  |
| 安全 | 开启认证与矩阵授权/RBAC、**禁用匿名**、CSRF、**脚本沙箱**（Script Approval）、Agent→Controller 访问控制、HTTPS 反向代理，见 [Nginx 反向代理](0584_Tools_Networks_Nginx.md) |
| 凭据 | 用 Vault/外部凭据；最小权限                                                                                                                    |
| 性能 | Controller 执行器数设为 0，构建全在 Agent；清理旧构建；监控（Prometheus 插件）                                                                               |
| 弹性 | Kubernetes/云 Agent 池                                                                                                                 |

## 与其它 CI 对比

| 项目   | Jenkins             | [GitHub Actions](0898_Linux_Cloud_GHActions.md) | GitLab CI |
| ---- | ------------------- | ----------------------------------------------- | --------- |
| 托管   | **自托管**             | 云托管（可自托管 runner）                                | 自托管/云     |
| 配置   | Jenkinsfile（Groovy） | YAML                                            | YAML      |
| 生态   | **插件最丰富**           | Action 市场                                       | 内置全流程     |
| 运维成本 | 高（要维护实例/插件）         | 低                                               | 中         |
| 灵活性  | 极高                  | 高                                               | 高         |

## 常见问题

| 现象                               | 原因                                                       |
| -------------------------------- | -------------------------------------------------------- |
| 构建排队                             | Agent 不足、标签不匹配，增加动态 Agent                                |
| `Cannot run program ... error=2` | Agent 缺工具（在容器中使用工具镜像）                                    |
| 磁盘满                              | `workspace`/旧构建/Docker 镜像堆积，清理策略                         |
| 插件冲突/重启后崩溃                       | 升级前备份，排查 `jenkins.log`                                   |
| 流水线脚本沙箱拒绝                        | 在 Script Approval 批准或改写                                  |
| 与 K8s 部署                         | 推荐只构建镜像，部署交给 [GitOps ArgoCD](0897_Linux_Cloud_GitOps.md) |

## Reference

  - [Jenkins 文档](https://www.jenkins.io/doc/)
