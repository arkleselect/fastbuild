# FastBuild 管理系统

FastBuild 是一个基于 Spring Boot 3 + Vue 3 的现代化管理系统，采用前后端分离架构，提供完整的用户认证、权限管理、系统监控、代码生成器等功能。

## 📋 项目简介

FastBuild 是一个企业级快速开发平台，旨在帮助开发者快速构建管理系统。项目采用模块化设计，代码结构清晰，易于扩展和维护。

### 核心特性

- 🔐 **JWT 认证授权** - 基于 JWT 的无状态认证机制
- 👥 **用户权限管理** - 完整的用户、角色、菜单权限管理
- 📊 **系统监控** - 实时监控系统运行状态和性能指标
- 🛠️ **代码生成器** - 根据数据库表自动生成前后端代码
- 📝 **操作日志** - 自动记录用户操作日志
- ⚙️ **系统配置** - 灵活的系统配置管理
- 🎨 **现代化 UI** - 基于 Arco Design 的现代化界面

## 🏗️ 项目结构

```
FastBuild-FB/
├── FastBuild/                    # 后端项目（Spring Boot）
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/fastbuild/
│   │   │   │   ├── auth/         # 认证模块
│   │   │   │   ├── system/       # 系统管理模块
│   │   │   │   ├── monitor/      # 监控模块
│   │   │   │   ├── generator/    # 代码生成器模块
│   │   │   │   ├── common/       # 公共模块
│   │   │   │   └── framework/    # 框架模块
│   │   │   └── resources/
│   │   │       ├── application.yml
│   │   │       └── sql/          # 数据库脚本
│   │   └── test/                 # 测试代码
│   └── pom.xml
│
└── fastbuild-fro/                # 前端项目（Vue 3）
    ├── src/
    │   ├── api/                  # API 模块
    │   ├── views/                # 视图模块
    │   ├── router/               # 路由模块
    │   ├── stores/               # 状态管理
    │   └── components/           # 公共组件
    └── package.json
```

## 🛠️ 技术栈

### 后端技术栈

- **框架**: Spring Boot 3.2.0
- **安全**: Spring Security 6 + JWT
- **数据库**: MySQL 8.0+
- **ORM**: MyBatis Plus 3.5.9
- **构建工具**: Maven
- **Java版本**: 17

### 前端技术栈

- **框架**: Vue 3 (Composition API)
- **UI组件库**: Arco Design Vue
- **路由**: Vue Router 4
- **状态管理**: Pinia
- **HTTP客户端**: Axios
- **构建工具**: Vite

## 🚀 快速开始

### 环境要求

- **后端**:
  - JDK 17+
  - MySQL 8.0+
  - Maven 3.6+

- **前端**:
  - Node.js 16+ (推荐 20+)
  - npm 或 yarn

### 1. 克隆项目

```bash
git clone <repository-url>
cd FastBuild-FB
```

### 2. 数据库配置

1. 创建数据库：
```sql
CREATE DATABASE fastbuild DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. 执行初始化脚本：
```bash
mysql -u root -p fastbuild < FastBuild/src/main/resources/sql/init.sql
```

### 3. 后端配置

1. 修改数据库连接配置（`FastBuild/src/main/resources/application.yml`）：
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/fastbuild?useUnicode=true&characterEncoding=utf8&useSSL=false&serverTimezone=Asia/Shanghai
    username: root
    password: your_password  # 修改为你的数据库密码
```

2. 修改 JWT 密钥（生产环境必须修改）：
```yaml
jwt:
  secret: your-secret-key  # 修改为随机生成的密钥
```

### 4. 启动后端

```bash
cd FastBuild

# 编译项目
mvn clean compile

# 运行项目
mvn spring-boot:run
```

后端启动后，访问地址：`http://localhost:8080/api`

API 文档（Swagger）：`http://localhost:8080/api/swagger-ui.html`

### 5. 启动前端

```bash
cd fastbuild-fro

# 安装依赖
npm install

# 开发模式运行
npm run dev

# 生产构建
npm run build
```

前端启动后，访问地址：`http://localhost:5173`（或 Vite 配置的端口）

### 6. 默认账号

- **用户名**: `admin`
- **密码**: `admin123`

> ⚠️ **安全提示**: 生产环境请务必修改默认密码和 JWT 密钥！

## 📚 文档

- [前端详细文档](./fastbuild-fro/README.md)
- [代码生成器使用指南](./FastBuild/src/main/java/com/fastbuild/generator/README.md)
- [部署文档](./DEPLOYMENT.md)
- [开发规范](./CODE_STYLE.md)
- [贡献指南](./CONTRIBUTING.md)
- [安全配置](./SECURITY.md)

## 🔧 开发指南

### 后端开发

#### 添加新模块

1. 在 `com.fastbuild` 包下创建新模块目录
2. 创建模块的 `controller`、`service`、`domain`、`mapper`、`dto` 等包
3. 在 `FastBuildApplication.java` 中添加 Mapper 扫描

#### 统一响应格式

使用 `ApiResponse<T>` 统一响应格式：

```java
// 成功响应
return ApiResponse.success(data);
return ApiResponse.success(data, "操作成功");

// 错误响应
return ApiResponse.error(500, "错误信息");
```

#### 异常处理

- 业务异常：抛出 `BusinessException`
- 全局异常处理器：`GlobalExceptionHandler` 会自动捕获并格式化响应

### 前端开发

#### 添加新页面

1. 在 `src/views` 下创建对应的目录和 Vue 组件
2. 在 `src/router/modules` 下添加路由配置
3. 在 `src/router/index.ts` 中导入路由模块

#### 添加新 API

1. 在 `src/api/modules` 下创建或更新对应的 API 文件
2. 在 `src/api/index.ts` 中导出 API

## 🐳 Docker 部署

项目支持 Docker 容器化部署，详见 [DEPLOYMENT.md](./DEPLOYMENT.md)。

快速启动（使用 docker-compose）：

```bash
docker-compose up -d
```

## 🧪 测试

### 后端测试

```bash
cd FastBuild
mvn test
```

### 前端测试

```bash
cd fastbuild-fro
npm run test
```

## 📝 更新日志

### v1.0.0 (2025-10-29)

- ✅ 完成模块化重构
- ✅ 后端采用模块化架构（auth、system、monitor、generator、common、framework）
- ✅ 前端采用模块化架构（api、views、router、stores）
- ✅ 实现完整的用户认证和权限管理
- ✅ 实现系统监控和仪表盘功能
- ✅ 实现操作日志记录功能
- ✅ 实现代码生成器功能
- ✅ 统一异常处理和响应格式

## 🤝 贡献

欢迎贡献代码！请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解贡献指南。

## 📄 许可证

MIT License

## 🔗 相关链接

- [Spring Boot 官方文档](https://spring.io/projects/spring-boot)
- [Vue 3 官方文档](https://vuejs.org/)
- [Arco Design Vue](https://arco.design/vue/docs/start)
- [MyBatis Plus](https://baomidou.com/)

## 💬 反馈

如有问题或建议，请提交 Issue 或 Pull Request。

---

**FastBuild** - 让开发更简单，让管理更高效 🚀

