# marsdb-go

Go bindings for [MarsDB](https://github.com/knoguchi/marsdb), an embeddable
property-graph database with an openCypher query subset. Unlike
`marsdb-python` (PyO3, in-process), Go has no equivalent in-process FFI
story with Rust, so this binding goes through a small C ABI crate,
[`marsdb-capi`](https://github.com/knoguchi/marsdb/tree/main/marsdb-capi),
via cgo. Results
travel over the C ABI's binary batch lane — one cgo crossing per query
returns the whole result as a compact blob (interned names, varint
ints; format spec in `marsdb.h`), decoded by a pure-Go stdlib-only
decoder — so the per-call cgo tax is paid once per query, not once per
value.

**No tagged release yet.** Use it by building `marsdb-capi` from the
[marsdb](https://github.com/knoguchi/marsdb) repo and pointing cgo at it.

## Build

Two steps: build the Rust cdylib in a marsdb checkout, then build this
module against it. The C header (`marsdb.h`) is vendored in
[`include/`](./include); only the library location is yours to supply,
via `CGO_LDFLAGS`.

```
# 1. In a marsdb checkout: build marsdb-capi
#    (produces target/debug/libmarsdb_capi.dylib on macOS, .so on Linux)
cargo build -p marsdb-capi

# 2. In this repo: build/test against it
export CGO_LDFLAGS="-L/path/to/marsdb/target/debug"
go build ./...
go test ./...
```

At runtime the shared library must be findable — on macOS the dylib's
install name is the absolute build path so a same-machine build just
works; on Linux add it to the loader path:

```
LD_LIBRARY_PATH=/path/to/marsdb/target/debug go test ./...
```

For a release build of the C ABI, point `CGO_LDFLAGS` at
`target/release` instead.

### macOS linking notes

The `.dylib`'s install name (`otool -L target/debug/libmarsdb_capi.dylib`)
is the absolute build path Cargo just produced it at
(`.../target/debug/deps/libmarsdb_capi.dylib`), not an `@rpath`-relative
one. That's enough for `go build`/`go test`/`go run` to link and run
correctly from this checkout, since the path is real and stays valid as
long as `target/` isn't moved or deleted out from under a build you've
already linked against. It is **not** yet set up to produce a Go binary
that's redistributable to a machine without this exact `target/` layout —
doing that would mean either statically linking `libmarsdb_capi.a`
(the `staticlib` output already exists; cgo can be pointed at it in place
of the `.dylib`) or re-pointing the dylib's install name at `@rpath` with
`install_name_tool -id @rpath/libmarsdb_capi.dylib` and passing
`-Wl,-rpath,...` at Go link time. Neither is done here — this first pass
only targets same-checkout local builds.

## Usage

```go
package main

import (
	"fmt"
	"log"

	marsdb "github.com/knoguchi/marsdb-go"
)

func main() {
	db, err := marsdb.InMemory() // or marsdb.Open("path/to.db")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	if _, err := db.Execute("CREATE (a:Person {name: 'Alice'})-[:KNOWS]->(b:Person {name: 'Bob'})"); err != nil {
		log.Fatal(err)
	}

	rows, err := db.Execute("MATCH (n:Person) RETURN n.name AS name ORDER BY n.name")
	if err != nil {
		log.Fatal(err)
	}
	for _, row := range rows {
		fmt.Println(row["name"])
	}
	// Alice
	// Bob
}
```

A runnable copy of this lives in [`examples/basic`](./examples/basic):

```
CGO_LDFLAGS="-L/path/to/marsdb/target/debug" go run ./examples/basic
```

`Execute` returns `[]map[string]any`, one map per matched row keyed by
column name — the same dict-per-row shape as `marsdb-python`. A returned
node decodes as `map[string]any{"__type": "node", "id": ..., "labels":
[]any{...}, "props": map[string]any{...}}`; an edge similarly with
`"__type": "edge"` plus `"src"`/`"dst"`. Integer properties and IDs retain
their full precision as `int64` (or `uint64` for an ID above `int64`'s range),
while fractional values are `float64`. Dates and durations are returned as
canonical ISO-8601 strings such as `"1984-10-11"` and `"P1M2D"`.

## Parameterized queries

`ExecuteWithParams` resolves `$name` placeholders — no string
concatenation, no escaping bugs:

```go
rows, err := db.ExecuteWithParams(
	"MATCH (p:Person {name: $name}) RETURN p.age AS age",
	map[string]any{"name": `O'Hara "Ada"`},
)
```

Values may be nil, bool, any integer/float type, string, or a FLAT
`[]any` of those (`WHERE x IN $list`). Nested lists and
`map[string]any` as parameter *values* are not supported through the
typed C ABI (map-shaped and nested data still round-trips fine in
results). `int64` values keep their full range end to end; a `uint64`
above `int64`'s range errors instead of silently rounding.

## Transactions

`BEGIN` / `COMMIT` / `ROLLBACK` are ordinary statements (`BEGIN
TRANSACTION` also accepted), so they work through `Execute` with nothing
binding-specific. One session per database handle; reads inside a
transaction see its own uncommitted writes; a statement that fails at
execution time rolls the whole transaction back.

```go
db.Execute("BEGIN")
db.Execute("CREATE (:Account {id: 1, balance: 100})")
db.Execute("CREATE (:Account {id: 2, balance: 0})")
db.Execute("COMMIT") // or ROLLBACK to discard both
```

## Schema introspection

```go
rows, _ := db.Execute("CALL db.labels()")
// [{label: Person, count: 2}]
rows, _ = db.Execute("CALL db.relationshipTypes()") // relationshipType, count
rows, _ = db.Execute("CALL db.propertyKeys()")      // propertyKey
rows, _ = db.Execute("CALL db.indexes()")           // label, property, unique
```

## Execution bounds

```go
rows, err := db.ExecuteWithOptions("MATCH (n) RETURN n", nil,
	marsdb.Options{MaxRows: 100000, Timeout: 5 * time.Second})
```

Both bounds are checked during evaluation — a runaway query errors at
the bound instead of materializing an unbounded result first.

## Streaming (bulk export)

```go
err := db.ExecuteStreaming("MATCH (n:Person) RETURN n.name AS name", nil, marsdb.Options{},
	func(row map[string]any) bool {
		fmt.Println(row["name"])
		return true // false stops the scan early
	})
```

Rows are pushed one at a time — bounded memory no matter how many rows
match. Accepts exactly the streamable shape (one plain `MATCH ...
RETURN`, `SKIP`/`LIMIT` fine) and errors for `ORDER BY`/aggregation/
`DISTINCT`/`WITH` — those must see all rows before emitting any, so
streaming them would be pretend; use `Execute`.

## What's not here yet

`execute_batch` (multi-statement, one transaction each) exists on the
Rust side but isn't wired through `marsdb-capi` or this package yet.

Arrow results live in the companion module
[`arrow/`](./arrow) (`github.com/knoguchi/marsdb-go/arrow`) — a separate
Go module so this one stays dependency-free (arrow-go is a heavyweight
dependency only columnar consumers should pay for). It imports the C
Data Interface stream zero-copy: ~1000x fewer Go-side allocations than
the batch lane on large results.

## License

Licensed under either of [Apache License, Version 2.0](./LICENSE-APACHE)
or [MIT license](./LICENSE-MIT) at your option, same as the rest of
MarsDB.
