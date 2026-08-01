# T01-01 使用 IDEA 创建项目

## 1. 任务基本信息

- 任务编号：`T01-01`
- 任务名称：使用 IDEA 创建 Spring Boot 项目
- 所属里程碑：`M01-创建自己的项目`
- 难度等级：入门
- 预计时间：45~60 分钟
- 前置任务：无
- 本任务完成后项目将新增什么能力：你会得到自己的 `reading-record-api` 最小项目骨架

## 2. 本任务最终效果

你将用 IntelliJ IDEA 从零创建一个新的 Spring Boot 项目。完成后你会看到：

- 一个独立于参考项目的新目录
- 项目名为 `reading-record-api`
- 已生成 `pom.xml`
- 已生成启动类
- 已生成基础目录 `src/main/java`、`src/main/resources`、`src/test/java`

完成效果示例：

- IDEA 左侧 Project 面板出现 `reading-record-api`
- 包路径类似 `com.example.readingrecordapi` 或你自己选定的包名

## 3. 开始前检查

```powershell
java -version
Get-ChildItem D:\Coding\Code
```

开始前确认：

- JDK 17 可用
- 你准备把新项目创建到 `D:\Coding\Code\reading-record-api`
- 参考项目目录不作为新项目目录

## 4. 本任务需要学习的知识

- `Group` 类似 Java 包组织的顶层归属
- `Artifact` 通常决定项目名和 jar 名
- 包名决定启动类和代码目录的默认路径
- Spring Boot 初始化器会帮你生成最小可运行工程

关键概念：

- Group
- Artifact
- Package
- JDK
- Dependency

## 5. 本任务涉及的项目结构

完成前：你的学习项目目录还不存在。  
完成后，至少应有：

```text
reading-record-api/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
│       └── java/
└── .gitignore
```

新增文件职责：

- `pom.xml`：管理依赖、插件和构建
- 启动类：项目入口
- `src/main/resources/application.properties`：配置文件
- 测试类：后续自动化测试入口

## 6. 分步骤施工说明

### 第1步：在 IDEA 中新建项目

- 操作目的：创建独立学习项目
- 在哪里操作：IDEA 欢迎页或 `File -> New -> Project`
- 指导等级：【允许完整代码】

如果你当前已经打开了参考项目，请按下面路径操作：

1. 点击 IDEA 顶部菜单 `File -> New -> Project`
2. 左侧选择 `Spring Initializr`
3. 如果右侧有 `Project SDK` 下拉框，明确选 `17`
4. 点击 `Next`

建议选择：

- 左侧类型：`Spring Initializr`
- JDK：`17`
- Language：`Java`
- Build system：`Maven`

正确时应看到：

- 页面上能继续填写 Group、Artifact 等字段

错误时优先检查：

- IDEA 是否安装完整 Java 开发支持
- 当前 IDEA 是否能识别本机 JDK 17

### 第2步：填写项目元信息

- 操作目的：生成正确的 Maven 坐标和包名
- 在哪里操作：IDEA New Project 向导
- 指导等级：【独立完成】

建议值：

- Name：`reading-record-api`
- Group：`com.example`
- Artifact：`reading-record-api`
- Package name：`com.example.readingrecordapi`
- Packaging：`Jar`
- Java：`17`

填写完成后立即自查：

- `Name` 会决定项目目录名
- `Artifact` 会进入 `pom.xml`
- `Package name` 会决定启动类默认包路径

正确时应看到：

- 预览路径类似 `com.example.readingrecordapi`

错误时优先检查：

- 不要把包名写成带横杠的 `reading-record-api`
- 包名里不要出现空格或中文

### 第3步：选择依赖

- 操作目的：先生成最小 Web 项目
- 在哪里操作：IDEA 依赖选择页
- 指导等级：【独立完成】

操作顺序建议：

1. 在搜索框中输入 `web`
2. 只勾选 `Spring Web`
3. `Spring Boot DevTools` 可以不选；如果你想体验热重载再选
4. 检查右侧已选依赖列表，确认没有额外依赖

本任务只选最少依赖：

- `Spring Web`
- `Spring Boot DevTools` 可选

现在不要选：

- JPA
- Validation
- MySQL Driver
- Docker Compose
- Security

正确时应看到：

- 已选依赖列表里只有极少数依赖

错误时优先检查：

- 不要因为“以后会用到”就提前勾选一堆依赖

### 第4步：选择项目目录并创建

