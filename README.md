# CampusHub 校园互助平台

CampusHub 是面向大学生的校园互助服务系统。系统支持学生发布互助需求、浏览与接单、订单流转、双向评价、信用与额度分、实名认证、私信沟通、通知中心、仲裁申诉和管理员后台，形成“需求发布 -> 接单执行 -> 完成确认 -> 评价信用”的完整业务闭环。

本 README 是 CampusHub 的课程答辩与仓库评分入口，集中呈现项目功能、运行方式、测试方式、交付材料、AI 协作证据和演示流程。

## 1. 答辩要求覆盖总览

| 检查要求 | 覆盖情况 | 仓库位置 |
| --- | --- | --- |
| 可运行项目代码 | 已覆盖 | `backend/`、`frontend/`、`docker-compose.yml` |
| README 与启动说明 | 已覆盖 | `README.md`、`Docker使用说明.md`、`docs/pre/06_运行部署与演示准备.md` |
| 前后端完整业务功能 | 已覆盖 | 用户、需求、订单、评价、聊天、通知、后台等模块 |
| 数据库与部署配置 | 已覆盖 | `backend/src/main/resources/schema.sql`、`.env.example`、`docker-compose.yml` |
| 自动化测试 | 已覆盖 | `backend/src/test/`、`frontend/src/__tests__/`、`.gitlab-ci.yml` |
| CI 检查 | 已覆盖 | GitLab CI 执行前端 build/test 与后端 Maven test |
| 需求、设计、实现、测试材料 | 已覆盖 | `docs/P0` 到 `docs/P4` |
| P0-P7 阶段要求说明 | 已覆盖 | `docs/pre/01_P0-P4覆盖原P0-P7说明.md` |
| AI 协作过程与反思 | 已覆盖 | `docs/pre/03_AI协作全景报告.md`、`docs/pre/04_Prompt工程档案.md` |
| 核心功能工程证据链 | 已覆盖 | `docs/pre/02_核心功能工程证据链.md` |
| 质量报告和 Bug 修复记录 | 已覆盖 | `docs/pre/05_测试与质量报告.md`、`docs/P4/交付物8-Bug修复日志/` |
| 答辩现场演示路线 | 已覆盖 | 本 README 第 8 节、`docs/pre/06_运行部署与演示准备.md` |

说明：本项目文档按 P0-P4 组织，但已覆盖原 P0-P7 的项目启动、需求、架构、详细设计、实现、测试、交付和 AI 协作要求。对应关系见 `docs/pre/01_P0-P4覆盖原P0-P7说明.md`。

## 2. 核心功能

| 模块 | 功能说明 |
| --- | --- |
| 用户认证 | 注册、登录、JWT 鉴权、角色权限、登录限流、密码哈希 |
| 个人中心 | 资料维护、头像上传、信用分、额度分、签到和记录查询 |
| 实名认证 | 校园卡认证提交、管理员审核、认证状态展示 |
| 需求广场 | 需求发布、分类、关键词搜索、校区筛选、排序和详情展示 |
| 订单系统 | 接单、送达、确认完成、取消、订单状态机和超时相关规则 |
| 双向评价 | 发布者和接单者互评、评分校验、低分申诉、高分额度奖励 |
| 信用体系 | 信用分变更、额度分奖励/冻结/记录、封禁和申诉 |
| 私信聊天 | 一对一私信、未读计数、图片消息、举报、黑名单 |
| 通知中心 | 系统通知、订单通知、评价通知、认证通知、已读管理 |
| 仲裁申诉 | 订单纠纷、信用申诉、封禁申诉、管理员处理 |
| 管理后台 | Dashboard、用户管理、认证审核、订单/需求管理、通知发送、举报处理、操作日志 |

核心展示主链路：

```text
注册/登录 -> 发布需求 -> 浏览需求 -> 接单 -> 标记送达 -> 确认完成 -> 双向评价 -> 通知/信用记录更新
```

该链路同时覆盖用户认证、需求广场、订单状态机、评价信用、通知和后台审核，是最适合现场演示的核心闭环。

## 3. 技术栈

