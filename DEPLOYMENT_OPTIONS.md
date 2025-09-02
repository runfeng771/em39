# 邮件管理系统 - 部署选项指南

## 概述

本项目提供了多种部署方式，以适应不同的需求和环境。所有方式都包含预配置的8个邮箱账号，部署后即可使用。

## 部署方式对比

| 部署方式 | 难度 | 推荐度 | 构建时间 | 稳定性 | 适用场景 |
|---------|------|--------|----------|--------|----------|
| Render非Docker | ⭐ | ⭐⭐⭐⭐⭐ | 快 | 高 | 生产环境首选 |
| Render Docker | ⭐⭐ | ⭐⭐⭐⭐ | 中 | 高 | 需要容器化时 |
| 传统VPS | ⭐⭐⭐ | ⭐⭐⭐ | 慢 | 中 | 有服务器管理经验 |
| 本地开发 | ⭐ | ⭐⭐⭐⭐⭐ | 最快 | 高 | 开发和测试 |

## 1. Render非Docker部署（强烈推荐）

最简单、最可靠的部署方式，无需Docker知识。

### 1.1 使用Render Dashboard

**步骤：**
1. 访问 [render.com](https://render.com) 并注册账户
2. 点击 "New +" → "Web Service"
3. 连接您的GitHub仓库（或上传代码）
4. 配置服务：
   - **名称**: email-management-system
   - **环境**: Node
   - **构建命令**: `npm run render-build`
   - **启动命令**: `npm start`

5. 设置环境变量：
   ```
   NODE_ENV=production
   DATABASE_URL=file:/tmp/custom.db
   NPM_CONFIG_PRODUCTION=false
   PORT=3000
   ```

6. 配置磁盘：
   - **名称**: tmp
   - **挂载路径**: /tmp
   - **大小**: 1GB

7. 点击 "Create Web Service" 部署

### 1.2 使用Blueprint（自动化）

1. 确保代码已推送到GitHub
2. 在Render Dashboard点击 "Blueprints"
3. 点击 "New Blueprint"
4. 连接GitHub仓库并选择 `render.yaml`
5. 点击 "Setup Blueprint"

**render.yaml内容：**
```yaml
services:
  - type: web
    name: email-management-system
    env: node
    buildCommand: npm run render-build
    startCommand: npm start
    envVars:
      - key: NODE_ENV
        value: production
      - key: DATABASE_URL
        value: file:/tmp/custom.db
      - key: NPM_CONFIG_PRODUCTION
        value: "false"
      - key: NPM_CONFIG_LOGLEVEL
        value: "warn"
      - key: PORT
        value: "3000"
    disk:
      name: tmp
      mountPath: /tmp
      sizeGB: 1
```

## 2. Render Docker部署

适合需要容器化部署的场景。

### 2.1 准备Dockerfile

使用已修复的`Dockerfile`：
```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --omit=dev

# Copy source code
COPY . .

# Build the application
RUN npm run render-build

# Expose port
EXPOSE 3000

# Start the application
CMD ["npm", "start"]
```

### 2.2 部署步骤

1. 在Render创建新服务
2. 选择 **Docker** 环境
3. 配置：
   - **Docker Context**: .
   - **Dockerfile路径**: ./Dockerfile

4. 设置环境变量：
   ```
   NODE_ENV=production
   DATABASE_URL=file:/tmp/custom.db
   PORT=3000
   ```

5. 配置磁盘（同非Docker部署）

### 2.3 使用Blueprint自动化

使用`render-docker.yaml`：
```yaml
services:
  - type: web
    name: email-management-system
    env: docker
    dockerContext: .
    dockerfilePath: ./Dockerfile
    envVars:
      - key: NODE_ENV
        value: production
      - key: DATABASE_URL
        value: file:/tmp/custom.db
      - key: PORT
        value: "3000"
    disk:
      name: tmp
      mountPath: /tmp
      sizeGB: 1
```

## 3. 传统VPS部署

适合有服务器管理经验的用户。

### 3.1 系统要求

- Ubuntu 20.04+ 或 CentOS 8+
- Node.js 18+
- 至少1GB内存
- 至少1GB磁盘空间

### 3.2 部署步骤

1. **连接服务器**
   ```bash
   ssh your-server-ip
   ```

2. **安装Node.js**
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs
   ```

3. **克隆项目**
   ```bash
   git clone your-repo-url
   cd email-management-system
   ```

4. **安装依赖**
   ```bash
   npm install
   ```

5. **构建应用**
   ```bash
   npm run build
   npm run render-build
   ```

6. **配置环境变量**
   ```bash
   export NODE_ENV=production
   export DATABASE_URL=file:./db/custom.db
   ```

7. **启动服务**
   ```bash
   npm start
   ```

8. **设置进程管理（使用PM2）**
   ```bash
   npm install -g pm2
   pm2 start "npm start" --name "email-system"
   pm2 startup
   pm2 save
   ```

### 3.3 配置Nginx反向代理

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## 4. 本地开发部署

适合开发和测试环境。

### 4.1 环境要求

- Node.js 18+
- npm 或 yarn

### 4.2 部署步骤

1. **克隆项目**
   ```bash
   git clone your-repo-url
   cd email-management-system
   ```

2. **安装依赖**
   ```bash
   npm install
   ```

3. **启动开发服务器**
   ```bash
   npm run dev
   ```

4. **访问应用**
   打开浏览器访问 `http://localhost:3000`

### 4.3 生产环境本地运行

```bash
# 构建
npm run build

# 启动生产服务器
npm start
```

## 环境变量配置

### 必需变量

| 变量名 | 值 | 说明 |
|--------|-----|------|
| NODE_ENV | production | 生产环境标识 |
| DATABASE_URL | file:/tmp/custom.db | 数据库路径 |
| PORT | 3000 | 应用端口 |

### 可选变量

| 变量名 | 值 | 说明 |
|--------|-----|------|
| NPM_CONFIG_PRODUCTION | false | 允许安装dev依赖 |
| NPM_CONFIG_LOGLEVEL | warn | 日志级别 |
| HOSTNAME | 0.0.0.0 | 监听地址 |

## 故障排除

### 常见问题

#### 1. 构建失败

**错误**: `npm ci` 相关错误
```bash
# 解决方案1：使用npm install
npm install --omit=dev

# 解决方案2：更新npm
npm install -g npm@latest

# 解决方案3：删除package-lock.json重新生成
rm package-lock.json
npm install
```

#### 2. 数据库连接错误

**错误**: `Unable to open the database file`
```bash
# 检查目录权限
ls -la /tmp/

# 创建数据库目录
mkdir -p /tmp
chmod 755 /tmp
```

#### 3. 端口占用

**错误**: `EADDRINUSE: address already in use`
```bash
# 查找占用端口的进程
lsof -i :3000

# 杀死进程
kill -9 <PID>
```

#### 4. 内存不足

**错误**: `JavaScript heap out of memory`
```bash
# 增加内存限制
export NODE_OPTIONS="--max-old-space-size=4096"
```

### 性能优化

#### 1. 构建优化

```bash
# 清理缓存
npm cache clean --force

# 使用yarn（更快）
npm install -g yarn
yarn install
yarn build
```

#### 2. 运行优化

```bash
# 使用PM2集群模式
pm2 start npm --name "email-system" -- start -i max

# 监控性能
pm2 monit
```

## 监控和维护

### 1. 健康检查

访问 `/api/health` 端点检查服务状态：
```bash
curl http://your-domain.com/api/health
```

### 2. 日志查看

**Render环境：**
- 在服务页面点击 "Logs" 标签
- 查看构建和运行日志

**VPS环境：**
```bash
# 应用日志
pm2 logs email-system

# 系统日志
journalctl -u your-service-name
```

### 3. 备份策略

```bash
# 备份数据库
cp /tmp/custom.db /backup/custom-$(date +%Y%m%d).db

# 备份配置
cp .env /backup/env-$(date +%Y%m%d).backup
```

## 安全建议

1. **环境变量安全**
   - 使用Render的环境变量功能
   - 不要在代码中硬编码敏感信息

2. **网络安全**
   - 启用HTTPS
   - 配置防火墙规则
   - 定期更新依赖

3. **数据安全**
   - 定期备份数据库
   - 使用强密码
   - 限制数据库访问权限

## 推荐配置

### 生产环境推荐

- **部署方式**: Render非Docker
- **实例类型**: Standard（2GB内存）
- **磁盘**: 1GB持久化磁盘
- **监控**: 启用健康检查和告警
- **备份**: 自动化备份策略

### 开发环境推荐

- **部署方式**: 本地开发
- **工具**: npm run dev
- **数据库**: 本地SQLite文件
- **调试**: 开启开发者工具

## 技术支持

如果遇到问题：

1. **查看日志**: 首先检查应用日志
2. **文档**: 参考相关文档
3. **社区**: 在GitHub Issues中搜索
4. **联系**: 通过适当渠道获取支持

---

选择最适合您需求的部署方式，开始使用您的邮件管理系统！