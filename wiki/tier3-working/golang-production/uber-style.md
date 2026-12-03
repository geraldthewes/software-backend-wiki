# Uber Go Style Guide (Tier 3)

> **Tier 3** | Source: Uber Go Style Guide | Authority: working | Derives From: wiki/tier1-sources/swebok-v4/ka04-construction.md

## Summary

This page is Uber's house style for Go, beyond what `gofmt` decides. It is working guidance. SWEBOK KA4 wins on construction. Official Go documents win over this page. Google's style guide is canonical, and Google's style decisions are normative. Google's best practices are not normative. Where this page and those higher sources disagree, this page is wrong for new code.

Two Uber rules lose outright. The soft 99-character line limit loses to the Google style guide, which says there is no fixed line length and that a line-length restriction is an invalid local style. Do not make 99 a gate. The underscore prefix on unexported globals loses to Google's decision that names generally contain no underscores. Do not apply that prefix in new code. Uber's two import groups also lose, where a file has the extra categories, to Google's four-group import decision.

The Test Tables section is not restated here. Use `wiki/tier3-working/golang-testing/uber-test-tables.md`. Samples that call `assert` or `require` stay rejected. Do not start a repository-wide rewrite to apply Uber.

## Key Concepts

### What loses

| Uber rule | Winner | What an agent does |
|-----------|--------|--------------------|
| Soft line limit of 99 | Google style guide | Do not wrap or reject a line for length. Refactor if the line is longer than it needs to be. Do not split before an indentation change or break a URL to hit a column. |
| Prefix unexported package-level `var` and `const` with `_` | Google style decision on underscores | Do not add the prefix. Uber's reason is real: a short global is easy to shadow from another file. Narrow the scope instead. `Err` / `err` sentinels never used the prefix. |
| Two import groups (standard library, then everything else) | Google style decision on import grouping | `goimports` does two groups. Google's order is standard library, other packages, protocol-buffer imports, then side-effect imports. Keep those breaks when the file has them. |

`go.uber.org/atomic` is Uber's recommendation, because a raw `sync/atomic` `int32` or `int64` is easy to read without the atomic operation. New code uses `sync/atomic` unless the repository already imports `go.uber.org/atomic`. Do not migrate an existing uber-atomic package as part of unrelated work. The guide's samples use `*zap.Logger` for interface checks and functional options. That is Uber's logger in the sample, not a logging rule. New code uses `log/slog` (`wiki/tier3-working/golang-production/slog.md`) unless the repository already uses zap. Do not migrate zap in unrelated work. `go.uber.org/goleak` is Uber's leak detector for packages that start goroutines. Do not add it unless the repository already uses it.

### Guidelines

Pass an interface by value. A pointer to an interface is almost never what you want. Methods that mutate the concrete value still use a pointer receiver on that concrete type.

Verify an interface with a compile-time assignment when the type is part of an exported contract, when several types must implement the same interface, or when a break would hurt users. The right-hand side is the zero value: `nil` for a pointer, slice, or map, and `T{}` for a struct.

```go
var _ http.Handler = (*Handler)(nil)
```

A value-receiver method can be called on a value or a pointer. A pointer-receiver method requires a pointer or an addressable value. A value stored in a map is not addressable. A pointer satisfies an interface even when the method has a value receiver. A non-pointer value does not satisfy an interface whose method has a pointer receiver.

The zero value of `sync.Mutex` and `sync.RWMutex` is valid. Use `var mu sync.Mutex`. On a struct that is used by pointer, the mutex is a non-pointer field. Do not embed it. Embedding exports `Lock` and `Unlock`.

If you store a slice or map from the caller, copy it first (`make` plus `copy`, or a new map filled by ranging). If you return an internal slice or map, return a copy. The caller can otherwise mutate storage your mutex no longer covers. The guide does not require a deep copy of elements that are themselves references.

`defer` cleanup for files and locks. The cost is not a reason to skip it unless you can show the function is on the order of nanoseconds and that cost matters.

Channel buffers are unbuffered or one. Any other size needs a reason: how it was chosen, what keeps it from filling under load, and what happens to writers when it fills.

Start an `iota` enum at one so the zero value is not a silent member. Start at zero only when zero is the intended default.

```go
const (
    Add Operation = iota + 1
    Subtract
    Multiply
)
```

