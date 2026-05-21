# 构建阶段
FROM node:18-alpine AS builder

WORKDIR /build

# 设置 OpenSSL 兼容选项
ENV NODE_OPTIONS=--openssl-legacy-provider

# 复制 package.json 和 package-lock.json
COPY package*.json ./

# 安装依赖
RUN npm install

# 复制源码
COPY . .

# 复制 .env.production 到构建目录
COPY .env.production .env

# 构建生产版本
RUN npm run build:prod

# 运行阶段 - 使用 nginx
FROM nginx:alpine

# 设置工作目录
WORKDIR /app

# 复制构建产物
COPY --from=builder /build/dist /usr/share/nginx/html

# 复制 nginx 配置
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]