# 企业级后台管理系统

基于 Vue 3 + Node.js + MySQL 技术栈构建的企业级后台管理系统，实现用户管理、产品管理、消息管理、文件管理等核心业务模块，支持完整的权限控制和日志审计功能。

## 技术栈

### 前端
- **框架**: Vue 3 + TypeScript
- **构建工具**: Vite
- **UI组件库**: Element Plus
- **状态管理**: Pinia + pinia-plugin-persistedstate
- **路由**: Vue Router 4
- **HTTP客户端**: Axios
- **富文本编辑器**: @wangeditor/editor
- **图表库**: ECharts
- **事件总线**: mitt
- **CSS预处理**: Sass
- **工具库**: lodash

### 后端
- **运行环境**: Node.js
- **Web框架**: Express.js
- **数据库**: MySQL
- **认证**: JWT (express-jwt)
- **密码加密**: bcryptjs
- **数据验证**: Joi
- **文件上传**: multer
- **跨域处理**: cors
- **时间处理**: moment

## 功能模块

### 用户管理
- 用户列表查看、添加、编辑、删除
- 角色管理（超级管理员/管理员/普通用户）
- 用户冻结/解冻
- 按账号/部门搜索
- 个人信息修改、密码修改、头像上传

### 产品管理
- 产品入库（添加产品、库存管理）
- 产品出库（申请、审核）
- 库存状态预警（较少/正常/过剩）
- 产品信息编辑/删除

### 消息管理
- 公司公告发布与管理
- 系统消息推送
- 按部门/等级筛选
- 阅读量统计
- 回收站（软删除管理）

### 文件管理
- 文件上传/下载
- 文件信息绑定（上传者、时间）
- 下载量统计
- 文件搜索与删除

### 系统设置
- 轮播图管理
- 公司信息设置（名称、介绍、架构、战略等）
- 部门管理
- 产品类别设置

### 日志审计
- 登录日志记录
- 操作日志记录
- 日志查询与统计

## 项目结构

```
manager_system/
├── back/                    # 后端项目
│   ├── router/             # 路由模块
│   ├── router_handle/      # 路由处理函数
│   ├── db/                 # 数据库配置
│   ├── jwt_config/         # JWT配置
│   ├── upload/             # 文件上传目录
│   ├── app.js              # 入口文件
│   ├── back_system.sql     # 数据库初始化文件
│   └── package.json
│
└── back-system-font-ts/    # 前端项目
    ├── src/
    │   ├── api/            # API接口
    │   ├── assets/         # 静态资源
    │   ├── components/     # 组件
    │   ├── pinia/          # 状态管理
    │   ├── router/         # 路由配置
    │   ├── utils/          # 工具函数
    │   ├── views/          # 页面组件
    │   └── main.ts         # 入口文件
    └── package.json
```

## 快速开始

### 环境要求
- Node.js 14+
- MySQL 5.7+

### 1. 克隆项目
```bash
git clone https://github.com/OACHNIB/research_agent.git
cd research_agent
```

### 2. 数据库配置
```sql
-- 创建数据库
CREATE DATABASE back_system;

-- 创建用户
CREATE USER 'back_system'@'localhost' IDENTIFIED BY '123456';
GRANT ALL PRIVILEGES ON back_system.* TO 'back_system'@'localhost';
FLUSH PRIVILEGES;

-- 导入数据表
USE back_system;
source back/back_system.sql
```

### 3. 安装依赖
```bash
# 后端依赖
cd back
npm install

# 前端依赖
cd ../back-system-font-ts
npm install
```

### 4. 启动项目
```bash
# 启动后端 (端口: 3007)
cd back
node app.js

# 启动前端 (端口: 8080)
cd back-system-font-ts
npm run dev
```

### 5. 访问系统
- 前端地址: http://localhost:8080
- 后端地址: http://127.0.0.1:3007

**默认测试账号**
- 账号: `123666`
- 密码: `123456`

## 项目亮点

- **前后端分离架构**: 采用 RESTful API 设计
- **权限控制**: 完整的三级权限体系（超级管理员/管理员/普通用户）
- **安全认证**: JWT 无状态认证 + bcrypt 密码加密
- **状态管理**: Pinia + 数据持久化
- **数据可视化**: ECharts 图表展示
- **性能优化**: 路由/组件懒加载
- **数据验证**: Joi 统一参数校验

## 开发规范

- ESLint + Prettier 代码规范
- TypeScript 类型安全
- 模块化组件设计
- RESTful API 设计

## License

MIT License
