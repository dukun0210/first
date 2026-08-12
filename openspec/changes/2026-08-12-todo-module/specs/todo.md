# Todo 待办清单模块规格

## 1. 模块边界

### 包含

- Todo CRUD（创建、查询、更新、删除）
- 按完成状态过滤：all / active / completed
- 固定按 createdAt 降序排序
- title 校验：最少 10 字符，最多 200 字符
- priority 三档：HIGH / MEDIUM / LOW
- dueDate 截止日期（可选，允许过去日期）
- tags 多标签（可选，最多 10 个，每个最长 50 字符）
- note 备注（可选，最多 500 字符）
- 前端 React UI：列表、新增、编辑、删除、勾选完成、过滤切换

### 不包含

- 用户认证 / 多用户隔离
- 协作 / 分享
- 分页
- 拖拽排序
- 文件附件
- API 限流（单用户本地场景不做）
- ID 混淆（使用自增 Long，接受可枚举风险）
- 幂等控制（不做重复提交防护）

### 设计决策

| 决策点 | 规则 | 理由 |
|---|---|---|
| 更新方式 | PUT 全量替换，所有必填字段必须传递 | 简化实现，避免 PATCH 合并逻辑 |
| 重复标题 | 允许，无唯一约束 | 用户可能有多条相似待办 |
| dueDate 过去日期 | 允许 | 支持补录历史待办 |
| 并发更新 | 无乐观锁，后写覆盖先写 | 单用户场景冲突概率极低 |
| tags: null vs [] | PUT 全量替换下，null 和 [] 均表示清空标签 | 语义统一，无歧义 |
| status 过滤无效值 | 忽略无效参数，按 all 处理 | 容错优先 |

---

## 2. 核心场景

### 正常路径

**创建 Todo**
- WHEN 用户提交 title="完成项目报告编写"（10-200字符）+ priority=HIGH + dueDate + tags
- THEN 返回 201，body 包含完整 Todo 对象（含 id、createdAt、updatedAt）
- AND completed 默认为 false

**查询单条**
- WHEN 用户请求 GET /api/todos/1（id 存在）
- THEN 返回 200，data 为该 Todo 完整对象

**查询列表（全部）**
- WHEN 用户请求 GET /api/todos
- THEN 返回 200，data 为数组，按 createdAt 降序
- AND 每条包含所有字段

**查询列表（过滤）**
- WHEN 用户请求 GET /api/todos?status=active
- THEN 返回 200，data 仅包含 completed=false 的条目

**查询列表（无效过滤值）**
- WHEN 用户请求 GET /api/todos?status=invalid
- THEN 返回 200，忽略无效 status 参数，等同于 status=all

**更新 Todo（全量替换）**
- WHEN 用户 PUT /api/todos/1，body 含所有必填字段（title, completed, priority）
- THEN 返回 200，data 为更新后的完整对象
- AND updatedAt 自动更新
- AND tags 传 null 或 [] 均表示清空标签（PUT 全量替换语义）

**删除 Todo**
- WHEN 用户 DELETE /api/todos/1
- THEN 返回 200，message="success"
- AND 再次 GET /api/todos/1 返回 404

### 异常路径

**title 过短**
- WHEN 用户提交 title="短标题"（<10字符）
- THEN 返回 400
- AND message 包含校验错误描述（如 "title: size must be between 10 and 200"）

**title 过长**
- WHEN 用户提交 title 超过 200 字符
- THEN 返回 400
- AND message 包含长度校验错误

**title 为空**
- WHEN 用户提交 title="" 或 title=null
- THEN 返回 400
- AND message 包含 "title" 字段校验错误

**note 超长**
- WHEN 用户提交 note 超过 500 字符
- THEN 返回 400
- AND message 包含 note 长度校验错误

**tags 超过数量限制**
- WHEN 用户提交 tags 数组包含 11+ 个元素
- THEN 返回 400
- AND message 包含 tags 数量校验错误

**tags 单项超长**
- WHEN 用户提交某个 tag 超过 50 字符
- THEN 返回 400
- AND message 包含 tag 长度校验错误

**dueDate 格式错误**
- WHEN 用户提交 dueDate="abc" 或 "2026/08/12"
- THEN 返回 400
- AND message 包含日期格式解析错误

**更新不存在的 id**
- WHEN 用户 PUT /api/todos/999
- THEN 返回 404
- AND message="Todo not found with id: 999"

**删除不存在的 id**
- WHEN 用户 DELETE /api/todos/999
- THEN 返回 404
- AND message="Todo not found with id: 999"

**查询不存在的 id**
- WHEN 用户 GET /api/todos/999
- THEN 返回 404
- AND message="Todo not found with id: 999"

**id 为 0 或负数**
- WHEN 用户 GET /api/todos/0 或 /api/todos/-1
- THEN 返回 404
- AND message="Todo not found with id: 0"

**无效 priority 值**
- WHEN 用户提交 priority="INVALID"
- THEN 返回 400
- AND message 包含参数类型转换错误描述

**更新缺少必填字段**
- WHEN 用户 PUT /api/todos/1，body 缺少 completed 或 priority
- THEN 返回 400
- AND message 包含对应字段的校验错误

**请求体格式错误**
- WHEN 用户提交非法 JSON
- THEN 返回 400
- AND message 描述解析失败原因

**并发更新同一 id**
- WHEN 两个 PUT 请求几乎同时到达 /api/todos/1
- THEN 两者均返回 200
- AND 最终数据为后到达请求的内容（后写覆盖）

