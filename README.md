<p align="center">
  <img src="juxiang-picture-frontend/src/assets/logo.png" alt="聚像智能图库 Logo" width="88" />
</p>

<h1 align="center">聚像智能图库（Juxiang Picture）</h1>

<p align="center">
  基于 Spring Boot + Redis + Caffeine + 腾讯云 COS + 阿里云百炼 AI + Sa-Token + WebSocket + Vue 3 构建的智能协同云图库平台
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring%20Boot-2.7.6-0F766E?style=flat-square" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Vue-3.5-42B883?style=flat-square" alt="Vue 3" />
  <img src="https://img.shields.io/badge/MyBatis--Plus-3.5.9-0F766E?style=flat-square" alt="MyBatis Plus" />
  <img src="https://img.shields.io/badge/Sa--Token-1.39.0-14B8A6?style=flat-square" alt="Sa-Token" />
  <img src="https://img.shields.io/badge/Redis%20%2B%20Caffeine-Multi--Level%20Cache-0F766E?style=flat-square" alt="Multi-Level Cache" />
  <img src="https://img.shields.io/badge/WebSocket-Disruptor-14B8A6?style=flat-square" alt="WebSocket Disruptor" />
</p>

---

## 一、项目简介

**聚像智能图库**是一款面向个人创作者与企业团队的智能协同云图库平台，围绕**公共图库**、**私有空间**与**团队共享空间**三大核心业务场景构建：

- **公共图库**：支持图片公开浏览、关键词 / 分类 / 标签多维检索、以图搜图与按主色调检索；管理员可进行图片审核、批量抓取入库与全站资源管理。
- **私有空间**：个人用户可开通独立云空间，支持容量与数量配额校验、图片批量编辑、空间使用情况多维统计分析（ECharts 可视化）以及 AI 智能扩图。
- **团队共享空间**：支持创建团队空间与成员邀请，基于 **Sa-Token** 实现细粒度 RBAC 权限隔离（管理员 / 编辑者 / 浏览者），并通过 **WebSocket + Disruptor** 实现多人实时协同编辑图片。

---

## 二、系统架构

```mermaid
flowchart TB
    Client["Vue 3 + TypeScript + Ant Design Vue 前端"]
    Client -->|HTTP REST / Cookie| API["Spring Boot 后端服务 (:8123/api)"]
    Client -->|WebSocket /ws/picture/edit| WS["WebSocket 协同编辑引擎"]

    subgraph AuthAndCache["鉴权与多级缓存"]
        Session["Spring Session + Redis 分布式登录态"]
        SaToken["Sa-Token 空间级 RBAC 鉴权"]
        LocalCache["Caffeine 本地缓存"]
        RedisCache["Redis 分布式缓存"]
    end

    subgraph CoreModules["核心业务与扩展"]
        Upload["模板方法图片上传链路"]
        Disruptor["LMAX Disruptor 无锁事件队列"]
        AI["阿里云百炼 AI 扩图异步任务"]
        Sharding["ShardingSphere 动态分表扩展"]
    end

    API --> AuthAndCache
    API --> CoreModules
    WS --> Disruptor
    Upload --> COS["腾讯云 COS + 数据万象"]
    API --> MySQL["MySQL 8.0 (juxiang_picture)"]
    AuthAndCache --> Redis["Redis 7"]
```

---

## 三、核心功能与技术亮点

| 模块 | 实现方案与核心类 | 解决的问题 |
| --- | --- | --- |
| **分布式登录态** | Spring Session + Redis（`UserServiceImpl`） | 实现跨实例会话共享，统一 30 天登录态过期策略与加盐摘要校验 |
| **多级权限控制** | 自定义 `@AuthCheck` AOP + Sa-Token `@SaSpaceCheckPermission`（`StpInterfaceImpl`、`SpaceUserAuthManager`） | 同时满足系统角色鉴权与私有/团队空间细粒度 RBAC 权限控制 |
| **多级缓存优化** | Caffeine 本地缓存 + Redis 分布式缓存（`PictureController`） | 加速公共图库热点分页查询，结合随机过期时间降低缓存雪崩风险 |
| **图片上传重构** | 模板方法模式（`PictureUploadTemplate`、`FilePictureUpload`、`UrlPictureUpload`）+ 腾讯云 COS & 数据万象 | 统一本地文件与 URL 上传校验流程，自动完成 WebP 压缩、缩略图生成及主色调提取 |
| **多维检索与分析** | MyBatis Plus 动态查询 + 颜色欧氏距离相似度（`ColorSimilarUtils`）+ 以图搜图 + `SpaceAnalyzeService` | 支持按色调、相似图检索及空间容量、分类、标签、上传趋势等可视化分析 |
| **实时协同编辑** | WebSocket + LMAX Disruptor（`WsHandshakeInterceptor`、`PictureEditHandler`、`PictureEditEventDisruptorConfig`） | 通过编辑锁防止多人并发编辑冲突，使用环形队列异步解耦广播事件提升吞吐量 |
| **AI 智能扩图** | 阿里云百炼大模型接口封装（`AliYunAiApi`） | 采用“创建异步任务 + 轮询查询状态”模式处理耗时 AI 绘图并统一错误码 |
| **分表扩展能力** | ShardingSphere 动态分表管理（`DynamicShardingManager`、`PictureShardingAlgorithm`） | 预留旗舰版团队空间按 `spaceId` 水平分表的扩展设计 |

---

## 四、技术栈

