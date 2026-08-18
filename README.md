# dsh-session-delete

为 DeepSeek Harness 增加「删除会话」功能的插件。在会话记录（侧栏会话行的 `...` 菜单）中，除已有的 **重命名 / 分叉会话 / 归档会话** 之外，新增 **删除会话** 项；同时提供会话头部垃圾桶按钮与 Agent 工具 `workbench_session_delete`。删除是彻底删除：会话日志、投影缓存与工作区记账一并移除，运行中的会话会先停止再删除。

## 功能

- **侧栏会话行 `...` 菜单新增「删除会话」**：与已有的 重命名 / 分叉会话 / 归档会话 并列（DOM 注入，见下文设计说明）
- 会话头部垃圾桶按钮（`conversation.session.header.actions` slot）
- 风险确认弹窗（`RiskConfirmation` 风格：需勾选「我已了解后果」后才可确认）
- 删除链路：会话日志目录 + 投影缓存 + 工作区记账（经活动 storageDomain，内存/磁盘一致）
- `workbench_session_delete` 工具：Agent 可直接删除会话
- 中英文适配（跟随界面语言，切换即时生效）

## 兼容性

- 已验证：DeepSeek Harness `0.1.0-rc.7`（web 界面，macOS）
- 理论上兼容一切基于 web 前端的 dsh 套壳客户端
- 删除为**物理删除**，不可恢复；归档会话（隐藏而非删除）不在本插件范围内

## 安装

### 方式一：从 GitHub 安装（推荐）

```sh
dsh plugin --profile <profile> add github:agent-lawyer/dsh-plugin-session-delete
```

或使用 git 地址：

```sh
dsh plugin --profile <profile> add https://github.com/agent-lawyer/dsh-plugin-session-delete.git
```

### 方式二：从本地目录安装（开发调试）

```sh
dsh plugin --profile <profile> add file:/abs/path/to/dsh-session-delete
```

### 方式三：npm 包安装

```sh
dsh plugin --profile <profile> add dsh-plugin-session-delete
```

### 生效

重启 profile 生效（web 端：重启 `dsh web` 进程后刷新页面）。

> 需要 `pnpm` 在 PATH 上（`dsh plugin` 通过 pnpm 转发）。安装后插件包会被 pnpm 链接进 profile，插件包中的 `cordis.patch.yml`（`dsh.bundle.patch` 声明的补丁层）自动把 `session-delete` 行插入组合树，无需手工编辑 profile 配置。
>
> 卸载：`dsh plugin --profile <profile> remove dsh-session-delete`，然后重启 profile。

## 插件结构

```
dsh-session-delete/
├── package.json          # dsh.bundle.patch + dsh.client 声明（双面插件）
├── cordis.patch.yml      # 补丁层：插入 session-delete 插件行
└── src/
    ├── index.js          # Host 半面：删除端点、会话列表端点、Agent 工具
    └── client.js         # Client 半面：菜单注入、删除弹窗、头部按钮
```

### package.json 关键字段

```jsonc
{
  "dsh": {
    "bundle": { "patch": "./cordis.patch.yml" },  // 组合树补丁层
    "client": {
      "inject": ["@deepseek-ai/dsh-client-runtime"],
      "platform": "web"                           // 浏览器插件（dsh.client 行）
    }
  },
  "exports": {
    ".": "./src/index.js",      // Host 入口
    "./client": "./src/client.js" // 浏览器 bundle 入口
  }
}
```

## 工作原理

### Host 半面（`src/index.js`）

删除在 Host 上完成，保证内存状态与磁盘单元一致（不会在下次 flush 时「复活」）：

1. **校验** sessionId（uuid 或 `session-<uuid>` 两种拼写）。
2. **停止运行中的 Agent**：`ctx.agents.get(id)` 存在则 `cancel({ kind: 'user' })` 并等待 quiescence（15s 超时兜底）。
3. **flush 活动会话**：先排空待写事件，使后续 dispose 阶段不会回写/重建日志目录。
4. **从内存 store 摘除**：经 `detachEntered`（store 自身的 teardown 路径），让 Host 会话列表不再返回该会话。
5. **删除磁盘日志目录**：`~/.dsh/sessions/<slug>/<id>/`，扫描全部 slug 目录并对两种 id 拼写各删一次；先删日志并确认成功后，再动工作区记账，避免半删除会话掉进「未分组」。
6. **删除投影缓存行**：storageDomain `session_projcache` → table `sessions`。
7. **删除工作区记账**：storageDomain `workspace` → table `workspaces` 的 `sessionIds` + global `archivedSessionIds`。仅在日志确认已删后进行。
8. 兜底：三遍清扫（dispose 竞态可能重建目录），仍残留则返回 500，不动工作区记账。

