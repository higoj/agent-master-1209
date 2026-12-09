# 辰光Agent平台 — 项目说明书 V2（RBAC 模块）

> 版本：V2
> 基线：`docs/PROJECT_SPEC.md`（V1）
> 范围：RBAC 认证与授权模块的需求基线，以及 V1 文档中与现状的勘误
> 状态：已自动 Review，待人工评审

---

## 〇、V2 说明

### 0.1 与 V1 的关系

本文档是 V1（`docs/PROJECT_SPEC.md`）的增量修订版，聚焦 **RBAC 模块**（认证 + 基于角色的授权），并勘正 V1 中与代码现状不符的表述。V1 中未涉及、也未在本文修订的部分（如前端页面结构、业务模块字段定义）继续有效。

### 0.2 V1 勘误（现状修正）

V1 基于 MySQL + Redis 编写，实际代码已演进为本地免 Docker 方案，以下表述以 V2 为准：

| 项 | V1 表述 | 实际现状（V2 基准） |
|----|---------|---------------------|
| 数据库 | MySQL + asyncmy，`.env` 中 DB_* 配置 | 本地开发默认 `sqlite+aiosqlite:///./chenguang.db`（`src/core/config.py` 硬编码）；MySQL/Redis/MinIO 仅存在于可选的 `docker/docker-compose.yaml` |
| 缓存 | Redis | 本地开发使用 fakeredis（内存实现，接口与 Redis 一致，`src/infra/redis_cache.py`） |
| 已实现模块 | 仅 RBAC 五个模块（auth/captcha/user/role/permission） | 后端 11 个模块均已实现：auth、captcha、user、role、permission、provider、model、prompt、knowledge、tool、agent |
| 本地启动 | 手动 conda + pip + alembic | `start.bat` 一键启动（前后端 + 建库 + 迁移 + 演示数据）；`bootstrap_db.py` 负责建库/迁移/损坏重建；`init_data.py` 提供幂等演示数据（admin/123456） |
| 前端对接 | 业务模块"待实现" | Agent/Prompt/知识库/工具等页面已对接真实 API（V1 变更记录 2026-03-20） |
| 前端环境变量 | `app/.env` 中 VITE_USE_MOCK=true | 实际 `app/.env.local`：`VITE_USE_MOCK=false`、`VITE_API_BASE=http://localhost:8080/api/v1` |
| 认证覆盖 | 全部 `/api/v1` 路由已挂 `get_current_user` | **仅 user/role/permission 及 /users/me 挂了认证**；agent/model/prompt/knowledge/tool/provider 的路由均未挂认证依赖（V2 要求补挂，见 4.2） |

### 0.3 V2 目标

在已实现的 RBAC 数据模型（users/roles/permissions + 关联表）与登录流程（验证码 + bcrypt + JWT）之上，补齐 **授权执行层**：

- **认证**：账号 + 密码 + 图形验证码登录（已实现，V2 规范其行为边界）
- **授权（菜单级）**：左侧菜单按角色权限动态过滤
- **授权（按钮级）**：页面内操作按钮按权限码显隐
- **授权（API 级）**：后端写路由按权限码拦截，前端隐藏不构成安全边界，后端为最终防线

### 0.4 非目标

- 不展开业务模块（Agent/模型/Prompt/知识库/工具/对话/统计）的功能需求，V1 第九章清单继续有效
- 不含数据级权限（行级隔离）、多级组织（部门）、多租户
- 不含 API Key / 审计日志 / 告警规则等系统管理扩展（V1 第 8 项；相关菜单项在 V2 权限目录中保留权限码，页面为占位）
- 不含前端表单校验（RHF+Zod）与图表（Recharts）两项 V1 待完善项
- 不引入 refresh token / 多设备会话管理

---

## 一、角色与使用场景

| 角色 | 典型用户 | 典型诉求 |
|------|---------|---------|
| 超级管理员 | 平台运维/创始人 | 全部菜单与操作可见；账号管理；角色/权限配置 |
| 运营人员 | 业务运营 | 日常查看 Agent/模型/Prompt 等，可创建与编辑，**不可**删除、不可进入系统管理 |
| 访客/只读（预留角色） | 临时协作方 | 仅查看类菜单与只读操作 |

