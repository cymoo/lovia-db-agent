# 升级到 lovia 0.9.369

[English](upgrade-lovia-0.9.369.md)

lovia-db-agent 现在要求 `lovia[web]>=0.9.369`（原来是 `>=0.9.349`）。这之间有一处改动会让旧代码
跑不起来：lovia 0.9.369 把工作区改成了插件，移除了 `Agent(workspace=)`，旧的检出在新版 lovia 上
启动就报错。`config.yaml` 不用改。

升级已有的检出：

```bash
cp .data/chats.db .data/chats.db.bak   # 只有可能回退时才需要
uv pip install -e ".[dev]" --upgrade-package lovia
```

## 必须改的

### 依赖下限

```toml
"lovia[web]>=0.9.369",
```

### 工作区是插件，放在第一个（lovia 0.9.369）

`Agent(workspace=...)` 没有了，传了会报
`TypeError: Agent.__init__() got an unexpected keyword argument 'workspace'`。工作区现在放进
`plugins`，并且**放第一个**：插件按列表顺序初始化，`ctx.workspace` 是工作区在自己的 setup 里设置的，
排在它前面的插件在自己的 setup 里读到的是 `None`。一个 agent 只能有一个工作区，第二个会报 `UserError`。

`db_agent/app.py` 现在按 `[工作区, SQLDatabase, Skills, Memory]` 组装，`workspace: false` 时不放工作区。
原来读 `agent.workspace` 的代码改用 `lovia.workspace.workspace_of(agent)`，`tests/test_app.py` 已经这样改。

自己组装 agent 的话：

```python
# 之前
Agent(..., plugins=[db, ...], workspace=Workspace.local(root, mode="coding"))

# 现在
Agent(..., plugins=[Workspace.local(root, mode="coding"), db, ...])
```

## 自定义过应用的话

- **第一次启动前备份 `chats.db`。** 和以前的升级一样，按“新版 lovia 打开过之后旧版打不开”来对待。
- **连官方 Anthropic 接口时默认开启 prompt caching（lovia 0.9.368）。** 经网关访问时不变。系统提示里
  仍然只放日期，一天之内都能命中缓存。
- **HTTP API 改了几个字段名（lovia 0.9.363）。** 只影响自己直接调 API 的代码，自带页面不受影响：工作区
  相关路由、`/api/memory`、`/api/skills` 的 `?session=` 改成 `?session_id=`；新建对话的目录改叫
  `workspace_root`；`/api/info` 的 `features` 去掉了恒为真的 `scheduling` 和 `events`；运行错误统一为
  `{message, code}` 或 `null`（`error_code` 并了进去）。
- **页面扩展 API 改名（lovia 0.9.363）。** `ChatUI(empty_*)` 改成 `welcome_*`（上一次提交已改），
  `lovia.openSession` 改成 `lovia.openChat`，`session` 事件改成 `chat`，`lovia.registerToolView` 改成
  `lovia.registerToolCard`，`lovia.d.ts` 里的类型都加了 `Lovia` 前缀。本应用的模板只加了一个 CSP
  `<meta>`，没有用到这些。`ui_result` 和 `registerRenderer` 现在拒绝以 `lovia.` 开头的 kind；本应用用的是
  `table` 和 `chart`。
- **`lovia.eval` 移除了（0.9.367）**，MCP 的 `auto_reconnect` 也没有了（0.9.363）：运行中断开的服务会作为
  工具错误报告。`MCP` 可以直接从 `lovia` 导入（0.9.364）。`SkillsError` 现在是 `LoviaError`，
  `except LoviaError` 能接住技能目录的错误。

## 验证

- 设置 `DB_AGENT_TEST_PG_URL`（本地 PostgreSQL，已导入演示数据）运行 `pytest`：177 个通过，5 个跳过。
  跳过的是 MySQL 集成测试模块：本地没有 MySQL，这次升级没有跑，CI 会跑。
- `ruff check .`、`ruff format --check .`、`mypy` 都没有问题。
- 记忆和工作区都开着（默认）时，应用能打开页面；经 `/api/chat` 跑一轮脚本化的对话，往工作区写了一个
  文件，也查询了 PostgreSQL。

## 回退

把下限改回 `>=0.9.349`，恢复旧的 `db_agent/app.py` 和 `tests/test_app.py`，用
`uv pip install "lovia[web]==0.9.349"` 重新安装，再从备份恢复 `chats.db`。