对外暴露：

- `GET /__session-delete/list` — 轻量会话列表（id/title/running），供客户端按标题解析 sessionId（侧栏 DOM 不携带 id）。
- `POST /__session-delete/delete` — `{ sessionId }`，执行上述删除链路。
- `workbench_session_delete` Agent 工具（`ctx.tools.register` + `defineTool`），走同一删除核心。

`webServer` 是可选服务：无 web 面的 profile（纯终端）不会挂起，路由通过 `ctx.inject(['webServer'], …)` 在服务出现时注册，并随插件 fiber 回收。

### Client 半面（`src/client.js`）

按 client-modules 协议以经典脚本注册：`window.__ModuleLoader__.load({ id, factory })`，factory 返回 `{ apply, inject: ['slots'] }`；全部使用 `React.createElement`，无 JSX。

**侧栏菜单项（核心需求）**：rc.7 的会话行 `...` 菜单（重命名/分叉/归档）在 `dsh-client-ui-workspace` 内是硬编码的，没有扩展 slot。因此插件在 DOM 层注入：`MutationObserver` 监听 `document.body`，当出现 `[role=menu]` 且存在带 `menuOpen` 类的会话行（`[class*=sessionRow]`）时，在菜单末尾追加分隔线与红色「删除会话」项。点击时把该行标题（`[class*=title]`）dispatch 为窗口事件 `dsh:session-delete` —— **不切换当前会话**。

**删除弹窗**：注册进 `shell.overlay`（root 作用域的 list slot，additive）。监听 `dsh:session-delete` 事件，按标题从客户端 `sessions.list.getSnapshot().byId` 解析 sessionId（精确 → 去 fork 后缀 → 包含，三级匹配）；store 未命中则回退 `GET /__session-delete/list`。弹窗展示会话名 + id + 运行警告，勾选确认后 `POST /__session-delete/delete`，成功后 `refreshList()` 原地刷新侧栏（不刷新页面）；若删除的是当前会话，自动打开剩余的第一个会话。

**头部垃圾桶按钮**：注册进 `conversation.session.header.actions`（list slot，order 30，框架 session kit 提供 `sessionId`/`useSessions`），点击直接带 id dispatch 同一事件。

**i18n**：zh/en 字典经 `locale.register(NS, { zh, en })` 注册，slot 组件声明 `locale: NS` 获得 `t` seat（切换语言即时重渲）；DOM 注入的菜单项通过 `locale/change` 事件刷新文案；无 locale 服务的环境按浏览器语言回退内置字典。

## 安装后验证

1. 重启 profile，刷新页面。
2. 侧栏某会话行悬停 → 点 `...` → 菜单末尾出现红色「删除会话」。
3. 点击弹出确认框：显示会话名与 id；运行中的会话显示黄色警告。勾选后「删除」可用。
4. 确认后该行从侧栏消失，日志目录 `~/.dsh/sessions/<slug>/<id>/`、投影缓存行与 `workspace.json` 记账均被清理。
5. 终端验证：`curl http://127.0.0.1:3080/__session-delete/list` 返回会话列表。

## 已知边界

- 菜单项依赖 ui-workspace 行结构（`sessionRow`/`menuOpen`/`title` 类名）。这是 rc.7 硬编码菜单下唯一不改源码的注入方式；上游若开放菜单 slot，可改为注册式实现。
- 删除是物理删除，不可恢复；归档会话（隐藏而非删除）不在本插件范围内。
- 工具名 `workbench_session_delete` 与同类插件（如 `dsh-plugin-session-delete`）冲突时，改名后重新 `dsh plugin` 安装即可。

## 许可

MIT
