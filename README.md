# @tabnas/feed

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/feed-npm.svg)](https://www.npmjs.com/package/@tabnas/feed)
[![CI](https://github.com/tabnas/feed/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/feed/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/feed-go.svg)](https://pkg.go.dev/github.com/tabnas/feed/go)
[![crates.io](https://tabnas.github.io/status/badges/feed-crate.svg)](https://crates.io/crates/tabnas-feed)
[![tabnas standard](https://tabnas.github.io/status/badges/feed-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

Parses RSS (0.90, 0.91, 0.92, 1.0, 2.0) and Atom (0.3, 1.0) syndication
feeds into a typed structure. By default every dialect is normalised to
a single **Atom-shaped** result, so the same downstream code can consume
feeds from any source. It is a plugin for the
[`tabnas`](https://github.com/tabnas/parser) parsing engine, built on top
of [`@tabnas/xml`](https://github.com/tabnas/xml), and ships in three
languages with identical output.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

## Install

```bash
# TypeScript / JavaScript
npm install @tabnas/feed @tabnas/parser @tabnas/xml

# Go
go get github.com/tabnas/feed/go

# Rust
cargo add tabnas-feed tabnas-xml tabnas-parser
```

The Rust crate is on crates.io as well, and one entry is not enough: the
crate's examples also name the engine, which is published as
`tabnas-parser`, and the XML grammar; [`rs/README.md`](rs/README.md) has
the three entries. It is those three that the Rust line installs.

## One tiny example

**TypeScript.** Hand in RSS, get Atom shape out:

```ts
import { Tabnas } from '@tabnas/parser'
import { Feed } from '@tabnas/feed'

const j = new Tabnas().use(Feed)
const feed = j.parse('<rss version="2.0"><channel><title>My Blog</title></channel></rss>')

feed.title    // { type: 'text', value: 'My Blog' }
feed.format   // 'atom'
```

**Go.** The same, returning a typed struct:

```go
j := tabnas.Make()
j.UseDefaults(tabnasfeed.Feed, tabnasfeed.Defaults)
got, _ := j.Parse(`<rss version="2.0"><channel><title>My Blog</title></channel></rss>`)
f := got.(tabnasfeed.AtomFeed)
fmt.Println(f.Title.Value) // My Blog
```

**Rust.** The same again, as an engine value:

```rust
let feed = tabnas_feed::parse(
    "<rss version=\"2.0\"><channel><title>My Blog</title></channel></rss>")?;
feed.to_json()["title"]["value"]; // "My Blog"
```

The input was RSS 2.0 but the result is in Atom shape: `title` is an
`AtomText` (`{ type, value }`), and the whole object follows RFC 4287.
Pass `{ format: 'native' }` to keep the source dialect's structure, or
`{ format: 'raw' }` for the underlying XML element tree.

Feeds are namespace-defined formats, so `@tabnas/feed` enforces
Namespaces in XML 1.0 by default: an undeclared prefix such as
`<dc:language>` with no `xmlns:dc` is an error. Pass
`{ strictNamespaces: false }` for the laxer bare-XML behaviour.

## Conformance

RSS/Atom have no single canonical test suite. The authoritative third-party
corpus is **rubys/feedvalidator**, the suite behind the W3C Feed Validation
Service, and the whole `testcases/` tree is wired into this repo's `make
test`, with both halves asserted:

- 1809/1809 well-formed RSS/Atom documents accepted;
- 1108/1108 with the dialect the corpus directory says they are;
- 18/18 not-well-formed documents rejected.

The **kurtmckee/feedparser** tree is asserted too:

- 1734/1734 RSS/Atom-rooted well-formed documents parse to an Atom shape;
- 1734/1734 with the dialect their document element says they are;
- 6/19 ill-formed documents rejected, the other 13 listed by path with the
  reason a string-input XML parser cannot reach them;
- 375 of 1360 machine-checkable upstream `Expect:` value assertions hold,
  a floor that may only be raised.

Every number above holds in **all three runtimes**. TypeScript, Go, and Rust
run both corpora through harnesses written to classify and assert
identically, so a runtime that disagreed would go red rather than report a
second set of figures.

See [`AGENTS.md`](AGENTS.md#conformance-what-is-actually-verified) for how
the corpora are fetched, which documents fall outside the RSS/Atom claim, and
what each enumerated set contains.

## Documentation

Full docs follow the four [Diátaxis](https://diataxis.fr) quadrants,
one file each, per language:

| Quadrant   | TypeScript                              | Go                                      |
| ---------- | --------------------------------------- | --------------------------------------- |
| Tutorial   | [ts/doc/tutorial.md](ts/doc/tutorial.md) | [go/doc/tutorial.md](go/doc/tutorial.md) |
| How-to     | [ts/doc/guide.md](ts/doc/guide.md)       | [go/doc/guide.md](go/doc/guide.md)       |
| Reference  | [ts/doc/reference.md](ts/doc/reference.md) | [go/doc/reference.md](go/doc/reference.md) |
| Concepts   | [ts/doc/concepts.md](ts/doc/concepts.md) | [go/doc/concepts.md](go/doc/concepts.md) |

Language hubs: [`ts/README.md`](ts/README.md),
[`go/README.md`](go/README.md) and [`rs/README.md`](rs/README.md). The
Rust crate documents itself in that one page rather than in a quadrant
set of its own.

## Repository layout

| Path                                                            | Description                                  |
| -------------------------------------------------------------- | -------------------------------------------- |
| [`ts/`](ts/)                                                   | Canonical TypeScript / JavaScript implementation. |
| [`go/`](go/)                                                   | Go port (`github.com/tabnas/feed/go`).       |
| [`rs/`](rs/)                                                   | Rust port (crate `tabnas-feed`).             |
| [`test/spec/`](test/spec/)                                    | Shared `.tsv` conformance fixtures, run by all three runtimes. |
| [`test/divergent.tsv`](test/divergent.tsv)                    | The divergence register: where a port disagrees, executed. |
| [`test/feedparser-wellformed/`](test/feedparser-wellformed/)  | Vendored well-formed corpus (BSD 2-Clause).  |

## Grammar diagram

`@tabnas/feed` contributes no grammar of its own; the accepted syntax
is the XML grammar from `@tabnas/xml`. The installed grammar as a
railroad / syntax diagram, generated with
[`@tabnas/railroad`](https://github.com/tabnas/railroad):

![feed grammar railroad diagram](ts/doc/grammar.svg)

A vertical ASCII version is in [`ts/doc/grammar.txt`](ts/doc/grammar.txt).

## License

MIT. Copyright (c) Richard Rodger and contributors.
