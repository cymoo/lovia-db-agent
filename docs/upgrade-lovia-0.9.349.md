# Upgrading to lovia 0.9.349

[中文](upgrade-lovia-0.9.349-zh.md)

lovia-db-agent now requires `lovia[web]>=0.9.349` (it was `>=0.9.235`). One change in between
breaks the app as it was: lovia 0.9.311 removed the Memory options this app passed, so an older
checkout fails at startup on a newer lovia. `config.yaml` is unchanged.

To upgrade an existing checkout:

```bash
cp .data/chats.db .data/chats.db.bak   # only needed if you may roll back
uv pip install -e ".[dev]" --upgrade-package lovia
```

## Required changes

### Dependency floor

```toml
"lovia[web]>=0.9.349",
```

### Memory: the agent is the only writer of notes (lovia 0.9.311)

lovia removed `Memory(auto_curate=, curate_in_background=)` and `Memory.drain()`, together with
the background pass they controlled. `db_agent/app.py` now builds the plugin as
`Memory(settings.memory_dir, index=None)` and no longer waits for it at shutdown.

What the app does is what it did before: notes are written only when the model calls `remember`,
and chats are not archived. What is gone is the periodic tidy-up of the notes; edit them under
**Settings → Memory** when they need it.

If you copied the old call into your own code, drop the two arguments and the `drain()` call:
with them, startup raises `TypeError: Memory.__init__() got an unexpected keyword argument
'auto_curate'`.

## If you customized the app

- **Back up `chats.db` before the first start.** As with earlier upgrades, assume an older lovia
  cannot open the file once the new one has.
- **No token on loopback: the API answers local names only (lovia 0.9.317).** Started without
  `LOVIA_WEB_TOKEN` on `127.0.0.1`, a request whose `Host` is not `localhost` or a loopback
  address gets 403 `local_origin_required`. Behind a reverse proxy that forwards the public
  `Host`, set a token.
- **Outbound requests follow the system proxy by default** (lovia's change to its HTTP clients).
  It applies to the model connection; database connections are not affected.

## Verification

- `pytest`: 151 passed, 31 skipped. The skipped ones are the PostgreSQL and MySQL integration
  modules, which need `DB_AGENT_TEST_PG_URL` / `DB_AGENT_TEST_MYSQL_URL`; they were not run
  locally for this upgrade. CI runs them.
- `ruff check .`, `ruff format --check .` and `mypy` are clean.
- With memory on (the default), the app builds, serves the page and shuts down cleanly.

## Rolling back

Set the floor back to `>=0.9.235`, restore the previous `db_agent/app.py`, reinstall with
`uv pip install "lovia[web]==0.9.235"`, and restore `chats.db` from the backup.
