# ---- 构建阶段 ----
FROM node:18-alpine AS build

WORKDIR /app

# 先复制 package.json 利用 Docker 缓存
COPY package.json package-lock.json* ./
RUN npm install

# 复制源码及环境变量
COPY . .

# 构建生产版本
RUN npm run build

# ---- 运行阶段 ----
FROM nginx:alpine

# 复制构建产物
COPY --from=build /app/dist /usr/share/nginx/html

# 复制 nginx 配置
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
