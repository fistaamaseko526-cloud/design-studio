# Design Studio

Creative Design Tool Platform with Resources, Portfolio & Blog.

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/fistaamaseko526-cloud/design-studio.git
cd design-studio
```

### 2. 安装依赖

安装前端依赖：

```bash
cd frontend
npm install
```

安装后端依赖：

```bash
cd ../backend
npm install
```

### 3. 配置环境变量

在 `backend/.env` 中添加以下配置：

```env
MONGODB_URI=mongodb://localhost:27017/design-studio
JWT_SECRET=your_secret_key
PORT=5000
```

### 4. 启动服务

启动后端服务（端口 `5000`）：

```bash
cd backend
npm start
```

打开另一个终端，启动前端服务（端口 `3000`）：

```bash
cd frontend
npm start
```

## 运行要求

- Node.js 和 npm
- MongoDB（默认连接地址：`mongodb://localhost:27017/design-studio`）