| 层级 | 技术 |
| --- | --- |
| 后端 | Java 17、Spring Boot 4.0.5、MyBatis-Plus、Spring MVC、JUnit、JaCoCo |
| 前端 | Vue 3、Vite、Pinia、Vue Router、Axios、Vitest |
| 数据库 | MySQL 8.0，开发测试可使用 H2 |
| 缓存/辅助服务 | Redis 7 |
| 部署 | Docker Compose 启动 MySQL + Redis，前后端本地运行 |
| CI | GitLab CI，前端 build/test + 后端 Maven test |

## 4. 快速启动

### 4.1 环境要求

- JDK 17+
- Docker Desktop
- Node.js 20+
- npm

### 4.2 启动 MySQL 和 Redis

在项目根目录执行：

```bash
docker compose up -d
```

默认端口：

| 服务 | 地址 |
| --- | --- |
| MySQL | `localhost:3307` |
| Redis | `localhost:6379` |

环境变量模板见 `.env.example`。本机端口冲突时，复制为 `.env` 后修改 `DB_PORT` 或 `REDIS_PORT`。

### 4.3 启动后端

```bash
cd backend
./mvnw spring-boot:run "-Dspring-boot.run.profiles=docker"
```

Windows PowerShell 同样使用上面的带引号写法。后端默认地址：

```text
http://localhost:8080
```

默认 profile 为 `docker`，连接 Docker Compose 中的 MySQL 和 Redis。本地快速开发环境使用 H2：

```bash
cd backend
./mvnw spring-boot:run "-Dspring-boot.run.profiles=dev"
```

### 4.4 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端默认地址：

```text
http://localhost:5173
```

Vite 已配置代理：

- `/api` -> `http://localhost:8080`
- `/uploads` -> `http://localhost:8080`

### 4.5 OpenAPI 文档

后端路径已配置：

- Swagger UI：`http://localhost:8080/docs`
- API Docs：`http://localhost:8080/api-docs`

`docker` profile 默认关闭 Swagger。启用 Swagger 时，在启动前设置：

```bash
SPRINGDOC_SWAGGER_UI_ENABLED=true
SPRINGDOC_API_DOCS_ENABLED=true
```

## 5. 初始账号与演示账号

系统首次启动且用户表为空时，会自动创建管理员账号：

| 用户名 | 密码 | 角色 |
| --- | --- | --- |
| `admin` | `admin123` | 管理员 |

展示流程使用两个学生账号：

| 用户名 | 用途 |
| --- | --- |
| `alice` | 需求方：发布需求、确认完成、评价 |
| `bob` | 服务方：浏览需求、接单、送达、评价 |

展示时使用两个浏览器，或一个普通窗口加一个无痕窗口，分别登录 Alice 和 Bob，保持需求方与服务方两个身份同时在线。

## 6. 测试与质量保障

### 6.1 后端测试

```bash
cd backend
./mvnw test
```

覆盖内容包括：

- 认证、JWT、密码哈希、登录限流
- 需求、订单、评价、状态机和匹配策略
- 用户资料、公开信息、实名认证实体
- 文件上传、图片校验、敏感词和频率限制
- 认证、需求、订单、SPA fallback、管理员安全集成测试

最近一次本地复查结果：后端测试通过，135 个测试用例通过。

### 6.2 前端测试和构建

```bash
cd frontend
npm install
npm run build
npm run test:unit:run
```

覆盖内容包括：

- App 基础渲染
- 用户展示格式
- 前端表单校验规则

最近一次本地复查结果：前端构建通过，Vitest 7 个测试用例通过。

### 6.3 CI

`.gitlab-ci.yml` 分为两个 job：

| Job | 镜像 | 执行内容 |
| --- | --- | --- |
| `frontend` | `node:20-alpine` | `npm install`、`npm run build`、`npm run test:unit:run` |
| `backend` | `maven:3.9.9-eclipse-temurin-17` | `mvn -B test` 并导出 Surefire/JaCoCo 报告 |

CI 产物：

- `frontend/dist/`
- `backend/target/surefire-reports/`
- `backend/target/site/jacoco/`

## 7. 项目结构

