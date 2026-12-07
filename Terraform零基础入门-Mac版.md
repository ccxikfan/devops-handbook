# Terraform 零基础入门 · Mac 版

> 写给「有 7 年 Linux / 云平台经验、但没碰过 Terraform」的人。
> 全文所有命令都在 macOS 上验证过写法，Apple Silicon 和 Intel 通用。

---

## 目录

- [代码块怎么读（先看 30 秒）](#代码块怎么读先看-30-秒)
- [一、先搞懂：Terraform 到底解决什么问题](#一先搞懂terraform-到底解决什么问题)
- [二、名词解释（先混个脸熟，后面会用到）](#二名词解释先混个脸熟后面会用到)
- [三、Mac 上安装](#三mac-上安装)
- [四、第一个实验：用 Docker 管容器（零成本、不碰云）](#四第一个实验用-docker-管容器零成本不碰云)
- [五、HCL 语法基础](#五hcl-语法基础)
- [六、第二个实验：真实云资源](#六第二个实验真实云资源)
- [七、变量与多环境](#七变量与多环境)
- [八、模块化（Module）](#八模块化module)
- [九、远程 State（多人才需要，但要知道）](#九远程-state多人才需要但要知道)
- [十、常见坑（都是真金白银换来的）](#十常见坑都是真金白银换来的)
- [十一、4 周节奏（对照学习计划 M0）](#十一4-周节奏对照学习计划-m0)
- [十二、命令速查](#十二命令速查)
- [十三、进阶语法（写真实项目才用得上）](#十三进阶语法写真实项目才用得上)
- [十四、`data` 数据源：查，不是建](#十四data-数据源查不是建)
- [十五、练习题库（25 题）](#十五练习题库25-题)
- [学习资源](#学习资源)
- [最后一句](#最后一句)

---

## 代码块怎么读（先看 30 秒）

| 标记 | 是什么 | 怎么用 |
|---|---|---|
| ` ```bash ` | 终端命令 | 粘到终端执行 |
| ` ```hcl ` | Terraform 配置 | 写进 `.tf` 文件，**不能敲进终端** |
| ` ```text ` | 目录结构 / 预期输出 | 对照看，不执行 |

**`hcl` 块敲进终端会报 `command not found`。** 它是文件内容，不是命令。

写文件最快的办法：

```bash
cat > main.tf <<'EOF'
# 把 hcl 块的内容粘在这里
EOF
```

---

## 一、先搞懂：Terraform 到底解决什么问题

### 你现在的做法

```text
登录华为云控制台 → 点「创建 VPC」→ 填网段 → 点「创建子网」→ 填 CIDR
→ 点「创建安全组」→ 加规则 → 点「创建云主机」→ 选镜像 → 选规格 → 确认
```

问题：

1. **不可复现**：换一套环境，你得再点一遍，点错一个参数就是事故
2. **不可 review**：没人能在你点之前检查你要干什么
3. **不可回滚**：点错了只能靠记忆改回去
4. **没有记录**：三个月后没人记得这套环境是怎么建的、为什么这么配

### 用 Terraform 的做法

把上面那串点击，写成一个文本文件：

```hcl
resource "huaweicloud_vpc" "main" {
  name = "prod-vpc"
  cidr = "192.168.0.0/16"
}
```

然后一条命令执行：

```bash
terraform apply
```

好处：

| 手工点控制台 | Terraform |
|---|---|
| 记不住点了什么 | 代码就是文档，git 里有全部历史 |
| 换环境要重点一遍 | 改一个参数，重跑一遍 |
| 没法 review | 代码可以 PR review |
| 改错了靠记忆回滚 | 改回代码，再 apply 一次 |

**一句话：Terraform 是「基础设施的源代码」。**

**它不创造新能力，它把你已经在控制台做的事，变成可重复、可审查、可版本管理的事。**

---

## 二、名词解释（先混个脸熟，后面会用到）

| 名词 | 一句话解释 | 你熟悉的类比 |
|---|---|---|
| **IaC** | Infrastructure as Code，用代码描述基础设施 | 用 Dockerfile 描述镜像 |
| **HCL** | Terraform 的配置语言（后缀 `.tf`） | YAML 的表亲，但更适合描述结构 |
| **Provider** | Terraform 连某个平台的「驱动」 | 手机装驱动才能连打印机 |
| **Resource** | 一个具体资源：一台机器、一个 VPC | Ansible 里的一个 task |
| **State** | Terraform 的「账本」，记录它建了什么 | 记账本：我买了哪些东西 |
| **Plan** | 预演：这次 apply 会改什么 | `git diff` |
| **Apply** | 真正执行 | `git commit` + 部署 |
| **Module** | 可复用的代码包 | **Ansible Role** |
| **Backend** | State 存在哪（本地 / 云存储） | 数据库 |
| **Workspace** | 同一份代码跑多套环境 | 分支 |

**最关键的两个是 Provider 和 State，记住这两句就够了：**

> **Provider 决定「能管哪些东西」，State 决定「Terraform 记得自己管过什么」。**

---

## 三、Mac 上安装

### 1. 检查你的 Mac 架构

```bash
uname -m
```

- 输出 `arm64` → Apple Silicon（M1/M2/M3/M4）
- 输出 `x86_64` → Intel

不用管，Homebrew 会自动装对版本。

### 2. 安装 Homebrew（如果还没有）

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 3. 安装 Terraform

**用官方 tap（推荐，版本最新）：**

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

> 不要用 `brew install terraform`。那个来自 homebrew-core，版本可能落后，而且和 tap 冲突。

### 4. 验证

```bash
terraform -version
```

正常输出类似：

```text
Terraform v1.9.x
on darwin_arm64
```

### 5. 开启命令补全（可选，但强烈建议）

```bash
terraform -install-autocomplete
```

装完重开一个终端窗口生效。之后敲 `terra<Tab>` 会自动补全。

---

## 四、第一个实验：用 Docker 管容器（零成本、不碰云）

**为什么先做这个？**
因为不用开云账号、不用配 AK/SK、不怕收到账单。你只需要理解 Terraform 的工作流程。

### 1. 准备 Docker

```bash
docker ps
```

如果报错，先装 Docker Desktop（个人免费）：

```bash
brew install --cask docker
```

装完打开 Docker Desktop，等鲸鱼图标变绿。

### 2. 建工作目录

```bash
mkdir -p ~/terraform-lab/01-docker
cd ~/terraform-lab/01-docker
```

### 3. 写第一个配置文件

新建 `main.tf`：

```bash
cat > main.tf <<'EOF'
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
  name         = "nginx:latest"
  keep_locally = false
}

resource "docker_container" "web" {
  image = docker_image.nginx.image_id
  name  = "tf-nginx"

  ports {
    internal = 80
    external = 8000
  }
}
EOF
```

### 4. 逐块解释这段代码

**`terraform { ... }` 块**

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}
```

- 这是**元配置**，不是资源
- `source` 是 provider 的地址，格式是 `<命名空间>/<类型>`
- `version = "~> 3.0"` 意思是「3.0 及以上，但不要 4.0」——**一定要锁版本**，否则别人跑你的代码可能因为 provider 升级而报错

**`provider "docker" {}` 块**

```hcl
provider "docker" {}
```

- 声明「我要用 docker 这个 provider」
- 括号里是连接参数（Docker 在本机，所以不用填）

**`resource` 块**

```hcl
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}
```

格式固定为：`resource "<资源类型>" "<本地名字>" { ... }`

- `docker_image` → 资源类型（由 provider 定义）
- `nginx` → 你给它起的名字，**只在你的代码里有效**
- `name`、`keep_locally` → 这个资源的参数

**引用其他资源**

```hcl
image = docker_image.nginx.image_id
```

这是 Terraform 最核心的语法：`<类型>.<名字>.<属性>`

Terraform 看到这行，就知道「必须先创建 docker_image，才能创建 container」——**依赖关系是自动推导的，不用你写顺序。**

### 5. 跑起来

```bash
terraform init
```

输出会显示正在下载 provider：

```text
Initializing provider plugins...
- Installing kreuzwerker/docker v3.x.x...
Terraform has been successfully initialized!
```

> `init` 会创建 `.terraform/` 目录和 `.terraform.lock.hcl` 文件。前者不用管，后者**要提交到 git**。

```bash
terraform plan
```

你会看到：

```text
Terraform will perform the following actions:

  # docker_container.web will be created
  + resource "docker_container" "web" {
      + name  = "tf-nginx"
      ...
    }

  # docker_image.nginx will be created
  + resource "docker_image" "nginx" { ... }

Plan: 2 to add, 0 to change, 0 to destroy.
```

`+` 表示新建，`~` 表示修改，`-` 表示删除。**每次 apply 前都要看这个。**

```bash
terraform apply
```

会再显示一次 plan，然后问你：

```text
Do you want to perform these actions?
  Enter a value:
```

输入 `yes`（必须打全 `yes`，打 `y` 不行）。

### 6. 验证

```bash
docker ps
```

应该能看到 `tf-nginx` 容器。浏览器打开 <http://localhost:8000>，能看到 nginx 欢迎页。

### 7. 销毁

```bash
terraform destroy
```

同样要输入 `yes`。

再 `docker ps`，容器没了。

### 8. 再 apply 一次试试

```bash
terraform apply
```

你会发现：**它又建了一模一样的容器，一个参数都没变。**

这就是**幂等性**——同样的代码，跑 100 次结果都一样。这是 IaC 最核心的价值。

---

## 五、HCL 语法基础

### 1. 基本结构

```hcl
<块类型> "<标签1>" "<标签2>" {
  <参数> = <值>
}
```

常见块类型：

| 块 | 用途 |
|---|---|
| `terraform` | 版本、provider 要求、backend |
| `provider` | 连接某个平台 |
| `resource` | 创建一个资源 |
| `variable` | 定义输入变量 |
| `output` | 定义输出 |
| `locals` | 定义局部值 |
| `module` | 引用模块 |
| `data` | 查询已有资源（不创建） |

### 2. 数据类型

```hcl
a = "hello"           # string
b = 8080              # number
c = true              # bool
d = ["a", "b", "c"]   # list
e = { key = "value" } # map
```

### 3. 变量（variable）

`variables.tf`：

```hcl
variable "region" {
  description = "部署区域"
  type        = string
  default     = "cn-east-3"
}

variable "instance_count" {
  type    = number
  default = 2
}
```

使用：

```hcl
provider "huaweicloud" {
  region = var.region
}
```

**变量优先级（从高到低）**：

1. 命令行 `-var` / `-var-file`
2. `*.auto.tfvars`
3. `terraform.tfvars`
4. 环境变量 `TF_VAR_xxx`
5. `default`

### 4. 输出（output）

```hcl
output "container_ip" {
  value       = docker_container.web.network_data[0].ip_address
  description = "容器 IP"
}
```

跑完 `apply` 会打印出来，也可以随时 `terraform output` 查看。

### 5. 局部值（locals）

```hcl
locals {
  name_prefix = "tf-${var.env}"
  common_tags = {
    Project = "terraform-lab"
    Owner   = "chenhui"
  }
}
```

用 `local.name_prefix` 引用。**作用是把重复的计算抽出来，避免到处复制。**

### 6. 字符串插值

```hcl
name = "web-${var.env}-01"
```

`${}` 里可以放变量、函数、表达式。

### 7. 条件表达式

```hcl
count = var.env == "prod" ? 3 : 1
```

### 8. 循环（for_each / count）

**count**（按数量）：

```hcl
resource "docker_container" "web" {
  count = 2
  name  = "web-${count.index}"
  ...
}
```

**for_each**（按集合）：

```hcl
resource "docker_container" "web" {
  for_each = toset(["a", "b", "c"])
  name     = "web-${each.key}"
  ...
}
```

> **建议**：能用 `for_each` 就别用 `count`。因为 `count` 删中间一个会导致后面全部重建，`for_each` 不会。

### 9. 常用函数

| 函数 | 用途 | 例子 |
|---|---|---|
| `file()` | 读文件内容 | `file("${path.module}/init.sh")` |
| `join()` | 拼接 | `join("-", ["web", "prod"])` |
| `lookup()` | map 取值带默认 | `lookup(var.tags, "env", "dev")` |
| `format()` | 格式化 | `format("%s-%02d", "web", 1)` |
| `toset()` | 去重转集合 | `toset(["a","a","b"])` |

---

## 六、第二个实验：真实云资源

> ⚠️ 这一步开始会产生真实资源。**练完务必 `terraform destroy`。**

### 1. 拿云账号

任选一个，都有免费试用：

- **华为云**：搜「免费试用」，注册后领 ECS / VPC 额度
- **阿里云**：搜「免费试用」，个人认证后有 300 元级额度

你熟悉华为云的概念，建议先用华为云。

### 2. 拿 AK/SK

控制台 → 右上角账号 → 「我的凭证」→ 「访问密钥」→ 新增

> **AK/SK 等于账号密码，绝不能写进代码、绝不能提交到 git。**

### 3. 用环境变量传密钥

```bash
export HW_ACCESS_KEY="你的AK"
export HW_SECRET_KEY="你的SK"
```

写进 `~/.zshrc` 就不用每次设（但注意这是明文，个人电脑可以，公司电脑别这么干）。

### 4. 写配置

新建 `~/terraform-lab/02-cloud/main.tf`：

```hcl
terraform {
  required_providers {
    huaweicloud = {
      source  = "huaweicloud/huaweicloud"
      version = ">= 1.60"
    }
  }
}

provider "huaweicloud" {
  region     = "cn-east-3"
  access_key = var.access_key
  secret_key = var.secret_key
}

variable "access_key" {
  type      = string
  sensitive = true
}

variable "secret_key" {
  type      = string
  sensitive = true
}

resource "huaweicloud_vpc" "main" {
  name = "tf-lab-vpc"
  cidr = "192.168.0.0/16"
}

resource "huaweicloud_vpc_subnet" "main" {
  name       = "tf-lab-subnet"
  cidr       = "192.168.1.0/24"
  gateway_ip = "192.168.1.1"
  vpc_id     = huaweicloud_vpc.main.id
}

output "vpc_id" {
  value = huaweicloud_vpc.main.id
}

output "subnet_id" {
  value = huaweicloud_vpc_subnet.main.id
}
```

对应的 `terraform.tfvars`：

```hcl
access_key = "你的AK"
secret_key = "你的SK"
```

> `sensitive = true` 会让 Terraform 在输出里打码，不会明文打印。

### 5. 跑起来

```bash
cd ~/terraform-lab/02-cloud
terraform init
terraform plan
terraform apply
```

### 6. 验证

```bash
terraform output
terraform state list
```

`state list` 会列出 Terraform 记得自己管了哪些资源——**这就是「账本」**。

然后去控制台看一眼，VPC 和子网确实建出来了。

### 7. 销毁

```bash
terraform destroy
```

**不销毁会一直计费。这是新手最常见的翻车点。**

---

## 七、变量与多环境

### 目录结构

```text
02-cloud/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars      # 默认值（不含密钥）
└── envs/
    ├── dev.tfvars
    └── prod.tfvars
```

### 用不同参数跑不同环境

```bash
terraform plan  -var-file=envs/dev.tfvars
terraform apply -var-file=envs/dev.tfvars
```

**关键认知**：`-var-file` 只是换参数，**state 还是同一份**。

如果你要两套环境同时存在，需要 **workspace** 或**独立的 state 路径**：

```bash
terraform workspace new dev
terraform workspace new prod
terraform workspace select dev
```

每个 workspace 有独立的 state。`terraform workspace list` 查看。

---

## 八、模块化（Module）

**Module 就是「一组资源的打包」，等价于 Ansible Role。**

### 拆出来

```text
modules/
└── network/
    ├── main.tf        # 资源定义
    ├── variables.tf   # 输入
    └── outputs.tf     # 输出
```

`modules/network/main.tf`：

```hcl
resource "huaweicloud_vpc" "this" {
  name = var.name
  cidr = var.cidr
}

resource "huaweicloud_vpc_subnet" "this" {
  name       = "${var.name}-subnet"
  cidr       = var.subnet_cidr
  gateway_ip = var.gateway_ip
  vpc_id     = huaweicloud_vpc.this.id
}
```

`modules/network/variables.tf`：

```hcl
variable "name"        { type = string }
variable "cidr"        { type = string }
variable "subnet_cidr" { type = string }
variable "gateway_ip"  { type = string }
```

`modules/network/outputs.tf`：

```hcl
output "vpc_id"    { value = huaweicloud_vpc.this.id }
output "subnet_id" { value = huaweicloud_vpc_subnet.this.id }
```

### 调用

```hcl
module "network_dev" {
  source      = "./modules/network"
  name        = "dev"
  cidr        = "192.168.0.0/16"
  subnet_cidr = "192.168.1.0/24"
  gateway_ip  = "192.168.1.1"
}

module "network_prod" {
  source      = "./modules/network"
  name        = "prod"
  cidr        = "10.0.0.0/16"
  subnet_cidr = "10.0.1.0/24"
  gateway_ip  = "10.0.1.1"
}
```

**同一份 module，传不同参数，起两套网络。**

---

## 九、远程 State（多人才需要，但要知道）

### 为什么不能把 state 放本地

- 换台电脑就丢了，Terraform 会以为资源不存在，再去建一遍
- 两个人同时 apply 会互相覆盖
- state 里有明文密码、密钥

### 为什么不能提交到 git

`.tfstate` 是明文 JSON，里面有资源的所有属性，**包括数据库密码**。

### 正确做法：远程 backend

```hcl
terraform {
  backend "s3" {
    bucket = "my-tfstate"
    key    = "prod/terraform.tfstate"
    region = "cn-east-3"
  }
}
```

华为云用 OBS backend，阿里云用 OSS backend，或者用 **Terraform Cloud 免费版**（最简单）。

**用 backend 之后，`apply` 会自动加锁，第二个人同时跑会报错，不会互相踩。**

### `.gitignore` 必须包含

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
crash.log
.terraform.lock.hcl.bak
```

> 注意：`.terraform.lock.hcl` **要提交**，它锁定 provider 版本；但 `.terraform/` 目录**不要提交**。

---

## 十、常见坑（都是真金白银换来的）

| 坑 | 后果 | 怎么避免 |
|---|---|---|
| 忘了 `destroy` | 月底账单 / 试用额度耗尽 | 练完立刻销毁；设个日历提醒 |
| 把 AK/SK 写进 `.tf` | 泄露，可能被盗刷 | 用变量 + 环境变量 + `sensitive = true` |
| 把 `.tfstate` 提交 git | 密码泄露 | `.gitignore` 第一行就写 |
| 不看 `plan` 直接 apply | 误删生产资源 | **永远先 plan** |
| 用 `count` 删中间元素 | 后面全部重建 | 优先用 `for_each` |
| 不锁 provider 版本 | 别人跑你的代码报错 | `version = "~> x.y"` |

---

## 十一、4 周节奏（对照学习计划 M0）

| 周 | 目标 | 完成标志 |
|---|---|---|
| **W1** | 装好、跑通 Docker 实验、看懂 HCL | 能独立写一个管 2 个容器的 `.tf`，destroy 干净 |
| **W2** | 云上建 VPC + 子网 | `apply` 一次起一套环境，控制台能看到，`destroy` 后干净 |
| **W3** | 拆 module + 两套环境 | 同一 module 传不同参数起 dev/prod，`state list` 能看懂 |
| **W4** | 收口 | GitHub 仓库 + README + 架构图；可选：Terraform 建 VM 再 kubeadm 搭集群 |

---

## 十二、命令速查

```bash
terraform init        # 初始化，下载 provider
terraform fmt         # 格式化代码（提交前跑）
terraform validate    # 语法检查
terraform plan        # 预演，看清楚要改什么
terraform apply       # 执行
terraform destroy     # 销毁（最容易忘）
terraform output      # 查看输出
terraform state list  # 账本：我管了哪些资源
terraform state show <资源>  # 看某个资源的详情
terraform workspace list     # 查看环境
terraform import      # 把已存在的资源纳管进来
```

---

## 十三、进阶语法（写真实项目才用得上）

前面第五节的语法够你写 80% 的配置。这一节是剩下 20%——**什么时候会用到 `dynamic`、`for`、`lifecycle`。**

### 1. `dynamic` 块：批量生成重复的嵌套块

需求：一个 Deployment 要有 5 个环境变量，每个环境变量都是一个 `env { }` 块。

**笨办法（复制粘贴）：**

```hcl
env { name = "A"  value = "1" }
env { name = "B"  value = "2" }
env { name = "C"  value = "3" }
```

**`dynamic` 的写法：**

```hcl
variable "env_vars" {
  type = map(string)
  default = {
    A = "1"
    B = "2"
    C = "3"
  }
}

resource "kubernetes_deployment_v1" "app" {
  # ...
  spec {
    template {
      spec {
        container {
          name  = "app"
          image = "nginx:1.27-alpine"

          dynamic "env" {
            for_each = var.env_vars
            content {
              name  = env.key
              value = env.value
            }
          }
        }
      }
    }
  }
}
```

**关键理解：**

| 名字 | 是什么 |
|---|---|
| `dynamic "env"` | 要生成 `env` 这个块 |
| `for_each` | 按哪个集合循环 |
| `content { }` | 每个块的内部结构 |
| `env.key` / `env.value` | 循环时的键和值 |

**什么时候用**：某个块要重复 N 次，N 是变量决定的。

**什么时候别用**：只重复 2 次，`dynamic` 反而更难读。

---

### 2. `for` 表达式：在值里做转换

```hcl
locals {
  # list 转 map
  names = ["web", "api", "db"]
  name_map = { for n in local.names : n => upper(n) }
  # 结果：{ web = "WEB", api = "API", db = "DB" }

  # 过滤
  prod_only = [for n in local.names : n if n != "db"]

  # 拼接字符串
  joined = join("-", local.names)
  # 结果："web-api-db"
}
```

**`for` 表达式 vs `for_each` 参数，别搞混：**

| | 在哪用 | 干什么 |
|---|---|---|
| `for_each` | **resource / module 的参数** | 生成**多个资源** |
| `{ for ... }` | **值里面** | 生成**一个转换后的值** |

---

### 3. 条件表达式

```hcl
locals {
  # 三元
  replicas = var.env == "prod" ? 3 : 1

  # 逻辑组合
  is_prod   = var.env == "prod"
  enable_hpa = local.is_prod && var.replicas > 2
}

resource "kubernetes_horizontal_pod_autoscaler_v2" "app" {
  count = local.enable_hpa ? 1 : 0    # 只有生产环境才建 HPA
  # ...
}
```

**`count = 条件 ? 1 : 0` 是「可选资源」的经典写法。**

---

### 4. `lifecycle`：控制资源怎么生、怎么死

```hcl
resource "kubernetes_persistent_volume_claim_v1" "data" {
  metadata {
    name      = "app-data"
    namespace = kubernetes_namespace_v1.app.metadata[0].name
  }
  spec {
    access_modes = ["ReadWriteOnce"]
    resources {
      requests = { storage = "1Gi" }
    }
  }

  lifecycle {
    prevent_destroy = true      # 禁止 terraform destroy 删它
    ignore_changes  = [metadata[0].annotations]   # 忽略某些字段的漂移
  }
}
```

| 参数 | 作用 | 什么时候用 |
|---|---|---|
| `prevent_destroy` | 删的时候直接报错 | **数据库、PVC、有数据的资源** |
| `ignore_changes` | 字段变了也不管 | 被外部系统改写的字段（注解、HPA 改的 replicas） |
| `create_before_destroy` | 先建新的再删旧的 | 零停机替换 |
| `replace_triggered_by` | 某资源变了就重建自己 | 配置变更触发滚动 |

**`prevent_destroy` 是新手最该先学的**——它能救你一命。

---

### 5. `depends_on`：显式声明依赖

```hcl
resource "kubernetes_deployment_v1" "app" {
  # ...
  depends_on = [kubernetes_namespace_v1.app]
}
```

**但大部分时候不需要它**——Terraform 会自动推导依赖：

```hcl
namespace = kubernetes_namespace_v1.app.metadata[0].name
#           ↑ 引用了，就有依赖了，不用写 depends_on
```

**什么时候必须手写 `depends_on`：**

- 两个资源之间没有字段引用，但逻辑上有先后
- 比如：先等某个 Job 跑完，再部署应用

---

### 6. `count` vs `for_each`：一个必须踩过的坑

```hcl
# ❌ 危险写法
resource "docker_container" "web" {
  count = 3
  name  = "web-${count.index}"
}

# ✅ 安全写法
resource "docker_container" "web" {
  for_each = toset(["a", "b", "c"])
  name     = "web-${each.key}"
}
```

**区别在哪：**

| | `count` | `for_each` |
|---|---|---|
| 标识 | 按**下标**（0,1,2） | 按**键**（a,b,c） |
| 删中间一个 | 后面的**全部重建** | 只删那一个 |
| 适合 | 数量固定、内容一致 | 有唯一标识的集合 |

**举例**：`count = 3` 建了 0/1/2。你删掉 `count.index == 1`，Terraform 会认为 1 号没了，把 2 号挪到 1 号位置——**实际是删了重建**。

**结论：能用 `for_each` 就别用 `count`。**

---

## 十四、`data` 数据源：查，不是建

`resource` 是「我要创建」，`data` 是「我要查现成的」。

```hcl
# 查集群里已有的 StorageClass，不创建它
data "kubernetes_storage_class_v1" "default" {
  metadata {
    name = "standard"
  }
}

# 用它
resource "kubernetes_persistent_volume_claim_v1" "data" {
  metadata {
    name      = "app-data"
    namespace = "tf-demo"
  }
  spec {
    storage_class_name = data.kubernetes_storage_class_v1.default.metadata[0].name
    access_modes       = ["ReadWriteOnce"]
    resources {
      requests = { storage = "1Gi" }
    }
  }
}
```

**`data` 的典型用途：**

| 场景 | 例子 |
|---|---|
| 用已有的网络 | 查 VPC、子网、安全组 ID |
| 用已有镜像 | 查最新 AMI / 镜像 ID |
| 读云厂商的区域列表 | `data "huaweicloud_availability_zones"` |
| 引用别的项目建的资源 | 查对方导出的名字 |

**关键区别：**

| | `resource` | `data` |
|---|---|---|
| 会不会创建 | 会 | **不会** |
| 会不会进 state | 会 | 会（记录查到的值） |
| `terraform destroy` | 会删除 | 什么都不做 |

---

## 十五、练习题库（25 题）

> 每题的详细步骤、提示和验收标准在 **《Terraform练习册-本机环境.md》** 里。

### 第一档：语法与基本操作

1. 用 `docker` provider 起 1 个 nginx，映射到本机 8081 端口
2. 用 `variable` 把镜像 tag 变成可调参数
3. 用 `locals` 统一生成资源名前缀
4. 用 `output` 输出容器的 IP 和访问地址
5. 用 `for_each` 一次起 3 个容器（web-a / web-b / web-c）
6. 用 `count` 起 3 个，然后删掉中间那个，对比 `for_each` 的行为

### 第二档：资源关系与状态

7. 用 `kubernetes` provider 创建一个 Namespace
8. 在上面创建 Deployment（2 副本）+ Service
9. 把 image 参数化，改一次验证滚动更新
10. 用 `data` 查集群里已有的 StorageClass
11. 创建 PVC（1Gi，用 `standard`），挂载到一个 Pod
12. 给 PVC 加 `prevent_destroy`，验证 `terraform destroy` 被拦住
13. 用 `terraform import` 纳管一个手工 `kubectl create` 出来的 namespace
14. 手动删掉 Service，`terraform plan` 观察漂移，`apply` 恢复
15. 手动 `kubectl scale` 改副本数，观察 `plan` 怎么处理

### 第三档：模块与多环境

16. 把第 8 题拆成一个 module（`modules/app`）
17. 用 module 起 dev 和 prod 两套（不同副本数、不同 namespace）
18. 用 `terraform.tfvars` 把两套的参数分离
19. 用 `terraform workspace` 管理两套 state
20. 给 module 写 `outputs`，输出访问命令

### 第四档：综合

21. 一套完整的：Namespace + ConfigMap + Deployment + Service + PVC，全部参数化
22. 加 `depends_on` 保证 ConfigMap 先于 Deployment 创建
23. 用 `dynamic` 块生成 3 个环境变量
24. 用 `lifecycle.ignore_changes` 让 Terraform 忽略 HPA 改的副本数
25. 把整个项目整理成仓库：README + 目录结构 + `.gitignore`

---

## 学习资源

- **官方教程（免费，跟着做）**：<https://developer.hashicorp.com/terraform/tutorials>
- **HCL 语法参考**：<https://developer.hashicorp.com/terraform/language/syntax>
- **华为云 Provider 文档**：<https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs>
- **阿里云 Provider 文档**：<https://registry.terraform.io/providers/aliyun/alicloud/latest/docs>

---

## 最后一句

**Terraform 的难点不在语法，在「想清楚要建什么」。**

语法你三天就能学会，剩下的时间都花在「这个 VPC 的网段该怎么划」「安全组该开哪些端口」上——**而这恰恰是你 7 年基础设施经验最值钱的地方。**

所以别怕，你比大多数学 Terraform 的人起点高得多。
