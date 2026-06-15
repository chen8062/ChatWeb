<h1 align="center">ChenChat 🍵</h1>
<p align="center"><strong>一个基于 Vue3 + Netty 的即时通讯（IM）聊天应用。<br>支持微信扫码登录、好友聊天、群聊、图片/语音/视频/文件等多种消息类型。</strong></p>

<p align="center">
  <a href="http://139.199.223.224"><img src="https://img.shields.io/badge/在线演示-立即体验-green?style=flat-square"></a>
  <a href="#技术栈"><img src="https://img.shields.io/badge/Vue-3.3-blue?style=flat-square&logo=vue.js"></a>
  <a href="#技术栈"><img src="https://img.shields.io/badge/TypeScript-5.1-blue?style=flat-square&logo=typescript"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=flat-square"></a>
</p>

---

## 📖 项目介绍

ChenChat 是一个全栈即时通讯系统的前端项目，提供与微信类似的聊天体验。主要功能包括：

- 🔐 **微信扫码登录** — 通过微信公众号扫码完成身份认证
- 💬 **实时通讯** — 基于 WebSocket（Netty 后端）实现消息实时收发
- 👥 **好友 & 群聊管理** — 添加好友、创建群组、成员管理
- 📸 **多媒体消息** — 支持文本、图片、语音、视频、文件、表情等多种消息类型
- 🎨 **消息互动** — 消息撤回、点赞、删除、已读回执
- 📋 **虚拟列表** — 大量消息的高性能渲染方案
- ⚡ **CI/CD 自动部署** — GitHub Actions 自动构建部署

> 🖥️ 在线演示：[http://139.199.223.224](http://139.199.223.224)  
> 💡 后端项目地址：[ChenChat-Server](https://github.com/chen8062/ChenChat-main)

---

## 🚀 快速开始

### 环境要求

- **Node.js**: >= 16.16.0
- **包管理工具**: pnpm >= 8.4（推荐）

### 安装 & 启动

```bash
# 1. 克隆项目
git clone https://github.com/chen8062/ChenChatWeb.git

# 2. 进入目录并安装依赖
cd ChenChatWeb
pnpm install

# 3. 启动开发服务器
pnpm dev
```

启动后在浏览器访问 `http://localhost:xxxx` 即可看到聊天界面。

### 构建部署

```bash
# 构建生产版本
pnpm build

# 构建产物位于 dist/ 目录，部署到 Nginx 即可
```

---

## 🛠 技术栈

| 技术 | 说明 | 官网 |
|:---|:---|:---|
| Vue 3 | 渐进式前端框架 | [vuejs.org](https://cn.vuejs.org) |
| TypeScript | 类型安全的 JavaScript 超集 | [typescriptlang.org](https://www.typescriptlang.org/) |
| Vite | 极速的前端构建工具 | [vitejs.dev](https://cn.vitejs.dev) |
| Pinia | Vue 3 官方状态管理 | [pinia.vuejs.org](https://pinia.vuejs.org) |
| Vue Router | Vue 官方路由 | [router.vuejs.org](https://router.vuejs.org) |
| Element Plus | Vue 3 组件库 | [element-plus.org](https://element-plus.org/) |
| Alova | 轻量级请求策略库 | [alova.js.org](https://alova.js.org/) |
| pnpm | 快速、节省磁盘的包管理器 | [pnpm.io](https://pnpm.io) |
| SCSS | CSS 预处理器 | [sass-lang.com](https://sass-lang.com) |

---

## 📁 项目结构

```
ChenChatWeb/
├── config/                # Vite 构建配置
├── public/                # 静态资源
├── src/
│   ├── components/        # 公共组件
│   │   ├── Avatar/        #   头像组件
│   │   ├── LoginBox/      #   登录弹窗
│   │   ├── RenderMessage/ #   消息渲染（文本/图片/语音/视频/文件/表情）
│   │   ├── VirtualList/   #   虚拟列表
│   │   └── ...
│   ├── views/             # 页面视图
│   │   └── Home/Chat/     #   聊天主界面
│   ├── hooks/             # 组合式函数
│   ├── router/            # 路由配置
│   ├── stores/            # Pinia 状态管理
│   ├── utils/             # 工具函数
│   └── main.ts            # 应用入口
├── .github/workflows/     # CI/CD 部署配置
├── package.json
└── tsconfig.json
```

---

## 🖼 功能预览

| 功能 | 说明 |
|:---|:---|
| 微信扫码登录 | 通过微信公众号扫码登录 |
| 好友聊天 | 一对一实时聊天 |
| 群组聊天 | 创建群组、多人聊天 |
| 文本消息 | 发送文字消息 + 表情 |
| 图片消息 | 发送和预览图片 |
| 语音消息 | 录制和播放语音 |
| 视频消息 | 发送和播放视频 |
| 文件消息 | 发送和下载文件 |
| 消息操作 | 撤回、点赞、删除、已读回执 |
| 联系人管理 | 添加好友、创建群组 |
| 上下线动画 | 成员在线状态动画展示 |

---

## 🔗 相关链接

- **后端项目**: [ChenChat-Server](https://github.com/chen8062/ChenChat-main)
- **原项目参考**: [MallChat](https://github.com/zongzibinbin/MallChat) / [MallChatWeb](https://github.com/Evansy/MallChatWeb)

---

## 📄 License

本项目基于 [Apache-2.0](LICENSE) 协议开源。