**验收场景（用户故事）**

1. 运营人员小王（`operator` 演示账号）登录后，左侧"系统管理"分组整体不出现（其角色无任何 `menu:system:*`）；进入 Agent 列表页看不到"删除"按钮，点击"新建 Agent"可正常创建。
2. 管理员登录后，所有菜单与按钮可见；管理员取消 operator 角色的 `agent:update` 权限后，小王**刷新页面**（重新拉 `/users/me/permissions`）即失去编辑能力——权限变更无需重新登录、无需重启。
3. 小王直接调用 `DELETE /api/v1/agents/{id}` 但无 `agent:delete` 权限时，后端返回 HTTP 200 + 业务码 40301。

---

## 二、权限模型设计

### 2.1 数据模型（在现有 `permissions` 表上扩展）

`Permission` 增加三个字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | `VARCHAR(20)` | `menu`（菜单权限）或 `action`（操作/按钮权限） |
| `module` | `VARCHAR(50)` | 所属模块：`dashboard`、`agent`、`model`、`prompt`、`knowledge`、`tool`、`conversation`、`analytics`、`system` |
| `route` | `VARCHAR(100)`，nullable | **仅菜单权限使用**：对应前端路由（如 `/agents`），使 `/users/me/permissions` 的菜单树完全由数据库生成，前后端单一事实来源 |

权限码规范保持不变：`{module}:{action}`；菜单权限码约定为 `menu:{module}:{page}`（dashboard/analytics 分组下为 `menu:dashboard`、`menu:analytics:{page}`）。

### 2.2 权限目录（全量清单，共 68 条：25 menu + 43 action）

**菜单权限（type=menu，route 列非空）**

| 权限码 | 名称 | route | 说明 |
|--------|------|-------|------|
| `menu:dashboard` | 工作台 | `/` | 所有内置角色默认拥有 |
| `menu:agent:list` | Agent 管理 | `/agents` | 子页（详情/创建/版本/测试/监控）随列表权限可见，不单独占码 |
| `menu:model:list` | 模型管理 | `/models` | 供应商页 `/models/providers` 同权 |
| `menu:prompt:list` | Prompt 管理 | `/prompts` | 版本页同权 |
| `menu:knowledge:list` | 知识库管理 | `/knowledge` | 详情/文档/分段/测试子页同权 |
| `menu:tool:list` | 工具管理 | `/tools` | 创建/详情页同权 |
| `menu:conversation:list` | 对话日志 | `/conversations` | 详情页同权 |
| `menu:analytics:usage` | 用量统计 | `/analytics` | 数据统计子菜单（index） |
| `menu:analytics:costs` | 费用分析 | `/analytics/costs` | 数据统计子菜单 |
| `menu:analytics:evaluation` | 效果评估 | `/analytics/evaluation` | 数据统计子菜单 |
| `menu:system:users` | 用户管理 | `/system/users` | 系统管理子菜单 |
| `menu:system:roles` | 角色管理 | `/system/roles` | 系统管理子菜单 |
| `menu:system:permissions` | 权限管理 | `/system/permissions` | 系统管理子菜单 |
| `menu:system:api_keys` | API Key | `/system/api-keys` | 占位页（后端模块未实现，码保留） |
| `menu:system:audit` | 审计日志 | `/system/audit` | 占位页（码保留） |
| `menu:system:alerts` | 告警规则 | `/system/alerts` | 占位页（码保留） |
| `menu:system:settings` | 系统配置 | `/system/settings` | 占位页（码保留） |

> 一级分组显示规则：侧边栏分组（如"系统管理""数据统计"）在该分组下**任一**子菜单权限命中时显示；子项按权限过滤。个人菜单（个人信息/个人设置）不占权限码，登录即可见。

**操作权限（type=action，按模块分组，标注挂载路由）**

