# Upgrading to lovia 0.9.369

[中文](upgrade-lovia-0.9.369-zh.md)

lovia-db-agent now requires `lovia[web]>=0.9.369` (it was `>=0.9.349`). One change in between
breaks the app as it was: lovia 0.9.369 made the workspace a plugin and removed
`Agent(workspace=)`, so an older checkout fails at startup on a newer lovia. `config.yaml` is
unchanged.

To upgrade an existing checkout:

```bash
cp .data/chats.db .data/chats.db.bak   # only needed if you may roll back
uv pip install -e ".[dev]" --upgrade-package lovia
```

## Required changes

### Dependency floor

```toml
"lovia[web]>=0.9.369",
```

### The workspace is a plugin, listed first (lovia 0.9.369)

`Agent(workspace=...)` is gone; passing it raises
`TypeError: Agent.__init__() got an unexpected keyword argument 'workspace'`. A workspace now goes
in `plugins`, and it goes **first**: plugins are set up in list order and the workspace's setup
is what sets `ctx.workspace`, so a plugin listed before it would find `None` there in its own
setup. An agent has one workspace; a second is a `UserError`.

`db_agent/app.py` now builds the list as `[workspace, SQLDatabase, Skills, Memory]`, with the
workspace left out when `workspace: false`. Code that read `agent.workspace` uses
`lovia.workspace.workspace_of(agent)` instead, as `tests/test_app.py` now does.

If you build the agent yourself:

```python
# before
Agent(..., plugins=[db, ...], workspace=Workspace.local(root, mode="coding"))

# now
Agent(..., plugins=[Workspace.local(root, mode="coding"), db, ...])
```

## If you customized the app

- **Back up `chats.db` before the first start.** As with earlier upgrades, assume an older lovia
  cannot open the file once the new one has.
- **Anthropic prompt caching is on by default against the official API (lovia 0.9.368).** Through
  a gateway nothing changes. The system prompt still carries the date only, so it stays cacheable
  for a day.
- **The HTTP API renamed a few fields (lovia 0.9.363).** Only relevant if you call the API
  yourself rather than through the bundled page: the workspace routes, `/api/memory` and
  `/api/skills` take `?session_id=` instead of `?session=`; a new chat's directory is
  `workspace_root`; `/api/info`'s `features` lost the always-true `scheduling` and `events`; a
  run's error is `{message, code}` or `null` everywhere (`error_code` is folded in).
- **The page's extension API renamed (lovia 0.9.363).** `ChatUI(empty_*)` is `welcome_*` (done in
  the previous commit), `lovia.openSession` is `lovia.openChat`, the `session` event is `chat`,
  `lovia.registerToolView` is `lovia.registerToolCard`, and `lovia.d.ts`'s types are prefixed
  `Lovia`. The app's template adds only a CSP `<meta>`, so nothing here used them. `ui_result` and
  `registerRenderer` now refuse kinds that start with `lovia.`; this app's are `table` and
  `chart`.
- **`lovia.eval` is removed (0.9.367)**, and MCP's `auto_reconnect` is gone (0.9.363): a server
  that drops mid-run is reported as a tool error. `MCP` is importable from `lovia` (0.9.364).
  `SkillsError` is a `LoviaError` now, so `except LoviaError` catches a bad skills directory.

## Verification

- `pytest` with `DB_AGENT_TEST_PG_URL` set (a local PostgreSQL loaded with the demo data):
  177 passed, 5 skipped. The skipped ones are the MySQL integration module: no MySQL was
  available locally, so it was not run for this upgrade. CI runs it.
- `ruff check .`, `ruff format --check .` and `mypy` are clean.
- With memory and the workspace on (the defaults), the app serves the page, and one scripted run
  through `/api/chat` wrote a file into the workspace and queried PostgreSQL.

## Rolling back

Set the floor back to `>=0.9.349`, restore the previous `db_agent/app.py` and `tests/test_app.py`,
reinstall with `uv pip install "lovia[web]==0.9.349"`, and restore `chats.db` from the backup.
