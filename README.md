# DevOps 学习手册合集 · Mac 本机环境

一套面向「有 Linux / 运维基础、想补齐容器与基础设施即代码」的学习资料。所有练习都能在**一台 Mac + Docker Desktop** 上离线完成，不需要云账号、不需要付费资源。

每份文档开头都有**带跳转链接的目录**，GitHub 网页、VS Code、Obsidian 里点击即可跳转。

## 文档索引

| 文档 | 内容 | 适合谁 | 体量 |
|---|---|---|---|
| [Terraform 零基础入门](Terraform零基础入门-Mac版.md) | 从「Terraform 解决什么问题」讲到变量、模块、多环境，含两个实验 | 完全没碰过 Terraform | 1124 行 |
| [Terraform 练习册](Terraform练习册-本机环境.md) | 25 道题，四档递进：语法 → 资源关系 → 模块 → 综合 | 看完入门想动手 | 1033 行 |
| [Helm + ArgoCD 零基础入门](Helm与ArgoCD零基础入门-Mac版.md) | 讲清「包管理」与「GitOps 持续部署」的分工，手写最小 Chart | 会用 K8s 但没上过生产 | 777 行 |
| [Docker + K8s 练习册](Docker+K8s练习册-本机环境.md) | A–F 共 35 题（Docker 基础/进阶、K8s 基础/运维、多节点调度、数据迁移）+ G 章实战项目 | 想系统练手 | 2081 行 |
| [K8s + Harbor 部署与排查手册](K8s+Harbor部署与排查手册.md) | Rocky Linux ARM64 上从零搭 Harbor、初始化单节点 K8s、5 个真实故障复盘、监控接入 | 要落地私有仓库 | 905 行 |
| [Terraform + K8s 踩坑记录](笔记-Terraform+K8s踩坑记录.md) | 11 个按遇到顺序记录的真实报错与排障过程 | 想少踩坑 | 869 行 |

> 说明：`K8s + Harbor 部署与排查手册` 的完整内容已并入 `Docker + K8s 练习册` 的 **G 章**，这里保留独立版便于单独分享；只想要一本的话可以删掉它。

## 推荐阅读顺序

```
Terraform 零基础入门 → Terraform 练习册
        ↓
Docker + K8s 练习册（A → F）→ G 章实战（Harbor + 监控）
        ↓
Helm + ArgoCD 零基础入门
        ↓
踩坑记录（当字典查）
```

## 目录结构

```
.
├── README.md
├── .gitignore
├── Terraform零基础入门-Mac版.md
├── Terraform练习册-本机环境.md
├── Helm与ArgoCD零基础入门-Mac版.md
├── Docker+K8s练习册-本机环境.md
├── K8s+Harbor部署与排查手册.md
├── 笔记-Terraform+K8s踩坑记录.md
└── assets/
    └── k8s-harbor/          # 手册配图（9 张截图）
```

## 本地查看

GitHub 网页直接点开即可。本地想看渲染效果：

```bash
git clone <本仓库地址>
cd <仓库目录>

# 方式一：VS Code 打开任意 .md，Cmd+Shift+V 预览，Cmd+Shift+O 看大纲
# 方式二：起个本地静态服务，图片和目录跳转都能正常显示
python3 -m http.server 8000
# 然后浏览器打开 http://localhost:8000
```

## 环境前提

- macOS（Apple Silicon / Intel 均可）
- Docker Desktop（启用内置 Kubernetes 即可，练习不依赖 kind 之外的东西）
- Terraform、Helm、kind 的安装方式在各文档里都有写

## 说明

- 内容来自本机实际操作与排障记录，命令均在 macOS 上验证过写法。
- 配图位于 `assets/k8s-harbor/`，使用相对路径引用，克隆后可直接显示。
- 目录链接采用 GitHub 风格的锚点；若用 Typora 打开，请改用左侧「大纲」面板跳转。