| 模块 | 权限码 → 挂载路由 |
|------|------------------|
| 用户管理 | `user:create` → `POST /users`；`user:update` → **无路由（本期保留数据，暂不挂载）**；`user:delete` → `DELETE /users/{id}`；`user:assign_roles` → `PUT /users/{id}/roles` |
| 角色管理 | `role:create` → `POST /roles`；`role:update` → `PUT /roles/{id}`；`role:delete` → `DELETE /roles/{id}`；`role:assign_permissions` → `PUT /roles/{id}/permissions` |
| 权限管理 | `permission:create` → `POST /permissions`；`permission:update` → `PUT /permissions/{id}`；`permission:delete` → `DELETE /permissions/{id}` |
| Agent | `agent:create` → `POST /agents`；`agent:update` → `PUT /agents/{id}`；`agent:delete` → `DELETE /agents/{id}`；`agent:publish` → `POST /agents/{id}/publish`；`agent:rollback` → `POST /agents/{id}/rollback`；`agent:test` → `POST /agents/{id}/test` |
| 模型 | `model_provider:create` → `POST /providers`；`model_provider:update` → `PUT /providers/{id}`；`model_provider:delete` → `DELETE /providers/{id}`；`model:create` → `POST /models`；`model:update` → `PUT /models/{id}`；`model:delete` → `DELETE /models/{id}` |
| Prompt | `prompt:create` → `POST /prompts`；`prompt:update` → `PUT /prompts/{id}`；`prompt:delete` → `DELETE /prompts/{id}`；`prompt:publish` → `POST /prompts/{id}/publish`；`prompt:rollback` → `POST /prompts/{id}/rollback` |
| 知识库 | `knowledge:create` → `POST /knowledge-bases`；`knowledge:update` → `PUT /knowledge-bases/{id}/config`；`knowledge:delete` → `DELETE /knowledge-bases/{id}`；`knowledge:document_upload` → `POST /knowledge-bases/{kb_id}/documents`（含文档重试 `POST .../documents/{doc_id}/retry`）；`knowledge:document_delete` → `DELETE /knowledge-bases/{kb_id}/documents/{doc_id}`；`knowledge:reindex` → **无路由（本期保留数据，暂不挂载）** |
| 工具 | `tool:create` → `POST /tools`；`tool:update` → `PUT /tools/{id}`；`tool:delete` → `DELETE /tools/{id}`；`tool:test` → `POST /tools/{id}/test`；`tool:toggle_status` → `POST /tools/{id}/status`（或对应启用/禁用路由，以实际 api.py 为准） |

> 约定：
> - **列表/详情/查看类操作不设权限码**，由对应 `menu:*` 覆盖（看到菜单即可查看）。
> - V1 遗留的 `user:list`、`role:list`、`permission:list` 三条权限码**保留数据不删**（存量库兼容），其查看语义由菜单权限承接。
> - "无路由"权限码：本期仅作为数据存在于目录中（权限管理页可见、可授权），无 API 挂载、DoD 不验收；待对应后端能力落地后补挂载。
> - 路由路径以各模块 `api.py` 实际定义为准，上表为对照基线；实现时如发现出入，以代码为准并回写本表。

**角色与权限映射（内置默认）**

| 角色 | 拥有权限 |
|------|---------|
| admin（超级管理员） | 代码层按 `is_superuser` 短路全部检查，**不依赖角色授权**（见 4.1）；角色行可授权全量目录 |
| operator（运营人员） | `menu:dashboard` + 各业务模块 `menu:*`（agent/model/prompt/knowledge/tool/conversation/analytics 共 10 条）＋ 各模块 create/update/test 类操作码；**不含** 任何 delete、publish、rollback，**不含** 全部 `menu:system:*` 及 system 操作码 |
| viewer（预留，`init_data` 补充创建） | `menu:dashboard` + 各模块查看类 menu 码（无操作码） |

### 2.3 菜单-路由-按钮对照（前端实现唯一事实来源）

