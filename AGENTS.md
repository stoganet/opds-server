# opds-server

Flask OPDS feed over a Chaptarr ebook folder. Stdlib-only epub handling, on purpose.

- `opds_server/catalog.py`: filesystem and epub inspection, no Flask.
- `opds_server/feed.py`: pure XML feed builder.
- `opds_server/app.py`: thin Flask routes.

## Rules

- Epubs are untrusted input.
- Book ids are URL-quoted paths under `BOOKS_ROOT`. `resolve_id()` is the only id-to-path function and keeps the `root not in candidate.parents` traversal guard.
- XML is parsed only through `_parse_xml()`, which rejects `<!DOCTYPE`.
- Cover content types come from the image's extension inside the epub. `EXT_CONTENT_TYPES` and `CONTENT_TYPE_EXTENSIONS` stay in sync.
- Downloads use `send_file(..., conditional=True)` so Range requests work.
- No caching layer, by design.

## Commands

```bash
python -m venv .venv && .venv/bin/pip install -e ".[dev]"
.venv/bin/pytest -q
.venv/bin/ruff check .
```

## Code review

A broken rule above is Important. Everything else is a Nit at most, five per review, then "plus N similar items". Skip formatting (ruff runs in CI), missing caching and `tests/fixtures/`. If every finding is a nit, start the summary with "No blocking issues."