**重复提交创建**
- WHEN 用户快速双击创建按钮，发送两次相同内容
- THEN 创建两条相同的 Todo
- AND 各自拥有不同 id（不做幂等去重）

---

## 3. 数据结构

### Todo 实体

| 字段 | 类型 | 约束 | 索引 | 说明 |
|---|---|---|---|---|
| id | Long | 自动生成 | PK | 主键，自增 |
| title | String | @NotBlank, @Size(min=10, max=200) | — | 标题 |
| completed | Boolean | 默认 false, NOT NULL | idx_completed | 完成状态 |
| priority | Enum(Priority) | @NotNull, @Enumerated(STRING) | — | HIGH / MEDIUM / LOW |
| dueDate | LocalDate | 可选 | — | 截止日期，允许过去日期 |
| tags | List\<String\> | 可选，@ElementCollection，最多10项，每项≤50字符 | — | 标签列表 |
| note | String | 可选，@Size(max=500) | — | 备注 |
| createdAt | Instant | @CreatedDate, NOT NULL | idx_created_at_desc | 创建时间 |
| updatedAt | Instant | @LastModifiedDate, NOT NULL | — | 更新时间 |

**索引定义**：
- `idx_completed`: (completed) — 支持按状态过滤
- `idx_created_at_desc`: (createdAt DESC) — 支持默认排序

### TodoCreateRequest（POST 请求体）

| 字段 | 类型 | 必填 | 校验 |
|---|---|---|---|
| title | String | 是 | @NotBlank, @Size(min=10, max=200) |
| priority | Priority | 是 | @NotNull |
| dueDate | String(ISO) | 否 | yyyy-MM-dd 格式，格式错误返回 400 |
| tags | List\<String\> | 否 | @Size(max=10)，每项 @NotBlank @Size(max=50) |
| note | String | 否 | @Size(max=500) |

### TodoUpdateRequest（PUT 请求体）

| 字段 | 类型 | 必填 | 校验 |
|---|---|---|---|
| title | String | 是 | @NotBlank, @Size(min=10, max=200) |
| completed | Boolean | 是 | @NotNull |
| priority | Priority | 是 | @NotNull |
| dueDate | String(ISO) | 否 | yyyy-MM-dd 格式 |
| tags | List\<String\> | 否 | @Size(max=10)，每项 @NotBlank @Size(max=50)；null 或 [] 均清空 |
| note | String | 否 | @Size(max=500) |

### TodoResponse（响应体 data 字段）

| 字段 | 类型 | 说明 |
|---|---|---|
| id | Long | 唯一标识 |
| title | String | 标题 |
| completed | Boolean | 完成状态 |
| priority | String | HIGH/MEDIUM/LOW |
| dueDate | String | ISO 格式（yyyy-MM-dd）或 null |
| tags | List\<String\> | 标签数组，无标签时为 [] |
| note | String | 备注或 null |
| createdAt | String | ISO-8601 |
| updatedAt | String | ISO-8601 |

### 响应包装（ApiResponse）

所有响应统一包装为：
```json
{
  "code": 200,
  "message": "success",
  "data": { ... }
}
```

**HTTP 状态码与 ApiResponse.code 保持一致**：
- POST 创建成功 → HTTP 201，code=201
- 其余操作成功 → HTTP 200，code=200
- 错误 → HTTP 4xx/5xx，code=对应错误码

---

## 4. 验收标准

### 后端

- [ ] POST /api/todos 创建成功返回 201 + 完整对象（含 id、createdAt、updatedAt），ApiResponse.code=201
- [ ] POST title < 10 字符返回 400 + 校验信息
- [ ] POST title > 200 字符返回 400 + 校验信息
- [ ] POST note > 500 字符返回 400
- [ ] POST tags 超过 10 项返回 400
- [ ] POST dueDate 格式非法返回 400
- [ ] GET /api/todos/{id} 存在时返回 200 + 完整对象
- [ ] GET /api/todos 返回按 createdAt 降序的列表
- [ ] GET /api/todos?status=active 仅返回未完成项
- [ ] GET /api/todos?status=completed 仅返回已完成项
- [ ] GET /api/todos?status=invalid 等同 all，返回全部
- [ ] PUT /api/todos/{id} 更新成功返回 200 + 更新后对象
- [ ] PUT /api/todos/{id} id 不存在返回 404
- [ ] PUT /api/todos/{id} 缺少必填字段返回 400
- [ ] PUT tags=[] 后查询该 Todo 的 tags 为空数组
- [ ] DELETE /api/todos/{id} 删除成功返回 200
- [ ] DELETE /api/todos/{id} id 不存在返回 404
- [ ] GET /api/todos/{id} id 不存在返回 404
- [ ] GET /api/todos/0 返回 404
- [ ] priority 传入非法值返回 400
- [ ] API 平均响应时间 < 200ms（本地 H2，单条操作）

### 前端

- [ ] 页面加载后 1s 内渲染 Todo 列表；无数据时展示空态提示文案
- [ ] 可新增 Todo（填写 title、priority、dueDate、tags、note）
- [ ] title < 10 字符时表单展示校验错误提示，不发送请求
- [ ] 可编辑已有 Todo 的所有字段（title、completed、priority、dueDate、tags、note）
- [ ] 删除前弹出确认提示，确认后调用 DELETE API
- [ ] 可勾选/取消完成，UI 即时更新且调用 PUT API
- [ ] 可切换 all/active/completed 过滤 tab，列表即时刷新
- [ ] 前端构建无错误（npm run build）
