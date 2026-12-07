# Terraform + K8s 实验踩坑记录

> 2026-12 · 从「装 Terraform」到「curl 出 `CI/CD demo build 4`」
> 一条命令都没少踩。这份笔记按**遇到顺序**记录，最后归纳排障方法。

---

## 目录

- [全链路长什么样](#全链路长什么样)
- [坑 1：brew tap 卡在 "Auto-updating Homebrew"](#坑-1brew-tap-卡在-auto-updating-homebrew)
- [坑 2：brew install 报 "CLT does not support macOS 27"](#坑-2brew-install-报-clt-does-not-support-macos-27)
- [坑 3：以为 Docker Desktop "无法启动"](#坑-3以为-docker-desktop-无法启动)
- [坑 4：Pod 一直 Pending](#坑-4pod-一直-pending)
- [坑 5：ImagePullBackOff 跑了 41 小时（最坑的一个）](#坑-5imagepullbackoff-跑了-41-小时最坑的一个)
- [坑 6：docker build 报 "requires 1 argument"](#坑-6docker-build-报-requires-1-argument)
- [坑 7：port-forward 连不上 localhost:30081](#坑-7port-forward-连不上-localhost30081)
- [坑 8：Pod Running 但 READY 0/1，一直重启](#坑-8pod-running-但-ready-01一直重启)
- [坑 9：重新构建了镜像，Pod 却还在跑旧的](#坑-9重新构建了镜像pod-却还在跑旧的)
- [坑 10：改了 tfvars，`apply` 却没生效](#坑-10改了-tfvarsapply-却没生效)
- [坑 11：`Unexpected Identity Change`](#坑-11unexpected-identity-change)
- [坑 12：`port-forward` 突然断了](#坑-12port-forward-突然断了)
- [坑 13：镜像叫 `:5`，`version.txt` 里却是 `build 4`](#坑-13镜像叫-5versiontxt-里却是-build-4)
- [坑 14：GitLab 502，其实和 GitLab 没关系](#坑-14gitlab-502其实和-gitlab-没关系)
- [坑 15：迁移 volume —— 差点把 1.6G 数据迁移丢](#坑-15迁移-volume--差点把-16g-数据迁移丢)
- [排障决策树（最值钱的部分）](#排障决策树最值钱的部分)
- [知识点沉淀](#知识点沉淀)
- [一句话复盘](#一句话复盘)

---

## 全链路长什么样

```
demo-app/Dockerfile
      ↓ docker build
   镜像 demo-app:4
      ↓ Terraform
K8s: Namespace → Deployment → Pod × 3 → Service
      ↓ kubectl port-forward
本机 30081
      ↓ curl
CI/CD demo build 4
```

**每一段都可能断，每一段的报错方式都不一样。**

---

## 坑 1：brew tap 卡在 "Auto-updating Homebrew"

**现象**
```
==> Auto-updating Homebrew...
Adjust how often this is run with `$HOMEBREW_AUTO_UPDATE_SECS`
```
然后等很久，像是卡住了。

**原因**
Homebrew 每天首次运行会自动更新索引，纯等待，不是死机。

**解决**
```bash
# 跳过自动更新
export HOMEBREW_NO_AUTO_UPDATE=1

# 永久关闭
echo 'export HOMEBREW_NO_AUTO_UPDATE=1' >> ~/.zshrc
```

**验证**
```bash
brew tap | grep hashicorp    # 有 hashicorp/tap 说明成功
```

---

## 坑 2：brew install 报 "CLT does not support macOS 27"

**现象**
```
Error: Your Command Line Tools (CLT) does not support macOS 27.
```

**原因**
系统是 macOS 27，但 Xcode 命令行工具还是旧版本。Homebrew 做安装后检查时拒绝继续。

**解决（绕开 brew）**

Terraform 是单文件可执行程序，根本不需要 brew：

```bash
ARCH=$([ "$(uname -m)" = "arm64" ] && echo arm64 || echo amd64)
cd ~/Downloads
curl -LO "https://releases.hashicorp.com/terraform/1.17.2/terraform_1.17.2_darwin_${ARCH}.zip"
unzip -o "terraform_1.17.2_darwin_${ARCH}.zip"
mkdir -p ~/bin && mv -f terraform ~/bin/
xattr -d com.apple.quarantine ~/bin/terraform 2>/dev/null || true
grep -q 'HOME/bin' ~/.zshrc || echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
terraform -version
```

**长期修复**（否则 helm / kubectl / kind 全装不了）
```bash
sudo rm -rf /Library/Developer/CommandLineTools
sudo xcode-select --install
```

**教训**
> **不是所有工具都需要包管理器。** 单文件二进制往往更快、更可控。

---

## 坑 3：以为 Docker Desktop "无法启动"

**现象**
图标点了没反应，以为挂了。

**真相**
`pgrep -fl docker` 看进程，发现：

```
com.docker.backend                ← 后端在跑
com.docker.virtualization ... --memoryMiB 6144 --cpus 10
                                  ← Linux 虚拟机已经起来了
Docker Desktop --reason=open-tray ← 界面进程也在
```

**虚拟机是活的，只是界面/引擎初始化慢。**

**排查顺序**
```bash
docker ps                        # 先验证，别先下结论
docker info | head -5
tail -25 "$HOME/Library/Group Containers/group.com.docker/log/host/com.docker.backend.log"
```

**教训**
> **报错之前先验证。** 日志里全是 `GET /time` 心跳、没有 Error，说明它没崩，只是在等。

---

## 坑 4：Pod 一直 Pending

**现象**
```
demo-app-xxx   0/1   Pending
```

**原因**
Pod 没被调度到节点上——**还没开始拉镜像**。

**排查**
```bash
kubectl -n tf-demo describe pod -l app=demo-app | tail -20
# 看 Events 段
```

**关键判断**

| Events 里写什么 | 含义 |
|---|---|
| `0/1 nodes are available: Insufficient cpu` | CPU 请求超过节点余量 |
| `Insufficient memory` | 内存不够 |
| `unbound PVC` | 存储卷没绑上 |

**解决**
- 调大 Docker Desktop 资源（Settings → Resources）
- 或降低 tf 里的 `resources.requests`

**关键认知**
> **Pending 一定是「调度层」的问题，和镜像无关。**
> 调度器会持续重试，资源够了会自动调度，不用重新 apply。

---

## 坑 5：ImagePullBackOff 跑了 41 小时（最坑的一个）

**现象**
```
NAME                        READY   STATUS             RESTARTS   AGE
demo-app-6d59995d78-dzxmg   0/1     ImagePullBackOff   0          41h
```

**第一次误判**
以为是 Docker Hub 网络问题（国内常见），准备配镜像加速器。

**真相**
```bash
kubectl -n tf-demo describe pod -l app=demo-app | tail -20
```

Events 里最新一条：

```
Failed to pull image "demo-app:4": ...
failed to resolve reference "docker.io/library/demo-app:4":
pull access denied, repository does not exist
```

**这个镜像根本不存在。**

**为什么会被补全成 `docker.io/library/...`**

K8s / Docker 的镜像名补全规则：

```
demo-app:4
   ↓ 没写 registry
docker.io/library/demo-app:4
   ↑          ↑
Docker Hub   官方库（只放 nginx/redis/mysql 这类官方镜像）
```

**`demo-app` 是自建镜像，官方库里当然没有。**

**验证**
```bash
docker images | grep demo-app
# 无输出 → 本地也没构建过
```

**解决**
```bash
cd demo-app
docker build --build-arg VERSION=4 -t demo-app:4 .
```

配合 `image_pull_policy = "IfNotPresent"`，本地有镜像就不会再联网拉。

**关键认知**
> **`ImagePullBackOff` 有两个完全不同的原因：**
> 1. 网络拉不到（公共镜像）
> 2. **镜像名根本不存在**（自建镜像没构建 / 名字写错）
>
> **先看 Events 最后一条**，`repository does not exist` 和 `i/o timeout` 是两回事。

---

## 坑 6：docker build 报 "requires 1 argument"

**现象**
```bash
$ docker build --build-arg VERSION=4 -t demo-app:4
ERROR: 'docker buildx build' requires 1 argument
```

**原因**
**少了构建上下文 `.`**

```
docker build [选项] <构建上下文>
```

**解决**
```bash
docker build --build-arg VERSION=4 -t demo-app:4 .
```

**认知**
> 那个 `.` 告诉 Docker「把当前目录打包给构建器」，`COPY index.html` 才找得到文件。

---

## 坑 7：port-forward 连不上 localhost:30081

**现象**
```
curl: (7) Failed to connect to localhost port 30081 after 0 ms
```

**`after 0 ms`** = 根本没尝试连接，本地没进程监听。

**三个原因，按概率**

| 原因 | 判断 | 解决 |
|---|---|---|
| port-forward 没真正跑起来 | 没看到 `Forwarding from ...` 两行 | 重新执行 |
| Pod 没 Running | `kubectl get pods` 看状态 | 先解决 Pod |
| macOS 的 IPv6 坑 | port-forward 在跑但仍连不上 | 用 `127.0.0.1` 代替 `localhost` |

**macOS 那个坑**
`kubectl port-forward` 默认只绑 `127.0.0.1`，而 `localhost` 可能先解析成 `::1`。

```bash
curl http://127.0.0.1:30081/        # 显式用 IP
```

**关键认知**
> **port-forward 依赖 Pod Ready。** 顺序是：Pod Running → Ready → 才能转发。

---

## 坑 8：Pod Running 但 READY 0/1，一直重启

**现象**
```
NAME                        READY   STATUS    RESTARTS
demo-app-6d59995d78-k8mrd   0/1     Running   5 (38s ago)
```

`curl` 偶尔能通，但 Pod 一直在重启。

**原因**
```bash
kubectl -n tf-demo describe pod ... | tail
```
```
Liveness probe failed: HTTP probe failed with statuscode: 403
Readiness probe failed: HTTP probe failed with statuscode: 403
```

**403 = nginx 读不到文件。**

看源文件权限：

```bash
ls -la demo-app/
-rw-------  healthz       ← 600
-rw-------  index.html    ← 600
```

**`docker build` 会把文件权限一起打进镜像。** 镜像里文件属于 root、权限 600，而 nginx 以 `nginx` 用户运行 → **读不了 → 403**。

`/version.txt` 能访问，是因为它是 `RUN echo` 生成的，权限 644。

**解决**
```bash
chmod 644 index.html healthz
docker build --build-arg VERSION=4 -t demo-app:4 .
kubectl -n tf-demo rollout restart deployment/demo-app
```

**加固（推荐写进 Dockerfile）**
```dockerfile
RUN chmod 644 /usr/share/nginx/html/index.html /usr/share/nginx/html/healthz
```

**关键认知**
> **文件权限会进镜像。** 本地能开、容器里 403/500，八成是权限问题。
> 探针失败 → 看 statuscode：`403` 是权限，`404` 是路径错，`connection refused` 是服务没起。

---

## 坑 9：重新构建了镜像，Pod 却还在跑旧的

**现象**
`chmod 644` 后重新 build、`rollout restart`，403 依旧。

**排查**
```bash
# Pod 实际用的镜像 ID
kubectl -n tf-demo get pods -o custom-columns='NAME:.metadata.name,IMAGEID:.status.containerStatuses[0].imageID'

# 本地镜像 ID
docker image inspect demo-app:4 --format '{{.Id}}'
```

两个 ID 不一样 → **节点跑的不是你刚构建的那个。**

**原因**
```hcl
image             = "demo-app:4"
image_pull_policy = "IfNotPresent"    # 有 tag 就用，永远不问新旧
```

节点上早缓存了 `demo-app:4`，`IfNotPresent` 让它**永远不去拉新的**。
而且 **`rollout restart` 只重启 Pod，不会重新拉镜像**。

**解决**
换一个新 tag：

```bash
docker build --build-arg VERSION=5 -t demo-app:5 .
sed -i '' 's/demo-app:4/demo-app:5/' terraform.tfvars
terraform apply
```

**关键认知**
> **同一个 tag 反复覆盖，是「代码改了但线上没变」的头号原因。**
>
> | 场景 | 该用什么 tag |
> |---|---|
> | 生产 | git sha / 构建号 / 时间戳（唯一） |
> | 测试 | 唯一 tag，或 `Always` |
> | **绝对不要** | `:latest`、`:4` 这种可变 tag |

---

## 坑 10：改了 tfvars，`apply` 却没生效

**现象**
`sed` 把 tfvars 改成 `demo-app:5` 了，但 `apply` 还在拉旧的 `demo:5`。

**原因**
**变量在 plan 阶段求值一次，apply 用的是那份 plan。** 正在运行的那次 apply，读的还是改之前的值。

**解决**
```bash
# 1. Ctrl+C 停掉当前 apply
# 2. 删掉集群里用错镜像的残留
kubectl -n tf-demo delete deployment demo-app --ignore-not-found
# 3. 重新 apply
terraform apply
```

**关键认知**
> 别在 `apply` 运行中改配置文件，改了不生效。
> **改完先 `terraform plan` 看一眼，再 apply。**

---

## 坑 11：`Unexpected Identity Change`

**现象**
```
Error: Unexpected Identity Change: During the read operation, the Terraform
Provider unexpectedly returned a different identity then the previously stored one.
Current Identity: 全是 null
New Identity:     apps/v1 / Deployment / demo-app / tf-demo
```

**原因**
Terraform 1.13 引入了「资源身份（identity）」，会把资源唯一标识存进 state。
**老 state 里 identity 是 null**，新版 provider 开始返回真实 identity，一对比就报错。

**解决**
```bash
terraform state rm kubernetes_deployment_v1.demo_app
kubectl -n tf-demo delete deployment demo-app --ignore-not-found
terraform apply
```

生产环境不想删资源的话，用 `state rm` + `import` 重新纳管：

```bash
terraform state rm kubernetes_service_v1.demo_app
terraform import kubernetes_service_v1.demo_app tf-demo/demo-app
```

**关键认知**
> **升级 Terraform 或 provider 版本后，老 state 可能不兼容。**
> 生产升级前一定要在测试环境跑一遍 `plan`。

---

## 坑 12：`port-forward` 突然断了

**现象**
```
curl: (7) Failed to connect ... after 0 ms
```
`localhost` 和 `127.0.0.1` 都连不上。

**原因**
`port-forward` **绑定的是具体 Pod**。Pod 被删掉重建后，转发就断了。

**快速判断**
```bash
lsof -nP -iTCP:30081 -sTCP:LISTEN
```
- 有输出 → 转发在跑，问题在 K8s 侧
- **没输出 → 转发没跑，问题在你这台电脑**

**解决**
重新执行，并且**必须另开一个窗口** curl（它是个前台进程，会一直占着终端）：

```bash
kubectl -n tf-demo port-forward svc/demo-app 30081:80
```

**关键认知**
> `lsof | grep 端口` 这一步，能省掉 80% 的网络瞎猜。

---

## 坑 13：镜像叫 `:5`，`version.txt` 里却是 `build 4`

**现象**
```bash
$ curl http://127.0.0.1:30081/version.txt
CI/CD demo build 4        # 明明是 demo-app:5
```

**原因**
构建时用的是 `--build-arg VERSION=4`——复制了旧命令，只改了 `-t` 的 tag。

```bash
docker build --build-arg VERSION=4 -t demo-app:5 .
                ↑                       ↑
          决定镜像内容             决定镜像标签
```

**关键认知**
> **tag 是名字，build-arg 是内容。改名不会改内容。**

**验证镜像里到底是什么**
```bash
docker run --rm --entrypoint cat demo-app:5 /usr/share/nginx/html/version.txt
```

**这条命令是排查「部署的到底是不是新版本」的最直接手段。**

---

## 坑 14：GitLab 502，其实和 GitLab 没关系

**现象**

浏览器显示 `HTTP 502: Waiting for GitLab to boot`，页面每 5 秒自动刷新，一直进不去。

**第一次误判**

页面自己写着"启动需要几分钟"，于是等了 10 分钟。

**真相：数据库根本没起来。**

```bash
# 1. 容器在跑，但不健康
docker ps --filter name=gitlab
# Up 6 minutes (unhealthy)

# 2. 看内部服务状态（关键一步）
docker exec gitlab gitlab-ctl status | grep postgresql
# down: postgresql: 1s, normally up, want up     ← 找到了

# 3. 确认数据库进程不存在
docker exec gitlab ps -eo comm | grep -c "^postgres$"
# 0

# 4. 看日志
docker logs gitlab --tail 30
# FATAL: lock file "/var/opt/gitlab/postgresql/.s.PGSQL.5432.lock" already exists
# HINT:  Is another postmaster (PID 600) using socket file?
```

**根因：PID 复用导致的「假锁」**

上次容器被强行关闭，postgres 没来得及清理 `.s.PGSQL.5432.lock`，文件里记着 `PID 600`。

这次启动，`PID 600` 恰好被 `postgres_exporter` 占用了——**postgres 检查时发现"这个 PID 还活着"，就以为数据库已经在跑，直接拒绝启动。**

**解决**

```bash
docker exec gitlab rm -f /var/opt/gitlab/postgresql/.s.PGSQL.5432.lock
docker restart gitlab
```

等 3–5 分钟：

```bash
docker exec gitlab gitlab-ctl status | grep postgresql
# run: postgresql: (pid 599) 230s
```

**一个容易搞混的点：`/var/opt/gitlab` 是容器内的路径**

在 Mac 上 `ls /var` 看不到 `opt`——**容器有独立的文件系统**。

```
Mac                       容器 gitlab
/var                      /var
 ├─ folders               ├─ opt/gitlab      ← 数据在这
 └─ （没有 opt）           └─ log/gitlab
```

数据实际存在 Docker Desktop 的虚拟机磁盘里：

```
~/Library/Containers/com.docker.docker/Data/vms/0/data/Docker.raw
```

**Mac 上无法直接浏览，只能通过 `docker exec` 或 `docker cp` 访问。**

**关键认知**

> **502 / 503 是「网关错误」，意思是「后端没响应」，不是「后端慢」。**

按这五层往下查：

```
容器 → 内部服务 → 数据库 → 应用 → 网络
```

这次卡在**数据库**这一层，GitLab 应用本身没毛病。

**排查口诀**

```bash
docker ps                                  # 1. 容器活着吗
docker exec <容器> <服务管理器> status       # 2. 内部服务都起来了吗
docker logs <容器> --tail 30                # 3. 日志里有 FATAL 吗
```

---

## 坑 15：迁移 volume —— 差点把 1.6G 数据迁移丢

### 什么时候会遇到这件事

| 真实场景 | 典型表现 |
|---|---|
| 手工 `docker run` 起的服务，想改成 compose 管 | 卷名没前缀，compose 会建一套**新空卷** |
| 改了 compose 的 `name:`，或把项目目录改了个名 | 项目名变了 → 卷前缀跟着变 → 数据"消失" |
| 从个人电脑迁到服务器 | 要导出/导入卷 |
| 换电脑、重装 Docker Desktop | 卷在旧机器的虚拟机里，必须备份 |
| 命名不规范（`jenkins_home` 下划线 vs `jenkins-home` 连字符） | 差一个字符，compose 就找不到数据 |

**触发条件很简单：容器实际挂载的卷名 ≠ compose 计算出来的卷名。**

### 先做这一件事：确认两边名字对不对得上

```bash
# 1. 容器实际挂载了哪些卷
docker inspect gitlab --format '{{range .Mounts}}{{.Type}}  {{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'

# 2. compose 认为应该用哪些卷
docker compose config | grep -A2 volumes:

# 3. 现有卷清单
docker volume ls
```

**名字对不上，就先做迁移，别直接 `docker compose up`。**

### 这次的真实情况

```
实际挂载：gitlab-data            （10 月 27 日手工 docker run 起的）
compose： cicd-lab_gitlab-data   （项目名 cicd-lab + 卷名）
```

如果直接 `docker compose up -d`，它会**创建 4 个空卷、起新容器**——打开页面是个全新的 GitLab，看起来"项目全没了"。

（其实数据一直在旧卷里，没丢，但新容器看不到。）

### 六步迁移法

**核心原则：全程不删旧卷，随时能退回去。**

```bash
# 0. 停机（数据库运行中复制 = 损坏的文件）
docker stop gitlab jenkins

# 1. 备份
for v in gitlab-data gitlab-config gitlab-logs; do
  docker run --rm -v "$v":/src:ro -v "$PWD/backup":/dst alpine:latest \
    tar czf "/dst/${v}.tar.gz" -C /src .
done

# 2. 建新卷
docker volume create cicd-lab_gitlab-data
docker volume create cicd-lab_gitlab-config
docker volume create cicd-lab_gitlab-logs

# 3. 复制（-a 保留属主和权限）
docker run --rm -v gitlab-data:/src:ro -v cicd-lab_gitlab-data:/dst \
  alpine:latest sh -c 'cp -a /src/. /dst/'

# 4. 验证：文件数、字节数、diff 三条都要过
docker run --rm -v gitlab-data:/a:ro -v cicd-lab_gitlab-data:/b:ro alpine:latest sh -c '
  echo "文件数 $(find /a|wc -l) / $(find /b|wc -l)"
  echo "字节   $(du -sb /a|cut -f1) / $(du -sb /b|cut -f1)"
  diff <(cd /a && find . | sort) <(cd /b && find . | sort) | head
'

# 5. 删旧容器（⚠️ 不加 -v，加了就把卷删了）
docker rm gitlab jenkins

# 6. compose 起来
docker compose up -d
```

### 三个致命细节

**① `cp -a`，不能用 `cp -r`**

PostgreSQL 的数据目录是 `700`、属主是容器内的 `gitlab-psql`（uid 996）。

```bash
# 复制后必须长这样
drwx------  19 996 996  /var/opt/gitlab/postgresql/data
```

权限或属主错了 → 数据库起不来 → 又回到 502。

**② tar 会报 `socket ignored`，这是正常的**

```
tar: ./postgresql/.s.PGSQL.5432: socket ignored
tar: ./gitaly/gitaly.socket: socket ignored
```

Socket 文件不能打包，**运行时会自动重建**，不影响数据。

**③ `docker rm` 别加 `-v`**

```bash
docker rm gitlab           # ✅ 容器没了，卷还在
docker rm -v gitlab        # ❌ 卷一起删了，数据没了
```

同样，`docker compose down -v` 也是**删卷**的。日常只用 `docker compose down`。

### 验证清单（迁移后逐条过）

```bash
# 1. 服务都起来了吗
docker exec gitlab gitlab-ctl status | grep -E "postgresql|puma|nginx"

# 2. 数据目录还在吗
docker exec gitlab ls /var/opt/gitlab/git-data/repositories

# 3. 应用能访问吗
curl -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/users/sign_in

# 4. 配置生效了吗
docker exec gitlab gitlab-ctl show-config | grep -m1 external_url
```

**四条全过，才算迁移成功。**

### 回滚方法

旧卷没删，就永远有退路：

```bash
docker compose down
docker run -d --name gitlab --hostname gitlab.local --restart unless-stopped \
  -p 8081:80 -p 2222:22 \
  -v gitlab-config:/etc/gitlab \
  -v gitlab-logs:/var/log/gitlab \
  -v gitlab-data:/var/opt/gitlab \
  gitlab/gitlab-ce:latest
```

### 什么时候可以删旧卷

**跑够三天，确认业务正常再删。**

```bash
docker volume rm gitlab-data gitlab-config gitlab-logs
```

### 关键认知

> **volume 的完整名字 = `<compose 项目名>_<卷名>`。**
>
> **改项目名 = 换一整套卷。** 这既是保护（不同项目隔离），也是陷阱（改个目录名，数据就"不见了"）。

---

## 排障决策树（最值钱的部分）

```
kubectl get pods
      │
      ├─ STATUS = Pending
      │     → 调度问题
      │     → describe pod 看 "Insufficient cpu/memory"
      │     → 调节点资源 或 降 requests
      │
      ├─ STATUS = ImagePullBackOff / ErrImagePull
      │     → 镜像问题
      │     → 看 Events 最后一条：
      │         "repository does not exist" → 镜像不存在，去构建
      │         "i/o timeout"               → 网络问题，换镜像源
      │         "unauthorized"              → 私有仓库没配凭据
      │
      ├─ STATUS = CrashLoopBackOff
      │     → 容器启动就崩
      │     → kubectl logs 看日志
      │
      ├─ STATUS = Running 但 READY 0/1
      │     → 探针没过
      │     → 看 statuscode：403 权限 / 404 路径 / timeout 太慢
      │
      └─ STATUS = Running 且 1/1
            → 容器没问题，问题在网络层
            → Service 的 selector 是否匹配 Pod 的 label
            → kubectl get endpoints <svc>   看有没有后端
            → DNS、NetworkPolicy
```

**记住这张图，80% 的 K8s 排障都能定位到。**

---

## 知识点沉淀

### 1. Terraform 变量优先级（高 → 低）
```
-var / -var-file  >  *.auto.tfvars  >  terraform.tfvars
                  >  TF_VAR_xxx 环境变量  >  variables.tf 的 default
```

这次的 `demo-app:4` 写在 `terraform.tfvars` 里，覆盖了 `variables.tf` 的 default。

### 2. 镜像名补全规则
```
nginx:1.25  →  docker.io/library/nginx:1.25      （官方库，存在）
demo-app:4  →  docker.io/library/demo-app:4      （官方库没有 → 拉取失败）
```

要推自建镜像，必须带 registry 前缀，或保证节点本地已有。

### 3. Events 怎么读
**最新的事件在最下面。** 从下往上看，能看出错误是怎么演变的：

```
41h 前：timeout          ← 早期猜测
26s 前：repository does not exist  ← 最终结论
```

### 4. 探针状态码的含义
| statuscode | 含义 |
|---|---|
| 403 | 权限（nginx 读不到文件） |
| 404 | 路径不对 |
| 500 | 应用内部错误 |
| connection refused | 服务没起来 / 端口不对 |

### 5. Terraform 和 K8s 的职责边界
```
Terraform  →  建 K8s 对象（Namespace / Deployment / Service）
ArgoCD     →  保证集群状态和 git 一致
```
**Terraform 管「建」，ArgoCD 管「守」。** 别用 Terraform 频繁改应用。

### 6. 容器内的路径 ≠ 宿主机的路径
```
docker exec <容器> ls /var/opt/gitlab    ← 看的是容器内
ls /var/opt/gitlab                       ← 在 Mac 上，不存在
```
**容器有独立文件系统。** 所有路径操作都要 `docker exec` 进去，或者用 `docker cp` 拷出来。

Mac 上能找到的只有 Docker Desktop 的虚拟机磁盘（`Docker.raw`），里面的 Linux 目录结构不可直接浏览。

### 7. 5xx 的正确理解
```
502 / 503 = 网关或后端错误，不是「慢」
```
排查顺序：**容器活着吗 → 内部服务都起来了吗 → 依赖的数据库活了吗 → 日志有 FATAL 吗**

**先扫日志里的 `FATAL` / `Error`，比瞎等有效得多。**

### 8. volume 的真实名字 = 项目名 + 卷名
```
compose 里的 jenkins-home
      ↓ 加上项目名
cicd-lab_jenkins-home        ← 这才是 docker volume ls 里看到的
```
**改 compose 的 `name:`、改项目目录名、换个 `-p` 参数，都会换一整套卷。**

迁移前先对比 `docker inspect` 和 `docker compose config` 两边的卷名，对不上就先迁数据。

---

## 一句话复盘

**这 15 个坑，没有一个是「Terraform 语法」问题。**

全部在**环境、网络、镜像、权限、版本**——也就是「基础设施」本身。

> **IaC 工具真正难的地方，从来不是语法，是它连接的那个世界。**

而这恰好是你 7 年基础设施经验最值钱的地方：你知道 VPC 怎么划、权限怎么给、镜像怎么发。**剩下的只是把这些经验翻译成代码。**
