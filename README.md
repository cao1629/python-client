# python-client

Python bindings (via pybind11) for the seekdb-client C library at `~/repo/seekdb-client/`.

The Python surface deliberately mirrors seekdb's `ob_embed_impl.cpp` — module-level `open` / `open_with_service` / `connect`, plus `Connection` / `Cursor` classes. Difference: this binds the **out-of-process** seekdb-client (which spawns a seekdb server per `db_dir` and talks MySQL wire protocol over Unix-domain socket / named pipe), whereas `ob_embed_impl.cpp` binds the in-process embed engine.

## Layout

```
python-client/
├── CMakeLists.txt
├── README.md
├── compile_commands.json -> build/compile_commands.json
├── src/
│   └── bindings.cpp       # pybind11 module (`seekdb_pyclient`)
└── tests/
    └── test.py            # open → connect → cursor → execute → fetchall
```

## Build

Prereqs on dev:

```
pip install --user pybind11
# python3-dev / python3-devel installed for the chosen interpreter
# ~/repo/seekdb-client built (libseekdb_client.so present)
```

Then:

```
cd ~/python-client
cmake -B build -DPython3_EXECUTABLE=$(which python3.8) \
               -DSEEKDB_CLIENT_DIR=$HOME/repo/seekdb-client
cmake --build build -j
```

Result: `build/seekdb_pyclient.cpython-3X-*.so` (RPATH-baked, finds `libseekdb_client.so` automatically).

## Test

`SEEKDB_BIN` must point at the seekdb server binary — seekdb-client's `seekdb_open` spawns it.

```
SEEKDB_BIN=/path/to/seekdb-server \
SEEKDB_DB=/tmp/seekdb_smoke_db \
PYTHONPATH=$HOME/python-client/build \
python3.8 tests/test.py
```

## Surface

```python
import seekdb_pyclient as sc

sc.open(db_dir="./seekdb.db")                    # spawn server, open engine
# or:
sc.open_with_service(db_dir="./seekdb.db", port=2881)

conn = sc.connect(database="test", autocommit=False)
conn.begin() / .commit() / .rollback()

cur = conn.cursor()
nrows = cur.execute("SELECT ...")
row  = cur.fetchone()                            # tuple or None
rows = cur.fetchall()                            # list[tuple]
cur.close()
conn.close()
```

`SEEKDB_BIN` env var supplies the server-binary path (the embed API doesn't need this; seekdb-client does because it spawns the server). Engine cleanup runs automatically at interpreter exit via `atexit.register(close)`.

Raises `sc.SeekdbError(code=N)` on any non-zero return code from the C API.

## Mapping to ob_embed_impl.cpp

| ob_embed_impl.cpp | This module |
|---|---|
| `m.def("open", &ObLiteEmbed::open, ...)` | `m.def("open", &gs::open, ...)` → `seekdb_open(SEEKDB_BIN, db_dir, 0, ...)` |
| `m.def("open_with_service", ...)` | `seekdb_open(SEEKDB_BIN, db_dir, port, ...)` |
| `m.def("connect", &ObLiteEmbed::connect, ...)` | `seekdb_connect(g_handle, ...)` |
| `Connection.cursor/begin/commit/rollback/close` | `seekdb_trx_begin/commit/rollback`, `seekdb_disconnect` |
| `Cursor.execute/fetchone/fetchall/close` | `seekdb_query` + `seekdb_result_next` + typed getters; `seekdb_result_free` |
| `atexit.register(ObLiteEmbed::close)` | `atexit.register(seekdb_close)` |

## Not yet bound

- Prepared statements (`seekdb_stmt_*`) — the C API has them but `Cursor` doesn't expose them yet.
- `Cursor.fetchone()` / `fetchall()` only emit INT64 / FLOAT — the C library doesn't yet expose typed getters for varchar / decimal / date / timestamp.
- `seekdb_query`'s `affected_rows` semantics — `Cursor.execute` currently returns `seekdb_result_row_count`, which is the SELECT row count, not strictly "affected rows" for INSERT/UPDATE.
- Error messages — the C API only returns an `int` code; `SeekdbError` carries that code but no message text.
