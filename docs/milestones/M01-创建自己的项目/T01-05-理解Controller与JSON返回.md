# T01-05 理解 Controller 与 JSON 返回

## 1. 任务基本信息

- 任务编号：`T01-05`
- 所属里程碑：`M01`
- 难度等级：入门
- 预计时间：30~45 分钟
- 前置任务：`T01-04`
- 新增能力：你能解释第一个接口的技术组成，不只是把它跑起来

## 2. 本任务最终效果

你能口头解释：

- 浏览器为什么能访问 `/hello`
- 为什么返回的是 JSON
- Spring Boot 如何找到你的 Controller

## 3. 开始前检查

确认 `GET /hello` 已能返回成功。

## 4. 本任务需要学习的知识

- `@SpringBootApplication` 会触发组件扫描
- `@RestController` 会让方法返回值进入响应体
- `@GetMapping` 绑定请求路径和方法

关键概念：

- 组件扫描
- Bean
- JSON 序列化

## 5. 本任务涉及的项目结构

仍然只涉及：

- 启动类
- `HelloController`

## 6. 分步骤施工说明

### 第1步：打开启动类

- 指导等级：【完成后可对照】

理解：

- 它是应用入口
- 它所在包及其子包会被优先扫描

### 第2步：打开 `HelloController`

- 指导等级：【完成后可对照】

你要能指出：

- 哪个注解让它成为 Controller
- 哪个注解定义了请求路径
- 哪个返回值最终变成 JSON

### 第3步：自己写 3 句解释

- 指导等级：【独立完成】

建议你自己写下：

1. 请求如何到达控制器
2. 方法为什么被调用
3. 返回值为什么变成 JSON

## 7. 代码指导等级

- 本任务不新增代码

## 8. 接口契约

沿用 `GET /hello`。

## 9. 数据库要求

不涉及。

## 10. 测试步骤

### 手动测试

- 再访问一次 `/hello`
- 对照代码解释接口过程

### 自动化测试

无新增

## 11. 错误排查表

| 错误现象 | 可能原因 | 检查位置 | 解决方向 |
|---|---|---|---|
| 只会运行，不会解释 | 只抄了代码 | 启动类和 Controller | 回到注解逐个理解 |
| 不理解扫描范围 | 包结构概念弱 | 启动类包路径 | 画出包树帮助理解 |

## 12. 当前任务完成标准

- [x] 能解释启动类作用
- [x] 能解释 `@RestController`
- [x] 能解释 `@GetMapping`
- [x] 能解释返回值如何变成 JSON

## 13. 当前任务不需要做什么

- 不新增接口
- 不改接口返回结构
- 不加测试框架新依赖

## 14. Git 提交要求

暂不提交。

## 15. Codex验收提示词

```text
请读取 docs/milestones/M01-创建自己的项目/T01-05-理解Controller与JSON返回.md。
只审查当前任务，不修改代码。
请检查我是否不仅能跑通 /hello，而且能正确解释启动类、@RestController、@GetMapping 和 JSON 返回过程。
输出“通过”或“不通过”。
```

## 16. 学习确认问题

1. 什么是组件扫描？
2. 为什么启动类通常放在根包最上层？
3. 如果把 Controller 放到扫描范围外，会发生什么？

## 17. 本次验收记录

- 验收结果：通过
- 验收日期：2026-08-01
- 验收项目：`D:\Coding\Code\reading-record-api`
- 已确认能结合 `ReadingRecordApiApplication` 与 `HelloController` 解释：启动类触发组件扫描、Controller 被扫描注册为 Bean、`@GetMapping("/hello")` 建立请求映射
- 已确认能说明浏览器访问 `/hello` 时，由 Tomcat 接收请求、Spring MVC 根据映射定位到 `hello()` 方法
- 已确认能说明 `@RestController` 表示返回值直接进入 HTTP 响应体，而不是走视图渲染流程
- 已确认能说明 `Map<String, String>` 最终由 `HttpMessageConverter` 序列化为 JSON 响应
- 本轮验收中，已纠正“`@Controller` 直接返回 HTML”“`@RestController` 是访问视图并返回 JSON”这两个常见误解