| 路由 | 菜单权限（路由守卫） | 该页按钮 → 操作权限 |
|------|--------------------|--------------------|
| `/agents` | `menu:agent:list` | 新建 `agent:create`；删除 `agent:delete`；测试入口 `agent:test` |
| `/agents/create` | `menu:agent:list` | 无操作按钮 |
| `/agents/:id` | `menu:agent:list` | 编辑 `agent:update`；发布 `agent:publish` |
| `/agents/:id/test` | `menu:agent:list` | 发起测试 `agent:test` |
| `/agents/:id/versions` | `menu:agent:list` | 回滚 `agent:rollback` |
| `/models` | `menu:model:list` | 新建 `model:create`；编辑 `model:update`；删除 `model:delete` |
| `/models/providers` | `menu:model:list` | 供应商新增 `model_provider:create`；编辑 `model_provider:update`；删除 `model_provider:delete` |
| `/prompts` | `menu:prompt:list` | 新建 `prompt:create`；编辑 `prompt:update`；删除 `prompt:delete`；发布 `prompt:publish` |
| `/prompts/:id/versions` | `menu:prompt:list` | 回滚 `prompt:rollback` |
| `/knowledge` | `menu:knowledge:list` | 新建 `knowledge:create`；删除 `knowledge:delete` |
| `/knowledge/:id`（文档 Tab） | `menu:knowledge:list` | 上传 `knowledge:document_upload`；删除文档 `knowledge:document_delete`；重试 `knowledge:document_upload` |
| `/tools` | `menu:tool:list` | 新建 `tool:create`；删除 `tool:delete`；启用/禁用 `tool:toggle_status` |
| `/tools/:id` | `menu:tool:list` | 编辑 `tool:update`；测试 `tool:test` |
| `/conversations`、`/analytics/*` | 对应 menu | 无操作按钮 |
| `/system/users` | `menu:system:users` | 新建 `user:create`；删除 `user:delete`；分配角色 `user:assign_roles` |
| `/system/roles` | `menu:system:roles` | 新建 `role:create`；编辑 `role:update`；删除 `role:delete`；分配权限 `role:assign_permissions` |
| `/system/permissions` | `menu:system:permissions` | 新建 `permission:create`；编辑 `permission:update`；删除 `permission:delete` |

> 规则：任何 `:id` 子路由、create 路由的可见性 = 其所属列表路由的菜单权限（"详情页随列表权限"）；路由守卫与按钮控制共用同一套权限码。

---

## 三、认证（Authentication）

### 3.1 登录流程（现状固化，交互不变）

```
前端 Login 页
  1. GET  /api/v1/captcha          → { key, image(base64) }
  2. POST /api/v1/auth/login       { username, password, captcha_key, captcha_code }
     后端顺序：验证码校验（fakeredis/Redis，5 分钟有效，验证成功即消费）
               → 用户存在性与 is_active → bcrypt 比对
     成功 → { token }（JWT，HS256，30 分钟）+ 更新 last_login
  3. token 存 localStorage（tokenStorage），所有业务请求自动携带 Authorization 头
```

### 3.2 错误码（与现状对齐，V2 沿用不重排）

| 场景 | 业务码 | 现状依据 |
|------|--------|---------|
| 验证码不存在/过期 | `10001` | captcha service |
| 验证码错误 | `10002` | captcha service（现状 10002 为"用户不存在"，V2 起改归此语义，auth service 同步调整，见下注） |
| 用户不存在或密码错误 | `10003` | 现状拆分为"用户不存在(10002)/密码错误(10003)"，V2 合并为 10003 防账号枚举 |
| 账号已停用 | `10004` | 现状已有，保持不变 |

> 注：错误码变更只影响 auth/captcha 两个 service 的抛出位置与文案，前端按 `10001/10002/10003/10004` 分别提示"验证码已失效/验证码错误/用户名或密码错误/账号已停用"。captcha 模块独立的 `POST /captcha` 校验端点若保留，其错误码同表。

### 3.3 行为边界与规则

