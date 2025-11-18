

## 三、backend 模块 README.md
```markdown
# backend - MiniShop 后端服务

`backend` 是 MiniShop 项目的后端服务，基于 Node.js + Express 构建，负责提供 **API 接口**、**数据存储**、**业务逻辑处理**、**身份认证**，为三端（Web/移动端/桌面端）提供统一的数据支撑。


## 📌 核心功能
1. **用户模块**：注册、登录（JWT 认证）、个人信息管理、地址管理；
2. **商品模块**：商品分类、列表查询、详情查询、搜索（关键词匹配）；
3. **购物车模块**：添加/删除/修改商品、购物车数据同步；
4. **订单模块**：创建订单、订单状态更新（待支付/已支付/已发货）、订单列表查询；
5. **缓存与通知**：Redis 缓存商品热点数据，订单状态变更时推送通知到桌面端。


## 📁 目录结构
```plaintext
backend/
├── src/
│   ├── modules/       # 业务模块（按领域拆分）
│   │   ├── user/      # 用户模块（控制器、服务、模型）
│   │   ├── goods/     # 商品模块
│   │   ├── cart/      # 购物车模块
│   │   └── order/     # 订单模块
│   ├── common/        # 公共组件
│   │   ├── auth.ts    # JWT 认证守卫（拦截未登录请求）
│   │   ├── error.ts   # 全局错误处理器
│   │   └── validator.ts # 请求参数校验（如登录手机号格式）
│   ├── database/      # 数据库配置
│   │   ├── index.ts   # MongoDB 连接（Mongoose）
│   │   └── redis.ts   # Redis 连接（缓存配置）
│   ├── config/        # 配置文件
│   │   ├── env.ts     # 环境变量（开发/生产）
│   │   └── jwt.ts     # JWT 密钥配置
│   └── index.ts       # 服务入口（启动 Express 服务）
├── .env               # 环境变量（本地开发，不提交到 Git）
├── package.json       # 依赖配置
├── tsconfig.json      # TS 编译配置
└── README.md          # 当前文档

```

## 🚀 快速启动
前置环境

Node.js ≥ 16

MongoDB（本地或 MongoDB Atlas 云端）

Redis（本地或 Redis 云端服务）

### 步骤 1：安装依赖
```bash
cd backend
npm install
```
### 步骤 2：配置环境变量
创建 .env 文件，添加以下配置（替换为你的实际信息）：
```env
# 服务端口
PORT=3000

# MongoDB 连接地址（本地：mongodb://localhost:27017/minishop；云端：替换为 Atlas 链接）
MONGO_URI=mongodb://localhost:27017/minishop

# Redis 连接地址（本地：redis://localhost:6379；云端：替换为 Redis 服务链接）
REDIS_URI=redis://localhost:6379

# JWT 密钥（自定义，如随机字符串）
JWT_SECRET=minishop_jwt_secret_2024

# 环境（development/production）
NODE_ENV=development
```
### 步骤 3：启动服务
```bash
# 开发环境（热更新，依赖 nodemon）
npm run dev

# 生产环境（先编译 TS，再启动）
npm run build
npm start
```
服务启动后，默认运行在 http://localhost:3000，可通过 http://localhost:3000/api/health 验证是否正常（返回 { "status": "ok" } 即为成功）。

## 📡 API 接口示例
接口路径	方法	功能	需登录	请求参数示例

/api/user/register	POST	用户注册	否	{ "phone": "13800138000", "password": "123456" }

/api/user/login	POST	用户登录（返回 JWT）	否	{ "phone": "13800138000", "password": "123456" }

/api/goods/list	GET	获取商品列表	否	?page=1&size=10&category=electronics

/api/cart/add	POST	添加商品到购物车	是	{ "goodsId": "123", "quantity": 2 }

/api/order/create	POST	创建订单	是	{ "cartIds": ["456", "789"], "addressId": "abc" }

## 🔧 开发规范
模块拆分：按 “领域驱动” 拆分模块（user/goods/cart/order），每个模块包含 controller（接口层）、service（业务逻辑层）、model（数据模型层）；

请求校验：所有接口参数需通过 validator.ts 校验（如手机号格式、订单金额非负）；

错误处理：统一使用 error.ts 抛出错误（如 “商品库存不足”“未登录”），避免直接返回 res.status(400).send()；

日志与监控：开发环境可添加 morgan 记录请求日志，生产环境可接入日志服务（如 ELK）。

## 📦 部署指南
推荐使用 MongoDB Atlas（云端数据库） + Vercel（后端服务部署）：

在 MongoDB Atlas 创建数据库，获取连接地址（替换 .env 中的 MONGO_URI）；

在 Vercel 导入 backend 目录，配置环境变量（与 .env 一致）；
部署完成后，Vercel 会生成后端服务地址（需更新前端 shared 包的 BaseURL）。

