# Eladmin 前后端整合项目

<h1 style="text-align: center">ELADMIN 后台管理系统</h1>
<div style="text-align: center">

[![AUR](https://img.shields.io/badge/license-Apache%20License%202.0-blue.svg)](https://github.com/elunez/eladmin/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/mo17610883969/eladmin-all.svg?style=social&label=Stars)](https://github.com/mo17610883969/eladmin-all)
[![GitHub forks](https://img.shields.io/github/forks/mo17610883969/eladmin-all.svg?style=social&label=Fork)](https://github.com/mo17610883969/eladmin-all)

</div>

## 项目简介

一个基于 Spring Boot 2.7.18 、 Spring Boot Jpa、 JWT、Spring Security、Redis、Vue的前后端分离的后台管理系统。

**开发文档：** [https://eladmin.vip](https://eladmin.vip)

**体验地址：** [https://eladmin.vip/demo](https://eladmin.vip/demo)

**账号密码：** `admin / 123456`

## 项目结构

```
eladmin-all/
├── eladmin/           # 后端项目 (Spring Boot)
│   ├── eladmin-common/    # 公共模块
│   ├── eladmin-generator/ # 代码生成模块
│   ├── eladmin-logging/   # 日志模块
│   ├── eladmin-system/   # 系统核心模块
│   ├── eladmin-tools/     # 第三方工具模块
│   ├── sql/               # SQL 脚本
│   └── Dockerfile         # 后端 Docker 配置
├── eladmin-web/       # 前端项目 (Vue)
│   ├── src/             # 源代码
│   ├── public/          # 静态资源
│   ├── Dockerfile       # 前端 Docker 配置
│   └── nginx.conf       # Nginx 配置
└── README.md
```

## 技术栈

### 后端
- Spring Boot 2.7.18
- Spring Security + JWT
- Spring Data JPA
- Redis
- Maven

### 前端
- Vue 2.7
- Element UI 2.15
- Vue Router
- Vuex
- Axios

## 本地开发运行

### 前置条件
- JDK 17+
- Maven 3.9+
- Node.js 16+
- Redis

### 后端运行

```bash
cd eladmin

# 修改 eladmin-system/src/main/resources/application-dev.yml 中的数据库和 Redis 配置

# 构建项目
mvn clean install -DskipTests

# 运行（IDE 中直接运行 EladminSystemApplication）
java -jar eladmin-system/target/eladmin-system-2.7.jar
```

### 前端运行

```bash
cd eladmin-web

# 安装依赖
npm install

# 启动服务 (localhost:8013)
npm run dev

# 构建生产环境
npm run build:prod
```

## Docker 部署

### 构建镜像

```bash
# 构建后端镜像
cd eladmin
docker build -t eladmin-backend .

# 构建前端镜像
cd ../eladmin-web
docker build -t eladmin-frontend .
```

### 运行容器

```bash
# 运行后端 (暴露 8000 端口)
docker run -d \
  --name eladmin-backend \
  -p 8000:8000 \
  eladmin-backend

# 运行前端 (暴露 80 端口)
docker run -d \
  --name eladmin-frontend \
  -p 80:80 \
  --link eladmin-backend \
  eladmin-frontend
```

### 访问地址

- 前端：http://localhost
- 后端 API：http://localhost:8000
- Swagger UI：http://localhost:8000/swagger-ui/

## Docker 说明

- **后端 Dockerfile**：使用 Maven 多阶段构建，Java 17 运行环境，暴露 8000 端口
- **前端 Dockerfile**：Node 18 构建 Vue 项目，Nginx 部署静态文件，暴露 80 端口
- **nginx.conf**：配置前端路由和 API 反向代理到后端

## 原始项目

|     |   后端源码  |   前端源码  |
|---  |--- | --- |
|  GitHub   |  https://github.com/elunez/eladmin   |  https://github.com/elunez/eladmin-web   |
|  码云   |  https://gitee.com/elunez/eladmin   |  https://gitee.com/elunez/eladmin-web   |

## 特别鸣谢

- 感谢 [PanJiaChen](https://github.com/PanJiaChen/vue-element-admin) 大佬提供的前端模板
- 感谢 [Moxun](https://github.com/moxun1639) 大佬提供的前端 Curd 通用组件
- 感谢 [JetBrains](https://www.jetbrains.com/) 提供的非商业开源软件开发授权

## 反馈交流

- QQ交流群：891137268、947578238、659622532