| 规则 | 说明 |
|------|------|
| 验证码 | 4 位随机字符，5 分钟过期，**验证成功即消费**（无论密码对错）；提交失败后需重新获取验证码再次提交 |
| Token 有效期 | 30 分钟；**不引入 refresh token**，到期重新登录 |
| Token 失效 | 缺失/过期/解析失败 → **transport 层 HTTP 401**（`get_current_user` 改抛 HTTPException(401)，不再走 BizException 200 通道），前端 apiClient 现有 `res.status===401` 逻辑直接可用：清 token → 跳 `/login` |
| 账号停用 | 登录返回 10004；已签发 token 的旧会话：每次请求实时查库，停用后该用户请求返回 **transport 层 HTTP 403**（`get_current_user` 检测 `is_active=false` 时抛 403），前端 403 处理：清 token 跳登录（与权限不足区分，见 4.3 之 403 双通道约定） |
| 超级管理员 | `is_superuser=true`：跳过所有权限检查（4.1），无角色也可登录 |
| 并发会话 | 不限制；同 token 30 分钟内请求互不影响 |

### 3.4 接口鉴权现状与 V2 要求

**现状（实测）**：user/role/permission 及 `/users/me` 已挂 `Depends(get_current_user)`；**agent/model/prompt/knowledge/tool/provider 全部写路由未挂任何认证依赖**。

**V2 要求**：
- 上述 6 个业务模块的**全部写路由**（create/update/delete/publish/rollback/test/upload/重试/状态切换）补挂 `Depends(get_current_user)` + 对应 `require_permission`（见 2.2 路由对照）
- **读路由（列表/详情/search）本期不挂**：维持现状（token 可选），避免存量前端在未授权场景下列表页集体 401 跳登录；读安全边界由菜单过滤承担（前端不发起无权限请求），API 读拦截列入下一迭代
- 挂 `get_current_user` 后，业务写路由对匿名请求返回 401（transport 层）

---

## 四、授权（Authorization）

### 4.1 判定模型

```
用户 ─(user_roles)─> 角色 ─(role_permissions)─> 权限
用户有效权限 = is_superuser ? ALL : union(所有角色的权限)
```

- 用户可挂多个角色，权限取并集；权限变更**即时生效**（不写入 token，`get_current_user` 每次请求 selectin 实时加载 roles→permissions）
- 无角色的普通用户：有效权限为空，登录后仅"工作台"与个人菜单可用
- `is_superuser=true` 短路一切检查（登录、菜单、按钮、API 全通）

### 4.2 后端实现（新增）

**新增接口**

```
GET /api/v1/users/me/permissions
→ {
    "is_superuser": false,
    "permissions": ["menu:agent:list", "agent:create", ...],   // 并集后的全量权限码
    "menus": [
      { "code": "menu:agent:list", "module": "agent", "name": "Agent 管理", "route": "/agents" },
      ...
    ]
  }
```

- `menus` 取该用户有效权限中 `type=menu` 的行，字段直接来自 `permissions` 表（含 route 列），**菜单结构由数据库生成**，前端不写死路由表
- 超级管理员：`is_superuser=true` + 全量权限码 + 全量菜单

**新增依赖 `require_permission("agent:delete")`**（`src/core/deps.py`）

- 用法（两种写法等价，实现择一）：
  - `@router.delete("/{id}", dependencies=[Depends(get_current_user), Depends(require_permission("agent:delete"))])`
  - `require_permission` 内部复用 `get_current_user`（作为其 `Depends` 上游），路由只需 `Depends(require_permission("agent:delete"))` 一行
- 对外行为一致：匿名 → 401（经 get_current_user）；已登录但无权限 → 40301（BizException）
- 无权限时抛 `BizException(code=40301, message="无权限执行该操作")`（HTTP 200 + 业务码，与现有 BizException 约定一致；**注意 40301 走 BizException 通道（HTTP 200），与 3.3 的 transport 层 403 是不同通道**）
- 挂载清单以 2.2 路由对照为准；`/users/me/permissions` 本身仅需登录（不检查具体权限码）

**错误码段（40xxx 授权类，走 BizException / HTTP 200 通道）**

| 码 | 含义 |
|----|------|
| 40301 | 无权限执行该操作（require_permission 拦截） |
| 40302 | 资源已停用类操作冲突（预留） |
| 40303 | 资源不存在或无权限访问（**本期预留，不启用**；现有读路由的 404 语义不动，避免掩盖真实 404） |

### 4.3 前端实现（新增）

**1. 权限 Store**

