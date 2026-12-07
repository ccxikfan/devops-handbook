# Helm + ArgoCD 零基础入门 · Mac 版

> 写给「会 Linux、会一点 K8s、但没在生产上用过 Helm 和 ArgoCD」的人。
> 和 Terraform 那份教程同一套结构：先讲为什么，再讲名词，然后动手，最后是坑和节奏。

---

## 目录

- [零、先分清这两样东西（很多人一开始就混了）](#零先分清这两样东西很多人一开始就混了)
- [一、先搞懂：解决什么问题](#一先搞懂解决什么问题)
- [二、名词解释](#二名词解释)
- [三、前置条件：你得先有一个 K8s 集群](#三前置条件你得先有一个-k8s-集群)
- [四、安装 Helm](#四安装-helm)
- [五、第一个实验：装一个现成的 Chart](#五第一个实验装一个现成的-chart)
- [六、解剖一个 Chart 的结构](#六解剖一个-chart-的结构)
- [七、模板语法入门（够用版）](#七模板语法入门够用版)
- [八、自己写一个最小 Chart（从零，不用 helm create）](#八自己写一个最小-chart从零不用-helm-create)
- [九、安装 ArgoCD](#九安装-argocd)
- [十、第一个 ArgoCD 实验](#十第一个-argocd-实验)
- [十一、多环境与进阶](#十一多环境与进阶)
- [十二、常见坑](#十二常见坑)
- [十三、学习节奏（3 周，接在 K8s 集群搭好之后）](#十三学习节奏3-周接在-k8s-集群搭好之后)
- [十四、命令速查](#十四命令速查)
- [学习资源](#学习资源)
- [最后一句](#最后一句)

---

## 零、先分清这两样东西（很多人一开始就混了）

| 工具 | 一句话 | 类比 |
|---|---|---|
| **Helm** | 把一堆 K8s YAML 打包成「可参数化的包」，一键装、一键升级、一键回滚 | **Ansible Role**：把多个 task 打成一个可复用的角色 |
| **ArgoCD** | 盯着一个 git 仓库，集群和 git 不一致就自动拉回来 | **一个永远在跑的 cron job**，专门做「纠偏」 |

**它们不是竞争关系，是上下游：**

```text
Helm 负责「怎么装」  →  ArgoCD 负责「保证一直是装好的样子」
```

**一个装，一个守。**

---

## 一、先搞懂：解决什么问题

### 没有 Helm 的世界

```text
deployment.yaml     ← 80 行
service.yaml        ← 20 行
configmap.yaml      ← 30 行
ingress.yaml        ← 25 行
hpa.yaml            ← 20 行
```

装到 dev 环境：改 5 个文件里的镜像 tag
装到 prod 环境：再改 5 个文件里的副本数和资源限制

问题：

1. **改漏一个**就是事故
2. **回滚**靠手动改回去
3. **没法参数化**：每套环境复制一份，越复制越乱

### 有了 Helm

```text
myapp/
├── Chart.yaml          # 元信息
├── values.yaml         # 所有可调参数
└── templates/          # 带 {{ .Values.xxx }} 的模板
```

一条命令装到任意环境：

```bash
helm install myapp ./myapp -f values-prod.yaml
```

回滚：

```bash
helm rollback myapp 1
```

### 有了 Helm，还是有问题

Helm 解决了「装」，没解决「**装完之后被人手动改乱了怎么办**」。

这就是 ArgoCD 的活：

```text
git 里写：副本数 = 3
实际集群：有人 kubectl scale 成了 1
ArgoCD：检测到不一致 → 自动改回 3
```

**git 是唯一真相源，集群必须向 git 看齐。**

---

## 二、名词解释

### Helm

| 名词 | 解释 | 类比 |
|---|---|---|
| **Chart** | 一个应用包（目录） | 一个 Ansible Role |
| **Release** | 一次安装实例（同一个 Chart 可以装多次，每次一个 release） | 一个 Role 应用到多台机器 |
| **Values** | 参数文件，覆盖模板里的默认值 | `vars` |
| **Template** | 带 `{{ }}` 占位符的 YAML | Jinja2 模板 |
| **Repository** | Chart 的仓库 | 软件源 / yum repo |
| **Revision** | 每次 upgrade 产生一个版本号，用于回滚 | git commit |

### ArgoCD

| 名词 | 解释 |
|---|---|
| **Application** | ArgoCD 里的一「条」部署定义：哪个 git 仓库的哪个路径，部署到哪个集群的哪个 namespace |
| **Sync** | 把 git 里的状态同步到集群的动作 |
| **OutOfSync** | 集群状态和 git 不一致 |
| **Drift** | 同上，指「漂移」 |
| **Self Heal** | 检测到漂移后自动纠正 |
| **App of Apps** | 用一个 Application 管一堆 Application |
| **Sync Wave** | 控制多个资源的创建顺序 |

**最关键的三个词：`Application`、`Synced`、`OutOfSync`。** 看懂这三个，ArgoCD 就懂一半了。

---

## 三、前置条件：你得先有一个 K8s 集群

**Helm 和 ArgoCD 都跑在 K8s 上，没有集群什么都做不了。** 这是硬前置。

### 方案 A：Docker Desktop 内置 K8s（最省事，你已经装了 Docker）

1. 打开 Docker Desktop → 右上角齿轮 **Settings**
2. 左侧 **Kubernetes** → 勾选 **Enable Kubernetes**
3. 点 **Apply & Restart**，等左下角两个图标都变绿（约 3–5 分钟）

验证：

```bash
kubectl get nodes
```

看到 `docker-desktop   Ready` 就成。

### 方案 B：kind（轻量，随时删了重来）

```bash
brew install kind
kind create cluster --name lab
kubectl get nodes
```

用完删除：

```bash
kind delete cluster --name lab
```

### 装 kubectl（如果还没有）

```bash
brew install kubectl
```

> **建议先用方案 A**，零新增安装。等你做 CKA 时再搭 kubeadm 真集群。

---

## 四、安装 Helm

```bash
brew install helm
helm version
```

### 加一个 Chart 仓库

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### 搜一个试

```bash
helm search repo nginx
```

会列出 `bitnami/nginx`、`bitnami/nginx-ingress-controller` 等等。

**Helm 的仓库概念和 yum/apt 一样：先加源，再搜，再装。**

---

## 五、第一个实验：装一个现成的 Chart

```bash
helm install my-nginx bitnami/nginx
```

输出会告诉你 release 名、namespace、访问方式。

### 看它装了什么

```bash
helm list                    # 当前所有 release
kubectl get pods             # Pod 起来了没
kubectl get svc              # Service 有没有
```

### 看这个 release 的详细信息

```bash
helm status my-nginx
helm get values my-nginx     # 这次安装用的参数
```

### 装第二个（同名 Chart，不同 release）

```bash
helm install my-nginx-2 bitnami/nginx --set service.type=NodePort
```

**关键认知**：**一个 Chart 可以装出无数个 Release**。`my-nginx` 和 `my-nginx-2` 是两个独立实例，互不影响。

### 卸载

```bash
helm uninstall my-nginx
helm uninstall my-nginx-2
```

`kubectl get pods` 确认清干净了。

---

## 六、解剖一个 Chart 的结构

```bash
cd ~/helm-lab 2>/dev/null || mkdir -p ~/helm-lab && cd ~/helm-lab
helm create myapp
tree myapp
```

结构：

```text
myapp/
├── Chart.yaml           # 元信息：名字、版本、appVersion
├── values.yaml          # 所有默认参数（最重要）
├── .helmignore          # 打包时忽略哪些文件
├── charts/              # 依赖的子 chart
└── templates/
    ├── _helpers.tpl     # 可复用的模板片段（函数定义）
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    ├── hpa.yaml
    ├── NOTES.txt        # 安装后打印的提示
    └── tests/
```

### 三个文件最关键

**`Chart.yaml`**

```yaml
apiVersion: v2
name: myapp
version: 0.1.0        # Chart 版本
appVersion: "1.0"     # 应用版本（镜像 tag 之类）
```

**`values.yaml`** —— 所有可调参数都在这里，**这是使用者唯一要看的文件**。

```yaml
replicaCount: 1

image:
  repository: nginx
  tag: "1.25"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

resources:
  limits:
    cpu: 100m
    memory: 128Mi
```

**`templates/deployment.yaml`** —— 带占位符的 YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

**模板渲染的本质：把 `{{ }}` 替换成 values 里的值，生成最终 YAML。**

想看渲染结果，不用装：

```bash
helm template myapp ./myapp
```

**这个命令非常有用——出问题先看渲染出来的 YAML 对不对。**

---

## 七、模板语法入门（够用版）

### 1. 取值

```yaml
{{ .Values.replicaCount }}          # 取 values.yaml 里的值
{{ .Release.Name }}                 # 这次安装的名字（helm install 时给的）
{{ .Release.Namespace }}            # 装在哪个 namespace
{{ .Chart.Name }}                   # Chart 名
{{ .Chart.Version }}                # Chart 版本
```

### 2. 条件

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
...
{{- end }}
```

> `{{-` 的减号是「吃掉前面的空白」，不加会多出一堆空行。这是 Helm 模板最常见的丑格式问题。

### 3. 循环

```yaml
env:
{{- range .Values.env }}
  - name: {{ .name }}
    value: {{ .value | quote }}
{{- end }}
```

对应的 values：

```yaml
env:
  - name: ENV
    value: prod
  - name: LOG_LEVEL
    value: info
```

### 4. 引用 `_helpers.tpl` 里定义的片段

`_helpers.tpl` 里：

```yaml
{{- define "myapp.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end }}
```

模板里用：

```yaml
name: {{ include "myapp.fullname" . }}
```

**作用**：统一生成资源名，避免多个 release 名字冲突。

### 5. 常用函数

| 函数 | 用途 |
|---|---|
| `quote` | 加引号：`{{ .Values.tag \| quote }}` |
| `default` | 默认值：`{{ .Values.replicas \| default 1 }}` |
| `toYaml` | 把 map 转 YAML：`{{ toYaml .Values.resources \| nindent 10 }}` |
| `nindent` | 换行 + 缩进 |
| `b64enc` | base64 编码（做 Secret 用） |

---

## 八、自己写一个最小 Chart（从零，不用 helm create）

```bash
mkdir -p ~/helm-lab/mychart/templates && cd ~/helm-lab/mychart
```

**`Chart.yaml`**

```yaml
apiVersion: v2
name: mychart
version: 0.1.0
appVersion: "1.0"
```

**`values.yaml`**

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.25"

service:
  port: 80
```

**`templates/deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-web
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-web
    spec:
      containers:
        - name: web
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
```

**`templates/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-web
spec:
  selector:
    app: {{ .Release.Name }}-web
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
```

### 检查 + 安装

```bash
helm lint .                 # 语法检查
helm template test .        # 先看渲染结果（强烈建议）
helm install test .         # 装
kubectl get pods,svc
```

### 升级

改 `values.yaml` 里的 `replicaCount: 5`，然后：

```bash
helm upgrade test .
kubectl get pods            # 变成 5 个
```

### 看历史 + 回滚

```bash
helm history test
helm rollback test 1        # 回到第 1 版
kubectl get pods            # 回到 2 个
```

**这就是 Helm 最值钱的能力：版本化 + 一键回滚。**

---

## 九、安装 ArgoCD

### 1. 装到集群里

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

等 Pod 起来（约 1–2 分钟）：

```bash
kubectl -n argocd get pods -w
```

看到 `argocd-server` 是 `Running` 就成。

### 2. 拿初始密码

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

用户名：`admin`

### 3. 开个端口转发

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

浏览器打开 <https://localhost:8080>

> 是 **https**，会有证书警告，点「继续访问」即可。

### 4. 装 CLI（可选但方便）

```bash
brew install argocd
argocd login localhost:8080 --insecure
```

---

## 十、第一个 ArgoCD 实验

### 1. 准备一个 git 仓库

在 GitHub 或你自建的 GitLab 上新建一个仓库，放一个 `manifests/` 目录，里面放一个 `deployment.yaml`：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
  template:
    metadata:
      labels:
        app: demo
    spec:
      containers:
        - name: demo
          image: nginx:1.25
```

> 如果是私有仓库，ArgoCD 需要先配凭据（Settings → Repositories）。

### 2. 创建 Application

```yaml
# app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/你的用户名/你的仓库.git
    targetRevision: HEAD
    path: manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: demo
  syncPolicy:
    automated:
      prune: true        # git 里删了，集群里也删
      selfHeal: true     # 集群被改乱，自动改回来
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f app.yaml
```

### 3. 看效果

```bash
kubectl get pods -n demo
```

Pod 应该起来了。UI 里能看到这个 Application 是 **Synced / Healthy**。

### 4. 验证「git 是唯一真相源」

**实验一：改 git**

把 `replicas: 2` 改成 `5`，提交。

约 3 分钟内，ArgoCD 自动同步，`kubectl get pods -n demo` 变成 5 个。

**实验二：改集群**

```bash
kubectl scale deploy demo -n demo --replicas=1
```

等一会儿，再查——**它自己变回 5 个了。**

这就是 `selfHeal`。**这个瞬间，你会真正理解 GitOps 是什么。**

### 5. 观察 OutOfSync

把 ArgoCD 的 automated 关掉（改 app.yaml 删掉 `automated` 段，重新 apply），再手动改集群，你会看到 UI 上变成橙色 **OutOfSync**——这时它只告警，不动手。

**这两种模式都要会用：**
- 开发环境用 `automated`（自动纠偏）
- 生产环境可以只告警，人工点 Sync

---

## 十一、多环境与进阶

### 结构一：Values 分环境（Helm 原生方式）

```text
myapp/
├── values.yaml
├── values-dev.yaml
└── values-prod.yaml
```

ArgoCD 的 Application 里指定：

```yaml
spec:
  source:
    repoURL: ...
    path: charts/myapp
    helm:
      valueFiles:
        - values-prod.yaml
```

### 结构二：Kustomize（ArgoCD 原生支持）

```text
base/          # 公共部分
overlays/
├── dev/
└── prod/
```

> **怎么选**：已经在用 Helm 就继续用 Helm；想要更轻量的「补丁式」覆盖就用 Kustomize。两个 ArgoCD 都支持。

### App of Apps

一个 Application 指向一个目录，目录里全是 Application 的 YAML：

```text
apps/
├── app-frontend.yaml
├── app-backend.yaml
└── app-db.yaml
```

**作用**：一个 git commit 就能管理几十个应用。这是生产环境的常见做法。

### Sync Wave（控制顺序）

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"   # 数字小的先创建
```

典型用途：先建 namespace / CRD，再建应用。

---

## 十二、常见坑

| 坑 | 现象 | 解决 |
|---|---|---|
| **以为 ArgoCD 会自动同步** | 改了 git，集群没变 | 默认**不自动**！必须配 `syncPolicy.automated` |
| **selfHeal 删了你手动改的东西** | 手动 kubectl 加的东西过一会没了 | 这是设计如此。要保留就写进 git |
| **port-forward 断了** | 页面打不开 | 重开命令；或改用 NodePort/Ingress 暴露 |
| **私有仓库同步失败** | `repository not accessible` | 在 Settings → Repositories 里配凭据 |
| **helm upgrade 报 values 冲突** | 参数没生效 | 检查 `-f` 顺序（后者覆盖前者）+ `--set` 优先级最高 |
| **`helm template` 结果和实际不符** | 装上去的 YAML 不对 | 永远先 `helm template` 看一眼 |
| **CRD 装不上** | `no matches for kind` | 用 sync-wave 让 CRD 先装 |
| **忘了 `--insecure`** | CLI 登录报证书错 | 自签证书必须加这个参数 |

---

## 十三、学习节奏（3 周，接在 K8s 集群搭好之后）

| 周 | 目标 | 完成标志 |
|---|---|---|
| **W1** | Helm 基础 | 能用现成 chart 装/升级/回滚，能看懂 `helm template` 的输出 |
| **W2** | 自己写 Chart | 从零写一个带 deployment + service + 环境变量参数的 chart，能装到两个环境 |
| **W3** | ArgoCD | 改 git 自动同步、手动改集群会自动纠偏、能看懂 OutOfSync |

**每周约 5 小时。** 全部在本地集群上做，零成本。

---

## 十四、命令速查

### Helm

```bash
helm repo add <名字> <URL>      # 加仓库
helm repo update                # 更新仓库索引
helm search repo <关键词>        # 搜 chart
helm show values <chart>        # 看默认 values
helm create <名字>              # 生成脚手架
helm lint <目录>                # 语法检查
helm template <名字> <目录>      # 渲染出 YAML（不安装）
helm install <名字> <chart> -f values.yaml
helm upgrade <名字> <chart> -f values.yaml
helm upgrade --install ...      # 幂等：没装就装，装了就更（推荐）
helm list                       # 所有 release
helm history <名字>              # 版本历史
helm rollback <名字> <版本号>     # 回滚
helm uninstall <名字>            # 卸载
```

### ArgoCD

```bash
kubectl -n argocd get pods                    # 看组件
kubectl port-forward svc/argocd-server -n argocd 8080:443
argocd login localhost:8080 --insecure        # CLI 登录
argocd app list                               # 列出应用
argocd app get <名字>                          # 看状态
argocd app sync <名字>                         # 手动同步
argocd app history <名字>                      # 部署历史
argocd app rollback <名字> <版本>               # 回滚
```

---

## 学习资源

- **Helm 官方文档**：<https://helm.sh/zh/docs/>（有中文）
- **ArgoCD 官方文档**：<https://argo-cd.readthedocs.io/>
- **ArgoCD 示例仓库**：<https://github.com/argoproj/argocd-example-apps>
- **GitOps 白皮书（CNCF）**：搜 "GitOps Principles"

---

## 最后一句

**Helm 学的是「怎么把应用打包成可复用的东西」，ArgoCD 学的是「怎么保证集群永远和预期一致」。**

前者是**打包思维**，后者是**声明式运维思维**。

而你 7 年做交付，最熟的恰恰是"**目标状态是什么、怎么保证达到并保持**"——**这两样工具，本质上是把你脑子里的流程，变成机器能执行的代码。**
