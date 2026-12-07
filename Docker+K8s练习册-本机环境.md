# Docker + K8s 练习册 · 基于你的本机环境

> 全部离线可做——用的是你本地已有的 `alpine:latest`、`demo-app:4/5` 镜像。
> 不需要联网拉镜像，不需要云账号。

---

## 目录

- [怎么读这份练习册（先看这个）](#怎么读这份练习册先看这个)
- [先回答你的问题：单节点够不够练「漂移」？](#先回答你的问题单节点够不够练漂移)
- [你的环境快照](#你的环境快照)
- **[A. Docker 基础（8 题）](#a-docker-基础8-题)**
  - [A1 · 写第一个 Dockerfile](#a1--写第一个-dockerfile)
  - [A2 · COPY 和 WORKDIR](#a2--copy-和-workdir)
  - [A3 · 多阶段构建](#a3--多阶段构建)
  - [A4 · 构建参数 ARG vs 环境变量 ENV](#a4--构建参数-arg-vs-环境变量-env)
  - [A5 · 镜像分层与缓存](#a5--镜像分层与缓存)
  - [A6 · .dockerignore](#a6--dockerignore)
  - [A7 · 数据卷持久化](#a7--数据卷持久化)
  - [A8 · 容器之间通信](#a8--容器之间通信)
- **[B. Docker 进阶（5 题）](#b-docker-进阶5-题)**
  - [B1 · 健康检查 HEALTHCHECK](#b1--健康检查-healthcheck)
  - [B2 · 非 root 运行](#b2--非-root-运行)
  - [B3 · 只读文件系统](#b3--只读文件系统)
  - [B4 · 限制资源](#b4--限制资源)
  - [B5 · 查看容器内部](#b5--查看容器内部)
- **[C. K8s 基础（8 题）](#c-k8s-基础8-题)**
  - [C1 · 第一个 Pod](#c1--第一个-pod)
  - [C2 · Deployment 与自愈](#c2--deployment-与自愈)
  - [C3 · Service 与访问](#c3--service-与访问)
  - [C4 · ConfigMap](#c4--configmap)
  - [C5 · Secret](#c5--secret)
  - [C6 · 探针（重点）](#c6--探针重点)
  - [C7 · 资源限制与 OOM](#c7--资源限制与-oom)
  - [C8 · PVC（注意 WaitForFirstConsumer）](#c8--pvc注意-waitforfirstconsumer)
- **[D. K8s 运维（6 题）](#d-k8s-运维6-题)**
  - [D1 · 滚动更新与回滚](#d1--滚动更新与回滚)
  - [D2 · 故意制造 CrashLoopBackOff](#d2--故意制造-crashloopbackoff)
  - [D3 · 故意制造 ImagePullBackOff](#d3--故意制造-imagepullbackoff)
  - [D4 · 用 events 排查](#d4--用-events-排查)
  - [D5 · 进入容器排查](#d5--进入容器排查)
  - [D6 · 清理所有练习资源](#d6--清理所有练习资源)
- **[E. 多节点调度（5 题，需要 kind）](#e-多节点调度5-题需要-kind)**
  - [E0 · 建 2 节点集群](#e0--建-2-节点集群)
  - [E1 · 观察 Pod 被调度到哪个节点](#e1--观察-pod-被调度到哪个节点)
  - [E2 · nodeSelector 强制调度](#e2--nodeselector-强制调度)
  - [E3 · 污点与容忍（这才是"为什么有的节点不接 Pod"）](#e3--污点与容忍这才是为什么有的节点不接-pod)
  - [E4 · drain 驱逐 —— 真正的"调度漂移"](#e4--drain-驱逐--真正的调度漂移)
- **[F. 数据迁移与备份（3 题）](#f-数据迁移与备份3-题)**
  - [F1 · 备份一个 volume](#f1--备份一个-volume)
  - [F2 · 把数据迁到一个新名字的卷](#f2--把数据迁到一个新名字的卷)
  - [F3 · `docker compose down` 到底会不会删数据](#f3--docker-compose-down-到底会不会删数据)
- **[G. 实战项目：K8s + Harbor 私有仓库与监控接入](#g-实战项目k8s--harbor-私有仓库与监控接入)**
  - [G1. 环境信息](#g1-环境信息)
  - [G2. Harbor 仓库搭建](#g2-harbor-仓库搭建)
  - [G3. Rocky Linux 部署 K8s 单节点集群与初始化](#g3-rocky-linux-部署-k8s-单节点集群与初始化)
  - [G4. 部署过程中的核心故障与解决方案](#g4-部署过程中的核心故障与解决方案)
  - [G5. 验证与结果测试](#g5-验证与结果测试)
  - [G6. 常用命令速查](#g6-常用命令速查)
  - [G7. 配套 YAML 配置片段](#g7-配套-yaml-配置片段)
  - [G8. Kubernetes 监控部署常用命令速查](#g8-kubernetes-监控部署常用命令速查)
- **[附录](#附录)**
  - [一、两套集群来回切](#一两套集群来回切)
  - [二、清理所有练习](#二清理所有练习)
  - [三、进度自查表](#三进度自查表)
  - [最后一句](#最后一句)

> 条目可点击跳转（GitHub、VS Code、Obsidian 支持）；Typora 用左侧「大纲」面板。

---

## 怎么读这份练习册（先看这个）

**每个代码块前面都有个"语言标记"，它决定这段东西放哪、怎么用：**

| 标记 | 是什么 | 怎么用 |
|---|---|---|
| ` ```bash ` | **终端命令** | 直接粘到终端执行 |
| ` ```dockerfile ` | **Dockerfile 的内容** | 写进名为 `Dockerfile` 的**文件**里，**不能直接敲** |
| ` ```yaml ` | **K8s 资源清单** | 写进 `xxx.yaml` 文件，再用 `kubectl apply -f` 执行 |
| ` ```text ` | 文件内容或预期输出 | 照着写 / 用来对照，不执行 |

**记法：`bash` 是「敲」的，`dockerfile` 和 `yaml` 是「写」的。**

### 最容易搞错的一处

看到这个：

```dockerfile
FROM alpine:latest
CMD ["echo", "hello"]
```

**这不是命令。** 敲进终端会报 `command not found: FROM`。

它要写进文件：

```bash
cat > Dockerfile <<'EOF'
FROM alpine:latest
CMD ["echo", "hello"]
EOF

docker build -t my-hello:v1 .
docker run --rm my-hello:v1
```

> `cat > Dockerfile <<'EOF' ... EOF` 的意思是：把中间的内容写进 `Dockerfile` 这个文件。
> 这也是练习时最快的写法——不用打开编辑器。

### 三个固定的"文件-命令"组合

| 你写的东西 | 放在哪 | 用什么命令跑 |
|---|---|---|
| `dockerfile` 块 | 文件名必须是 `Dockerfile` | `docker build -t 名字:tag .` |
| `yaml` 块 | `xxx.yaml` | `kubectl apply -f xxx.yaml` |
| `bash` 块 | 不落地 | 直接粘贴 |

---

## 先回答你的问题：单节点够不够练「漂移」？

**要看你说的是哪种漂移。这两种完全不同：**

| 漂移类型 | 是什么 | 单节点够吗 |
|---|---|---|
| **配置漂移**（configuration drift） | 有人手动改了集群，实际状态 ≠ 期望状态 | ✅ **完全够** |
| **调度漂移**（rescheduling） | 节点挂了，Pod 被重新调度到别的节点 | ❌ **不够** |

### 配置漂移——单节点够用

你现在就能练：

```bash
kubectl -n tf-demo scale deploy demo-app --replicas=1   # 手动改
terraform plan                                          # Terraform 发现漂移
kubectl -n tf-demo delete svc demo-app                  # 手动删
terraform apply                                         # 重建
```

**你之前的练习 14、15 就是在做这个，单节点毫无问题。**

甚至「删掉 Pod，Deployment 自动重建」——**这也是一种漂移纠偏**，单节点就能练。

### 调度漂移——单节点做不了

单节点只有一台机器，节点挂了 Pod **无处可去**。所以这些练不了：

- Pod 因节点资源不足被驱逐到别的节点
- `nodeSelector` / 节点亲和性 的真实效果
- `kubectl drain` 驱逐后 Pod 在别的节点重建
- 节点 NotReady 后的迁移

**能"看到"机制，但看不到效果。**

### 解决办法：用 kind 建 2 节点集群

你本地已经有 `kindest/node:v1.36.1` 镜像，**不用下载，直接能起。**

```bash
# 1. 装 kind（brew 修好了就用第一条，没修好就用第二条）
brew install kind

# 或者直接下二进制
curl -Lo /tmp/kind https://github.com/kubernetes-sigs/kind/releases/latest/download/kind-darwin-arm64
chmod +x /tmp/kind && sudo mv /tmp/kind /usr/local/bin/kind

# 2. 写配置
cat > /tmp/kind-2node.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
EOF

# 3. 创建（指定本地已有的镜像版本，避免下载）
kind create cluster --name lab --config /tmp/kind-2node.yaml --image kindest/node:v1.36.1

# 4. 验证
kubectl get nodes
# 应该看到 lab-control-plane 和 lab-worker 两个 Ready
```

> ⚠️ **你的 Docker 虚拟机总共只有 5.78 GiB 内存。**
> 内置 K8s 和 kind 同时跑会很吃紧。练 E 部分时建议先关掉内置 K8s
> （Docker Desktop → Settings → Kubernetes → 取消勾选），练完再开回来。

**切回内置集群：**

```bash
kubectl config use-context docker-desktop
```

**切到 kind 集群：**

```bash
kubectl config use-context kind-lab
```

---

## 你的环境快照

| 项 | 值 |
|---|---|
| Docker | **29.9.2** |
| CPU / 内存 | **10 核 / 5.78 GiB** |
| K8s | 单节点 `desktop-control-plane`，**v1.36.1**，Debian 13，containerd 2.3.1 |
| StorageClass | **`standard`（默认）**，`rancher.io/local-path`，`WaitForFirstConsumer` |
| 可离线用的镜像 | **`alpine:latest`**、**`demo-app:4`**、**`demo-app:5`** |
| 内置 K8s 里已有 | `tf-demo`：Deployment `demo-app` 3/3 + Service |

**`demo-app:5` 是 nginx 基础镜像**，所以做 Web 类练习不用另外拉 nginx。

---

# A. Docker 基础（8 题）

> 全部用 `alpine:latest` 做，离线可跑。

## A1 · 写第一个 Dockerfile

**目标**：基于 `alpine:latest` 构建一个镜像，容器启动时打印一行文字。

```bash
mkdir -p ~/dk-lab/a1 && cd ~/dk-lab/a1
```

```dockerfile
FROM alpine:latest
CMD ["echo", "hello from my first image"]
```

```bash
docker build -t my-hello:v1 .
docker run --rm my-hello:v1
```

**验收**：输出 `hello from my first image`；`docker images | grep my-hello` 能看到。

---

## A2 · COPY 和 WORKDIR

**目标**：把本地文件复制进镜像，并设置工作目录。

**这道题真正要理解的**：`COPY` 只能复制**构建上下文（当前目录）里存在**的文件。文件不存在，build 直接失败。

### 第 1 步 · 单独建目录

```bash
mkdir -p ~/dk-lab/a2 && cd ~/dk-lab/a2
pwd
# 必须是 ~/dk-lab/a2，不在这个目录里 COPY 就找不到文件
```

### 第 2 步 · 造一个被复制的文件

```bash
echo "这是从文件里读出来的内容" > hello.txt
cat hello.txt
```

### 第 3 步 · 写 Dockerfile

```dockerfile
FROM alpine:latest
WORKDIR /app
COPY hello.txt .
CMD ["cat", "hello.txt"]
```

```bash
cat > Dockerfile <<'EOF'
FROM alpine:latest
WORKDIR /app
COPY hello.txt .
CMD ["cat", "hello.txt"]
EOF
```

### 第 4 步 · 构建（换了内容必须重新 build）

```bash
docker build -t my-copy:v1 .
```

> ⚠️ **最容易犯的错**：改完 Dockerfile 直接 `docker run`——跑的**还是旧镜像**。
> `docker run` 用的是镜像，不是 Dockerfile。改了文件不 build，镜像里还是老内容。

### 第 5 步 · 运行

```bash
docker run --rm my-copy:v1
# 这是从文件里读出来的内容
```

### 验收

```bash
# 1. 内容对
docker run --rm my-copy:v1
# 这是从文件里读出来的内容

# 2. 文件确实进了镜像，而且在 /app 下
docker run --rm my-copy:v1 ls -l /app
# -rw-r--r--  1 root  root  37 ... hello.txt
```

**`ls -l /app` 能列出 hello.txt，才算 COPY 成功。**

### 常见报错对照

| 报错 | 原因 |
|---|---|
| `failed to compute cache key: "/hello.txt" not found` | **当前目录没有 hello.txt**，或 build 时不在 a2 目录 |
| `cat: can't open 'hello.txt'` | `WORKDIR` 没写，或 `CMD` 里的路径不对 |
| 输出的还是上一题的内容 | **没重新 build**，还在跑旧镜像 |

### 思考

1. `COPY . .` 和 `COPY hello.txt .` 有什么区别？**为什么推荐后者？**
2. `COPY hello.txt .` 里的 `.` 指的是哪？
   （提示：是 `WORKDIR`，不是宿主机的当前目录）

---

## A3 · 多阶段构建

**目标**：用两个 `FROM`，第一阶段"构建"，第二阶段只拷产物，让最终镜像变小。

**提示**

```dockerfile
# 阶段一：构建（假设产物是一个文本文件）
FROM alpine:latest AS builder
RUN echo "compiled at $(date)" > /build/app.txt

# 阶段二：只拷产物
FROM alpine:latest
COPY --from=builder /build/app.txt /app.txt
CMD ["cat", "/app.txt"]
```

**验收**：`docker images` 里最终镜像比单阶段的小（或至少不把构建工具带进去）。

**关键认知**：**多阶段构建是减小镜像体积最有效的手段。**

---

## A4 · 构建参数 ARG vs 环境变量 ENV

**目标**：搞清楚 `ARG` 和 `ENV` 的区别。

```dockerfile
FROM alpine:latest
ARG BUILD_NO=0
ENV APP_ENV=dev
RUN echo "build=${BUILD_NO}" > /info.txt
CMD ["sh", "-c", "cat /info.txt; echo app_env=${APP_ENV}"]
```

```bash
docker build --build-arg BUILD_NO=42 -t arg-demo:v1 .
docker run --rm arg-demo:v1
```

**验收**：输出 `build=42` 和 `app_env=dev`。

**关键区别**

| | `ARG` | `ENV` |
|---|---|---|
| 什么时候生效 | **构建时** | 构建时 + **运行时** |
| 容器里能读到吗 | 不能（除非再 ENV） | 能 |
| 常见用途 | 版本号、构建号 | 应用配置 |

> 你之前踩的「镜像叫 `:5`，version.txt 却是 build 4」就是这个坑——**`--build-arg` 决定内容，`-t` 只是标签。**

---

## A5 · 镜像分层与缓存

**目标**：观察「改一行代码导致整个依赖重新安装」的现象。

**提示**

```dockerfile
# 版本一：先拷贝所有文件（差）
FROM alpine:latest
COPY . /app
RUN echo "installing deps..." && sleep 2
CMD ["sh", "-c", "ls /app"]
```

```dockerfile
# 版本二：先装依赖，再拷代码（好）
FROM alpine:latest
WORKDIR /app
RUN echo "installing deps..." && sleep 2
COPY . /app
CMD ["sh", "-c", "ls /app"]
```

**操作**：各 build 两次，第二次改一下 `hello.txt` 的内容再 build。

**验收**：版本二第二次 build **跳过了** `RUN` 那层（显示 `CACHED`）；版本一没有。

**关键认知**：**Docker 按层缓存，把「变化少的」放前面，「变化多的」放后面。**

---

## A6 · .dockerignore

**目标**：让构建上下文变小。

```bash
mkdir -p ~/dk-lab/a6 && cd ~/dk-lab/a6
echo "FROM alpine:latest" > Dockerfile
dd if=/dev/zero of=big.bin bs=1m count=100   # 造一个 100MB 的无用文件
```

先 build 一次（观察上下文大小），然后加 `.dockerignore`：

```text
big.bin
*.log
.git
node_modules
```

再 build，对比 `Sending build context` 那行的大小。

**验收**：加了 `.dockerignore` 后，构建上下文从 100MB 降到几 KB。

---

## A7 · 数据卷持久化

**目标**：容器删了，数据还在。

```bash
docker volume create mydata
docker run --rm -v mydata:/data alpine:latest sh -c 'echo persist > /data/f.txt'
docker run --rm -v mydata:/data alpine:latest cat /data/f.txt
```

**验收**：第二个容器能读到 `persist`——**说明数据在卷里，不在容器里。**

**清理**：`docker volume rm mydata`

---

## A8 · 容器之间通信

**目标**：两个容器通过自定义网络，用**容器名**互相访问。

```bash
docker network create mynet

docker run -d --name web --network mynet demo-app:5
docker run --rm --network mynet alpine:latest \
  sh -c 'wget -qO- http://web/version.txt'
```

**验收**：输出 `CI/CD demo build N`。

**关键认知**：**默认 bridge 网络只能用 IP 互访；自定义网络才有 DNS，能用容器名。** 这也是 docker-compose 里服务名能直接当主机名的原因。

**清理**

```bash
docker rm -f web && docker network rm mynet
```

---

# B. Docker 进阶（5 题）

## B1 · 健康检查 HEALTHCHECK

**目标**：给镜像加健康检查，让 `docker ps` 显示 `healthy`。

```dockerfile
FROM demo-app:5
HEALTHCHECK --interval=5s --timeout=2s --retries=3 \
  CMD wget -qO- http://localhost/healthz || exit 1
```

```bash
docker build -t hc-demo:v1 .
docker run -d --name hc hc-demo:v1
sleep 20 && docker ps --format '{{.Names}}\t{{.Status}}'
```

**验收**：`STATUS` 列显示 `Up ... (healthy)`。

**进阶**：把 `/healthz` 改成一个不存在的路径（如 `/nope`），再看状态变成 `unhealthy`。

---

## B2 · 非 root 运行

**目标**：让容器以普通用户运行，而不是 root。

```dockerfile
FROM alpine:latest
RUN adduser -D -u 1000 appuser
USER appuser
CMD ["id"]
```

**验收**：输出 `uid=1000(appuser)`。

**为什么重要**：容器里默认是 root，一旦逃逸影响面很大。**生产镜像必须非 root**——这也是 K8s `securityContext` 的常见要求。

---

## B3 · 只读文件系统

```bash
docker run --rm --read-only alpine:latest sh -c 'echo x > /tmp/a' 
# 会失败
docker run --rm --read-only --tmpfs /tmp alpine:latest sh -c 'echo x > /tmp/a && cat /tmp/a'
# 成功
```

**验收**：能解释「为什么要只读 + tmpfs」。

---

## B4 · 限制资源

```bash
docker run --rm --memory=64m --cpus=0.5 alpine:latest \
  sh -c 'echo limited ok'
```

**验收**：能跑通。再试试 `--memory=8m`，观察是否 OOM。

**关键认知**：**Docker 的 `--memory` 对应 K8s 的 `resources.limits.memory`，是同一套 cgroup 机制。**

---

## B5 · 查看容器内部

```bash
docker run -d --name inspect-me demo-app:5
docker exec -it inspect-me sh
# 在里面：ls /usr/share/nginx/html/ 、cat /etc/os-release
exit
docker logs inspect-me
docker inspect inspect-me | head -30
```

**验收**：能说清 `exec` / `logs` / `inspect` 三个命令各自看什么。

---

# C. K8s 基础（8 题）

> 需要切回内置集群：`kubectl config use-context docker-desktop`

## C1 · 第一个 Pod

```bash
kubectl run c1-pod --image=demo-app:5 --image-pull-policy=IfNotPresent --restart=Never
kubectl get pod c1-pod -w
kubectl logs c1-pod
kubectl delete pod c1-pod
```

**验收**：Pod 从 `ContainerCreating` → `Running` → `Completed`。

---

## C2 · Deployment 与自愈

```bash
kubectl create deployment c2-app --image=demo-app:5 --replicas=2
kubectl get pods -l app=c2-app
kubectl delete pod -l app=c2-app        # 手动删
kubectl get pods -l app=c2-app          # 立刻重建了
```

**验收**：删完 Pod 后 10 秒内又出现 2 个新的。

**这就是"漂移纠偏"**——Deployment 控制器发现实际副本数不等于期望值，自动补齐。

---

## C3 · Service 与访问

```bash
kubectl expose deployment c2-app --port=80 --target-port=80 --name=c2-svc
kubectl get svc c2-svc
kubectl get endpoints c2-svc
kubectl port-forward svc/c2-svc 30101:80
# 另开窗口
curl http://127.0.0.1:30101/version.txt
```

**验收**：`endpoints` 有 2 个 IP；curl 返回版本号。

---

## C4 · ConfigMap

```bash
kubectl create configmap c4-config --from-literal=APP_ENV=lab --from-literal=LOG=debug
kubectl get cm c4-config -o yaml
```

然后建一个 Pod 引用它：

```bash
kubectl run c4-pod --image=alpine:latest --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"c4","image":"alpine:latest","command":["sh","-c","env; sleep 3600"],"envFrom":[{"configMapRef":{"name":"c4-config"}}]}]}}'
kubectl logs c4-pod | grep -E "APP_ENV|LOG"
```

**验收**：日志里能看到 `APP_ENV=lab`。

**清理**：`kubectl delete pod c4-pod`

---

## C5 · Secret

```bash
kubectl create secret generic c5-secret --from-literal=password=123456
kubectl get secret c5-secret -o yaml     # base64，不是加密！
echo -n 'MTIzNDU2' | base64 -d           # 能直接解出明文
```

**关键认知**：**Secret 默认只是 base64 编码，不是加密。** 生产要配合 `etcd` 加密、RBAC、Kyverno 策略。

---

## C6 · 探针（重点）

**目标**：亲手制造一次 `Running 但 0/1`。

```yaml
# c6.yaml
apiVersion: v1
kind: Pod
metadata:
  name: c6-probe
spec:
  containers:
    - name: app
      image: demo-app:5
      imagePullPolicy: IfNotPresent
      readinessProbe:
        httpGet:
          path: /no-such-path     # 故意写错
          port: 80
        periodSeconds: 5
```

```bash
kubectl apply -f c6.yaml
kubectl get pod c6-probe -w
```

**验收**：状态一直是 `Running` 但 `READY 0/1`；`kubectl describe` 里能看到 `Readiness probe failed: HTTP probe failed with statuscode: 404`。

**把 `/no-such-path` 改成 `/healthz`**，再 apply，观察变成 `1/1`。

**关键认知**：`404` = 路径错，`403` = 权限，`connection refused` = 服务没起。

**清理**：`kubectl delete pod c6-probe`

---

## C7 · 资源限制与 OOM

**目标**：让容器因为内存超限被 Killed。

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: c7-oom
spec:
  containers:
    - name: app
      image: alpine:latest
      command: ["sh", "-c", "dd if=/dev/zero of=/dev/null bs=1M"]
      resources:
        limits:
          memory: "16Mi"
```

**验收**：`kubectl get pod c7-oom` 显示 `OOMKilled`；`describe` 里 `Last State: Terminated, Reason: OOMKilled`。

> ⚠️ 你的节点只有 5.8 GiB，**别写大内存限制做实验**。`16Mi` 足够触发。

**清理**：`kubectl delete pod c7-oom`

---

## C8 · PVC（注意 WaitForFirstConsumer）

```yaml
# c8.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: c8-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: c8-pod
spec:
  containers:
    - name: app
      image: alpine:latest
      command: ["sh", "-c", "echo hello > /data/f.txt; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: c8-pvc
```

**观察点**：只 `kubectl apply -f c8.yaml` 里的 PVC 部分，PVC 会一直 `Pending`——**因为 `standard` 是 `WaitForFirstConsumer`，没有 Pod 用就不会绑定。**

**验收**：Pod 起来后 `kubectl get pvc c8-pvc` 变成 `Bound`。

**清理**：`kubectl delete -f c8.yaml`

---

# D. K8s 运维（6 题）

## D1 · 滚动更新与回滚

```bash
kubectl create deployment d1-app --image=demo-app:5 --replicas=3
kubectl set image deploy/d1-app demo-app=demo-app:4     # 换镜像
kubectl rollout status deploy/d1-app
kubectl rollout history deploy/d1-app
kubectl rollout undo deploy/d1-app                       # 回滚
kubectl get rs                                            # 看到多个 ReplicaSet
```

**验收**：能看到 `REVISION` 变化，回滚后 Pod 又用回 `demo-app:5`。

---

## D2 · 故意制造 CrashLoopBackOff

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: d2-crash
spec:
  containers:
    - name: app
      image: alpine:latest
      command: ["sh", "-c", "echo starting; exit 1"]   # 启动就退出
```

**验收**：状态从 `Running` → `Error` → `CrashLoopBackOff`，`RESTARTS` 递增。

**排查**：`kubectl logs d2-crash --previous` 能看到上一次的输出。

---

## D3 · 故意制造 ImagePullBackOff

```bash
kubectl run d3-bad --image=nginx:no-such-tag --restart=Never
kubectl get pod d3-bad -w
kubectl describe pod d3-bad | tail -10
```

**验收**：Events 里能看到 `manifest unknown` 或 `pull access denied`。

**关键认知**：**这是「镜像不存在」，不是网络问题。** 看 Events 最后一条能区分。

---

## D4 · 用 events 排查

```bash
kubectl get events --sort-by=.lastTimestamp | tail -20
kubectl get events --field-selector type=Warning
kubectl get events -w        # 实时
```

**验收**：能在一堆正常事件里，快速找到 `Warning` 的那几条。

---

## D5 · 进入容器排查

```bash
kubectl exec -it deploy/c2-app -- sh
# 里面：curl localhost/version.txt 、ls /usr/share/nginx/html/
exit

kubectl exec deploy/c2-app -- env | sort
```

**关键认知**：**`exec` 是「在 Pod 内部验证」，能快速区分「应用有问题」还是「网络有问题」。**

---

## D6 · 清理所有练习资源

```bash
kubectl delete pod c1-pod c4-pod c5-... 2>/dev/null
kubectl delete deploy c2-app d1-app
kubectl delete svc c2-svc
kubectl delete cm c4-config
kubectl delete secret c5-secret
kubectl get all
```

**验收**：`kubectl get all` 只剩 `service/kubernetes`。

---

# E. 多节点调度（5 题，需要 kind）

> 这 4 题是**单节点做不到**的。做完你就理解「调度漂移」了。

## E0 · 建 2 节点集群

见本文开头「解决办法」那一节。

**验收**

```bash
kubectl get nodes -o wide
# lab-control-plane   Ready   control-plane
# lab-worker          Ready   <none>
```

---

## E1 · 观察 Pod 被调度到哪个节点

```bash
kubectl create deployment e1-app --image=demo-app:5 --replicas=4
kubectl get pods -o wide
```

**验收**：看 `NODE` 列——**4 个 Pod 会被分散到两个节点上。**

**思考**：为什么不是全在一个节点？

---

## E2 · nodeSelector 强制调度

```bash
kubectl label node <worker节点名> disk=ssd

cat > /tmp/e2.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: e2-pinned
spec:
  nodeSelector:
    disk: ssd
  containers:
    - name: app
      image: demo-app:5
      imagePullPolicy: IfNotPresent
EOF

kubectl apply -f /tmp/e2.yaml
kubectl get pod e2-pinned -o wide
```

**验收**：`NODE` 列一定是那个打了 `disk=ssd` 的节点。

**进阶**：把 label 删了再重建 Pod，观察它 `Pending`（没有节点满足条件）。

---

## E3 · 污点与容忍（这才是"为什么有的节点不接 Pod"）

```bash
# 给 worker 打污点：不接受任何 Pod
kubectl taint node <worker节点名> dedicated=lab:NoSchedule

# 1. 普通 Pod → 只能去 control-plane
kubectl create deployment e3-normal --image=demo-app:5 --replicas=2
kubectl get pods -o wide

# 2. 带容忍的 Pod → 才能去 worker
kubectl run e3-tolerate --image=demo-app:5 --image-pull-policy=IfNotPresent \
  --overrides='{"spec":{"tolerations":[{"key":"dedicated","operator":"Equal","value":"lab","effect":"NoSchedule"}]}}'

kubectl get pod e3-tolerate -o wide
```

**验收**：`e3-normal` 的 Pod 全在 control-plane；`e3-tolerate` 在 worker 上。

**清理污点**：`kubectl taint node <worker> dedicated=lab:NoSchedule-`

---

## E4 · drain 驱逐 —— 真正的"调度漂移"

**这是单节点做不到、也是最能理解"漂移"的一题。**

```bash
# 1. 建一个 3 副本 Deployment
kubectl create deployment e4-app --image=demo-app:5 --replicas=3
kubectl get pods -o wide

# 2. 驱逐 worker 节点上的所有 Pod
kubectl drain <worker节点名> --ignore-daemonsets --delete-emptydir-data

# 3. 观察
kubectl get pods -o wide
```

**验收**：**原本在 worker 上的 Pod 全部在 control-plane 重建了。**

**这就是调度漂移**——节点不可用，Pod 被重新调度到别处。

**恢复节点**

```bash
kubectl uncordon <worker节点名>
kubectl get nodes
```

**思考题**：如果只有一个节点，`drain` 之后 Pod 会去哪？（答案：**无处可去，会一直 Pending**——这就是单节点的局限。）

---

# F. 数据迁移与备份（3 题）

> 这部分练的是**「数据比容器重要」**这件事。
> 用测试数据做，**别拿你的 GitLab 卷做实验**。

## F1 · 备份一个 volume

**目标**：把卷打包成 tar.gz，删掉原卷，再从备份恢复。

**知识点**：`docker run -v` 挂载卷、`tar`、备份/恢复的标准姿势

```bash
# 1. 造数据
docker volume create f1-src
docker run --rm -v f1-src:/data alpine:latest sh -c '
  mkdir -p /data/sub && echo hello > /data/a.txt && echo world > /data/sub/b.txt
  ls -lR /data
'

# 2. 备份（注意 :ro 只读挂载）
mkdir -p ~/dk-lab/f1 && cd ~/dk-lab/f1
docker run --rm -v f1-src:/src:ro -v "$PWD":/backup alpine:latest \
  tar czf /backup/f1-src.tar.gz -C /src .

ls -lh f1-src.tar.gz

# 3. 删掉原卷（模拟"数据丢了"）
docker volume rm f1-src

# 4. 恢复到一个新卷
docker volume create f1-restored
docker run --rm -v f1-restored:/dst -v "$PWD":/backup alpine:latest \
  sh -c 'tar xzf /backup/f1-src.tar.gz -C /dst'

# 5. 验证
docker run --rm -v f1-restored:/data alpine:latest sh -c 'find /data -type f -exec sh -c "echo === {}; cat {}" \;'
```

**验收**：能看到 `a.txt` 和 `sub/b.txt` 两个文件，内容分别是 `hello` 和 `world`。

**清理**

```bash
docker volume rm f1-restored
rm -rf ~/dk-lab/f1
```

**关键认知**：**卷可以删了再恢复——前提是你备份过。** 没备份的卷删了就是没了。

---

## F2 · 把数据迁到一个新名字的卷

**目标**：不删原卷，把内容复制到新卷，验证一致后再切换。

**知识点**：`cp -a`、`diff`、迁移的「先复制后切换」原则

```bash
# 1. 源卷（多造点文件，模拟真实场景）
docker volume create f2-old
docker run --rm -v f2-old:/data alpine:latest sh -c '
  mkdir -p /data/{conf,logs} && \
  echo cfg > /data/conf/app.conf && \
  for i in $(seq 1 100); do echo "line $i" > /data/logs/$i.log; done
'

# 2. 建新卷
docker volume create f2-new

# 3. 复制（-a 保留权限！）
docker run --rm -v f2-old:/src:ro -v f2-new:/dst alpine:latest \
  sh -c 'cp -a /src/. /dst/'

# 4. 三项验证
docker run --rm -v f2-old:/a:ro -v f2-new:/b:ro alpine:latest sh -c '
  echo "文件数: $(find /a|wc -l) / $(find /b|wc -l)"
  echo "字节数: $(du -sb /a|cut -f1) / $(du -sb /b|cut -f1)"
  echo "差异行: $(diff <(cd /a && find . |sort) <(cd /b && find . |sort) | wc -l)"
'
```

**验收**

- 文件数相同
- 字节数相同
- **差异行 = 0**

**进阶 · 故意搞错一次**

把第 3 步的 `cp -a` 换成 `cp -r`，然后对比权限：

```bash
docker run --rm -v f2-new:/b:ro alpine:latest ls -l /b/conf/app.conf
```

`cp -r` 会让新文件**变成 root:root**（取决于 umask），而 `cp -a` 会保留原属主。

> 真实的 PostgreSQL 数据目录是 `700 + 非 root 属主`，**用 `cp -r` 迁移后数据库直接起不来**。

**清理**

```bash
docker volume rm f2-old f2-new
```

---

## F3 · `docker compose down` 到底会不会删数据

**目标**：亲手验证 `down` 和 `down -v` 的区别。

**知识点**：compose 卷生命周期、命名规则 `<项目名>_<卷名>`

```bash
mkdir -p ~/dk-lab/f3 && cd ~/dk-lab/f3

cat > compose.yaml <<'EOF'
name: f3lab
services:
  app:
    image: alpine:latest
    command: ["sh", "-c", "sleep 3600"]
    volumes:
      - data:/data
volumes:
  data:
EOF

# 1. 起来，写数据
docker compose up -d
docker compose exec app sh -c 'echo persist-me > /data/x.txt'

# 2. 卷的真实名字是什么
docker volume ls | grep f3lab
# f3lab_data        ← 注意：项目名_data

# 3. down（不加 -v）
docker compose down
docker volume ls | grep f3lab
# f3lab_data        ← 还在

# 4. 再起来，数据还在吗
docker compose up -d
docker compose exec app cat /data/x.txt
# persist-me        ← 还在

# 5. 换成 down -v
docker compose down -v
docker volume ls | grep f3lab
# （空，卷没了）
```

**验收**：第 4 步能看到 `persist-me`，第 5 步卷消失。

**关键认知**

| 命令 | 容器 | 网络 | **卷** |
|---|---|---|---|
| `docker compose down` | 删 | 删 | **保留** |
| `docker compose down -v` | 删 | 删 | **删掉** |

> **`-v` 是 `--volumes` 的缩写，不是 verbose。**
> 一个字母，差别是「数据还在」和「数据没了」。

**清理**

```bash
cd ~ && rm -rf ~/dk-lab/f3
```

---

# G. 实战项目：K8s + Harbor 私有仓库与监控接入

> 这一部分来自你的实战笔记：在一台 Rocky Linux ARM64 上从零搭 Harbor、初始化单节点 K8s、踩完私有仓库的坑，再把 Prometheus / Grafana / Node Exporter 接进监控。

> **环境**：Rocky Linux ARM64 · Kubernetes v1.30.2（单节点 all-in-one）· Containerd · Flannel · Harbor 2.15.1
> **来源**：Notion 笔记整理，2026-12-07

---

## G1. 环境信息

- 操作系统：Rocky Linux (ARM64)
- K8s 版本：v1.30.2 (Single Node / All-in-one)
- 容器运行时：Containerd
- 网络插件 (CNI)：Flannel
- 私有镜像仓库：Harbor (172.16.65.129，HTTP 协议)

## G2. Harbor 仓库搭建

### 1、基础环境准备

创建Rocky Linux虚拟机，这里以4G内存，20G硬盘为例

![图 1](assets/k8s-harbor/img-01.png)

Harbor下载链接

相关链接：<https://github.com/goharbor/harbor/releases/>

解压harbor压缩包

```bash
tar xvf harbor-offline-installer-aarch64-v2.15.1.tar
```

进入解压目录

```bash
cd harbor/ && ls
```

导入harbor镜像

```bash
docker load -i harbor.v2.15.1.tar.gz
```

![图 2](assets/k8s-harbor/img-02.png)

备份harbor.yml配置文件并修改

```bash
cp harbor.yml.tmpl harbor.yml
```

![图 3](assets/k8s-harbor/img-03.png)

hostname修改为本机实际ip

![图 4](assets/k8s-harbor/img-04.png)

内网使用，建议使用http协议，https的部分#注释即可

![图 5](assets/k8s-harbor/img-05.png)

密码可以自行更改

![图 6](assets/k8s-harbor/img-06.png)

```bash
./install.sh
```

执行安装脚本

![图 7](assets/k8s-harbor/img-07.png)

安装完成后，会有9个容器

修改 /etc/docker/daemon.json文件，指定harbor地址

```json
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me",
    "https://docker.m.daocloud.io"
  ],
  "insecure-registries":["172.16.65.129"],
  "log-driver":"json-file",
  "log-opts":{"max-size":"100m"}
}
```

重启docker

```bash
systemctl restart docker
```

注意：harbor容器停止重启命令要在有docker-compose.yml的目录下执行

```bash
docker compose stop & docker compose start
```

登陆harbor 默认用户admin

![图 8](assets/k8s-harbor/img-08.png)

![图 9](assets/k8s-harbor/img-09.png)

镜像推送

```bash
docker tag SOURCE_IMAGE[:TAG] 172.16.65.129/publichub/REPOSITORY[:TAG]
docker push 172.16.65.129/publichub/REPOSITORY[:TAG]
```

## G3. Rocky Linux 部署 K8s 单节点集群与初始化

### 1. 基础环境准备

在 Rocky Linux 虚拟机上关闭 swap 并加载必需的网络模块：

```bash
# 1. 临时与永久关闭 Swap
swapoff -a
sed -i '/swap/s/^/#/' /etc/fstab

# 2. 配置防火墙与 SELinux（测试环境建议关闭）
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
systemctl stop firewalld && systemctl disable firewalld

# 3. 加载内核模块与网络参数
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sysctl --system
```

### 2. 安装 Containerd 与 Kubernetes 工具

添加 Kubernetes 软件源并安装：

```bash
# 1. 配置 Kubernetes v1.30 YUM 源
cat <<EOF | tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.30/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.30/rpm/repodata/repomd.xml.key
EOF

# 2. 安装 containerd, kubelet, kubeadm, kubectl
yum install -y containerd.io kubelet-1.30.2 kubeadm-1.30.2 kubectl-1.30.2
systemctl enable --now kubelet containerd
```

### 3. 初始化单节点集群 (kubeadm)

初始化单节点并配置 CNI 网络与污点去除：

```bash
# 1. 使用 kubeadm 初始化集群（指定 Pod 网段为 Flannel 默认网段）
kubeadm init \
  --kubernetes-version=v1.30.2 \
  --pod-network-cidr=10.244.0.0/16 \
  --ignore-preflight-errors=NumCPU
  
  或者 kubeadm init --kubernetes-version=v1.30.2 --pod-network-cidr=10.244.0.0/16 --v=5

# 2. 配置 kubectl 命令行工具权限
mkdir -p $HOME/.kube
cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config

# 3. 单节点（All-in-one）关键步骤：去除 Master/Control-plane 污点，允许在控制节点调度 Pod
kubectl taint nodes --all node-role.kubernetes.io/control-plane-

# 4. 部署 Flannel 网络插件
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

## G4. 部署过程中的核心故障与解决方案

### 问题 1：Harbor 部署目录与 Docker Compose 识别失败

- 现象/报错：在非 Harbor 安装目录下运行 `docker compose ps` 时报错：

```text
no configuration file provided: not found
```

- 原因分析：`docker compose` 默认会在当前工作目录寻找 `docker-compose.yml` 或 `harbor.yml` 文件。
- 解决办法：使用 `find / -name harbor.yml 2>/dev/null` 定位安装目录（如 `/opt/harbor`）。进入安装目录运行，或在任意位置使用 `f` 参数指定配置文件路径：

```bash
docker compose -f /opt/harbor/docker-compose.yml up -d
```

### 问题 2：Containerd 未配置镜像源文件目录（`config_path` 输出为空）

- 现象/报错：运行检查命令：

```bash
containerd config dump | grep config_path
```

- 输出为空，且在 `/etc/containerd/certs.d/` 下配置的私有仓库代理/HTTP 规则完全不生效。
- 原因分析：Containerd 的主配置文件 `/etc/containerd/config.toml` 中缺少 `config_path` 参数，导致 Containerd 不会去读取 `/etc/containerd/certs.d/` 目录下的镜像源与证书配置。
- 解决办法：修改 `/etc/containerd/config.toml`，在 cri 插件配置段落中指定 `config_path`：

```toml
[plugins."io.containerd.grpc.v1.cri".registry]
  config_path = "/etc/containerd/certs.d"
```

- 重启 Containerd 生效：

```bash
systemctl restart containerd
```

- *验证方法*：再次运行 `containerd config dump | grep config_path`，能够正确输出 `config_path = "/etc/containerd/certs.d"`。

### 问题 3：Containerd 默认强拉 HTTPS 导致 443 端口拒绝 (Connection Refused)

- 现象/报错：部署 Pod 时，`kubectl describe pod` 中出现针对 443 端口的连接拒绝报错：

```text
Warning  Failed  kubelet  Failed to pull image "172.16.65.129/proxy/alpine:latest": ...
failed to do request: Head "https://172.16.65.129/v2/proxy/alpine/manifests/latest": dial tcp 172.16.65.129:443: connect: connection refused
```

- 原因分析：Harbor 部署在 HTTP 端口（80），没有开启 TLS/HTTPS（443）。而 Containerd 默认尝试使用 HTTPS 协议向 443 端口发起请求，由于 443 端口未监听，直接触发 `connection refused`。
- 解决办法：配置 Containerd 信任该私有仓库的 HTTP 协议并跳过 TLS 校验：在 `certs.d` 目录下创建 Endpoint 镜像映射目录并编写 `hosts.toml`：

```bash
mkdir -p /etc/containerd/certs.d/172.16.65.129

cat <<EOF | tee /etc/containerd/certs.d/172.16.65.129/hosts.toml
server = "http://172.16.65.129"

[host."http://172.16.65.129"]
  capabilities = ["pull", "resolve"]
  skip_verify = true
EOF
```

- 重启 Containerd 加载新配置：

```bash
systemctl restart containerd
```

### 问题 4：80 端口连接拒绝或 HTTP/HTTPS 协议冲突

- 现象/报错：配置过程中可能伴随出现以下报错：

```text
dial tcp 172.16.65.129:80: connect: connection refused
# 或
http: server gave HTTP response to HTTPS client
```

- 原因分析：80 端口拒绝：Harbor 服务未完全启动，或 `docker compose` 挂掉。HTTP/HTTPS 冲突：客户端（Docker 或 Containerd）尝试用 HTTPS 访问了仅开启 HTTP 的 Harbor 服务。
- 解决办法：确认 Harbor 容器状态均正常（`docker compose ps`）。确保 Docker 客户端也设置了不安全仓库信任（`/etc/docker/daemon.json` 中添加 `"insecure-registries": ["172.16.65.129"]`）。

### 问题 5：镜像名称或 Tag 不存在导致 `ImagePullBackOff` / `ErrImagePull`

- 现象/报错：

- `kubectl describe pod` 报错如下：

```bash
Warning  Failed  kubelet  failed to resolve image: 172.16.65.129/publichub/nginx:latest: not found
```

- 原因分析：YAML 配置文件中填写的镜像 Tag（如 `:latest`）在 Harbor 对应的项目内不存在（例如仓库里只有 `1.20.2`）。修改 YAML 后，旧 Pod 一直处于失败退避（BackOff）重试状态，导致更新未生效。
- 解决办法：在 Harbor Web 界面或本地 Docker 检查确认仓库下真实的镜像名与 Tag。重新给本地镜像打标签并推送到 Harbor：

```bash
docker pull nginx:alpine
docker tag nginx:alpine 172.16.65.129/publichub/nginx:latest
docker push 172.16.65.129/publichub/nginx:latest
```

- 强制清理旧 Pod 并重新应用配置：

```bash
kubectl delete pod harbor-test-pod --force --grace-period=0
kubectl apply -f test-pod.yaml
```

## G5. 验证与结果测试

1. 查看 Pod 运行状态：

```bash
kubectl get pods -o wide
NAME              READY   STATUS    RESTARTS   AGE   IP           NODE          ...
harbor-test-pod   1/1     Running   0          10s   10.244.0.6   linux.local   ...

curl http://10.244.0.6
```

## G6. 常用命令速查

### G6.1 kubectl 操作命令

```bash
kubectl get svc prometheus -n monitoring -o wide

# 获取镜像名称(jsonpath)
kubectl get deployment prometheus -n monitoring -o jsonpath='{.spec.template.spec.containers[0].image}'

# 查看标签
kubectl get pods -n monitoring --show-labels
kubectl get deployment prometheus -n monitoring --show-labels

# 扩缩副本
kubectl scale deployment prometheus --replicas=3 -n monitoring
kubectl scale deployment grafana --replicas=1 -n monitoring

# 查看滚动更新状态
kubectl rollout status deployment/prometheus -n monitoring

# 查看pod状态，实时监控
kubectl get pods -n monitoring
kubectl get pods -n monitoring -w

# 删除命名空间下的yaml资源
kubectl delete -f prometheus.yaml
kubectl delete -f grafana.yaml

# 删除PVC存储卷
kubectl delete pvc prometheus-pvc grafana-pvc -n monitoring

# 查看service
kubectl get svc -n monitoring

# 查看pod事件，排查报错
kubectl describe pod <pod-name> -n monitoring

# 进入pod内执行命令
kubectl exec -it node-exporter-fkv5l -n monitoring -- curl http://127.0.0.1:9100/metrics

# 端口转发，本地访问集群内prometheus
kubectl port-forward svc/prometheus -n monitoring 9090:9090

# 节点污点操作（磁盘压力污点）
kubectl taint nodes --all node.kubernetes.io/disk-pressure-

# 编辑configmap配置（prometheus配置改完即生效）
kubectl edit cm prometheus-config -n monitoring

# 编辑deployment部署（改镜像、副本数、加volume等）
kubectl edit deployment prometheus -n monitoring
kubectl edit deployment grafana -n monitoring
kubectl edit daemonset node-exporter -n monitoring

# 编辑service服务（改端口类型NodePort等）
kubectl edit svc prometheus -n monitoring
kubectl edit svc grafana -n monitoring

# 编辑pv/pvc存储
kubectl edit pv prometheus-pv
kubectl edit pvc prometheus-pvc -n monitoring

# 编辑节点
kubectl edit node <node-name>

# 扩缩容副本数（比edit改副本更快）
kubectl scale deployment prometheus --replicas=3 -n monitoring
kubectl scale deployment grafana --replicas=1 -n monitoring
```

### G6.2 containerd 镜像管理命令（离线镜像）

```bash
# 离线导入镜像到k8s.io命名空间
ctr -n k8s.io images import node-exporter.tar

# 查看containerd镜像列表
ctr -n k8s.io images list
ctr -n k8s.io images list |grep node
ctr -n k8s.io images list |grep -E "prom|grafana"

# 镜像打标签
ctr -n k8s.io image tag 原镜像名 新镜像名

# crictl查看容器镜像（CRI接口）
crictl images
crictl images | grep grafana
crictl images | grep prom

# crictl检查容器信息
crictl inspect
```

### G6.3 Linux 系统磁盘 / 扩容排查命令

```bash
# 查看磁盘挂载与使用率
df -h

# 查看块设备（磁盘分区，LVM扩容用）
lsblk

# 扩容分区
growpart /dev/nvme0n1 3

# 查找服务器大文件
find / -type f -size +1G

# 清理journal日志
journalctl --vacuum-size=500M
```

### G6.4 网络 / 连通性测试命令

```bash
# curl测试域名/端口连通
curl -v https://swr-cm-east-2.myhuaweicloud.com/v2/
curl -v https://swr.cn-east-2.myhuaweicloud.com/v2/
curl http://10.104.155.124/metrics
curl http://172.16.65.129/metrics

# 测试node-exporter指标
curl http://172.16.65.129:9100/metrics
```

### G6.5 压测命令（CPU 负载测试）

```bash
# 方式1：无安装，bash循环压满4核CPU
for i in {1..4}; do while : ; do : ; done & done
# 结束压测
kill %1 %2 %3 %4

# 方式2：yes命令压测
yes > /dev/null & yes > /dev/null & yes > /dev/null & yes > /dev/null &
# 结束
pkill yes

# 安装epel源，安装stress-ng
dnf install -y epel-release
dnf install -y stress-ng

# stress-ng压测4核CPU
stress-ng --cpu 4
# 内存压测
stress-ng --vm 2 --vm-bytes 512M
```

### G6.6 Rocky Linux 系统基础命令

```bash
# 关闭selinux临时
setenforce 0

# 防火墙放行端口（裸机部署用）
firewall-cmd --add-port=9100/tcp --permanent
firewall-cmd --add-port=9090/tcp --permanent
firewall-cmd --add-port=3000/tcp --permanent
firewall-cmd --reload

# 时间同步
dnf install chrony -y
systemctl enable --now chronyd
```

### G6.7 Grafana 管理命令（重置密码）

```bash
grafana-cli admin reset-admin-password 新密码
```

## G7. 配套 YAML 配置片段

### G7.1 Prometheus 部署镜像配置（离线镜像核心：imagePullPolicy）

```yaml
containers:
  - args:
    - --config.file=/etc/prometheus/prometheus.yml
    - --storage.tsdb.path=/prometheus
    image: docker.io/prom/prometheus:v2.49.1
    imagePullPolicy: IfNotPresent
    name: prometheus
```

### G7.2 containerd 镜像加速器 TOML

```toml
[plugins."io.containerd.grpc.v1.cri".registry.mirrors]
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors."docker.io"]
    endpoint = ["https://xxx.mirror.aliyuncs.com"]
```

## G8. Kubernetes 监控部署常用命令速查

结合前面 Prometheus + Grafana + Node Exporter 的部署方案，下面把中间会用到的 `kubectl` 命令按实际操作顺序整理出来，方便你部署时直接复制使用。

先明确一点：如果 Prometheus 和 Grafana 部署在独立 Linux 虚拟机上，Node Exporter 以 systemd 方式运行，那么大部分安装命令是在 Linux 上执行的；`kubectl` 主要用于查看 K8s 节点、核对 IP、排查集群状态，以及后续配置 Kubernetes 级别的监控。

### G8.1 查看 Kubernetes 集群基础信息

以下命令在能够访问 Kubernetes API 的管理节点或已配置好 `kubeconfig` 的运维机执行。

#### G8.1.1 检查 kubectl 和集群连接

```bash
# 查看 kubectl 版本
kubectl version --client

# 查看当前使用的集群上下文
kubectl config current-context

# 查看集群 API 地址和基础信息
kubectl cluster-info

# 查看当前 kubectl 的身份权限
kubectl auth whoami

# 查看当前用户是否有权限读取节点
kubectl auth can-i get nodes
```

如果 `kubectl cluster-info` 报连接错误，优先检查 `kubeconfig`、API Server 地址、网络连通性和认证信息。

#### G8.1.2 查看集群节点

```bash
# 查看所有节点
kubectl get nodes

# 查看节点 IP、角色、版本
kubectl get nodes -o wide

# 查看节点详细信息
kubectl describe node <节点名称>

# 查看节点标签
kubectl get nodes --show-labels

# 只输出节点名称和 InternalIP
kubectl get nodes -o custom-columns=NAME:.metadata.name,INTERNAL-IP:.status.addresses[0].address
```

重点关注：

- `STATUS` 是否为 `Ready`。
- `ROLES` 是否包含 `control-plane` 或 `worker`。
- `INTERNAL-IP` 是否是监控虚拟机可以访问的地址。
- Kubernetes 节点实际使用的主机名是否与你在 Prometheus 中填写的 `node_name` 一致。
注意：最后一条自定义列命令取决于地址数组的顺序，不保证第一个地址一定是 InternalIP。更稳妥的查看方式是：

```bash
kubectl get nodes -o wide
kubectl describe node <节点名称>
```

#### G8.1.3 一次性列出所有节点的内网 IP

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.addresses[?(@.type=="InternalIP")]}{.address}{end}{"\n"}{end}'
```

输出示例：

```bash
k8s-master-01    10.0.0.21
k8s-worker-01    10.0.0.22
k8s-worker-02    10.0.0.23
```

这些 IP 就可以用于前面 Prometheus 的 `scrape_configs` 配置，但要先确认它们是监控 VM 实际可达的地址。

### G8.2 检查 Kubernetes 集群健康状况

#### G8.2.1 查看系统组件和 Pod

```bash
# 查看所有命名空间的 Pod
kubectl get pods -A

# 查看 Kubernetes 系统组件
kubectl get pods -n kube-system -o wide

# 查看所有命名空间的服务
kubectl get svc -A

# 查看节点状态
kubectl get nodes
```

重点检查 `kube-system` 下的网络插件、DNS 等核心组件是否正常运行。

#### G8.2.2 查看异常 Pod

```bash
# 查看非 Running / Completed 状态的 Pod（初步筛查）
kubectl get pods -A --field-selector=status.phase!=Running

# 查看指定命名空间的 Pod
kubectl get pods -n kube-system

# 查看 Pod 详细信息和事件
kubectl describe pod <Pod名称> -n <命名空间>

# 查看 Pod 日志
kubectl logs <Pod名称> -n <命名空间>

# 查看上一次容器运行的日志
kubectl logs <Pod名称> -n <命名空间> --previous
```

注意：`status.phase!=Running` 是初步筛查，可能同时显示 `Pending`、`Failed` 等 Pod，也不会完整覆盖所有容器未就绪的情况。

#### G8.2.3 查看集群事件

```bash
# 查看所有命名空间的事件
kubectl get events -A --sort-by='.lastTimestamp'

# 查看指定命名空间事件
kubectl get events -n kube-system --sort-by='.lastTimestamp'
```

如果 Node Exporter 或监控组件后续以 Pod 方式部署，出现 `ImagePullBackOff`、`CrashLoopBackOff`、`FailedScheduling` 等问题时，这两条命令非常有用。

### G8.3 核对 Node Exporter 部署条件

前面采用的是 每台 Linux 节点以 systemd 运行 Node Exporter 的方式。这种方式不需要创建 Kubernetes Deployment 或 DaemonSet。

#### G8.3.1 查看节点地址和操作系统信息

```bash
# 查看节点地址
kubectl get nodes -o wide

# 查看节点操作系统、内核、容器运行时等信息
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,OS:.status.nodeInfo.operatingSystem,KERNEL:.status.nodeInfo.kernelVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion'
```

#### G8.3.2 从监控虚拟机测试节点连通性

以下命令是在 Linux 监控虚拟机执行，不是 `kubectl` 命令：

```bash
# 测试节点网络
ping -c 4 10.0.0.21

# 测试 Node Exporter 端口
nc -zv -w 3 10.0.0.21 9100

# 测试指标接口
curl -sS --max-time 5 \
  http://10.0.0.21:9100/metrics | head
```

如果节点禁止 ICMP，`ping` 失败不代表 TCP 不通，应以端口测试和 HTTP 请求为准。

### G8.4 用 Kubernetes 方式部署 Node Exporter

如果你希望后续在 K8s 中统一管理 Node Exporter，可以采用 DaemonSet，让每个符合调度条件的节点运行一个实例。

先检查集群中是否已经存在 Node Exporter，避免重复部署：

```bash
kubectl get pods -A | grep -i node-exporter
kubectl get daemonsets -A
kubectl get services -A
```

如果已经使用 `kube-prometheus-stack` 或其他监控套件，Node Exporter 很可能已经部署，不需要重复安装。

#### G8.4.1 查看 DaemonSet 运行情况

```bash
# 查看所有命名空间的 DaemonSet
kubectl get daemonsets -A

# 查看指定命名空间的 DaemonSet
kubectl get daemonsets -n monitoring

# 查看 DaemonSet 详细信息
kubectl describe daemonset <DaemonSet名称> -n monitoring

# 查看 Pod 分布在哪些节点
kubectl get pods -n monitoring -o wide
```

DaemonSet 的 `DESIRED`、`CURRENT`、`READY` 数量可以帮助判断节点级采集器是否部署完整。

注意：systemd 安装和 DaemonSet 安装是两种不同的部署方式。不要不加区分地同时在同一节点、同一个端口运行两份 Node Exporter，否则可能出现端口冲突或重复采集。

### G8.5 增加 Kubernetes 组件监控前的检查

如果后续需要采集 Pod、Deployment、容器资源等指标，可以先通过以下命令确认集群的现状。

#### G8.5.1 检查 kube-state-metrics

```bash
# 查找 kube-state-metrics Pod
kubectl get pods -A | grep kube-state-metrics

# 查找对应 Service
kubectl get svc -A | grep kube-state-metrics

# 查看部署详情
kubectl get deployment -A | grep kube-state-metrics

# 查看 Pod 日志
kubectl logs -n monitoring deployment/kube-state-metrics
```

最后一条命令假设该组件部署在 `monitoring` 命名空间且 Deployment 名称正好为 `kube-state-metrics`。如果实际名称不同，需要替换为查询结果。

#### G8.5.2 检查 Metrics Server

```bash
# 检查 Metrics Server 是否存在
kubectl get deployment -A | grep metrics-server

# 查看节点资源用量
kubectl top nodes

# 查看所有命名空间的 Pod 资源用量
kubectl top pods -A

# 查看指定命名空间的 Pod
kubectl top pods -n default
```

如果 `kubectl top` 报错 `Metrics API not available`，通常需要检查 Metrics Server 是否部署、是否正常运行，以及它与 kubelet 之间的连接和证书配置。

这里要区分：`kubectl top` 依赖 Metrics API，而 Prometheus 的长期时序存储和 Grafana 监控面板是另一条链路。

#### G8.5.3 查看 kubelet 服务与节点信息

```bash
# 查看节点详细信息
kubectl describe node <节点名称>

# 查看 kubelet 相关的节点条件
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,READY:.status.conditions[-1].type'

# 查看 kube-system 中与节点相关的组件
kubectl get pods -n kube-system -o wide
```

第二条自定义列命令不建议作为生产健康检查，因为节点条件数组的最后一个元素不保证始终是 `Ready`。应使用以下方式查看完整条件：

```bash
kubectl describe node <节点名称>
```

### G8.6 Prometheus 部署在集群外时的命令

独立 VM 方案不要求在 K8s 中创建 Prometheus 的 Service。不过，当你后续接入集群内部指标时，以下命令会很常用。

#### G8.6.1 检查监控命名空间

```bash
kubectl get namespaces

# 如果还没有 monitoring 命名空间，可以创建
kubectl create namespace monitoring

# 查看命名空间
kubectl get namespace monitoring
```

如果你只是使用独立 VM 监控节点，不需要为了 Prometheus 或 Grafana 专门创建这个命名空间。

#### G8.6.2 查看服务和 Endpoint

```bash
# 查看监控命名空间的服务
kubectl get svc -n monitoring

# 查看 EndpointSlice
kubectl get endpointslices -n monitoring

# 查看指定 Service 详情
kubectl describe svc <Service名称> -n monitoring
```

这些命令适合排查后续部署在 K8s 内的监控组件是否正确暴露服务、是否存在可用后端。

#### G8.6.3 查看资源用量和调度状态

```bash
# 查看 Pod 调度到哪些节点
kubectl get pods -A -o wide

# 查看 Deployment 状态
kubectl get deployments -A

# 查看 StatefulSet
kubectl get statefulsets -A

# 查看 DaemonSet
kubectl get daemonsets -A

# 查看节点资源容量
kubectl describe nodes
```

### G8.7 常见 kubectl 排障命令速查

| **排障场景** | **命令** |
|---|---|
| 集群连接失败 | kubectl cluster-info |
| 节点不健康 | kubectl get nodes -o wide |
| 查看节点原因 | kubectl describe node <节点名称> |
| Pod 启动失败 | kubectl describe pod <Pod名称> -n <命名空间> |
| 查看容器日志 | kubectl logs <Pod名称> -n <命名空间> |
| 查看上次崩溃日志 | kubectl logs <Pod名称> -n <命名空间> –previous |
| 查看系统事件 | kubectl get events -A –sort-by=’.lastTimestamp’ |
| 查看服务 | kubectl get svc -A |
| 查看节点资源 | kubectl top nodes |
| 查看 Pod 资源 | kubectl top pods -A |
| 查看监控 DaemonSet | kubectl get daemonsets -A |
| 查看监控 Pod 分布 | kubectl get pods -n monitoring -o wide |

### G8.8 建议的执行顺序

1. **检查集群**：`kubectl get nodes -o wide`
2. **获取节点 IP**：`kubectl get nodes -o wide`
3. **检查节点健康**：`kubectl describe node <节点名称>`
4. **部署 Node Exporter**：在监控 VM 和目标 Linux 节点安装并启动 systemd 服务
5. **测试网络**：从监控 VM 执行 nc -zv <节点IP> 9100
6. **配置 Prometheus**：编辑 prometheus.yml，加入所有节点的 9100 targets
7. **检查配置**：`promtool check config /etc/prometheus/prometheus.yml`
8. **验证采集**：打开 Prometheus → Status → Targets，确认目标 UP
9. **配置 Grafana**：添加 Prometheus 数据源并导入 Node Exporter Full 仪表盘
10. **验证告警**：检查 Prometheus Alerts 页面及 Alertmanager 通知链路

建议你优先记住四组命令：

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl describe node <节点名称>
kubectl get events -A --sort-by='.lastTimestamp'
```

它们基本覆盖了监控部署前的节点信息确认、集群健康检查和大部分基础故障排查。实际安装和启动 Prometheus、Grafana、Node Exporter 时，再结合 `systemctl`、`journalctl`、`curl`、`ss` 和 `promtool` 使用即可。

---

# 附录

## 一、两套集群来回切

```bash
kubectl config get-contexts
kubectl config use-context docker-desktop    # 内置单节点
kubectl config use-context kind-lab          # kind 多节点
```

## 二、清理所有练习

```bash
# Docker
docker ps -a --format '{{.Names}}' | grep -E '^(c[0-9]|a[0-9]|d[0-9]|e[0-9]|my|hc)' | xargs -r docker rm -f
docker images --format '{{.Repository}}:{{.Tag}}' | grep -E 'my-|arg-demo|hc-demo' | xargs -r docker rmi

# K8s（内置集群）
kubectl delete deploy --all
kubectl delete pod --all
kubectl delete svc --all --field-selector metadata.name!=kubernetes

# kind 集群整个删掉
kind delete cluster --name lab
```

## 三、进度自查表

| # | 练习 | 完成 |
|---|---|---|
| A1 | 第一个 Dockerfile | ☐ |
| A2 | COPY / WORKDIR | ☐ |
| A3 | 多阶段构建 | ☐ |
| A4 | ARG vs ENV | ☐ |
| A5 | 分层缓存 | ☐ |
| A6 | .dockerignore | ☐ |
| A7 | 数据卷 | ☐ |
| A8 | 自定义网络 | ☐ |
| B1 | HEALTHCHECK | ☐ |
| B2 | 非 root | ☐ |
| B3 | 只读文件系统 | ☐ |
| B4 | 资源限制 | ☐ |
| B5 | exec/logs/inspect | ☐ |
| C1 | 第一个 Pod | ☐ |
| C2 | Deployment 自愈 | ☐ |
| C3 | Service | ☐ |
| C4 | ConfigMap | ☐ |
| C5 | Secret | ☐ |
| C6 | 探针 | ☐ |
| C7 | OOMKilled | ☐ |
| C8 | PVC | ☐ |
| D1 | 滚动更新/回滚 | ☐ |
| D2 | CrashLoopBackOff | ☐ |
| D3 | ImagePullBackOff | ☐ |
| D4 | events | ☐ |
| D5 | exec 排查 | ☐ |
| D6 | 清理 | ☐ |
| E0 | kind 2 节点 | ☐ |
| E1 | 调度分布 | ☐ |
| E2 | nodeSelector | ☐ |
| E3 | 污点与容忍 | ☐ |
| E4 | drain 驱逐 | ☐ |
| F1 | volume 备份与恢复 | ☐ |
| F2 | volume 迁移 | ☐ |
| F3 | down vs down -v | ☐ |
| G1 | 环境信息 | ☐ |
| G2 | Harbor 仓库搭建 | ☐ |
| G3 | K8s 单节点初始化 | ☐ |
| G4 | 5 个核心故障排查 | ☐ |
| G5 | 验证与结果测试 | ☐ |
| G6 | 常用命令速查 | ☐ |
| G7 | 配套 YAML 片段 | ☐ |
| G8 | K8s 监控命令手册 | ☐ |

---

## 最后一句

**配置漂移你现在就能练，调度漂移得先有第二个节点。**

而这两件事在生产里的分量完全不同：

- **配置漂移** → 每天都会发生，靠 Terraform / ArgoCD 治
- **调度漂移** → 一两个月一次，但一次就是 P0 事故，靠多副本 + 反亲和 + PDB 治

**单节点练不到第二种，所以那 4 道 E 题别跳过。**
