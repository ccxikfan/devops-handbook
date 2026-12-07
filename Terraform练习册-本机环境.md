# Terraform 练习册 · 基于你的本机环境

> 所有练习都跑在**你现在的这台 Mac + Docker Desktop 内置 K8s** 上，不需要云账号。
> 每题都有「目标 / 提示 / 验收 / 清理」四段，照着做就能自测。

---

## 目录

- [怎么读这份练习册（先看这个）](#怎么读这份练习册先看这个)
- [你的环境快照（2026-12-04 采集）](#你的环境快照2026-12-04-采集)
- [怎么用这本练习册](#怎么用这本练习册)
- **[第一档 · 语法与基本操作（6 题）](#第一档--语法与基本操作6-题)**
  - [练习 01 · 第一个容器](#练习-01--第一个容器)
  - [练习 02 · 把镜像 tag 变成参数](#练习-02--把镜像-tag-变成参数)
  - [练习 03 · 用 locals 统一命名](#练习-03--用-locals-统一命名)
  - [练习 04 · 输出访问地址](#练习-04--输出访问地址)
  - [练习 05 · for_each 起多个](#练习-05--for_each-起多个)
  - [练习 06 · count 的坑（对比实验）](#练习-06--count-的坑对比实验)
- **[第二档 · 资源关系与状态（9 题）](#第二档--资源关系与状态9-题)**
  - [练习 07 · 创建一个命名空间](#练习-07--创建一个命名空间)
  - [练习 08 · Deployment + Service](#练习-08--deployment--service)
  - [练习 09 · 改镜像触发滚动更新](#练习-09--改镜像触发滚动更新)
  - [练习 10 · 用 data 查已有资源](#练习-10--用-data-查已有资源)
  - [练习 11 · PVC + 挂载（重点）](#练习-11--pvc--挂载重点)
  - [练习 12 · prevent_destroy 保护 PVC](#练习-12--prevent_destroy-保护-pvc)
  - [练习 13 · terraform import 纳管已有资源](#练习-13--terraform-import-纳管已有资源)
  - [练习 14 · 制造漂移，观察 plan](#练习-14--制造漂移观察-plan)
  - [练习 15 · 手动改副本数，看 plan 怎么处理](#练习-15--手动改副本数看-plan-怎么处理)
- **[第三档 · 模块与多环境（5 题）](#第三档--模块与多环境5-题)**
  - [练习 16 · 把练习 08 拆成模块](#练习-16--把练习-08-拆成模块)
  - [练习 17 · 用同一个模块起两套环境](#练习-17--用同一个模块起两套环境)
  - [练习 18 · 用 tfvars 分离配置](#练习-18--用-tfvars-分离配置)
  - [练习 19 · workspace 隔离两套 state](#练习-19--workspace-隔离两套-state)
  - [练习 20 · 给模块写输出](#练习-20--给模块写输出)
- **[第四档 · 综合（5 题）](#第四档--综合5-题)**
  - [练习 21 · 完整的一套](#练习-21--完整的一套)
  - [练习 22 · 用 depends_on 控制顺序](#练习-22--用-depends_on-控制顺序)
  - [练习 23 · dynamic 块](#练习-23--dynamic-块)
  - [练习 24 · ignore_changes 配合 HPA](#练习-24--ignore_changes-配合-hpa)
  - [练习 25 · 整理成仓库](#练习-25--整理成仓库)
- **[附录 · 本机常用片段](#附录--本机常用片段)**
  - [最后一句](#最后一句)

---

## 怎么读这份练习册（先看这个）

**代码块前面的「语言标记」决定了这段东西放哪：**

| 标记 | 是什么 | 怎么用 |
|---|---|---|
| ` ```bash ` | **终端命令** | 直接粘到终端执行 |
| ` ```hcl ` | **Terraform 配置** | 写进 `.tf` 文件（如 `main.tf`），**不能敲进终端** |
| ` ```text ` | 目录结构 / 预期输出 | 对照看，不执行 |

**记法：`bash` 是「敲」的，`hcl` 是「写」的。**

### 最容易搞错的一处

看到这个：

```hcl
resource "docker_image" "nginx" {
  name = "nginx:1.27-alpine"
}
```

**这不能敲进终端**——会报 `command not found: resource`。

它要写进 `main.tf`：

```bash
cat > main.tf <<'EOF'
resource "docker_image" "nginx" {
  name = "nginx:1.27-alpine"
}
EOF

terraform init
terraform apply
```

> `cat > main.tf <<'EOF' ... EOF` 就是把中间内容写进 `main.tf`。
> 练习阶段用这个最快，不用开编辑器。

### 一句话记住

| 你写的 | 放哪 | 怎么跑 |
|---|---|---|
| `hcl` 块 | `*.tf` 文件 | `terraform plan` / `terraform apply` |
| `bash` 块 | 不落地 | 直接粘贴 |

**Terraform 不认文件名**——目录下所有 `.tf` 都会被读，但练习里统一用 `main.tf` / `variables.tf` / `outputs.tf`。

---

## 你的环境快照（2026-12-04 采集）

| 项 | 值 |
|---|---|
| Terraform | **v1.17.2**（darwin_arm64） |
| Docker | **29.9.2**（client / server 同版本） |
| kubectl | client **v1.32.7** ／ server **v1.36.1** |
| context | **docker-desktop** |
| 节点 | **desktop-control-plane**，Ready，control-plane |
| K8s 版本 | **v1.36.1** |
| 节点系统 | Debian GNU/Linux 13 (trixie)，kernel 7.0.14-linuxkit (arm64) |
| 容器运行时 | containerd **2.3.1** |
| 可分配资源 | **CPU 10 核 / 内存 ≈ 5.8 GiB / 最多 110 个 Pod** |
| StorageClass | **`standard`（默认）**、`hostpath`，都是 `rancher.io/local-path`，绑定模式 `WaitForFirstConsumer` |
| 已有命名空间 | default / kube-node-lease / kube-public / kube-system / local-path-storage / **tf-demo** |
| 已有工作负载 | `tf-demo/demo-app`：Deployment 3/3 + Service ClusterIP `10.96.76.217:80` |
| 已有镜像 | `alpine:latest`、**`demo-app:4`**、**`demo-app:5`**、`jenkins/jenkins:lts-jdk17`、`gitlab/gitlab-ce:latest`、`kindest/node:v1.36.1` 等 |

### 三条必须知道的本地约束

1. **内存只有 ≈5.8 GiB** —— 每个副本的 `requests.memory` 别超过 `256Mi`，副本别超过 3
2. **`standard` 是默认 StorageClass，且 `WaitForFirstConsumer`** —— PVC 只有在 Pod 被调度后才会绑定，所以**只建 PVC 不建 Pod，PVC 会一直 Pending**，这是正常的
3. **Docker 和 K8s 共享镜像** —— 本地 `docker build` 出来的镜像，K8s 用 `IfNotPresent` 能直接用，不用推仓库

---

## 怎么用这本练习册

```bash
# 所有练习放在这个目录下，一个练习一个子目录
mkdir -p ~/tf-lab && cd ~/tf-lab
```

**每题的固定流程：**

```bash
mkdir 01-hello-docker && cd 01-hello-docker
# 写 main.tf
terraform init
terraform plan
terraform apply
# 验收
terraform destroy      # ← 每题做完必须清
```

> ⚠️ **练习本身不难，难的是「不清理」。** 每题结束都 `destroy`，否则第二天你会忘了哪个还开着。

---

# 第一档 · 语法与基本操作（6 题）

## 练习 01 · 第一个容器

**目标**：用 `docker` provider 起一个 nginx，映射到本机 **8081** 端口。

**知识点**：`terraform` 块、`provider` 块、`resource`、`ports` 嵌套块

**提示**

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name         = "nginx:1.27-alpine"
  keep_locally = false
}

resource "docker_container" "web" {
  image = docker_image.nginx.image_id
  name  = "lab-01"
  ports {
    internal = 80
    external = 8081
  }
}
```

**验收**

```bash
docker ps | grep lab-01          # 有容器
curl -I http://127.0.0.1:8081    # 返回 200
```

**清理**：`terraform destroy`

---

## 练习 02 · 把镜像 tag 变成参数

**目标**：把 `nginx:1.27-alpine` 里写死的 tag 抽成变量，默认值 `1.27-alpine`。

**知识点**：`variable`、`type`、`default`、`var.xxx`、字符串插值

**提示**

```hcl
variable "image_tag" {
  description = "nginx 镜像 tag"
  type        = string
  default     = "1.27-alpine"
}

# 用的时候
name = "nginx:${var.image_tag}"
```

**验收**：`terraform plan` 里能看到 `nginx:1.27-alpine`；把默认值改成 `1.26-alpine` 再 plan，能看到变化。

**进阶**：试试用 `-var="image_tag=1.27"` 从命令行覆盖。

**清理**：`terraform destroy`

---

## 练习 03 · 用 locals 统一命名

**目标**：用 `locals` 生成 `lab-03-web`、`lab-03-net` 这样的统一前缀，避免每处手写。

**知识点**：`locals`、`local.xxx`、字符串插值

**提示**

```hcl
variable "project" {
  type    = string
  default = "lab03"
}

locals {
  prefix = "${var.project}-demo"
}

# 用
name = "${local.prefix}-web"
```

**验收**：`terraform apply` 后 `docker ps` 里容器名是 `lab03-demo-web`。

**清理**：`terraform destroy`

---

## 练习 04 · 输出访问地址

**目标**：用 `output` 输出容器的 IP 和一条可以直接复制的 curl 命令。

**知识点**：`output`、`value`、`description`、`docker_container.xxx.network_data`

**提示**

```hcl
output "container_ip" {
  value = docker_container.web.network_data[0].ip_address
}

output "curl_cmd" {
  value = "curl -I http://127.0.0.1:8081"
}
```

**验收**：`terraform apply` 结束后终端直接打印出这两个值；`terraform output` 也能查到。

**清理**：`terraform destroy`

---

## 练习 05 · for_each 起多个

**目标**：一次起 3 个容器，名字分别是 `web-a` / `web-b` / `web-c`，端口 8081 / 8082 / 8083。

**知识点**：`for_each`、`toset`、`each.key`、`each.value`

**提示**

```hcl
locals {
  ports = {
    a = 8081
    b = 8082
    c = 8083
  }
}

resource "docker_container" "web" {
  for_each = local.ports
  name     = "web-${each.key}"
  image    = docker_image.nginx.image_id
  ports {
    internal = 80
    external = each.value
  }
}
```

**验收**

```bash
docker ps --format '{{.Names}}\t{{.Ports}}' | grep web-
terraform state list | grep docker_container    # 3 个
```

**清理**：`terraform destroy`

---

## 练习 06 · count 的坑（对比实验）

**目标**：先用 `count = 3` 起 3 个容器，然后**删掉中间那个**，观察发生了什么。

**知识点**：`count`、`count.index`、资源寻址、`for_each` 对比

**步骤**

```hcl
resource "docker_container" "web" {
  count = 3
  name  = "count-web-${count.index}"
  # ...
  ports {
    internal = 80
    external = 8090 + count.index
  }
}
```

1. `apply` 后 `docker ps` 看到 3 个
2. 把 `count = 3` 改成 `count = 2`，`terraform plan`
3. **重点看 plan 说了什么**——是"删掉 1 个"，还是"销毁 2 个、重建 1 个"？

**结论**：`count` 按下标管理，删中间会导致**后面的全部重建**。

**再验证**：换成 `for_each`，删掉 `b`，`plan` 只销毁 `b` 一个。

**验收**：能用自己的话解释「为什么生产环境优先用 `for_each`」。

**清理**：`terraform destroy`

---

# 第二档 · 资源关系与状态（9 题）

> 从这里开始用 `kubernetes` provider，provider 配置和你 `cicd-lab/terraform-demo/versions.tf` 里的一样。

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.0"
    }
  }
}

provider "kubernetes" {
  config_path    = pathexpand("~/.kube/config")
  config_context = "docker-desktop"
}
```

## 练习 07 · 创建一个命名空间

**目标**：用 Terraform 建一个叫 `lab-07` 的 namespace。

**知识点**：`resource "kubernetes_namespace_v1"`

**提示**

```hcl
resource "kubernetes_namespace_v1" "lab" {
  metadata {
    name = "lab-07"
    labels = {
      managed-by = "terraform"
      owner      = "chenhui"
    }
  }
}
```

**验收**：`kubectl get ns lab-07`，`LABELS` 列有 `managed-by=terraform`。

**清理**：`terraform destroy`

---

## 练习 08 · Deployment + Service

**目标**：在 `lab-08` 里起 2 副本的 `demo-app:5`，再建一个 ClusterIP Service。

> `demo-app:5` 是你本地已有的镜像，直接用 `IfNotPresent` 就能跑，不用联网。

**知识点**：`kubernetes_deployment_v1`、`kubernetes_service_v1`、`match_labels`、`selector`

**提示**

```hcl
locals {
  app_labels = {
    app = "lab08"
  }
}

resource "kubernetes_deployment_v1" "app" {
  metadata {
    name      = "lab08-app"
    namespace = "lab-08"
  }
  spec {
    replicas = 2
    selector {
      match_labels = local.app_labels
    }
    template {
      metadata {
        labels = local.app_labels
      }
      spec {
        container {
          name              = "app"
          image             = "demo-app:5"
          image_pull_policy = "IfNotPresent"
          port {
            container_port = 80
          }
          resources {
            requests = { cpu = "20m", memory = "32Mi" }
            limits   = { cpu = "200m", memory = "128Mi" }
          }
        }
      }
    }
  }
}

resource "kubernetes_service_v1" "app" {
  metadata {
    name      = "lab08-svc"
    namespace = "lab-08"
  }
  spec {
    selector = local.app_labels
    port {
      port        = 80
      target_port = 80
    }
  }
}
```

**验收**

```bash
kubectl -n lab-08 get pods              # 2 个 1/1
kubectl -n lab-08 get endpoints lab08-svc   # 有 2 个 IP
kubectl -n lab-08 port-forward svc/lab08-svc 30082:80
curl -s http://127.0.0.1:30082/version.txt   # CI/CD demo build 4
```

**清理**：`terraform destroy`

---

## 练习 09 · 改镜像触发滚动更新

**目标**：把上面第 8 题里的镜像从 `demo-app:5` 改成 `demo-app:4`，观察 Pod 怎么变。

**知识点**：不可变字段、滚动更新、ReplicaSet

**提示**：只改 `image` 一行，其余不动。

**验收**

```bash
terraform plan
# 应该看到 "must be replaced" 或 "will be updated in-place"

terraform apply
kubectl -n lab-08 get pods -w     # 看到新 Pod 起来、旧 Pod 销毁
kubectl -n lab-08 get rs          # 看到两个 ReplicaSet，旧的副本为 0
```

**思考**：为什么改 image 会导致 Pod 重建，而不是重启容器？

**清理**：`terraform destroy`

---

## 练习 10 · 用 data 查已有资源

**目标**：不创建，只用 `data` 查出集群里默认 StorageClass 的名字。

**知识点**：`data`、`kubernetes_storage_class_v1`

**提示**

```hcl
data "kubernetes_storage_class_v1" "default" {
  metadata {
    name = "standard"
  }
}

output "sc_provisioner" {
  value = data.kubernetes_storage_class_v1.default.storage_provisioner
}
```

**验收**：`terraform apply` 后输出 `rancher.io/local-path`。

**关键认知**：`data` 不会创建任何东西，`terraform destroy` 也不会删它。

**清理**：`terraform destroy`

---

## 练习 11 · PVC + 挂载（重点）

**目标**：在 `lab-11` 里创建一个 1Gi 的 PVC（用 `standard`），挂到一个 nginx Pod 上，往里写文件。

**知识点**：`kubernetes_persistent_volume_claim_v1`、`volume`、`volume_mount`、`WaitForFirstConsumer`

**提示**

```hcl
resource "kubernetes_persistent_volume_claim_v1" "data" {
  metadata {
    name      = "lab11-data"
    namespace = "lab-11"
  }
  spec {
    access_modes       = ["ReadWriteOnce"]
    storage_class_name = "standard"
    resources {
      requests = { storage = "1Gi" }
    }
  }
}
```

**⚠️ 你环境的一个特殊点**：`standard` 是 `WaitForFirstConsumer`。

意思是：**PVC 创建后不会立刻 Bound，要等有 Pod 用它才会绑定。** 所以：

```bash
kubectl -n lab-11 get pvc
# STATUS 会先显示 Pending —— 这是正常的！
```

**验收**

```bash
# Pod 起来后
kubectl -n lab-11 get pvc          # 变成 Bound
kubectl -n lab-11 exec deploy/lab11-app -- sh -c 'echo hello > /data/test.txt'
kubectl -n lab-11 exec deploy/lab11-app -- cat /data/test.txt   # hello
```

**清理**：`terraform destroy`

---

## 练习 12 · prevent_destroy 保护 PVC

**目标**：给第 11 题的 PVC 加 `lifecycle { prevent_destroy = true }`，然后试图销毁，观察报错。

**知识点**：`lifecycle`、`prevent_destroy`

**验收**

```bash
terraform destroy
# 应该报错：
# Error: Instance cannot be destroyed
# Resource ... has lifecycle.prevent_destroy set
```

**这是「防误删」的最后一道保险。** 生产里的数据库、PVC 必须加。

**清理**：先临时把 `prevent_destroy` 改成 `false`，`apply` 一次，再 `destroy`。

---

## 练习 13 · terraform import 纳管已有资源

**目标**：先用 `kubectl` 手动建一个 namespace，再用 Terraform 把它纳管进来。

**知识点**：`terraform import`、state 与配置文件的关系

**步骤**

```bash
# 1. 手工建
kubectl create namespace lab-13-manual

# 2. 写配置（不能带 create，只声明长什么样）
cat > main.tf <<'EOF'
resource "kubernetes_namespace_v1" "manual" {
  metadata {
    name = "lab-13-manual"
  }
}
EOF

# 3. 先 init
terraform init

# 4. 导入
terraform import kubernetes_namespace_v1.manual lab-13-manual

# 5. 验证：应该显示 no changes
terraform plan
```

**关键认知**：

- `import` **只写 state，不写配置**——配置文件必须你自己写
- `plan` 显示 `No changes` 才算导对了
- 如果 plan 显示要改，说明你配置写得和实际不一致

**清理**

```bash
terraform state rm kubernetes_namespace_v1.manual
kubectl delete namespace lab-13-manual
```

---

## 练习 14 · 制造漂移，观察 plan

**目标**：用 Terraform 建一个 Service，然后手动 `kubectl delete` 掉，看 `terraform plan` 怎么反应。

**知识点**：漂移检测（drift）、refresh、state 与实际不一致

**步骤**

```bash
terraform apply
kubectl -n lab-14 delete svc lab14-svc     # 手动删

terraform plan
# 会显示：1 to add —— 它发现实际没了，准备重建

terraform apply
kubectl -n lab-14 get svc lab14-svc        # 回来了
```

**关键认知**：**Terraform 每次 plan 都会先 refresh（读真实状态）**，所以它能发现漂移。

**清理**：`terraform destroy`

---

## 练习 15 · 手动改副本数，看 plan 怎么处理

**目标**：Terraform 里 `replicas = 2`，手动 `kubectl scale` 成 5，看 `plan` 说什么。

**知识点**：配置漂移、`lifecycle.ignore_changes`

**步骤**

```bash
terraform apply
kubectl -n lab-15 scale deploy lab15-app --replicas=5
kubectl -n lab-15 get pods                # 5 个

terraform plan
# 会显示：replicas 5 -> 2（要改回去）

# 如果你不想让 Terraform 管副本数（比如交给 HPA）
# 加一行：
# lifecycle {
#   ignore_changes = [spec[0].replicas]
# }
```

**思考**：如果生产上开了 HPA，Terraform 也不该管副本数——这就是 `ignore_changes` 的典型用途。

**清理**：`terraform destroy`

---

# 第三档 · 模块与多环境（5 题）

## 练习 16 · 把练习 08 拆成模块

**目标**：把「Namespace + Deployment + Service」这套东西封装成一个可复用的 module。

**知识点**：`module` 块、`source`、模块的 `variables` / `outputs`

**建议目录**

```text
16-module/
├── main.tf              # 调用模块
└── modules/
    └── app/
        ├── main.tf      # 资源定义
        ├── variables.tf # 输入：namespace / image / replicas / port
        └── outputs.tf   # 输出：service 名、访问命令
```

**验收**

```bash
terraform init          # 会 "Installing module"
terraform apply
terraform output
```

**关键认知**：module 本质就是「把一组资源打包」，等价于 Ansible Role。

---

## 练习 17 · 用同一个模块起两套环境

**目标**：用练习 16 的模块，起 `lab-17-dev`（1 副本）和 `lab-17-prod`（3 副本）。

**知识点**：module 复用、传不同参数

**提示**

```hcl
module "dev" {
  source    = "./modules/app"
  namespace = "lab-17-dev"
  replicas  = 1
  image     = "demo-app:5"
}

module "prod" {
  source    = "./modules/app"
  namespace = "lab-17-prod"
  replicas  = 3
  image     = "demo-app:5"
}
```

**验收**

```bash
kubectl -n lab-17-dev get pods     # 1 个
kubectl -n lab-17-prod get pods    # 3 个
terraform state list | grep module # 能看到 module.dev.* / module.prod.*
```

**清理**：`terraform destroy`

---

## 练习 18 · 用 tfvars 分离配置

**目标**：把练习 17 的参数从 `main.tf` 里挪到 `terraform.tfvars`。

**知识点**：`terraform.tfvars`、变量优先级

**提示**

```hcl
# variables.tf
variable "dev_replicas"  { type = number }
variable "prod_replicas" { type = number }
```

```hcl
# terraform.tfvars
dev_replicas  = 1
prod_replicas = 3
```

**验收**：改 tfvars 里的数字 → `terraform plan` 能看到副本数变化。

**进阶**：加一个 `envs/dev.tfvars` 和 `envs/prod.tfvars`，用 `-var-file` 切换。

**⚠️ 注意**：`-var-file` 只换参数，**state 还是同一份**。真要多套环境，看下一题。

---

## 练习 19 · workspace 隔离两套 state

**目标**：用 `terraform workspace` 让 dev 和 prod 各有独立 state。

**知识点**：workspace、`terraform.workspace`

**步骤**

```bash
terraform workspace new dev
terraform apply

terraform workspace new prod
terraform apply

terraform workspace list     # 三个（default/dev/prod）
terraform workspace select dev
terraform state list         # 只看到 dev 的资源
```

**验收**：切换 workspace 后，`state list` 的内容不同。

**关键认知**：**workspace 换的是 state 文件，不是变量。** 变量还得靠 tfvars 或 `terraform.workspace` 判断。

---

## 练习 20 · 给模块写输出

**目标**：让模块输出「一条可以直接执行的验证命令」。

**知识点**：模块 `outputs`、`try()` / `coalesce()`

**提示**

```hcl
# modules/app/outputs.tf
output "verify_cmd" {
  value = "kubectl -n ${var.namespace} port-forward svc/${kubernetes_service_v1.app.metadata[0].name} 30099:80"
}
```

**验收**：`terraform apply` 后终端打印出这条命令，复制粘贴就能跑。

---

# 第四档 · 综合（5 题）

## 练习 21 · 完整的一套

**目标**：一套完整的应用栈，全部参数化：

```text
Namespace + ConfigMap + Deployment(3) + Service + PVC
```

**要求**

- 镜像、副本数、端口、存储大小都通过变量传入
- ConfigMap 里放一个 `APP_ENV` 环境变量，Deployment 用 `config_map_ref` 引进去
- 加 `outputs` 输出访问命令

**验收**

```bash
kubectl -n lab-21 exec deploy/app -- env | grep APP_ENV
kubectl -n lab-21 get pvc            # Bound
curl http://127.0.0.1:30021/         # 200
```

---

## 练习 22 · 用 depends_on 控制顺序

**目标**：让 ConfigMap 一定先于 Deployment 创建。

**知识点**：`depends_on`、隐式依赖 vs 显式依赖

**思考**：其实你用 `config_map_ref` 引用它时，Terraform 已经自动推导出依赖了。**什么情况下必须手写 `depends_on`？**

**提示**：找一个"没有字段引用但逻辑上有先后"的例子，比如：先等一个 Job 跑完（做数据库迁移），再部署应用。

---

## 练习 23 · dynamic 块

**目标**：用 `dynamic` 块生成 3 个环境变量，而不是手写 3 个 `env { }`。

**知识点**：`dynamic`、`for_each`、`content`、`iterator`

```hcl
variable "env_vars" {
  type = map(string)
  default = {
    APP_ENV    = "lab"
    LOG_LEVEL  = "debug"
    BUILD_TIME = "2026-12"
  }
}

# 在 container 里
dynamic "env" {
  for_each = var.env_vars
  content {
    name  = env.key
    value = env.value
  }
}
```

**验收**：`kubectl -n lab-23 exec deploy/app -- env | grep -E 'APP_ENV|LOG_LEVEL'`

---

## 练习 24 · ignore_changes 配合 HPA

**目标**：让 Terraform 忽略副本数，交给 HPA 管。

**知识点**：`lifecycle.ignore_changes`

```hcl
lifecycle {
  ignore_changes = [spec[0].replicas]
}
```

**验收**：手动 `kubectl scale` 后，`terraform plan` 显示 **No changes**。

**思考**：为什么生产上「Terraform 和 HPA 都管副本数」会打架？

---

## 练习 25 · 整理成仓库

**目标**：把前面所有练习里最好的那套，整理成一个像样的仓库。

**要求**

```text
tf-lab-project/
├── README.md              # 这个项目做什么、怎么用
├── .gitignore             # 排除 .terraform/ *.tfstate *.tfvars
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
├── terraform.tfvars.example
└── modules/
    └── app/
```

**验收**：另一个人（或三个月后的你）clone 下来，照着 README 三步能跑起来。

**这是你 GitHub 上的第一个 IaC 作品。**

---

# 附录 · 本机常用片段

### provider 模板（kubernetes）

```hcl
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.0"
    }
  }
}

provider "kubernetes" {
  config_path    = pathexpand("~/.kube/config")
  config_context = "docker-desktop"
}
```

### 安全的最小资源规格（你的节点只有 5.8Gi）

```hcl
resources {
  requests = {
    cpu    = "20m"
    memory = "32Mi"
  }
  limits = {
    cpu    = "200m"
    memory = "128Mi"
  }
}
```

### 一键清理某个练习

```bash
cd ~/tf-lab/08-deploy-svc
terraform destroy -auto-approve
```

### 检查有没有残留

```bash
# 命名空间
kubectl get ns | grep lab-

# 容器
docker ps --format '{{.Names}}' | grep lab

# 目录里的 state
find ~/tf-lab -name "*.tfstate" | head
```

### 练习进度自查表

| # | 练习 | 完成 |
|---|---|---|
| 01 | 第一个容器 | ☐ |
| 02 | 镜像 tag 参数化 | ☐ |
| 03 | locals 命名 | ☐ |
| 04 | output | ☐ |
| 05 | for_each | ☐ |
| 06 | count 的坑 | ☐ |
| 07 | Namespace | ☐ |
| 08 | Deployment + Service | ☐ |
| 09 | 滚动更新 | ☐ |
| 10 | data 查询 | ☐ |
| 11 | PVC + 挂载 | ☐ |
| 12 | prevent_destroy | ☐ |
| 13 | terraform import | ☐ |
| 14 | 漂移检测 | ☐ |
| 15 | ignore_changes | ☐ |
| 16 | 拆模块 | ☐ |
| 17 | 两套环境 | ☐ |
| 18 | tfvars | ☐ |
| 19 | workspace | ☐ |
| 20 | 模块输出 | ☐ |
| 21 | 完整栈 | ☐ |
| 22 | depends_on | ☐ |
| 23 | dynamic | ☐ |
| 24 | 配合 HPA | ☐ |
| 25 | 整理仓库 | ☐ |

---

## 最后一句

**这 25 题做完，你的 Terraform 水平就超过大多数写了两年配置的人。**

因为大部分人是「会抄模板但不懂 state」，而你会经历：漂移、import、prevent_destroy、workspace、模块化——**这些才是真实项目里的难点，语法从来不是。**
