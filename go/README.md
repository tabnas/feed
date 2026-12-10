# feed (Go)

A Go port of [`@tabnas/feed`](https://github.com/tabnas/feed), a
[`tabnas`](https://github.com/tabnas/parser) plugin (built on
[`xml`](https://github.com/tabnas/xml)) that parses syndication feeds
(**RSS 0.90, 0.91, 0.92, 1.0, 2.0** and **Atom 0.3, 1.0**) into typed
Go structs. By default every dialect is normalised to an Atom-shaped
result, so the same downstream code can consume feeds from any source.

The output JSON shape matches the TypeScript implementation exactly
(both pass the shared [`../test/spec/`](../test/spec/) fixtures).

## Install

```bash
go get github.com/tabnas/feed/go
```

## One tiny example

```go
package main

import (
    "fmt"

    tabnasfeed "github.com/tabnas/feed/go"
    tabnas "github.com/tabnas/parser/go"
)

func main() {
    j := tabnas.Make()
    if err := j.UseDefaults(tabnasfeed.Feed, tabnasfeed.Defaults); err != nil {
        panic(err)
    }
    got, err := j.Parse(`<rss version="2.0"><channel><title>My Blog</title></channel></rss>`)
    if err != nil {
        panic(err)
    }
    f := got.(tabnasfeed.AtomFeed)
    fmt.Println(f.Title.Value) // My Blog
    fmt.Println(f.Format)      // atom
}
```

The input was RSS 2.0 but `f` is an `AtomFeed`: `Title` is an
`*AtomText` (carrying its content type), and the whole struct follows
RFC 4287. Pass `map[string]any{"format": "native"}` to keep the source
dialect's struct, or `"raw"` for the underlying `map[string]any` XML
element tree.

`tabnasfeed.Make()` builds the same parser and declares the engine's
window option on it, so `ParseReader` reads a feed from a reader a
window at a time rather than whole. The
[reference](doc/reference.md#registration-and-the-parse-entry) has the
details.

## Documentation

Full docs follow the four [Diátaxis](https://diataxis.fr) quadrants:

- [Tutorial](doc/tutorial.md). Your first feed parse, step by step.
- [How-to guide](doc/guide.md). Recipes: native shape, raw tree,
  dialect detection, error handling.
- [Reference](doc/reference.md). The API, the `format` option, the
  Atom/native structs, mapping tables, and the accepted grammar.
- [Concepts](doc/concepts.md). Why it defaults to Atom, what
  conversion loses, and the **differences from the TS version**.

The project [main README](../README.md) covers all three languages side by
side; the TypeScript implementation is in [`../ts/`](../ts/).

## Testing

```bash
go test -count=1 ./...
```

Runs the shared `.tsv` fixtures in [`../test/spec/`](../test/spec/), the
vendored well-formed corpus in
[`../test/feedparser-wellformed/`](../test/feedparser-wellformed/), and the
full `rubys/feedvalidator` conformance corpus. The last is fetched, not
committed; run `make fetch` from the repo root, or let the test fetch it on
demand. It never skips when the corpus is absent; it fails.

Pass `-count=1`: all three of those live above the Go module root, so Go does
not treat them as test inputs and would otherwise replay a cached pass.

`go test` resolves every module at the version `go.mod` names, from the
module proxy, as CI does. Where the `link.sh` script from `tabnas/admin`
has written a `go.work` one level up for local work, `go test` here
resolves the sibling `@tabnas/xml` checkout through it instead;
`GOWORK=off go test` resolves the published module.
The two are not interchangeable; check with
`go list -m github.com/tabnas/xml/go`.

## License

MIT. Copyright (c) Richard Rodger and contributors.
