# T02-02 创建 Student 基础类

## 1. 任务基本信息

- 任务编号：`T02-02`
- 所属里程碑：`M02`
- 难度等级：入门
- 预计时间：30~45 分钟
- 前置任务：`T02-01`
- 新增能力：项目中出现第一个业务对象 Student

## 2. 本任务最终效果

你会创建一个最简单的 Student 类，用来承载内存版接口的数据。

## 3. 开始前检查

```powershell
Set-Location D:\Coding\Code\reading-record-api
.\mvnw.cmd test
```

## 4. 本任务需要学习的知识

- 业务对象类用于描述当前业务数据
- 当前阶段先把它当成简单 Java 类，不急着引入数据库注解

关键概念：

- Java 类
- 字段
- getter/setter

## 5. 本任务涉及的项目结构

建议新增：

```text
src/main/java/.../
└── student/
    └── Student.java
```

文件职责：

- `Student.java`
  - 职责：表示一个学生数据对象
  - 为什么现在创建：后续接口需要有返回和存储的数据结构
  - 被谁调用：后续 StudentController 使用

## 6. 分步骤施工说明

### 第1步：创建 `student` 包

- 指导等级：【独立完成】

### 第2步：创建 `Student.java`

- 指导等级：【代码骨架】

建议字段：

```java
private Long id;
private String name;
private Integer grade;
private String className;
```

你需要自己补齐：

- 无参构造
- getter/setter
- `toString` 可选

现在不要加：

- JPA 注解
- Lombok
- 校验注解

### 第3步：编译验证

- 指导等级：【允许完整代码】

```powershell
.\mvnw.cmd test
```

## 7. 代码指导等级

- 类结构：【代码骨架】
- 核心逻辑：【独立完成】

## 8. 接口契约

本任务暂不对外开放 Student 接口。

## 9. 数据库要求

当前不涉及数据库实体映射。

## 10. 测试步骤

### 手动测试

- 检查 `Student.java` 是否能被正常编译

### 自动化测试

- 运行 `.\mvnw.cmd test`

## 11. 错误排查表

| 错误现象 | 可能原因 | 检查位置 | 解决方向 |
|---|---|---|---|
| 编译失败 | getter/setter 或类结构写错 | `Student.java` | 逐项检查字段和方法 |
| 包路径错误 | 放错目录 | Project 面板 | 确保在主源码目录 |

## 12. 当前任务完成标准

- [ ] 创建了 `Student.java`
- [ ] 包路径清晰
- [ ] 字段包含 `id/name/grade/className`
- [ ] 项目可编译
- [ ] 没有加入 JPA、Lombok、DTO 等后续内容

## 13. 当前任务不需要做什么

- 不写 Controller
- 不写集合存储
- 不写数据库注解

## 14. Git 提交要求

建议和 `T02-03` 一起提交。

## 15. Codex验收提示词

```text
请读取 docs/milestones/M02-内存版Student/T02-02-创建Student基础类.md。
只审查当前任务，不修改代码。
请检查 Student.java 的字段、包路径和当前阶段边界是否符合要求，并确认项目能正常编译。
输出“通过”或“不通过”。
```

## 16. 学习确认问题

1. 为什么此时 Student 先不加数据库注解？
2. 为什么不直接把 Student 做成完整数据库实体？
3. 业务对象类在当前阶段解决了什么问题？