- 操作目的：避免把学习项目建到参考项目里
- 在哪里操作：IDEA 目录选择
- 指导等级：【独立完成】

建议目录：

- `D:\Coding\Code\reading-record-api`

操作时重点确认：

1. 目录不是 `D:\Coding\Code\spring-petclinic-rest`
2. 目录不是参考项目的子目录
3. 如果 IDEA 自动在最后追加了项目名，最终路径仍应落在 `D:\Coding\Code\` 下

### 第5步：等待 IDEA 导入完成

- 操作目的：让 Maven 下载依赖并建立索引
- 指导等级：【独立完成】

验证：

- 右下角不再显示 Maven 导入进行中
- 没有红色大量报错

补充检查：

- 左侧 Project 面板能看到 `pom.xml`
- `src/main/java` 下有启动类
- `src/test/java` 下有初始化测试类

## 7. 代码指导等级

- 项目元信息选择：【独立完成】
- 依赖选择：【独立完成】
- 本任务不写业务代码

## 8. 接口契约

本任务还不涉及自定义接口。

## 9. 数据库要求

本任务不接数据库。

## 10. 测试步骤

### 手动测试

- 检查项目结构是否生成完整

### 自动化测试

- 先不写新测试
- 只确认初始化项目自带测试类存在
- 如果 IDEA 已自动完成导入，也可以先不运行任何命令，下一任务再验证构建

## 11. 错误排查表

| 错误现象 | 可能原因 | 检查位置 | 解决方向 |
|---|---|---|---|
| 没有 `Spring Initializr` 选项 | IDEA 版本或插件问题 | IDEA 新建项目页 | 更新 IDEA 或改用浏览器生成 |
| 项目导入后全红 | Maven 依赖没下载完 | Maven 工具窗口 | 等待导入或重新加载 |
| 包名层级异常 | Group/Package 填错 | 启动类路径 | 删除重建，别硬改一堆路径 |
| 项目建到了参考项目内部 | 目录选择错误 | 文件系统位置 | 立刻删除错误目录后重建 |

## 12. 当前任务完成标准

- [x] 创建了独立项目 `reading-record-api`
- [x] 项目不在参考项目目录内
- [x] 已使用 JDK 17
- [x] 已选最小依赖 `Spring Web`
- [x] 能看到 `pom.xml` 和启动类
- [x] 没有提前添加数据库相关依赖

## 13. 当前任务不需要做什么

- 暂不接 MySQL
- 暂不加 JPA
- 暂不加 Swagger
- 暂不写 Student 业务代码

## 14. Git 提交要求

本任务先不提交。等 `M01` 至少跑通并有第一个接口后再提交更合理。

## 15. Codex验收提示词

```text
请读取 docs/milestones/M01-创建自己的项目/T01-01-使用IDEA创建项目.md。
只审查当前任务，不修改代码。
请检查我的 reading-record-api 是否是独立 Spring Boot 项目，确认项目目录、JDK、依赖选择和基础结构是否符合任务要求，并检查我是否提前加入了后续任务内容。
输出“通过”或“不通过”。
```

## 16. 学习确认问题

1. `Group` 和 `Artifact` 分别影响什么？
2. 为什么一开始只选 `Spring Web`？
3. 为什么不应该把学习项目创建在参考项目目录里？

## 17. 本次验收记录

- 验收结果：通过
- 独立项目目录：`D:\Coding\Code\reading-record-api`
- 已确认项目不在参考项目 `D:\Coding\Code\spring-petclinic-rest` 目录内，也不是其子目录
- 已确认创建时使用 `JDK 17`
- 已确认构建方式为 `Maven`，打包方式为 `Jar`
- 已确认当前只选择最小依赖 `Spring Web`，未提前加入 `JPA`、`MySQL Driver`、`Validation`、`Security` 等后续依赖
- 已确认基础结构完整：`pom.xml`、启动类 `ReadingRecordApiApplication`、`src/main/java`、`src/main/resources`、`src/test/java`、初始化测试类 `ReadingRecordApiApplicationTests`
- 本次学习补充理解：
  - `pom.xml` 是 Maven 项目的依赖清单和构建说明书，负责定义项目身份、依赖、构建和打包方式
  - `Maven` 表示项目使用 Maven 管理依赖与构建流程
  - `Jar` 表示项目后续默认产出可运行的 jar 包
  - 当前阶段只保留最小骨架，有助于先跑通项目创建、结构确认和后续单步学习，避免把数据库、权限、安全等复杂度提前引入