- 登录成功后（及 `PermissionProvider` 挂载时，刷新页面会重新拉取）调用 `GET /users/me/permissions`，结果写入 React Context（`PermissionProvider` 包裹 `DashboardLayout` 内容区）
- 暴露 `useHasPermission(code): boolean`（超管恒 true）与 `menus` 数据
- Mock 模式（`VITE_USE_MOCK=true`）：`mock/data/system.ts` 同步为 68 条新目录（补 `type/module/route` 字段），mock 返回全量权限（等价超管），开发体验不变

**2. 菜单过滤**

```
侧边栏渲染 = 遍历 menus（后端下发，按 module 分组 + route）
  子项可见 = menus 中存在对应 code
  分组可见 = 该分组下 ≥1 个子项可见
  当前路由无对应菜单权限时：页面由路由守卫拦截（见 4）
```

**3. 按钮控制**

- `PermissionGate` 组件（`app/src/components/PermissionGate.tsx`）：
  ```tsx
  <PermissionGate code="agent:delete">
    <Button>删除</Button>
  </PermissionGate>
  ```
  无权限**不渲染**（非置灰）。按 2.3 对照表包裹列表行操作、详情页操作、发布/回滚按钮
- 侧边栏底部用户区现状硬编码"管理员/admin@example.com"，改为读取 `/users/me` 真实登录用户（username + email），退出逻辑不变

**4. 路由守卫升级**

- `AuthGuard`（未登录 → `/login`）保留
- 新增**菜单权限守卫**：按 2.3 路由→菜单码映射，进入路由时校验 `menus` 是否含该码；无权限 → 重定向 `/`（工作台）+ toast"无访问权限"
- 直接 URL 访问无权限页面：即使绕过守卫，数据请求被后端 40301 拦截，页面展示统一 403 空态（图标 + 文案 + "联系管理员"），不白屏

**5. 403 双通道统一处理（apiClient 改造）**

现状 apiClient 只识别 transport 层 401、对 `code≠200` 一律 throw 后由页面 catch 静默吞掉。V2 改造：

| 通道 | 触发 | apiClient 行为 |
|------|------|---------------|
| HTTP 401（transport） | token 缺失/过期/非法 | 清 token → 跳 `/login`（现状逻辑保留） |
| HTTP 403（transport） | 账号停用（3.3） | 清 token → toast"账号已停用" → 跳 `/login` |
| HTTP 200 + code=40301 | 权限不足（4.2） | toast"无权限执行该操作"，**不**跳登录、**不**清 token |
| HTTP 200 + 其他 code≠200 | 业务错误 | 维持现状（throw，页面 catch） |

> 40301 是"请求被拒但登录有效"，必须与 401/transport-403 的"登录态失效"区分，否则用户会被误踢回登录页。

### 4.4 权限管理页面的联动

- "角色管理 → 分配权限"弹窗：按 `module` 分组的**树形勾选**（菜单权限为组内父节点，操作权限为子节点；勾选父级自动带出该模块全部操作码——纯前端便捷交互，后端仍存打平的权限码集合）
- "权限管理"列表新增 `type` 列（菜单/操作标签）与 `module` 列；创建权限时选 type + module，权限码自动拼接
- 删除角色：角色下仍有用户时二次确认（现状已有）；删除权限：被角色引用时级联删除授权行（ondelete=CASCADE，现状已有），仅确认提示

### 4.5 存量数据迁移与演示数据

**权限目录迁移（针对已灌入 12 条通配码的存量库）**

1. 新增 alembic 迁移：`permissions` 加 `type/module/route` 三列 + 按 2.2 目录插入 68 条新权限行
2. **旧行处置**：`user:list`/`role:list`/`permission:list` 三条保留（补 type=action、module=system）；其余 9 条通配行（`agent:*` 等）标记删除——迁移脚本按 code 将 `role_permissions` 中引用旧通配码的授权行重绑到该模块对应的新操作码后删除旧行（admin 角色全量授权语义不变）
3. `init_data.py::seed_auth` 现状"users 非空即整体跳过"守卫**重写为逐行幂等**：缺哪条权限行补哪条、缺哪个角色建哪个、不触碰已有人工配置的角色授权集合
4. 全新环境：直接按 68 条目录建表灌数，无旧行