- **后端**：Spring Boot 2.7.6、MyBatis Plus 3.5.9、MySQL 8.0、Redis 7、Spring Session、Caffeine、Sa-Token 1.39、WebSocket、LMAX Disruptor、ShardingSphere 5.2、腾讯云 COS SDK、Hutool、Jsoup、Knife4j
- **前端**：Vue 3.5、TypeScript 5.6、Vite 6、Ant Design Vue 4、Pinia、Vue Router、Axios、ECharts、Vue Cropper、Vue3 Colorpicker

---

## 五、项目目录结构

```text
yuntuku/
├── README.md                                  # 项目说明文档
├── .gitignore                                 # Git 忽略规则（自动过滤敏感密钥与构建产物）
├── juxiang-picture-backend/                   # Spring Boot 后端工程
│   ├── pom.xml
│   ├── sql/create_table.sql                   # 数据库建表脚本（juxiang_picture）
│   └── src/main/
│       ├── java/com/sean/juxiang/
│       │   ├── annotation/ & aop/             # 自定义鉴权注解与切面
│       │   ├── api/                           # 阿里云百炼 AI 扩图与以图搜图外部接口封装
│       │   ├── common/ & exception/           # 统一响应封装与全局异常处理
│       │   ├── config/                        # CORS、COS、MyBatis Plus、请求体 UTF-8 包装器
│       │   ├── controller/                    # 用户、图片、空间、空间成员、空间分析接口
│       │   ├── manager/                       # auth 权限 / upload 模板 / websocket 协同 / sharding 分表
│       │   ├── mapper/ & model/ & service/    # 数据访问层、实体/DTO/VO 与核心业务层
│       │   └── utils/                         # 颜色转换与相似度计算工具
│       └── resources/
│           ├── application.yml                # 基础配置
│           ├── application-local.yml.example  # 本地敏感配置模板
│           ├── biz/                           # 空间角色权限配置与会员兑换码
│           └── mapper/                        # MyBatis XML 映射文件
└── juxiang-picture-frontend/                  # Vue 3 前端工程
    ├── index.html
    ├── package.json
    ├── public/favicon.ico                     # 站点图标
    └── src/
        ├── api/                               # 后端接口请求与 TypeScript 类型定义
        ├── assets/                            # 品牌 Logo 与全局主题变量（theme.css）
        ├── components/                        # 全局导航、侧栏、图片卡片、裁切、AI 扩图、分析图表等组件
        ├── layouts/BasicLayout.vue            # 吸顶毛玻璃顶栏 + 侧栏响应式布局框架
        ├── pages/                             # 首页、空间详情、图片详情、空间分析、登录注册与后台管理
        ├── router/ & stores/ & utils/         # 路由配置、Pinia 状态管理与 WebSocket 客户端
        └── access.ts                          # 全局路由权限守卫
```

---

## 六、数据库设计概览

执行 [create_table.sql](juxiang-picture-backend/sql/create_table.sql) 将自动初始化 `juxiang_picture` 数据库及 4 张核心表：

| 表名 | 说明 | 关键设计 |
| --- | --- | --- |
| `user` | 用户表 | 账号唯一索引、角色权限（`user` / `admin`）、逻辑删除、会员兑换扩展字段 |
| `picture` | 图片表 | 原图与缩略图 URL、尺寸/格式/宽高比/主色调、审核状态字段、`spaceId` 归属隔离及多维检索索引 |
| `space` | 空间表 | 区分私有空间（`0`）与团队空间（`1`）、空间级别配额（`maxSize` / `maxCount`）与实时用量统计 |
| `space_user` | 空间成员关联表 | `(spaceId, userId)` 联合唯一索引，支持 `viewer` / `editor` / `admin` 空间级角色 |

---

## 七、快速启动指南

### 1. 环境要求

- JDK 8 或 JDK 17、Maven 3.8+
- MySQL 8.0+、Redis 7（支持本地安装或 Docker Desktop 运行）
- Node.js 18+

### 2. 初始化数据库

创建数据库 `juxiang_picture`（字符集 `utf8mb4`，排序规则 `utf8mb4_unicode_ci`），并执行建表脚本：

```text
juxiang-picture-backend/sql/create_table.sql
```

### 3. 配置后端本地环境

复制模板文件 `juxiang-picture-backend/src/main/resources/application-local.yml.example` 并重命名为 `application-local.yml`（已被 `.gitignore` 忽略，不会提交到 Git），按本机环境填写：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/juxiang_picture
    username: root
    password: your_mysql_password
  redis:
    host: 127.0.0.1
    port: 6379
    password: "" # 若 Redis 未设密码则保持为空
    database: 0

cos:
  client:
    host: https://your-bucket.cos.ap-shanghai.myqcloud.com
    secretId: your_secret_id
    secretKey: your_secret_key
    region: ap-shanghai
    bucket: your-bucket-name

aliYunAi:
  apiKey: your_aliyun_dashscope_api_key
```

### 4. 启动后端服务

```bash
cd juxiang-picture-backend
mvn spring-boot:run
```

- 服务地址：`http://localhost:8123/api`
- 接口文档（Knife4j）：`http://localhost:8123/api/doc.html`
- 健康检查：`http://localhost:8123/api/health`

### 5. 启动前端工程

```bash
cd juxiang-picture-frontend
npm install
npm run dev
```

- 默认访问地址：`http://localhost:5173`
- **管理员初始化**：在页面注册首个账号后，将 `juxiang_picture.user` 表中对应记录的 `userRole` 字段改为 `admin` 即可解锁审核与后台管理菜单。