Use `time.Time` for an instant and `time.Duration` for a span. `AddDate(0, 0, 1)` is the next calendar day. `Add(24 * time.Hour)` is twenty-four hours, which is not always the next calendar day. Prefer those types at flag, JSON, SQL, and YAML boundaries when the format supports them. If a duration must be a number, put the unit in the name (`IntervalMillis`). If a timestamp must be a string and nothing else was agreed, use RFC 3339. The `time` package does not handle leap seconds (Go issues 8728 and 15190).

Errors. Match the declaration to the caller's needs:

| Match? | Message | Form |
|--------|---------|------|
| No | static | `errors.New` |
| No | dynamic | `fmt.Errorf` |
| Yes | static | exported `var`, `errors.Is` |
| Yes | dynamic | custom type, `errors.As` |

An exported error is API. Return the original error when it already has context. Wrap with `%w` when the caller should match the cause, and document that contract. Wrap with `%v` when the cause should stay hidden. Do not write "failed to". Handle the error once: wrap and return, or log and degrade, or match a known error and degrade and wrap the rest. Do not log and also return. Sentinel names are `Err` or `err`. Custom types end in `Error`.

A type assertion uses the comma-ok form. The single-value form panics. The guide mentions that a few single-value cases might be acceptable and does not list them. Do not invent any.

Production code returns errors. Panic is for an irrecoverable fault, such as a nil dereference, or for a startup `template.Must`. Tests use `t.Fatal` or `t.FailNow`, not `panic`.

Do not mutate package-level state, including a function pointer used as a test seam. Put the dependency on a struct. The guide's test calls `assert.Equal`. Do not copy that call.

Do not embed a concrete type or an interface in an exported struct. Write the delegating methods. The embedded type becomes part of the API: adding a method to an embedded interface, removing a method from an embedded struct, or removing or replacing the embedded type is a breaking change.

Do not reuse predeclared names (`error`, `string`, and the other spec names). The compiler often allows the shadow. `go vet` should report it.

Avoid `init`. If you use it, it must be deterministic, independent of other `init` functions, and free of environment reads and I/O. Libraries do not do init magic. The guide allows `init` for an expression that cannot be a single assignment, for registration hooks such as `database/sql` dialects, and for deterministic precomputation.

`os.Exit` and `log.Fatal*` run only in `main`, and preferably once. Other functions return errors. Multiple exits hide control flow, kill the test binary, and skip `defer`. A `run` function may return an error or an exit code. Its name and signature are not fixed. One site in `main` is what matters.

Tag every field that is marshaled to JSON, YAML, or a similar format. The tag is the wire contract, so a Go rename does not change it.

Do not leak a goroutine. It needs a known stop time or a stop signal, and the owner must be able to wait. The guide uses a `stop` channel plus a `done` channel, a `WaitGroup` (its listing calls `wg.Go`) when there are many, and a `done` channel when there is one. `init` does not start a goroutine. A constructor starts it. `Close`, `Stop`, or `Shutdown` signals and waits.

### Performance

Hot path only. Prefer `strconv` to `fmt` for primitive and string conversion. Convert a fixed string to `[]byte` once, outside the loop. Pass a capacity to `make` when you know it. A map hint does not promise that later inserts avoid allocation. A slice capacity does allocate, and `append` does not allocate again until length reaches it.

### Style that still applies

Be consistent inside a package. Do not apply this guide one file at a time, and do not open a repository-wide restyle to apply it.

Group related imports, constants, variables, and types. Do not put an unrelated constant in an `iota` group. Inside a function, group adjacent variables even if they are unrelated.

Package names are lowercase, with no underscores, short, not in need of a rename at most call sites, not plural (`net/url`, not `net/urls`), and not `common`, `util`, `shared`, or `lib`. Function names are MixedCaps. Test names may use an underscore to group cases.

Alias an import only when the package name is not the last path element, or when two imports would share a name.

Order functions in rough call order and group them by receiver. Exported functions follow the type and the const and var blocks. A constructor may sit directly under the type. Helpers with no receiver go at the end of the file.

Return or `continue` on the error path so the normal path stays flat. If both branches only assign one variable, assign the common value and override it in one `if`.

Package-level `var` omits the type when it matches the expression, and writes the type when it does not (a concrete error stored as `error`).

Embedded fields, when embedding is justified, come first, then a blank line, then ordinary fields. Embed only if you would add every exported inner method to the outer type. Never embed a mutex. Do not embed a pointer that makes the zero value panic. Do not embed for convenience, to expose an unexported type, or to change copy or API behavior.

