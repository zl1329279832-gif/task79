# 用户端订单模块 -- 前端集成说明

> 适用对象：负责用户端（前台）页面开发的前端团队
> 后端基座：Spring Boot + MyBatis-Plus，统一返回格式 `R`（见下文）

---

## 1. 统一响应结构

所有接口返回 JSON，顶层结构如下：

```jsonc
// 成功
{ "code": 0, "data": { ... } }

// 失败
{ "code": 401, "msg": "请先登录" }   // Token 无效或缺失
{ "code": 511, "msg": "具体错误描述" } // 业务级错误
```

前端应优先判断 `code === 0`，非零时用 `msg` 做 `ElMessage.error` 提示。

---

## 2. Token 校验与放行路径

### 2.1 拦截器执行顺序

`AuthorizationInterceptor` 注册在 `/**`（排除 `/static/**`），对每个请求按以下顺序依次判断：

```
请求进入
  │
  ├─① 硬编码白名单放行（最先判断，不看 Token 也不看注解）
  │     /dictionary/page
  │     /file/upload
  │     /yonghu/register
  │   → 直接放行，return true
  │
  ├─② 设置 CORS 响应头
  │
  ├─③ @IgnoreAuth 注解放行
  │     检查目标 Controller 方法是否标注 @IgnoreAuth
  │   → 如果有注解，放行（不要求 Token）
  │
  ├─④ 读取请求头 Token 并验证
  │     Header-Key: "Token"
  │     验证通过 → 向 Session 写入 userId / role / tableName / username，放行
  │
  └─⑤ 验证失败
      → 返回 { "code": 401, "msg": "请先登录" }，请求被拦截
```

### 2.2 对前端的影响

| 接口 | 是否需要 Token | 原因 |
|------|:-----------:|------|
| `POST /file/upload` | **否** | 步骤 ① 硬编码白名单放行 |
| `GET /zixishiOrder/list` | **否** | 步骤 ③ 方法标注了 `@IgnoreAuth` |
| `GET /zixishiOrder/page` | **是** | 无白名单、无 `@IgnoreAuth`，走步骤 ④ |
| `GET /zixishiOrder/detail/{id}` | **是** | 同上 |
| `POST /zixishiOrder/add` | **是** | 同上，且依赖 Session 中的 userId |
| `POST /zixishiOrder/refund` | **是** | 同上 |
| `POST /zixishiOrder/deliver` | **是** | 同上 |

### 2.3 前端 axios 建议

```js
// 在 axios 实例的请求拦截器中统一挂载 Token
service.interceptors.request.use(config => {
  const token = localStorage.getItem('Token')
  if (token) {
    config.headers['Token'] = token   // Header key 必须是 "Token"（首字母大写）
  }
  return config
})

// 响应拦截器统一处理 401
service.interceptors.response.use(
  res => {
    if (res.data.code === 401) {
      // 跳转到登录页
    }
    return res.data
  }
)
```

> **注意**：`/file/upload` 在拦截器步骤 ① 就已放行，因此即使请求头带了 Token 也不会被解析写入 Session。如果上传后需要把文件路径关联到当前用户的订单，须在后续 `/add` 请求中携带 Token。

---

## 3. 订单列表接口：`/page` 与 `/list` 的区别

### 3.1 适用场景对比

| 维度 | `/zixishiOrder/page` | `/zixishiOrder/list` |
|------|---------------------|---------------------|
| 定位 | 后台管理 / **用户端「我的订单」** | 前台公开展示（如首页订单动态） |
| Token | **必需** | 不需要（`@IgnoreAuth`） |
| 角色过滤 | 有（见 3.2） | **无** -- 返回全部订单 |
| 返回结构 | 相同 | 相同 |

### 3.2 `/page` 的 yonghuId 角色自动过滤

```
Controller 伪逻辑：

role = session.getAttribute("role")

if role == "用户":
    params["yonghuId"] = session.getAttribute("userId")
    // 用户只能看到自己的订单，前端无需也无法传入其他 yonghuId
```

