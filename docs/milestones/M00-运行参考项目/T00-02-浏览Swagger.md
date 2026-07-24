# T00-02 浏览 Swagger 与主接口

## 1. 任务基本信息

- 任务编号：`T00-02`
- 所属里程碑：`M00`
- 难度等级：入门
- 预计时间：30~45 分钟
- 前置任务：`T00-01`
- 新增能力：你能通过 Swagger UI 观察接口并发起调用

## 2. 本任务最终效果

你能在 Swagger UI 中看到参考项目的主要接口分组，并成功调用至少 2 个接口，例如：

- `GET /api/pettypes`
- `GET /api/owners/{ownerId}`

## 3. 开始前检查

```powershell
Invoke-RestMethod http://localhost:9966/petclinic/actuator/health
```

应看到 `UP`。

## 4. 本任务需要学习的知识

- Swagger UI 是接口文档和调试工具
- REST API 不一定有网页界面，但应该有接口文档
- 参考项目的 OpenAPI 源文件在 `src/main/resources/openapi.yml`

关键概念：

- OpenAPI
- Swagger UI
- 请求方法
- 路径参数

## 5. 本任务涉及的项目结构

- `src/main/resources/openapi.yml`：接口定义来源
- `src/main/java/.../rest/controller/`：控制器实现位置

## 6. 分步骤施工说明

### 第1步：打开 Swagger UI

- 指导等级：【独立完成】
- 地址：`http://localhost:9966/petclinic/swagger-ui/index.html`

正确结果：看到接口分组，如 `owners`、`pets`、`vets`、`pettypes`。

### 第2步：查看接口分组

- 指导等级：【完成后可对照】

观察：

- `owners`
- `pets`
- `pettypes`
- `visits`
- `vets`

验证：你能说出这是一个纯后端 REST 项目。

### 第3步：调用 `GET /api/pettypes`

- 指导等级：【独立完成】

预期：

- 状态码：`200`
- 响应体：数组

### 第4步：调用 `GET /api/owners/1`

- 指导等级：【独立完成】

预期：

- 状态码：`200`
- 返回一个 owner JSON

### 第5步：调用一个不存在的资源

- 指导等级：【独立完成】

示例：

- `GET /api/owners/999999`

预期：

- 状态码：`404`

## 7. 代码指导等级

- 本任务不写代码
- 重点是读接口文档和观察响应

## 8. 接口契约

### `GET /api/pettypes`

- 成功状态码：`200`
- 成功响应：JSON 数组

### `GET /api/owners/1`

- 成功状态码：`200`
- 成功响应：包含 `id`、`firstName`、`lastName` 等字段

### `GET /api/owners/999999`

- 失败状态码：`404`

## 9. 数据库要求

本任务不要求直接操作数据库。

## 10. 测试步骤

### 手动测试

- 直接在 Swagger UI 点 `Try it out`

### 自动化测试

本任务不新增测试。

## 11. 错误排查表

| 错误现象 | 可能原因 | 检查位置 | 解决方向 |
|---|---|---|---|
| Swagger 页面打不开 | 应用未启动 | 健康检查接口 | 回到 T00-01 |
| 接口调用 500 | 应用状态异常 | 控制台日志 | 重新启动并观察日志 |
| 接口调用 404 | 地址或 context-path 写错 | 浏览器地址栏 | 检查 `/petclinic` 前缀 |

## 12. 当前任务完成标准

- [ ] 已打开 Swagger UI
- [ ] 成功调用 `GET /api/pettypes`
- [ ] 成功调用 `GET /api/owners/1`
- [ ] 看过一个 `404` 示例
- [ ] 能说出 Swagger 解决的问题

## 13. 当前任务不需要做什么

- 不修改 OpenAPI 文件
- 不研究生成代码
- 不切换数据库

## 14. Git 提交要求

不要求提交。

## 15. Codex验收提示词

```text
请读取 docs/milestones/M00-运行参考项目/T00-02-浏览Swagger.md。
只审查当前任务，不修改代码。
请确认我是否真正打开 Swagger UI，并通过实际接口验证我至少调用了 pettypes 和 owners 两类接口。
输出“通过”或“不通过”。
```

## 16. 学习确认问题

1. Swagger UI 和普通网页前端有什么区别？
2. `GET /api/owners/1` 中的 `1` 属于什么参数？
3. 为什么纯后端项目也需要接口文档？