Use `:=` for an explicit initializer and `var` for a zero value, including a slice you will `append` to. Return a nil slice, not `[]T{}`. Test emptiness with `len(s) == 0`. A nil slice and a non-nil empty slice compare differently, including under serialization. Narrow a variable's scope with `if err := ...` only when you do not need the other result afterward and the nesting does not get worse. Keep a one-function constant in that function.

Do not pass a bare bool whose meaning is invisible. A `/* name */` comment is the guide's minimum. A named type is better. Use a raw string to avoid escaped quotes. Name struct fields in composite literals. `go vet` enforces that. A test-table row with three or fewer fields may omit them. Omit zero fields unless the name carries the case, as in a table. An all-zero struct is `var user User`. A pointer is `&T{}`, not `new(T)`.

`make` an empty or programmatically filled map so it is obviously not nil, and so a hint is easy to add. A nil map panics on write. Use a literal for a fixed set of entries. A format string that is not inline is a `const`, so `go vet` can see it. A printf-style function uses a known printf name or ends in `f`, and is passed to `-printfuncs` when the name is not predefined.

### Patterns and lint

Functional options are for optional arguments on a public function that is likely to grow, especially past three parameters. An unexported `apply` method records the option on an unexported struct. Uber prefers that to a closure so tests can compare options and so an option can implement `fmt.Stringer`. The sample's logger field is zap. Use the repository's logger, or `log/slog` if it has none.

```go
type Option interface{ apply(*options) }

func Open(addr string, opts ...Option) (*Connection, error) {
    cfg := options{cache: defaultCache}
    for _, o := range opts {
        o.apply(&cfg)
    }
    // ...
}
```

Lint the same set across the repo. Uber's minimum is `errcheck`, `goimports`, `revive`, `go vet`, and `staticcheck`. The introduction still names `golint`. The linting section says `revive` replaces it. The recommended runner is `golangci-lint`. A linter does not promote a rule this page marked as losing.

## Agent Guidance

### Do

- Copy a slice or map that crosses a trust boundary when you store it or when you return internal storage.
- Return errors. Exit the process from one place in `main`. Stop goroutines you start, and wait for them.
- Use `time.Time` and `time.Duration`, `%w` when the caller may match the cause, and compile-time interface checks for exported contracts.
- Follow Google's line-length rule, underscore rule, and import grouping when they disagree with Uber.
- Use `sync/atomic` and `log/slog` in new code unless this repository already uses Uber's atomic or zap packages.

### Do Not

- Do not enforce 99 columns, and do not prefix a new global with `_`.
- Do not import `testify` because a listing in the guide does, and do not restate the test-table page.
- Do not add `go.uber.org/zap`, `go.uber.org/atomic`, or `go.uber.org/goleak` to a repository that does not already use them.
- Do not start a repository-wide style rewrite to apply this guide.
- Do not panic for a bad argument, call `os.Exit` outside `main`, or leave a goroutine with no stop.

## Checklist

- [ ] Line length was not used as a gate, and no new name contains an underscore prefix
- [ ] Imports follow Google's groups when protobuf or side-effect imports are present
- [ ] New logging and atomics use `log/slog` and `sync/atomic`, or the Uber library this repository already uses
- [ ] Stored and returned slices and maps do not alias the caller's or the callee's storage by accident
- [ ] Errors are handled once, with `%w` only when matching the cause is part of the contract
- [ ] Process exit is a single site in `main`, and every started goroutine can be stopped and awaited
- [ ] No `assert`, `require`, or test-table restatement was copied from the guide
- [ ] No drive-by restyle of unrelated files was made to match Uber

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/google-style-decisions.md
- wiki/tier3-working/golang-production/slog.md
- wiki/tier3-working/golang-production/go-proverbs.md
- wiki/tier3-working/golang-production/practical-go.md
- wiki/tier3-working/golang-testing/uber-test-tables.md

## Source

Uber Technologies, Inc. *Uber Go Style Guide*. https://github.com/uber-go/guide/blob/master/style.md. Stitched from `src/`. Captured 2026-12-03. The guide body does not name a license. The repository license is Apache-2.0: https://github.com/uber-go/guide/blob/master/LICENSE. Originally by Prashant Varanasi and Simon Newton. Summary in `references/golang-production/uber-style.md`.