- 当登录角色为 **"用户"** 时，后端会**强制覆盖** `yonghuId` 为当前登录用户的 ID，即使前端传了别的值也会被替换。
- 管理员角色不会被自动注入 `yonghuId`，可以查看所有订单或按 `yonghuId` 筛选。

**结论**：用户端「我的订单」页面应调用 `/zixishiOrder/page`，无需手动传 `yonghuId`，后端会自动注入。

### 3.3 `/list` 的注意事项

`/list` 标注了 `@IgnoreAuth`，不经过 Token 验证，也不做角色过滤：
- 它会返回系统中所有订单的分页数据。
- 适合做公开的数据展示（如"最新预约动态"），**不适合做「我的订单」**。
- 因为没有 Session 写入，不要依赖 Session 中的 userId。

---

## 4. 分页与排序 -- Element UI 表格参数映射

### 4.1 后端参数约定

`CommonUtil.checkMap` 在分页查询前清洗参数并补充默认值：

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `page` | String/Number | `"1"` | 当前页码（**从 1 开始**） |
| `limit` | String/Number | `"10"` | 每页条数 |
| `sort` | String | `"id"` | 排序字段（数据库列的驼峰名） |
| `order` | String | `"desc"` | 排序方向：`asc` 或 `desc` |

> `checkMap` 还会自动移除值为 `null`、空字符串或 `"null"` 的参数，因此前端无需手动过滤空查询条件。

### 4.2 Element UI el-table + el-pagination 映射示例

```js
// -------- 数据 --------
data() {
  return {
    tableData: [],
    pagination: {
      currPage: 1,     // 对应后端 page
      pageSize: 10,    // 对应后端 limit
      total: 0
    },
    sortInfo: {
      sort: 'id',      // 对应后端 sort
      order: 'desc'    // 对应后端 order
    }
  }
}

// -------- 拉取数据 --------
methods: {
  async fetchOrders(extraFilters = {}) {
    const params = {
      page: this.pagination.currPage,
      limit: this.pagination.pageSize,
      sort: this.sortInfo.sort,
      order: this.sortInfo.order,
      ...extraFilters   // 如 zixishiOrderTypes: 101
    }
    const res = await this.$http.get('/zixishiOrder/page', { params })
    if (res.code === 0) {
      const pageData = res.data
      this.tableData = pageData.list       // 列表数组
      this.pagination.total = pageData.total       // 总记录数
      this.pagination.currPage = pageData.currPage // 当前页
    }
  },

  // el-pagination 的 current-change 事件
  handleCurrentChange(val) {
    this.pagination.currPage = val
    this.fetchOrders()
  },

  // el-pagination 的 size-change 事件
  handleSizeChange(val) {
    this.pagination.pageSize = val
    this.pagination.currPage = 1
    this.fetchOrders()
  },

  // el-table 的 sort-change 事件
  handleSortChange({ prop, order }) {
    // Element UI 的 order 值: "ascending" / "descending" / null
    // 后端期望: "asc" / "desc"
    this.sortInfo.sort = prop || 'id'
    this.sortInfo.order = order === 'ascending' ? 'asc' : 'desc'
    this.fetchOrders()
  }
}
```

### 4.3 返回的分页数据结构

```jsonc
{
  "code": 0,
  "data": {
    "total": 58,        // 总记录数
    "pageSize": 10,     // 每页条数
    "totalPage": 6,     // 总页数
    "currPage": 1,      // 当前页码
    "list": [           // 当前页数据（ZixishiOrderView 数组）
      {
        "id": 1,
        "zixishiOrderUuidNumber": "1718000000000",
        "zixishiId": 3,
        "yonghuId": 1,
        "zixishiOrderTypes": 101,
        "zixishiOrderValue": "已预约",        // 字典转换后的中文
        "buyZuoweiNumber": "A3,A4",
        "buyZuoweiTime": "2026-06-15",
        "insertTime": "2026-06-14 10:30:00",
        "createTime": "2026-06-14 10:30:00",
        // --- 级联：自习室信息 ---
        "zixishiName": "三楼自习室A",
        "zixishiPhoto": "upload/zixishi1.jpg",
        "zixishiTypes": 1,
        "zixishiValue": "开放式",             // 字典转换后的中文
        "zuoweiNumber": 50,
        // --- 级联：用户信息 ---
        "yonghuName": "张三",
        "yonghuPhone": "13800001111",
        "yonghuPhoto": "upload/user1.jpg"
      }
    ]
  }
}
```

