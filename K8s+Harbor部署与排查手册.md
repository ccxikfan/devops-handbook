# Rocky Linux (ARM64) K8s + Harbor 部署与排查手册

> **适用环境**：Rocky Linux ARM64 · Kubernetes v1.30.2（单节点 all-in-one）· Containerd · Flannel · Harbor 2.15.1
> **文档来源**：Notion 原始笔记（导出整理版）
> **整理日期**：2026-12-07

本手册覆盖从 Harbor 私有镜像仓库搭建、K8s 单节点集群初始化，到部署故障排查、验证测试与日常运维命令的完整流程，可直接作为实施与排障的操作参考。

## 目录

- [一、环境信息](#一环境信息)
- [二、Harbor 仓库搭建](#二harbor-仓库搭建)
  - [1、基础环境准备](#1基础环境准备)
- [三、Rocky Linux 部署 K8s 单节点集群与初始化](#三rocky-linux-部署-k8s-单节点集群与初始化)
  - [1. 基础环境准备](#1-基础环境准备)
  - [2. 安装 Containerd 与 Kubernetes 工具](#2-安装-containerd-与-kubernetes-工具)
  - [3. 初始化单节点集群 (kubeadm)](#3-初始化单节点集群-kubeadm)
- [四、部署过程中的核心故障与解决方案](#四部署过程中的核心故障与解决方案)
  - [问题 1：Harbor 部署目录与 Docker Compose 识别失败](#问题-1harbor-部署目录与-docker-compose-识别失败)
  - [问题 2：Containerd 未配置镜像源文件目录（`config_path` 输出为空）](#问题-2containerd-未配置镜像源文件目录config_path-输出为空)
  - [问题 3：Containerd 默认强拉 HTTPS 导致 443 端口拒绝 (Connection Refused)](#问题-3containerd-默认强拉-https-导致-443-端口拒绝-connection-refused)
  - [问题 4：80 端口连接拒绝或 HTTP/HTTPS 协议冲突](#问题-480-端口连接拒绝或-httphttps-协议冲突)
  - [问题 5：镜像名称或 Tag 不存在导致 `ImagePullBackOff` / `ErrImagePull`](#问题-5镜像名称或-tag-不存在导致-imagepullbackoff--errimagepull)
- [五、验证与结果测试](#五验证与结果测试)
- [六、常用命令速查](#六常用命令速查)
  - [6.1 kubectl 操作命令](#61-kubectl-操作命令)
  - [6.2 containerd 镜像管理命令（离线镜像）](#62-containerd-镜像管理命令离线镜像)
  - [6.3 Linux 系统磁盘 / 扩容排查命令](#63-linux-系统磁盘--扩容排查命令)
  - [6.4 网络 / 连通性测试命令](#64-网络--连通性测试命令)
  - [6.5 压测命令（CPU 负载测试）](#65-压测命令cpu-负载测试)
  - [6.6 Rocky Linux 系统基础命令](#66-rocky-linux-系统基础命令)
  - [6.7 Grafana 管理命令（重置密码）](#67-grafana-管理命令重置密码)
- [七、配套 YAML 配置片段](#七配套-yaml-配置片段)
  - [7.1 Prometheus 部署镜像配置（离线镜像核心：imagePullPolicy）](#71-prometheus-部署镜像配置离线镜像核心imagepullpolicy)
  - [7.2 containerd 镜像加速器 TOML](#72-containerd-镜像加速器-toml)
- [八、Kubernetes 监控部署常用命令速查手册](#八kubernetes-监控部署常用命令速查手册)
  - [8.1 查看 Kubernetes 集群基础信息](#81-查看-kubernetes-集群基础信息)
  - [8.2 检查 Kubernetes 集群健康状况](#82-检查-kubernetes-集群健康状况)
  - [8.3 核对 Node Exporter 部署条件](#83-核对-node-exporter-部署条件)
  - [8.4 用 Kubernetes 方式部署 Node Exporter](#84-用-kubernetes-方式部署-node-exporter)
  - [8.5 增加 Kubernetes 组件监控前的检查](#85-增加-kubernetes-组件监控前的检查)
  - [8.6 Prometheus 部署在集群外时的命令](#86-prometheus-部署在集群外时的命令)
  - [8.7 常见 kubectl 排障命令速查](#87-常见-kubectl-排障命令速查)
  - [8.8 建议的执行顺序](#88-建议的执行顺序)

---

## 一、环境信息

- 操作系统：Rocky Linux (ARM64)
- K8s 版本：v1.30.2 (Single Node / All-in-one)
- 容器运行时：Containerd
- 网络插件 (CNI)：Flannel私有镜像仓库：Harbor (172.16.65.129，HTTP 协议)

## 二、Harbor 仓库搭建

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

## 三、Rocky Linux 部署 K8s 单节点集群与初始化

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

## 四、部署过程中的核心故障与解决方案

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

## 五、验证与结果测试

1. 查看 Pod 运行状态：

```bash
kubectl get pods -o wide
NAME              READY   STATUS    RESTARTS   AGE   IP           NODE          ...
harbor-test-pod   1/1     Running   0          10s   10.244.0.6   linux.local   ...

curl http://10.244.0.6
```

## 六、常用命令速查

### 6.1 kubectl 操作命令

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

### 6.2 containerd 镜像管理命令（离线镜像）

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

### 6.3 Linux 系统磁盘 / 扩容排查命令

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

### 6.4 网络 / 连通性测试命令

```bash
# curl测试域名/端口连通
curl -v https://swr-cm-east-2.myhuaweicloud.com/v2/
curl -v https://swr.cn-east-2.myhuaweicloud.com/v2/
curl http://10.104.155.124/metrics
curl http://172.16.65.129/metrics

# 测试node-exporter指标
curl http://172.16.65.129:9100/metrics
```

### 6.5 压测命令（CPU 负载测试）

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

### 6.6 Rocky Linux 系统基础命令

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

### 6.7 Grafana 管理命令（重置密码）

```bash
grafana-cli admin reset-admin-password 新密码
```

## 七、配套 YAML 配置片段

### 7.1 Prometheus 部署镜像配置（离线镜像核心：imagePullPolicy）

```yaml
containers:
  - args:
    - --config.file=/etc/prometheus/prometheus.yml
    - --storage.tsdb.path=/prometheus
    image: docker.io/prom/prometheus:v2.49.1
    imagePullPolicy: IfNotPresent
    name: prometheus
```

### 7.2 containerd 镜像加速器 TOML

```toml
[plugins."io.containerd.grpc.v1.cri".registry.mirrors]
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors."docker.io"]
    endpoint = ["https://xxx.mirror.aliyuncs.com"]
```

## 八、Kubernetes 监控部署常用命令速查手册

结合前面 Prometheus + Grafana + Node Exporter 的部署方案，下面把中间会用到的 `kubectl` 命令按实际操作顺序整理出来，方便你部署时直接复制使用。

先明确一点：如果 Prometheus 和 Grafana 部署在独立 Linux 虚拟机上，Node Exporter 以 systemd 方式运行，那么大部分安装命令是在 Linux 上执行的；`kubectl` 主要用于查看 K8s 节点、核对 IP、排查集群状态，以及后续配置 Kubernetes 级别的监控。

### 8.1 查看 Kubernetes 集群基础信息

以下命令在能够访问 Kubernetes API 的管理节点或已配置好 `kubeconfig` 的运维机执行。

#### 1.1 检查 kubectl 和集群连接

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

#### 1.2 查看集群节点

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

#### 1.3 一次性列出所有节点的内网 IP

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

### 8.2 检查 Kubernetes 集群健康状况

#### 2.1 查看系统组件和 Pod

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

#### 2.2 查看异常 Pod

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

#### 2.3 查看集群事件

```bash
# 查看所有命名空间的事件
kubectl get events -A --sort-by='.lastTimestamp'

# 查看指定命名空间事件
kubectl get events -n kube-system --sort-by='.lastTimestamp'
```

如果 Node Exporter 或监控组件后续以 Pod 方式部署，出现 `ImagePullBackOff`、`CrashLoopBackOff`、`FailedScheduling` 等问题时，这两条命令非常有用。

### 8.3 核对 Node Exporter 部署条件

前面采用的是 每台 Linux 节点以 systemd 运行 Node Exporter 的方式。这种方式不需要创建 Kubernetes Deployment 或 DaemonSet。

#### 3.1 查看节点地址和操作系统信息

```bash
# 查看节点地址
kubectl get nodes -o wide

# 查看节点操作系统、内核、容器运行时等信息
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,OS:.status.nodeInfo.operatingSystem,KERNEL:.status.nodeInfo.kernelVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion'
```

#### 3.2 从监控虚拟机测试节点连通性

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

### 8.4 用 Kubernetes 方式部署 Node Exporter

如果你希望后续在 K8s 中统一管理 Node Exporter，可以采用 DaemonSet，让每个符合调度条件的节点运行一个实例。

先检查集群中是否已经存在 Node Exporter，避免重复部署：

```bash
kubectl get pods -A | grep -i node-exporter
kubectl get daemonsets -A
kubectl get services -A
```

如果已经使用 `kube-prometheus-stack` 或其他监控套件，Node Exporter 很可能已经部署，不需要重复安装。

#### 4.1 查看 DaemonSet 运行情况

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

### 8.5 增加 Kubernetes 组件监控前的检查

如果后续需要采集 Pod、Deployment、容器资源等指标，可以先通过以下命令确认集群的现状。

#### 5.1 检查 kube-state-metrics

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

#### 5.2 检查 Metrics Server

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

#### 5.3 查看 kubelet 服务与节点信息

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

### 8.6 Prometheus 部署在集群外时的命令

独立 VM 方案不要求在 K8s 中创建 Prometheus 的 Service。不过，当你后续接入集群内部指标时，以下命令会很常用。

#### 6.1 检查监控命名空间

```bash
kubectl get namespaces

# 如果还没有 monitoring 命名空间，可以创建
kubectl create namespace monitoring

# 查看命名空间
kubectl get namespace monitoring
```

如果你只是使用独立 VM 监控节点，不需要为了 Prometheus 或 Grafana 专门创建这个命名空间。

#### 6.2 查看服务和 Endpoint

```bash
# 查看监控命名空间的服务
kubectl get svc -n monitoring

# 查看 EndpointSlice
kubectl get endpointslices -n monitoring

# 查看指定 Service 详情
kubectl describe svc <Service名称> -n monitoring
```

这些命令适合排查后续部署在 K8s 内的监控组件是否正确暴露服务、是否存在可用后端。

#### 6.3 查看资源用量和调度状态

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

### 8.7 常见 kubectl 排障命令速查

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

### 8.8 建议的执行顺序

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