```text
SECIITask/
├─ backend/                     Spring Boot 后端
│  ├─ src/main/java/com/example/backend/
│  │  ├─ admin/                 管理后台
│  │  ├─ auth/                  注册登录、JWT、限流和密码安全
│  │  ├─ chat/                  私信、举报和黑名单
│  │  ├─ common/                公共响应、异常、文件、限流、初始化
│  │  ├─ config/                Web、权限和跨域配置
│  │  ├─ demand/                需求、订单、评价、仲裁和设计模式实现
│  │  ├─ notification/          通知中心
│  │  └─ user/                  用户资料、认证、信用和额度
│  ├─ src/main/resources/       配置文件、MySQL/H2 schema
│  └─ src/test/                 后端自动化测试
├─ frontend/                    Vue 3 前端
│  ├─ src/api/                  Axios API 封装
│  ├─ src/stores/               Pinia 状态管理
│  ├─ src/views/                用户端页面
│  ├─ src/views/admin/          管理后台页面
│  └─ src/__tests__/            前端单元测试
├─ docs/
│  ├─ P0/                       项目启动、AI 工具和协作契约
│  ├─ P1/                       调研、用户故事、需求规格和 Prompt 日志
│  ├─ P2/                       架构设计、ADR、模块划分和技术选型
│  ├─ P3/                       API、数据库、类图、详细设计和 SOLID 检查
│  ├─ P4/                       开发交付、Bug 修复、测试调试和 AI 复盘
│  └─ pre/                      答辩检查材料索引和速备材料
├─ scripts/                     辅助脚本
├─ docker-compose.yml           MySQL + Redis 编排
├─ .gitlab-ci.yml               GitLab CI
├─ .env.example                 环境变量模板
└─ Docker使用说明.md             Docker 详细说明
```

## 8. 答辩演示流程

### 8.1 运行状态

- Docker Desktop 已启动。
- `docker compose up -d` 成功。
- 后端 `http://localhost:8080` 正常启动。
- 前端 `http://localhost:5173` 可访问。
- `admin / admin123` 可登录。
- Alice 和 Bob 两个学生账号已注册。
- 至少包含一条可接单需求。

### 8.2 现场演示路线

| 步骤 | 账号 | 操作 | 预期结果 |
| --- | --- | --- | --- |
| 1 | Alice | 注册/登录 | 进入需求大厅 |
| 2 | Alice | 发布跑腿或学习互助需求 | 进入需求详情页，状态为开放 |
| 3 | Bob | 登录并浏览需求大厅 | 能看到 Alice 发布的需求 |
| 4 | Bob | 点击立即接单 | 生成订单，需求不再可被重复接单 |
| 5 | Bob | 在订单详情中标记已送达 | 订单状态变为待确认 |
| 6 | Alice | 在我的订单中确认完成 | 订单状态变为已完成 |
| 7 | Alice/Bob | 双方提交评价 | 评价记录出现，评分和通知更新 |
| 8 | Alice | 查看通知和个人中心 | 能看到通知、信用/额度记录 |
| 9 | Admin | 进入后台 Dashboard | 展示用户、订单、认证、仲裁、通知管理 |

### 8.3 扩展演示能力

| 场景 | 展示价值 |
| --- | --- |
| 连续输错密码 | 登录限流和安全控制 |
| 上传头像/校园卡 | 文件校验和实名认证流程 |
| 低分评价 | 仲裁申诉链路 |
| 私信、举报、拉黑 | 用户间沟通和平台治理 |
| 管理员封禁/解封 | 后台权限和风控 |
| 发送系统通知 | 通知中心和后台运营能力 |

## 9. 工程证据链

工程证据链围绕“订单闭环”展开，覆盖从需求到代码的完整链路：

