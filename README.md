# Healthy - 智能健康管理平台

一个基于 Vue 3 + Express 的全栈健康管理平台，帮助用户记录并分析睡眠、运动、体重、情绪、经期等多维度健康数据，内置 AI 健康助手与社区论坛，实现"记录 - 分析 - 交流"的健康管理闭环。

## 功能特性

### 健康数据追踪
- 睡眠管理：记录每日睡眠时长与深睡数据，可视化睡眠趋势
- 运动管理：步数打卡、运动记录，展示运动量变化
- 体重管理：体重趋势记录与可视化分析
- 情绪管理：心情打卡与情绪变化追踪
- 经期管理：经期记录与 AI 辅助分析

### AI 健康助手
- 基于 DeepSeek 大模型，支持自然语言健康问答
- 结合睡眠、运动、体重等个人数据提供个性化建议

### 社区论坛
- 支持发帖、评论、点赞互动
- 富文本编辑器（Quill）与 Markdown 渲染
- 图片上传与展示

### 用户系统
- 注册 / 登录（JWT 认证，密码 bcrypt 加密）
- 个人资料管理与头像上传

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Vue 3、TypeScript、Vite、Pinia、Vue Router、ECharts |
| 后端 | Node.js、Express 5、Mongoose |
| 数据库 | MongoDB |
| 认证 | JWT、bcrypt |
| AI | OpenAI SDK（DeepSeek 兼容接口） |
| 其他 | Axios、Multer、Helmet、CORS、XSS 防护 |

## 项目结构

```
Healthy
├── src/                      # 前端源码
│   ├── api/                  # API 请求封装
│   ├── components/           # 通用组件（登录、评论、健康卡片等）
│   ├── views/                # 页面视图
│   │   ├── Aboutview/        # 健康分析页（睡眠/运动/体重/经期/AI）
│   │   ├── Chat/             # 社区发帖
│   │   └── home/             # 首页健康记录
│   ├── router/               # 路由配置
│   ├── stores/               # Pinia 状态管理
│   └── App.vue
├── server/                   # 后端源码
│   ├── config/db.js          # MongoDB 连接配置
│   ├── controllers/          # 业务控制器
│   ├── middleware/           # 认证与上传中间件
│   ├── models/               # Mongoose 数据模型
│   ├── routes/               # 路由定义
│   ├── uploads/              # 上传文件目录
│   └── index.js              # 服务入口
├── public/                   # 静态资源
├── index.html
├── package.json
└── vite.config.ts
```


## 快速开始

### 环境要求
- Node.js 20+
- MongoDB（本地默认连接 `mongodb://127.0.0.1:27017/healthApp`）

### 安装依赖

```sh
npm install
```

### 启动后端

```sh
node server/index.js
```

服务默认运行在 `http://localhost:3000`。如需修改数据库连接，请编辑 `server/config/db.js`。

### 启动前端

```sh
npm run dev
```

前端开发服务器默认运行在 `http://localhost:5173`。

## API 概览

| 模块 | 路径前缀 | 说明 |
|------|----------|------|
| 用户认证 | `/api` | 注册、登录、用户信息 |
| 睡眠 | `/api/sleep`、`/api/deepsleep` | 睡眠与深睡记录 |
| 运动 | `/api/steps`、`/api/sport` | 步数与运动记录 |
| 体重 | `/api/weight` | 体重记录 |
| 情绪 | `/api/mood` | 情绪记录 |
| 经期 | `/api/menstrual` | 经期记录 |
| AI 助手 | `/api/ai` | AI 健康问答 |
| 论坛 | `/api/post`、`/api/comment`、`/api/articles` | 发帖、评论、点赞 |
| 文件上传 | `/api/uploads` | 图片上传与静态访问 |

## 构建部署

### 前端生产构建

```sh
npm run build-only
```

构建产物输出至 `dist/` 目录，可部署至 Vercel、Netlify 或任意静态托管服务。

### 后端部署

后端为标准 Node.js 服务，可部署至 Railway、Render 等平台，需配置 MongoDB 连接地址与 `PORT` 环境变量。

### 项目预览
[![Demo](https://img.shields.io/badge/Demo-Online-success)](https://mayby-healthy.vercel.app)