### 4.4 可用的筛选参数

以下参数均通过 query string 传递，后端 MyBatis XML 动态拼接 WHERE 条件：

| 参数 | 类型 | 匹配方式 | 说明 |
|------|------|---------|------|
| `zixishiOrderUuidNumber` | String | LIKE 模糊 | 按订单号搜索 |
| `zixishiId` | Integer | 精确 | 按自习室 ID 筛选 |
| `yonghuId` | Integer | 精确 | 按用户 ID（`/page` 下用户角色会被强制覆盖） |
| `zixishiOrderTypes` | Integer | 精确 | 按订单状态筛选（101/102/103） |
| `buyZuoweiNumber` | String | LIKE 模糊 | 按座位号搜索 |
| `buyZuoweiTimeStart` | String | >= | 预定日期起始，格式 `yyyy-MM-dd` |
| `buyZuoweiTimeEnd` | String | <= | 预定日期截止 |
| `zixishiName` | String | LIKE 模糊 | 按自习室名称搜索（级联表字段） |

---

## 5. 「我的订单」页 -- 订单状态流转

### 5.1 状态码定义

| zixishiOrderTypes | 字典值 | 含义 | 用户可执行操作 |
|:-:|--------|------|-------------|
| **101** | 已预约 | 订单创建成功，座位已锁定 | 取消订单 |
| **102** | 已取消 | 用户主动取消 | （终态，无操作） |
| **103** | 已完成 | 使用结束/管理员确认完成 | （终态，无操作） |

### 5.2 状态流转图

```
                ┌─────────────────────────────┐
                │         用户下单             │
                │   POST /zixishiOrder/add     │
                └──────────┬──────────────────┘
                           │
                           ▼
                   ┌───────────────┐
                   │  101 已预约    │
                   └───┬───────┬───┘
                       │       │
          用户取消      │       │    管理员/系统确认完成
    POST /refund?id=   │       │    POST /deliver?id=
                       ▼       ▼
              ┌──────────┐  ┌──────────┐
              │ 102 已取消│  │ 103 已完成│
              └──────────┘  └──────────┘
                (终态)         (终态)
```

### 5.3 各操作对应的接口

#### 创建订单 `POST /zixishiOrder/add`

```js
// 请求体（JSON）
{
  "zixishiId": 3,               // 自习室 ID（必填）
  "buyZuoweiNumber": "A3,A4",   // 要预定的座位，逗号分隔（必填）
  "buyZuoweiTime": "2026-06-15" // 预定日期（必填）
}
// 后端自动设置：yonghuId（从 Session）、zixishiOrderTypes=101、订单号、时间戳
```

> 如果所选座位在同一天已被其他未取消订单占用，后端返回 `{ "code": 511, "msg": "[A3] 的座位已经被使用" }`。

#### 取消订单 `POST /zixishiOrder/refund?id={orderId}`

- 参数通过 query string 传递
- 后端将 `zixishiOrderTypes` 设为 `102`

#### 完成订单 `POST /zixishiOrder/deliver?id={orderId}`

- 通常由管理端调用，但接口本身对角色无硬性限制
- 后端将 `zixishiOrderTypes` 设为 `103`

### 5.4 「我的订单」页 UI 建议