| 阶段 | 证据 | 说明 |
| --- | --- | --- |
| 需求 | `docs/P1/需求规格说明书/需求规格说明书.md`、`docs/P1/用户建模与用户故事/用户故事.md` | 说明为什么要支持发布、接单、确认和评价 |
| 架构 | `docs/P2/架构设计文档/架构设计文档.md`、`docs/P2/ADR/ADR.md` | 说明前后端分离、模块划分和技术取舍 |
| 接口 | `docs/P3/API 文档/API规范文档.md` | 说明 `/api/auth`、`/api/demands`、`/api/orders`、`/api/reviews` 等接口 |
| 数据库 | `docs/P3/数据库设计/ER.md`、`docs/P3/数据库设计/schema.sql` | 说明用户、需求、订单、评价、通知、仲裁等表 |
| 代码 | `backend/src/main/java/com/example/backend/demand/`、`frontend/src/views/` | 说明控制器、服务、实体、页面和状态管理 |
| 测试 | `backend/src/test/`、`frontend/src/__tests__/`、`.gitlab-ci.yml` | 说明自动化测试和 CI |
| 交付 | `docker-compose.yml`、`.env.example`、`Docker使用说明.md` | 说明如何部署和运行 |

更完整的证据链见 `docs/pre/02_核心功能工程证据链.md`。

## 10. 文档材料索引

| 材料 | 位置 |
| --- | --- |
| 答辩检查材料索引 | `docs/pre/00_答辩检查材料索引.md` |
| P0-P4 覆盖 P0-P7 说明 | `docs/pre/01_P0-P4覆盖原P0-P7说明.md` |
| 核心功能工程证据链 | `docs/pre/02_核心功能工程证据链.md` |
| AI 协作全景报告 | `docs/pre/03_AI协作全景报告.md` |
| Prompt 工程档案 | `docs/pre/04_Prompt工程档案.md` |
| 测试与质量报告 | `docs/pre/05_测试与质量报告.md` |
| 运行部署与演示准备 | `docs/pre/06_运行部署与演示准备.md` |
| 个人答辩准备清单 | `docs/pre/07_个人答辩准备清单.md` |
| 答辩速备稿和演讲稿 | `docs/pre/08_C_HarryXu答辩速备稿.md`、`docs/pre/09_C_HarryXu现场演讲稿.md` |

## 11. AI 协作说明

本项目不是简单让 AI 直接生成代码，而是采用以下流程：

```text
AI 生成初稿 -> 团队审查业务规则 -> 人工补充异常流和边界 -> 编写/运行测试 -> 修复后合入
```

AI 主要参与：

- 需求规格、用户故事、访谈提纲和 Prompt 初稿；
- 架构方案比较、ADR 草稿和模块边界梳理；
- API、数据库、类图和 SOLID 检查清单；
- 代码骨架、测试点、编译错误和 Bug 定位辅助。

人工重点审查：

- 权限、安全、隐私字段和封禁逻辑；
- 订单状态机、并发接单、评分、信用分和额度分；
- 跨模块副作用，例如评价触发通知、低分触发仲裁；
- 是否有可验证的测试或手工验收步骤。

相关材料：

- `docs/P0/AI协作契约.md`
- `docs/P1/Prompt 日志/prompt.md`
- `docs/P4/交付物6-AI代码信任度实验报告/`
- `docs/P4/交付物7-AI调试对决实验报告/`
- `docs/pre/03_AI协作全景报告.md`
- `docs/pre/04_Prompt工程档案.md`

## 12. 环境变量

复制 `.env.example` 为 `.env` 后配置以下环境变量：

```env
DB_ROOT_PASSWORD=root123
DB_USERNAME=root
DB_PASSWORD=root123
DB_NAME=campushub
DB_PORT=3307
REDIS_PORT=6379
JWT_SECRET=campushub-dev-secret-key-change-in-production
```

生产或云服务器部署时必须更换 `JWT_SECRET` 和数据库密码。

## 13. 项目展示介绍

展示口径：

> CampusHub 是一个校园互助平台，学生既可以发布需求，也可以接单提供服务。我们实现了从注册登录、发布需求、接单、送达、确认完成、双向评价到信用和通知更新的完整闭环，并补充了实名认证、私信、仲裁、封禁申诉和管理员后台。工程上使用 Spring Boot + Vue 前后端分离，MySQL 和 Redis 由 Docker Compose 启动，仓库中提供自动化测试、GitLab CI、P0-P4 阶段文档和 AI 协作证据。P0-P4 是按软件工程过程重组后的目录，已经覆盖原 P0-P7 的全部要求。
