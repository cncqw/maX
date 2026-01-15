## 项目介绍

后台系统基于 Hyperf 框架开发。企业级架构分层，轻松支撑创业公司及个人前期发展使用，使用少量的服务器资源媲美静态语言的性能。
前端使用Vue3 + Vite4 + Pinia + Arco，一端适配PC、移动端、平板


## 内置功能

1. 用户管理，完成用户添加、修改、删除配置，支持不同用户登录后台看到不同的首页
2. 角色管理，角色菜单权限分配、角色数据权限分配
3. 菜单管理，配置系统菜单和按钮等
4. 操作日志，用户对系统的一些正常操作的查询
5. 登录日志，用户登录系统的记录查询
6. 附件管理，管理当前系统上传的文件及图片等信息
7. 部门管理，可以管理组织架构
8. 岗位管理，在部门内管理，可以为部门设置岗位，再为用户分配岗位
9. 数据权限，数据权限功能跟随岗位而设置，同时，也可以对用户单独设置数据权限，使岗位的数据权限失效。
10. 应用市场，可下载各种基础应用、插件、前端组件等等

## 环境需求

- Swoole >= 5.0 并关闭 `Short Name`
- PHP >= 8.1 并开启以下扩展：
  - mbstring
  - json
  - pdo
  - openssl
  - redis
  - pcntl
- [x] Mysql >= 5.7
- [x] Pgsql >= 10
- [x] Sql Server Latest
- Sqlsrv is Latest
- Redis >= 4.0
- Git >= 2.x

## 安装说明

### 后端启动

```shell
# 复制环境配置文件
cp .env.example .env
```

修改配置
```dotenv
# 应用配置
APP_NAME=max
APP_ENV=local
APP_DEBUG=true

# 数据库配置
DB_DRIVER=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=mineadmin
DB_USERNAME=root
DB_PASSWORD=your_password
DB_CHARSET=utf8mb4
DB_COLLATION=utf8mb4_unicode_ci

# Redis 配置
REDIS_HOST=127.0.0.1
REDIS_AUTH=
REDIS_PORT=6379
REDIS_DB=0

# JWT 配置（需要手动生成）
JWT_SECRET=your_jwt_secret_key
```

Docker部署
```shell
docker-compose up -d
```

初始化
```shell
# 进入应用容器
docker compose exec hyperf bash

# 安装依赖（按场景二选一）

# 开发环境:
composer install -vvv

# 生产环境安装:
composer install --no-dev --optimize-autoloader

# 数据库迁移
php bin/hyperf.php migrate

# 数据填充
php bin/hyperf.php db:seed
```

启动 Hyperf 服务
```shell
php bin/hyperf.php start
```
开发模式
```shell
php bin/hyperf.php server:watch
```

### 前端启动

安装环境
```shell
# 安装并使用推荐的 Node.js 版本
nvm install 22
nvm use 22

# 全局安装 pnpm（如果还没安装）
npm install -g pnpm
```

安装依赖
```shell
# 进入前端目录
cd web

# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev
```
