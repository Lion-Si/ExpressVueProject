# ExpressVueProject

一个基于 **Express、MongoDB 和 Vue 2** 的《王者荣耀》攻略站示例项目，包含面向访客的内容网站和用于维护内容的管理后台。

## 功能概览

- **内容网站（`web/`）**：展示首页轮播图、新闻资讯、分类及英雄列表；提供文章详情、英雄详情页面。
- **管理后台（`admin/`）**：登录后管理文章、分类、英雄、装备、广告和管理员账号；支持图片上传及富文本文章编辑。
- **服务端（`server/`）**：使用 Express 提供 REST API、JWT 管理员认证、MongoDB 数据模型，并托管两个前端的构建文件和上传资源。

## 技术栈

| 部分 | 技术 |
| --- | --- |
| API 服务 | Node.js、Express 5（alpha 版本）、Mongoose、JWT、Multer |
| 访客网站 | Vue 2、Vue Router、Axios、Vue CLI、Swiper |
| 管理后台 | Vue 2、Vue Router、Axios、Element UI、vue2-editor |
| 数据库 | MongoDB |

## 项目结构

```text
.
├── admin/                 # 管理后台 Vue 应用
├── web/                   # 访客网站 Vue 应用
└── server/
    ├── index.js           # Express 入口，默认监听 3000 端口
    ├── models/            # 管理员、文章、分类、英雄、装备和广告模型
    ├── routes/
    │   ├── admin/         # 管理 API 和上传接口
    │   └── web/           # 网站内容 API
    ├── middleware/        # JWT 认证和资源模型加载
    ├── plugins/db.js      # MongoDB 连接配置
    ├── admin/             # 管理后台构建产物
    ├── web/               # 访客网站构建产物
    └── uploads/           # 上传文件
```

## 环境要求

- Node.js 与 npm
- MongoDB 服务

服务端当前连接本机 MongoDB 的 `EVproject` 数据库（见 `server/plugins/db.js`）。如需使用其他数据库地址，请修改该文件中的连接 URI。

## 安装与运行

先启动 MongoDB，然后分别安装并构建两个前端：

```bash
cd web
npm install
npm run build
```

```bash
cd ../admin
npm install
npm run build
```

两个构建命令会将静态文件输出到 `server/web` 和 `server/admin`。接着启动 API 服务：

```bash
cd ../server
npm install
npm run server
```

服务默认运行在 [http://localhost:3000](http://localhost:3000)。访客网站由根路径提供，管理后台位于 [http://localhost:3000/admin](http://localhost:3000/admin)。

开发模式下，可在 `web/` 或 `admin/` 目录执行 `npm run serve`；前端 API 默认分别使用 `/web/api` 和 `/admin/api`。如果开发服务器与 API 服务端口不同，需要配置开发代理或相应的 API 地址。

## 数据与账号

应用启动时会连接 MongoDB；项目没有提供数据库迁移或初始化脚本。管理后台登录需要数据库中已有管理员账号。管理员密码通过 bcryptjs 保存哈希，登录成功后由服务端签发 JWT。

## 主要 API 路径

- `POST /admin/api/login`：管理员登录
- `POST /admin/api/upload`：上传图片（需要登录）
- `/admin/api/rest/:resource`：管理内容资源的增删改查（需要登录）
- `/web/api`：访客网站内容接口

上传文件通过 `/uploads/<文件名>` 访问。服务端及数据库连接配置可按本机环境调整。

## 构建检查

在对应前端目录执行 `npm run build`；开发服务器使用 `npm run serve`。服务端的 `npm test` 目前是占位脚本，不包含实际测试。
