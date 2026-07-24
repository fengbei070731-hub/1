# T02-08 补充内存版 Student 测试

## 1. 任务基本信息

- 任务编号：`T02-08`
- 所属里程碑：`M02`
- 难度等级：入门
- 预计时间：60~90 分钟
- 前置任务：`T02-04`、`T02-05`、`T02-06`、`T02-07`
- 新增能力：内存版 Student 接口形成基本自动化回归测试

## 2. 本任务最终效果

你会拥有一个 StudentController 测试类，至少覆盖：

- 新增学生成功
- 按 ID 查询成功
- 列表查询成功
- 查询不存在学生返回 404

## 3. 开始前检查

```powershell
Set-Location D:\Coding\Code\reading-record-api
```

确保 Student 接口已可手动访问。

## 4. 本任务需要学习的知识

- 自动化测试的价值在于回归验证
- 现在先做 Controller 层行为测试，足够支撑当前阶段

关键概念：

- MockMvc
- 测试隔离
- 回归测试

## 5. 本任务涉及的项目结构

建议新增：

```text
src/test/java/.../controller/
└── StudentControllerTest.java
```

建议本任务开始前你已经有：

```text
src/main/java/.../controller/
└── StudentController.java

src/test/java/.../controller/
└── HelloControllerTest.java
```

新增文件说明：

- `StudentControllerTest.java`
  - 职责：验证 Student 接口是否符合当前 M02 要求
  - 为什么现在创建：把内存版 Student 的行为固定下来，避免后面接数据库时改坏
  - 被谁调用：JUnit 和 Maven 测试流程
  - 它会调用哪个类：通过 `MockMvc` 间接调用 `StudentController`

## 6. 分步骤施工说明

### 第1步：创建测试类

- 操作目的：为 Student 接口建立专门测试入口
- 在哪里操作：IDEA 中右键 `src/test/java/你的根包/controller -> New -> Java Class`
- 指导等级：【独立完成】

建议类名：

- `StudentControllerTest`

### 第2步：写新增成功测试

- 指导等级：【代码骨架】

测试类建议沿用 `HelloControllerTest` 的配置方式：

```java
@SpringBootTest
@AutoConfigureMockMvc
class StudentControllerTest {

    @Autowired
    private MockMvc mockMvc;
}
```

你需要验证：

- `POST /students`
- 状态码成功
- 响应中有 `id`
- `name` 等字段正确

请求 JSON 示例：

```json
{
  "name": "张小明",
  "grade": 3,
  "className": "三年级二班"
}
```

建议断言方向：

- `status().isOk()` 或如果你主动改成 201 就断言 `isCreated()`
- `jsonPath("$.id").exists()`
- `jsonPath("$.name").value("张小明")`
- `jsonPath("$.grade").value(3)`

### 第3步：写按 ID 查询成功测试

- 指导等级：【独立完成】

思路：

- 先在测试中创建学生
- 再查询其 ID

关键提醒：

- 不要假设永远是 ID = 1，除非你已经保证每个测试执行前内存状态会重置
- 更稳妥的做法是先从创建接口的响应里读取 `id`，再拼接到 `GET /students/{id}`

### 第4步：写列表查询测试

- 指导等级：【独立完成】

验证：

- `GET /students`
- 返回数组

建议断言：

- `status().isOk()`
- `jsonPath("$").isArray()`
- `jsonPath("$[0].id").exists()` 或先创建数据后断言数组长度不为 0

### 第5步：写不存在 ID 返回 404 的测试

- 指导等级：【独立完成】

建议请求：

- `GET /students/999999`

建议断言：

- `status().isNotFound()`

### 第6步：运行测试

```powershell
.\mvnw.cmd test
```

正确时应看到：

- `BUILD SUCCESS`

错误时优先检查：

- Student 接口路径和测试中的路径是否一致
- 测试之间是否共用脏数据
- 404 场景是否真的返回了 `ResponseEntity.notFound()`

## 7. 代码指导等级

- 测试目标：【独立完成】
- 测试骨架：【代码骨架】

## 8. 接口契约

测试的接口：

- `POST /students`
- `GET /students/{id}`
- `GET /students`

## 9. 数据库要求

本任务不涉及数据库。

## 10. 测试步骤

### 手动测试

- 按顺序手动调用 3 个接口

### 自动化测试

至少需要这些测试用例：

- `shouldCreateStudent`
- `shouldGetStudentById`
- `shouldListStudents`
- `shouldReturn404WhenStudentNotFound`

测试隔离建议：

- 如果你发现测试顺序影响结果，优先考虑在每个测试开始前重新创建 Spring 上下文，或者给内存存储增加测试用重置方式
- 当前阶段不要为了“测过”而把断言写得很松

## 11. 错误排查表

| 错误现象 | 可能原因 | 检查位置 | 解决方向 |
|---|---|---|---|
| 测试彼此影响 | 共享内存数据未隔离 | 测试类 | 每个测试前重置状态或使用新上下文 |
| 404 用例失败 | 控制器仍返回 200 | `StudentController` | 回到 T02-07 |
| POST 测试失败 | JSON 请求体结构不对 | 测试 JSON | 对齐字段名 |

## 12. 当前任务完成标准

- [ ] 已创建 `StudentControllerTest`
- [ ] 至少 4 个关键用例通过
- [ ] `.\mvnw.cmd test` 通过
- [ ] 覆盖新增、按 ID、列表、404 四类场景
- [ ] 没有提前加入数据库测试

## 13. 当前任务不需要做什么

- 不测数据库
- 不写 Service 单元测试
- 不加 Mockito 复杂 Mock

## 14. Git 提交要求

提交前执行：

```powershell
.\mvnw.cmd test
git status
```

建议提交信息：

```text
feat: add in-memory student api and tests
```

## 15. Codex验收提示词

```text
请读取 docs/milestones/M02-内存版Student/T02-08-补充内存版Student测试.md。
只审查当前任务，不修改代码。
请运行当前相关测试，检查 StudentControllerTest 是否覆盖新增、按 ID 查询、列表查询和不存在返回 404 四类场景，并检查我是否提前引入了数据库或复杂分层。
输出“通过”或“不通过”。
```

## 16. 学习确认问题

1. 为什么当前阶段优先做 Controller 测试？
2. 为什么“不存在返回 404”也要写自动化测试？
3. 为什么测试之间需要尽量避免互相影响？