```
┌─────────────────────────────────────────────────────────┐
│  我的订单                                                │
│  ┌─────────┬─────────┬─────────┐                        │
│  │  全部    │  已预约   │  已取消   │   ← tab 切换          │
│  └─────────┴─────────┴─────────┘     传 zixishiOrderTypes │
│                                                         │
│  ┌────────┬────────┬──────┬──────┬────────┬─────┐       │
│  │ 订单号  │ 自习室  │ 座位  │ 日期  │  状态   │ 操作 │       │
│  ├────────┼────────┼──────┼──────┼────────┼─────┤       │
│  │ ...    │三楼A   │A3,A4 │06-15 │ 已预约  │[取消]│       │
│  │ ...    │二楼B   │B1    │06-14 │ 已取消  │  -  │       │
│  └────────┴────────┴──────┴──────┴────────┴─────┘       │
│                                                         │
│  ← 1  2  3 →            每页 10 条，共 58 条              │
└─────────────────────────────────────────────────────────┘
```

Tab 切换逻辑：
```js
// "全部" → 不传 zixishiOrderTypes
fetchOrders()

// "已预约" → 传 101
fetchOrders({ zixishiOrderTypes: 101 })

// "已取消" → 传 102
fetchOrders({ zixishiOrderTypes: 102 })
```

操作列按钮显隐规则：
```js
// 只有「已预约」状态的订单显示「取消」按钮
showCancelBtn(row) {
  return row.zixishiOrderTypes === 101
}
```

---

## 6. 完整数据流

```
┌──────────┐         ┌───────────────────────┐         ┌──────────┐
│          │ ──①───→ │  AuthorizationInter-   │ ──②───→ │          │
│  前端     │         │  ceptor                │         │ Controller│
│ (axios)  │         │                        │         │          │
│          │         │ ① 白名单 / @IgnoreAuth  │         │          │
│          │         │   检查                  │         │          │
│          │         │ ② Token→Session 写入    │         │          │
└──────────┘         │   userId, role          │         └────┬─────┘
     ▲               └───────────────────────┘              │
     │                                                       │
     │                                                       ▼
     │               ┌───────────────────────┐    ┌─────────────────┐
     │               │ CommonUtil.checkMap   │    │  /page 方法      │
     │               │                       │    │  role=="用户"?   │
     │               │ 清除空值参数           │◀───│  → 注入 yonghuId │
     │               │ 补全默认值:            │    └─────────────────┘
     │               │  page=1, limit=10     │
     │               │  sort=id, order=desc  │
     │               └──────────┬────────────┘
     │                          │
     │                          ▼
     │               ┌───────────────────────┐
     │               │  MyBatis 分页查询      │
     │               │  LEFT JOIN yonghu     │
     │               │  LEFT JOIN zixishi    │
     │               │  WHERE 动态条件        │
     │               │  ORDER BY ${sort}     │
     │               │         ${order}      │
     │               └──────────┬────────────┘
     │                          │
     │                          ▼
     │               ┌───────────────────────┐
     │               │  字典表转换            │
     │               │  zixishiOrderTypes    │
     │               │  → zixishiOrderValue  │
     │               │  (101 → "已预约")     │
     │               └──────────┬────────────┘
     │                          │
     └──────── R.ok(page) ◀─────┘

  响应 JSON:
  {
    "code": 0,
    "data": {
      "currPage": 1,
      "pageSize": 10,
      "total": N,
      "totalPage": M,
      "list": [ ZixishiOrderView, ... ]
    }
  }
```

---

## 7. 常见问题

### Q: 前端表格排序字段名应该传什么？
后端 SQL 使用 `a.${params.sort}`，`sort` 值应为 **Entity 的驼峰字段名**（非数据库下划线列名）。例如：
- 按创建时间排序 → `sort=insertTime`
- 按预定日期排序 → `sort=buyZuoweiTime`
- 按订单号排序 → `sort=zixishiOrderUuidNumber`

### Q: `/list` 能否用于「我的订单」？
不推荐。`/list` 标注了 `@IgnoreAuth`，不做登录校验也不注入 `yonghuId`，会返回全部用户的订单。虽然前端可以手动传 `yonghuId` 筛选，但该参数没有被后端强制校验，存在越权风险。应使用 `/page`。

### Q: 取消订单后座位是否自动释放？
是。后端在判断座位冲突时（`/add`），查询条件排除了 `zixishi_order_types = 102`（已取消）的订单，因此被取消订单的座位可被重新预订。