**演示账号**

- `init_data.py` 新增演示用户 `operator/123456`（绑定 operator 角色），供验收场景 1/2 直接使用；admin 维持 `admin/123456`

---

## 五、验收标准（DoD）

1. **认证**：错误验证码 → 10001/10002（失效/错误）；错误用户名或密码 → 10003；停用账号 → 10004；token 过期 → transport 401 → 前端清 token 跳登录；停用账号旧会话请求 → transport 403 → toast 后跳登录
2. **菜单**：创建仅含 `menu:agent:list` + `agent:create` 的测试角色，新用户登录后侧边栏仅"工作台 + Agent 管理"；Agent 列表页有"新建"无"删除"；operator 演示账号侧边栏无"系统管理"分组
3. **双层控制**：第 2 条用户绕过前端直接调 `DELETE /api/v1/agents/{id}` → HTTP 200 + code=40301；匿名调用同一接口（无 token）→ 401
4. **即时生效**：管理员取消 operator 的 `agent:update`，小王**刷新页面**后编辑按钮消失，下一次写请求被 40301 拦截
5. **超管**：`is_superuser` 用户全菜单全按钮可用；`/users/me/permissions` 返回 `is_superuser: true`
6. **覆盖核对**：2.3 对照表中**有挂载路由**的权限码逐条核对无遗漏（"无路由"码不验收）；`start.bat` 一键启动后 `admin/123456` 登录全功能可用、`operator/123456` 按 operator 权限矩阵可用
7. **Mock 回归**：`VITE_USE_MOCK=true` 下 68 条目录全量可见，菜单/按钮无隐藏，原 mock 开发流程不破坏

---

## 六、方案权衡（Approaches）

菜单授权粒度考虑过三种：

| 方案 | 内容 | 取舍 |
|------|------|------|
| A 模块级 | 每模块 1 条菜单权限（~9 条），按钮级照做 | 配置最省，但无法"放行对话日志、隐藏数据统计"，粒度太粗 |
| B 菜单节点级（**选定**） | 侧边栏每个可点节点一条 `menu:*`（~25 条），父分组按子项推导显隐 | 与前端侧边栏 1:1 对应；成本只是权限数据量（68 行）+ 三列扩展，无额外代码路径 |
| C 权限内嵌路由 | 不扩表，菜单可见性编码进角色 JSON 字段 | 无独立权限表可审计/增删，违背 RBAC 三表模型，弃 |

选定 B 的理由：权限目录是**数据**（insert + 三列），`Permission.module` 支撑角色授权弹窗的模块树形化；`route` 列让菜单树由 DB 生成，前后端单一事实来源。

其余关键决策（V2 明确约定，实现者无需再议）：

- 权限**每请求实时计算**，不写 token（多一次 selectin，换来权限变更/账号停用即时生效）
- 读路由本期不挂认证、写路由全挂（3.4）；读拦截留下一迭代，文档明示
- 403 双通道：transport 403 = 登录态问题（踢登录页）；BizException 40301 = 权限不足（toast 留原页）（4.3）
- 旧通配权限行迁移重绑而非直接删（4.5），保证存量库 admin/operator 授权语义不丢
- 业务模块功能需求（V1 第九章非 RBAC 部分）不在本文档，按 V1 待办推进

---

## 七、交付物与落地顺序（供实施参考）

1. `Permission` 三列扩展 + alembic 迁移（含 68 条目录插入、旧行重绑删除）+ `init_data.py` 幂等重写与 operator 演示账号
2. 后端：`/users/me/permissions`、`require_permission` 依赖、6 个业务模块写路由补挂认证与权限依赖、auth 错误码对齐 3.2、`get_current_user` 改 transport 层 401/403
3. 前端：apiClient 403 双通道改造 → `PermissionProvider` + `useHasPermission` + `PermissionGate` → 菜单过滤 + 路由守卫升级 + 侧边栏真实用户 → 403 空态
4. 角色分配权限弹窗树形化、权限列表页新列
5. mock 目录同步 68 条 → 按第五章 DoD 逐条验收（含 mock 回归）
