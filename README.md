# 在线课程与教学论坛管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/52667) · [GitHub](https://github.com/ouyangxiaobai/course-forum-boot) · [Gitee](https://gitee.com/asdfasdasdfe/course-forum-boot)

前台提供课程浏览和教学讨论，后台维护分类、公告及授课信息。阅读时可从 KechengxinxiController 查看课程数据，再对照 ForumController 和 NewsController 理解互动与公告流程。此版与另一份网课资料共用 springboot38dw8 上下文，数据库独立。并行运行请修改 server.port 和对应前端请求地址。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 网课首页

![网课首页](docs/1.png)

### 后台登录

![后台登录](docs/2.png)

### 前台课程列表

![前台课程列表](docs/3.png)

### 课程管理

![课程管理](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 16 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE wkglxt CHARACTER SET utf8mb4;
USE wkglxt;
SOURCE schema.sql;
~~~

## 部署应用

修改 [数据源](src/main/resources/application.yml)，使用 JDK 8 和 Maven 启动 com.SpringbootSchemaApplication。上下文为 `/springboot38dw8`，默认端口 8080。前台页面从 [index.html](src/main/resources/front/front/index.html) 进入。在 [管理端](src/main/resources/admin/admin/package.json) 所在目录执行 `npm install` 和 `npm run serve`。核对前端请求前缀与后端上下文。 重置口令采用随机值，测试前请自行配置口令发放流程。

请勿将本机数据库口令提交到仓库。

## 功能检查

为测试课程设置分类并发布一条公告。用学生身份浏览分类、打开课程并发帖，再核对管理端的记录。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
