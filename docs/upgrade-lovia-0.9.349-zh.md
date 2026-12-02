# 升级到 lovia 0.9.349

[English](upgrade-lovia-0.9.349.md)

lovia-db-agent 现在要求 `lovia[web]>=0.9.349`（原来是 `>=0.9.235`）。这之间有一处改动会让旧代码
跑不起来：lovia 0.9.311 移除了本应用传给 Memory 的几个选项，旧的检出在新版 lovia 上启动就报错。
`config.yaml` 不用改。

升级已有的检出：

```bash
cp .data/chats.db .data/chats.db.bak   # 只有可能回退时才需要
uv pip install -e ".[dev]" --upgrade-package lovia
```

## 必须改的

### 依赖下限

```toml
"lovia[web]>=0.9.349",
```

### 记忆：笔记只由 agent 自己写（lovia 0.9.311）

lovia 移除了 `Memory(auto_curate=, curate_in_background=)` 和 `Memory.drain()`，以及它们控制的
后台整理。`db_agent/app.py` 现在用 `Memory(settings.memory_dir, index=None)` 构建插件，关停时
也不再等它。

应用的行为和以前一样：只有模型调用 `remember` 时才写笔记，对话不归档。少掉的是对笔记的定期整理；
需要时在 **设置 → 记忆** 里手动编辑。

如果你把旧的调用抄进了自己的代码，去掉这两个参数和 `drain()` 调用。不去掉的话，启动时会报
`TypeError: Memory.__init__() got an unexpected keyword argument 'auto_curate'`。

## 如果你定制过应用

- **第一次启动前备份 `chats.db`。** 和之前几次升级一样，按"新版打开过之后旧版打不开"来对待。
- **本机无 token 时，API 只应答本机名字（lovia 0.9.317）。** 不设 `LOVIA_WEB_TOKEN`、绑在
  `127.0.0.1` 上启动时，`Host` 不是 `localhost` 或回环地址的请求会得到 403
  `local_origin_required`。放在会转发公网 `Host` 的反向代理后面时，请设 token。
- **对外请求默认走系统代理**（lovia 对自己 HTTP 客户端的改动）。影响的是模型连接，数据库连接
  不受影响。

## 验证

- `pytest`：151 通过，31 跳过。跳过的是 PostgreSQL 和 MySQL 的集成测试，需要
  `DB_AGENT_TEST_PG_URL` / `DB_AGENT_TEST_MYSQL_URL`；这次升级没有在本地跑，CI 会跑。
- `ruff check .`、`ruff format --check .`、`mypy` 均无问题。
- 开着记忆（默认）时，应用能构建、能提供页面、能正常关停。

## 回退

把下限改回 `>=0.9.235`，恢复原来的 `db_agent/app.py`，用 `uv pip install "lovia[web]==0.9.235"`
重装，再从备份恢复 `chats.db`。
