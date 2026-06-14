# 用户端订单模块 — 前端集成说明

> 本文档面向外包前端团队，描述「自习室预约系统」用户端订单相关接口的调用约定、鉴权机制、分页/排序映射及推荐的状态流转方案。
> 不涉及后端代码实现，也不规定前端框架选型——仅约定**接口契约**与**交互建议**。

---

## 目录

1. [接口总览](#1-接口总览)
2. [鉴权机制：Token 校验与放行路径](#2-鉴权机制token-校验与放行路径)
3. [/page 与 /list 的适用场景](#3-page-与-list-的适用场景)
4. [yonghuId 角色过滤](#4-yonghuid-角色过滤)
5. [分页与排序参数映射（element-ui 风格）](#5-分页与排序参数映射element-ui-风格)
6. [订单数据模型](#6-订单数据模型)
7. [「我的订单」页状态流转说明](#7-我的订单页状态流转说明)
8. [数据流总览](#8-数据流总览)
9. [错误码速查](#9-错误码速查)

---

## 1. 接口总览

| 接口 | 方法 | 需登录 | 用途 |
|------|------|:------:|------|
| `/zixishiOrder/page` | POST | **是** | 管理后台分页列表；用户角色调用时自动只看自己的订单 |
| `/zixishiOrder/list` | GET | 否 | 前台公开分页列表（`@IgnoreAuth`），任何人可查 |
| `/zixishiOrder/add` | POST | 是 | 用户端创建订座订单 |
| `/zixishiOrder/detail/{id}` | GET | 是 | 用户端查看单条订单详情（含自习室 + 用户关联信息） |
| `/zixishiOrder/refund` | POST | 是 | 取消订单（状态 → 102 已取消） |
| `/zixishiOrder/deliver` | POST | 是 | 完成订单（状态 → 103 已完成） |
| `/file/upload` | POST | **否** | 文件上传，拦截器硬编码放行 |

> **Base URL** 与前端部署地址同源，无需额外配置跨域前缀。若前后端分离部署，拦截器已内置 CORS 响应头设置（见第 2 节）。

---

## 2. 鉴权机制：Token 校验与放行路径

### 2.1 整体流程

```
                          请求进入
                             │
                             ▼
                ┌────────────────────────┐
                │  拦截器 preHandle()     │
                └────────────┬───────────┘
                             │
                             ▼
              ┌──────────────────────────────┐
              │ 路径是否命中硬编码放行列表？    │
              │  · /dictionary/page           │
              │  · /file/upload               │
              │  · /yonghu/register           │
              └──────┬──────────────┬─────────┘
                 是  │              │ 否
                     ▼              ▼
              直接放行,       ┌────────────────────┐
              不设 CORS,      │ 设置 CORS 响应头     │
              不读 Token      └─────────┬──────────┘
                                       │
                                       ▼
                        ┌──────────────────────────┐
                        │ 是否为 HandlerMethod？     │
                        │ (非 Controller 方法则放行)  │
                        └──────┬───────────┬────────┘
                           否  │           │ 是
                               ▼           ▼
                            放行    ┌─────────────────────┐
                                    │ 方法上有 @IgnoreAuth？│
                                    └──┬────────────┬─────┘
                                   是  │            │ 否
                                       ▼            ▼
                                    放行     ┌──────────────────┐
                                             │ 读取 Header: Token│
                                             └────────┬─────────┘
                                                      │
                                                      ▼
                                           ┌─────────────────────┐
                                           │ Token 查库 + 校验过期 │
                                           │ (有效期 1 小时)       │
                                           └──┬────────────┬─────┘
                                          有效 │            │ 无效/过期
                                              ▼            ▼
                                   写入 Session          返回 401
                                   (userId, role,       {"code":401,
                                    tableName,           "msg":"请先登录"}
                                    username)
                                        │
                                        ▼
                                     放行到 Controller
```

### 2.2 关键约定

| 项目 | 说明 |
|------|------|
| Token 传递方式 | 请求头 `Token` 字段（注意大写 T） |
| Token 有效期 | **1 小时**，过期后需重新登录获取 |
| Token 获取 | `POST /yonghu/login` 返回 `{ token, role, userId, username, tableName }` |
| 401 响应格式 | `{ "code": 401, "msg": "请先登录" }` |
| CORS | 拦截器动态设置 `Access-Control-Allow-Origin` 为请求方 Origin；`Allow-Credentials: true` |

### 2.3 `/file/upload` 放行的先后顺序

`/file/upload` 在拦截器中属于**第一批判断**——硬编码路径匹配，位于所有其他逻辑之前：

```
1. 硬编码路径比对 (/dictionary/page, /file/upload, /yonghu/register)
   → 命中则立即 return true，不执行任何后续步骤
2. 设置 CORS 响应头（放行路径不会走到这里，所以 /file/upload 响应中没有 CORS 头）
3. HandlerMethod 判断
4. @IgnoreAuth 注解检查
5. Token 读取与校验
```

> **前端注意**：`/file/upload` 不需要传 Token 头，但因为不走 CORS 设置流程，如果前端 dev server 需要跨域代理，请确保代理层不会因缺少 CORS 头而报错。上传接口只接收文件，不返回业务 JSON 结构。

### 2.4 需要 Token vs 不需要 Token 的接口一览

```
需要 Token（登录后调用）                 不需要 Token（公开）
─────────────────────────              ──────────────────────────
/zixishiOrder/page                     /zixishiOrder/list
/zixishiOrder/add                      /yonghu/login
/zixishiOrder/detail/{id}              /yonghu/register
/zixishiOrder/refund                   /file/upload
/zixishiOrder/deliver                  /dictionary/page
/yonghu/*（除 login/register/resetPass）
```

---

## 3. `/page` 与 `/list` 的适用场景

两个接口返回**相同的数据结构**（`PageUtils` 分页包装 + `ZixishiOrderView` 列表），但使用场景不同：

### 3.1 对比表

| 维度 | `/zixishiOrder/page` | `/zixishiOrder/list` |
|------|---------------------|---------------------|
| HTTP 方法 | POST | GET |
| 鉴权 | **需要 Token** | **不需要**（`@IgnoreAuth`） |
| 角色过滤 | 用户角色自动注入 `yonghuId`，只看自己 | 无角色过滤，返回全部 |
| 典型场景 | 「我的订单」页 / 管理后台订单管理 | 前台公开订单展示（如公告板、数据大屏） |
| 参数传递 | POST body（form-data 或 JSON） | URL query string |

### 3.2 推荐用法

```
┌─────────────────────┐          ┌─────────────────────┐
│  「我的订单」页面     │          │  前台公开展示页面     │
│                     │          │                     │
│  用户已登录          │          │  访客无需登录         │
│  调用 /page          │          │  调用 /list          │
│  Header: Token: xxx  │          │  无 Token            │
│  → 自动只看自己       │          │  → 返回全部公开数据   │
└─────────────────────┘          └─────────────────────┘
```

> **结论**：用户端「我的订单」页面**必须**使用 `/page` 接口（POST），不要使用 `/list`。`/list` 适用于不需要身份区分的公开展示场景。

---

## 4. `yonghuId` 角色过滤

### 4.1 机制

`/zixishiOrder/page` 接口在 Controller 层执行以下逻辑：

```
从 Session 读取当前用户 role
  ├─ role == "用户"  → 向查询参数注入 yonghuId = 当前用户 ID
  │                    → SQL 追加 WHERE a.yonghu_id = {当前用户ID}
  │                    → 结果：只返回当前用户自己的订单
  │
  └─ role != "用户"  → 不注入 yonghuId
                       → SQL 不追加用户过滤条件
                       → 结果：返回全部订单（管理视角）
```

### 4.2 对前端的影响

| 场景 | 前端需要做什么 |
|------|--------------|
| 用户端「我的订单」 | 正常调用 `/page`，无需手动传 `yonghuId`，后端自动过滤 |
| 管理端「订单管理」 | 管理角色调用 `/page`，看到全部订单；可通过传 `yonghuId` 参数筛选特定用户 |
| 创建订单 `/add` | `yonghuId` 由后端从 Session 自动写入，前端**不要**传此字段 |

> **安全提示**：即使用户端手动传 `yonghuId` 参数，后端注入的 Session 值会覆盖，不会导致越权查看他人订单。

---

## 5. 分页与排序参数映射（element-ui 风格）

### 5.1 后端参数约定

后端使用 `CommonUtil.checkMap` 对分页参数做默认值填充：

| 后端参数名 | 类型 | 默认值 | 说明 |
|-----------|------|--------|------|
| `page` | 整数 | `1` | 当前页码（从 1 开始） |
| `limit` | 整数 | `10` | 每页条数 |
| `sort` | 字符串 | `"id"` | 排序字段（对应数据库列名） |
| `order` | 字符串 | `"desc"` | 排序方向：`asc` 或 `desc` |

如果前端不传这四个参数，后端自动填充上述默认值。空值、`null` 字符串、空字符串会被后端自动剔除。

### 5.2 element-ui `el-table` + `el-pagination` 映射

element-ui 分页组件的事件和属性与后端参数的对应关系：

```
el-pagination                          后端参数
─────────────────────────              ──────────
:current-page  ──────────────────→     page
:page-size     ──────────────────→     limit
@current-change(val) {                 page = val  → 重新请求
    发起请求
}
@size-change(val) {                    limit = val → 重新请求
    发起请求                            (同时建议 page 重置为 1)
}
```

element-ui `el-table` 的排序事件映射：

```
el-table                               后端参数
─────────────────────────              ──────────
@sort-change({ prop, order }) {
    sort  = prop   ──────────────→     sort
    order = order  ──────────────→     order
    // order 值为 "ascending" 或 "descending"
    // 需要转换为 "asc" / "desc"
    发起请求
}
```

### 5.3 参数转换伪代码

```
请求发起时：

params = {
    page:  this.currentPage,        // el-pagination :current-page
    limit: this.pageSize,           // el-pagination :page-size
    sort:  this.sortField,          // el-table @sort-change → prop
    order: this.sortOrder === 'ascending' ? 'asc'
         : this.sortOrder === 'descending' ? 'desc'
         : 'desc'                   // 默认降序
}

对于 /page 接口（POST）：以 form-data 或 JSON body 发送
对于 /list 接口（GET）：拼接为 query string ?page=1&limit=10&sort=id&order=desc
```

### 5.4 可用的排序字段

`sort` 参数直接拼接到 SQL 的 `ORDER BY` 子句，可使用的字段名对应 `zixishi_order` 表的列名：

| 排序字段 | 含义 |
|----------|------|
| `id` | 订单主键（默认） |
| `buy_zuowei_time` | 预约日期 |
| `insert_time` | 下单时间 |
| `zixishi_order_types` | 订单状态 |
| `buy_zuowei_number` | 座位编号 |

> **注意**：`sort` 值直接使用数据库列名（下划线命名），不是前端驼峰字段名。传错字段名会导致 SQL 报错。

### 5.5 响应结构

```json
{
    "code": 0,
    "data": {
        "total": 86,
        "pageSize": 10,
        "totalPage": 9,
        "currPage": 1,
        "list": [
            {
                "id": 101,
                "zixishiOrderUuidNumber": "1718265600000",
                "zixishiId": 3,
                "yonghuId": 5,
                "zixishiOrderTypes": 101,
                "zixishiOrderValue": "已预约",
                "buyZuoweiNumber": "1,3,5",
                "buyZuoweiTime": "2026-06-15",
                "insertTime": "2026-06-14 10:30:00",
                "zixishiName": "A 区自习室",
                "zixishiPhoto": "/upload/xxx.jpg",
                "yonghuName": "张三",
                "yonghuPhone": "138****0001"
            }
        ]
    }
}
```

el-pagination 绑定：

```
:total       ← data.total
:current-page ← data.currPage
:page-size   ← data.pageSize
表格数据      ← data.list
```

---

## 6. 订单数据模型

### 6.1 核心字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | Integer | 订单 ID |
| `zixishiOrderUuidNumber` | String | 订单编号（时间戳生成） |
| `zixishiId` | Integer | 自习室 ID |
| `yonghuId` | Integer | 用户 ID |
| `zixishiOrderTypes` | Integer | 状态码（见下方枚举） |
| `zixishiOrderValue` | String | 状态中文（后端字典自动翻译） |
| `buyZuoweiNumber` | String | 座位编号，逗号分隔，如 `"1,3,5"` |
| `buyZuoweiTime` | String | 预约日期，格式 `yyyy-MM-dd` |
| `insertTime` | String | 下单时间，格式 `yyyy-MM-dd HH:mm:ss` |

### 6.2 关联字段（View 层自动 JOIN）

**自习室信息**（来自 `zixishi` 表）：

| 字段 | 说明 |
|------|------|
| `zixishiName` | 自习室名称 |
| `zixishiPhoto` | 自习室图片 URL |
| `zixishiTypes` / `zixishiValue` | 自习室类型码 / 中文 |
| `zuoweiNumber` | 总座位数 |
| `zixishiContent` | 自习室详情（长文本） |

**用户信息**（来自 `yonghu` 表）：

| 字段 | 说明 |
|------|------|
| `yonghuName` | 用户姓名 |
| `yonghuPhoto` | 用户头像 URL |
| `yonghuPhone` | 手机号 |
| `yonghuIdNumber` | 身份证号 |

### 6.3 状态码枚举

| 码值 | 中文 | 含义 |
|:----:|------|------|
| `101` | 已预约 | 订单创建后的初始状态 |
| `102` | 已取消 | 用户主动取消 |
| `103` | 已完成 | 订单已完成（管理员操作或到期自动完成） |

> 前端展示时优先使用 `zixishiOrderValue` 字段（后端已翻译），逻辑判断时使用 `zixishiOrderTypes` 整数值。

---

## 7. 「我的订单」页状态流转说明

### 7.1 状态流转图

```
                    ┌──────────────┐
                    │   用户选座    │
                    │  提交预约     │
                    └──────┬───────┘
                           │
                     POST /add
                    (zixishiId,
                     buyZuoweiNumber,
                     buyZuoweiTime)
                           │
                           ▼
                   ┌───────────────┐
                   │  101 · 已预约  │◄──── 订单创建成功
                   └───────┬───────┘
                           │
                 ┌─────────┴──────────┐
                 │                    │
           用户点击「取消」       管理员点击「完成」
                 │              或到期系统自动完成
                 │                    │
          POST /refund         POST /deliver
            ?id=xxx              ?id=xxx
                 │                    │
                 ▼                    ▼
         ┌──────────────┐    ┌──────────────┐
         │ 102 · 已取消  │    │ 103 · 已完成  │
         └──────────────┘    └──────────────┘
              终态                 终态
```

### 7.2 页面交互建议

```
┌─────────────────────────────────────────────────────────────────┐
│  我的订单                                                        │
├─────────┬──────────┬──────────┬──────────┬──────────┬───────────┤
│ 订单编号 │ 自习室    │ 预约日期  │ 座位     │ 状态     │ 操作      │
├─────────┼──────────┼──────────┼──────────┼──────────┼───────────┤
│ ...600  │ A区自习室 │ 06-15    │ 1, 3, 5  │ 已预约   │ [取消]    │
│ ...500  │ B区自习室 │ 06-12    │ 2, 4     │ 已取消   │           │
│ ...400  │ A区自习室 │ 06-10    │ 7        │ 已完成   │           │
└─────────┴──────────┴──────────┴──────────┴──────────┴───────────┘
                                                     ‹ 1 2 3 ›
```

**操作按钮显示规则：**

| 当前状态 | 可用操作 | 按钮显示 |
|---------|---------|---------|
| 101（已预约） | 取消订单 | 显示「取消预约」按钮 |
| 102（已取消） | 无 | 不显示操作按钮 |
| 103（已完成） | 无 | 不显示操作按钮 |

**状态筛选标签页（推荐）：**

```
[全部]  [已预约]  [已取消]  [已完成]
  ↑        ↑        ↑        ↑
 不传    types=101 types=102 types=103
zixishiOrderTypes 参数
```

点击标签页时，向 `/page` 接口传 `zixishiOrderTypes` 筛选参数：

```
POST /zixishiOrder/page
参数: { page: 1, limit: 10, zixishiOrderTypes: 101 }
```

### 7.3 创建订单的前端校验要点

调用 `POST /zixishiOrder/add` 前，前端应确认：

| 校验项 | 说明 |
|--------|------|
| 已登录 | 必须有有效 Token，否则接口返回 401 |
| `zixishiId` | 必填，自习室 ID |
| `buyZuoweiNumber` | 必填，逗号分隔的座位编号字符串，如 `"1,3,5"` |
| `buyZuoweiTime` | 必填，格式 `yyyy-MM-dd` |

后端会校验座位冲突：同一自习室 + 同一预约日期下，已被预约（且未取消）的座位不能重复预约。冲突时返回：

```json
{ "code": 511, "msg": "[1, 3] 的座位已经被使用" }
```

前端应将此错误信息展示给用户，并建议重新选座。

---

## 8. 数据流总览

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              浏览器 (前端)                                │
│                                                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────────────────┐  │
│  │ 登录页   │   │ 自习室列表│   │ 选座弹窗  │   │ 我的订单             │  │
│  │          │   │          │   │          │   │ · 状态标签页筛选      │  │
│  │          │   │          │   │          │   │ · el-table 排序       │  │
│  │          │   │          │   │          │   │ · el-pagination 翻页  │  │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘   └──────────┬───────────┘  │
│       │              │              │                     │              │
└───────┼──────────────┼──────────────┼─────────────────────┼──────────────┘
        │              │              │                     │
        │  POST        │  GET         │  POST              │  POST
        │  /yonghu     │  /zixishi/   │  /zixishiOrder     │  /zixishiOrder
        │  /login      │  list        │  /add              │  /page
        │              │              │                     │
        ▼              ▼              ▼                     ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                         AuthorizationInterceptor                         │
│                                                                          │
│  /yonghu/login     → @IgnoreAuth → 放行                                  │
│  /zixishi/list     → @IgnoreAuth → 放行                                  │
│  /file/upload      → 硬编码放行   → 跳过所有逻辑                          │
│  /zixishiOrder/add → 校验 Token  → 写 Session(userId, role) → 放行       │
│  /zixishiOrder/page→ 校验 Token  → 写 Session(userId, role) → 放行       │
└──────────────────────────────────────────────────────────────────────────┘
        │              │              │                     │
        ▼              ▼              ▼                     ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                           Controller 层                                  │
│                                                                          │
│  /yonghu/login     → 校验账密 → 生成 Token(1h) → 返回 token + 用户信息    │
│  /zixishi/list     → 返回自习室列表                                     │
│  /zixishiOrder/add → 座位冲突检测 → 创建订单(status=101)                  │
│  /zixishiOrder/page:                                                    │
│      ① role == "用户" → 注入 yonghuId = session.userId                   │
│      ② checkMap → 填充 page/limit/sort/order 默认值                      │
│      ③ SQL 查询 + JOIN 自习室/用户                                        │
│      ④ dictionaryConvert → 状态码翻译为中文                               │
│      ⑤ 返回 PageUtils { total, currPage, pageSize, list }               │
└──────────────────────────────────────────────────────────────────────────┘
```

### 创建订单详细流程

```
用户选座 → 点击「提交预约」
              │
              ▼
       ┌──────────────┐     否    ┌─────────────┐
       │ Token 有效？  │─────────→│ 跳转登录页   │
       └──────┬───────┘          └─────────────┘
              │ 是
              ▼
       POST /zixishiOrder/add
       { zixishiId, buyZuoweiNumber, buyZuoweiTime }
              │
              ▼
       ┌──────────────┐     是    ┌─────────────────────┐
       │ 座位冲突？    │─────────→│ 提示 "X号座位已被占用" │
       │ (同日同室)    │          │ 引导重新选座          │
       └──────┬───────┘          └─────────────────────┘
              │ 否
              ▼
       订单创建成功 (status=101)
              │
              ▼
       跳转「我的订单」页 / 显示成功提示
```

---

## 9. 错误码速查

| code | 含义 | 前端处理建议 |
|:----:|------|------------|
| `0` | 成功 | 正常渲染数据 |
| `401` | Token 无效或过期 | 清除本地 Token，跳转登录页 |
| `500` | 服务器内部错误 | 提示「系统异常，请稍后重试」 |
| `511` | 业务校验失败 | 展示 `msg` 字段内容给用户（如座位冲突提示） |

---

> **文档版本**：v1.0 — 2026-06-14
> **后端对应源码**：`ZixishiOrderController.java`、`AuthorizationInterceptor.java`、`CommonUtil.java`、`InterceptorConfig.java`
