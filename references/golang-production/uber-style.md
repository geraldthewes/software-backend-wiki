# Uber Go Style Guide

> Captured: 2026-12-03 from https://github.com/uber-go/guide/blob/master/style.md
> © Uber Technologies, Inc. The guide body does not name a license. The repository LICENSE is Apache-2.0: https://github.com/uber-go/guide/blob/master/LICENSE
> Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/uber-style.md` from this summary.

The captured file is the stitchmd output of `src/`. It was written by Prashant Varanasi and Simon Newton and later amended. It describes Uber's conventions beyond what `gofmt` settles. It points at Effective Go, the Go wiki Common Mistakes page, and the Go wiki Code Review Comments. Samples are aimed at the two most recent Go minor releases. The introduction still says code should be clean under `golint` and `go vet`, and that editors should run `goimports` on save. The later linting section says `revive` replaces deprecated `golint`. Follow the linting section.

This summary does not restate the Test Tables section. That section is already ingested at `references/golang-testing/uber-test-tables.md`. Listings in this guide that call `assert` or `require` are not copied.

## Guidelines

### Pointers to interfaces

Almost never use a pointer to an interface. Pass the interface by value. The interface value is two words: a pointer to type information, and a data word. If the dynamic value is already a pointer, that pointer is stored directly. If it is a non-pointer, the data word points at the value. Methods that mutate the dynamic value still need a pointer receiver on the concrete type.

### Verify interface compliance

Check compliance at compile time when an exported type's API contract requires an interface, when a set of types is supposed to implement the same interface, or when a break would hurt users. The check is an assignment of the zero value to a blank name:

```go
var _ http.Handler = (*Handler)(nil)
```

The right-hand side is the zero value of the asserted type: `nil` for a pointer, slice, or map, and `T{}` for a struct. The guide's struct example uses `*zap.Logger` as a field. That is Uber's logger in the sample, not a logging rule. See the library note below.

### Receivers and interfaces

A value-receiver method can be called on a value or a pointer. A pointer-receiver method can be called only on a pointer or an addressable value. Values stored in a map are not addressable, so a pointer-receiver method cannot be called on `m[k]` when the map holds values. A map of pointers is addressable. An interface is satisfied by a pointer even when the method has a value receiver. A non-pointer value does not satisfy the interface when the method has a pointer receiver. The guide points at Effective Go, Pointers vs. Values.

### Zero-value mutexes

The zero value of `sync.Mutex` and `sync.RWMutex` is valid. Declare `var mu sync.Mutex`. Do not use `new(sync.Mutex)` for this. If the containing struct is used by pointer, the mutex field is a non-pointer. Do not embed the mutex, even on an unexported struct. Embedding exports `Lock` and `Unlock` on an exported struct. A named `mu` field keeps them as implementation details.

### Copy slices and maps at boundaries

A slice or map value contains a pointer to its backing storage. If a method stores a slice or map argument, the caller can still mutate that storage. Copy on the way in (`make` plus `copy` for a slice). If a method returns an internal slice or map, the caller can mutate it, and a mutex held only inside the method no longer covers later access. Copy on the way out (a new map filled by ranging, or the same idea for a slice). The guide does not state a deep-copy rule for elements that are themselves references.

### Defer to clean up

Use `defer` to release files and locks so early returns cannot skip the cleanup. The guide says the overhead is extremely small. Skip `defer` only when you can prove the function runs on the order of nanoseconds and the cost matters. For larger methods the readability win dominates.

### Channel size is one or none

Channels are unbuffered unless you set a size. Prefer unbuffered, or a buffer of one. Any other size needs a reason: how the size was chosen, what stops the channel filling under load and blocking writers, and what happens when it does fill. A comment that the buffer is "large enough" is the guide's bad example.

### Start enums at one

An enum is a defined integer type plus an `iota` const block. The zero value is the default for a missing field, so start at one unless zero is the intended default.

```go
const (
    Add Operation = iota + 1
    Subtract
    Multiply
)
```

When zero is the desired default (the guide's example is "log to stdout"), start at `iota` without the `+ 1`. The guide has an unfinished note about `String` methods and does not specify one.

### Use `time` to handle time

Do not do calendar arithmetic on raw integers. The guide lists false assumptions: a day is not always 24 hours, an hour is not always 60 minutes, a week is not always 7 days, a year is not always 365 days.

Use `time.Time` for an instant, and `Before`, `Equal`, and `After` to compare. Use `time.Duration` for a span, so `poll(10 * time.Second)` carries its unit. `Time.AddDate(0, 0, 1)` is the next calendar day. `Time.Add(24 * time.Hour)` is exactly 24 hours later, which is not always the next calendar day.

Prefer `time.Time` and `time.Duration` at external boundaries when the system supports them. The guide names `flag` (`time.ParseDuration`), `encoding/json` (`time.Time` as RFC 3339), `database/sql` (DATETIME or TIMESTAMP when the driver supports it), and `gopkg.in/yaml.v2` (RFC 3339 and `time.ParseDuration`). When a duration cannot be represented, use `int` or `float64` and put the unit in the field name (`IntervalMillis`, not `Interval`). When a timestamp cannot be a `time.Time` and nothing else was agreed, use a string in RFC 3339 (`time.RFC3339`, `Time.UnmarshalText`). The `time` package does not parse leap seconds (Go issue 8728) and does not include leap seconds in differences (Go issue 15190).

### Errors

Pick the declaration from two questions: does the caller need to match the error, and is the message static or dynamic?

| Match? | Message | Form |
|--------|---------|------|
| No | static | `errors.New` |
| No | dynamic | `fmt.Errorf` |
| Yes | static | exported `var` from `errors.New`, matched with `errors.Is` |
| Yes | dynamic | custom type, matched with `errors.As` |

An exported error variable or type is part of the package API.

Propagation has three choices: return the original error when it already has enough context; wrap with `fmt.Errorf` and `%w` when the caller should match the cause; wrap with `%v` when the cause should stay hidden. `%w` is the guide's default, but callers can come to depend on a known variable or type, so document and test that part of the contract. `%v` can be changed to `%w` later. Do not prefix context with "failed to". Those words pile up. Once the text is sent to another system, mark it as an error (an `err` tag, or a "Failed" prefix in the log). The guide points at Dave Cheney's "Don't just check errors, handle them gracefully."

Sentinel variables use an `Err` or `err` prefix, exported only when callers may match them. That naming supersedes the underscore-prefix section. Custom types use an `Error` suffix (`NotFoundError`, unexported `resolveError`).

Handle an error once. Do not log it and also return it. Either wrap and return, or log and degrade when the failure is optional, or match a known error and degrade and wrap everything else.

### Handle type assertion failures

The single-value form `i.(T)` panics on the wrong type. Use the comma-ok form. The guide notes that a few single-assignment cases might be fine and does not list them. Do not invent exceptions.

### Don't panic

Production code returns an error and lets the caller decide. Panic is for something irrecoverable, such as a nil dereference, not for a bad argument. A stated exception is program startup: `template.Must` may panic on a bad parse. In tests, use `t.Fatal` or `t.FailNow`, not `panic`, so the test is marked failed.

### Use go.uber.org/atomic

Uber's rule: `sync/atomic` operations on raw `int32` and `int64` are easy to forget on a later read, which races. `go.uber.org/atomic` hides the raw value and adds `atomic.Bool`. The guide's bad sample reads a plain `int32` that was written with `atomic.SwapInt32`.

This wiki does not adopt that library for new code. New code uses `sync/atomic` unless the repository already uses `go.uber.org/atomic`. Do not migrate an existing uber-atomic codebase as part of unrelated work. See the library note.

### Avoid mutable globals

Do not mutate package-level variables, including function pointers used as test seams. Put the dependency on a struct and set the field in the test. The guide's bad sample is a package-level `_timeNow`. The good sample is a `signer` struct whose `now` field is `time.Now` in production and a fixed function in the test. The test listing calls `assert.Equal`. Do not copy that call. The struct seam is the rule. Checks use `testing` and `cmp`.

### Avoid embedding types in public structs

Embedding a concrete helper or an interface in an exported struct leaks the implementation, freezes it into the API, and hides the real method set in the docs. Write the delegating methods. The outer type also gains a field named for the embedded type, and that field is exported when the inner type is exported. Keeping the embedded type is then a compatibility promise.

An embedded interface is not an escape hatch. Adding a method to that interface is a breaking change. Removing a method from an embedded struct is a breaking change. Removing the embedded type, or replacing it with another type that implements the same interface, is a breaking change. The extra delegating methods hide the detail and leave room to change it.

### Avoid using built-in names

Do not reuse predeclared identifiers (`error`, `string`, and the rest listed in the spec) as names. Shadowing hides the built-in in that scope. Using them as field names makes a search ambiguous and makes `f.error` look like the built-in. The compiler often accepts the shadow. The guide says `go vet` should report it.

### Avoid `init`

Prefer not to use `init`. If you do, the function should be deterministic regardless of environment or how the program was started. It should not depend on the order or side effects of other `init` functions. It should not read machine info, the environment, the working directory, or arguments. It should not do file, network, or other system I/O. Code that needs those belongs in a helper called from `main`, or in `main`. A library must not do "init magic."

The guide allows `init` for a complex expression that cannot be a single assignment, for pluggable hooks such as `database/sql` dialects and encoding registries, and for deterministic precomputation such as the Google Cloud Functions guidance it links.

### Exit in main

Call `os.Exit` or `log.Fatal*` only in `main`. Every other function returns an error. Panic is not an exit mechanism. Several exits make control flow hard to follow, abort the test binary (and can skip later tests), and skip `defer` cleanups.

Prefer a single exit in `main`. Put the work in a `run` function that returns an error, or an exit code if the program must distinguish codes. `main` is the only place that exits. The name and signature are not fixed: `run` may accept `os.Args[1:]`, `main` may parse flags and pass them in, a custom error may carry the code, and the business logic may live outside `package main`. The requirement is one exit site. The same rule applies to any library helper that itself calls `os.Exit`.

### Use field tags in marshaled structs

A struct field that is serialized to JSON, YAML, or another tagged format gets an explicit tag (`json:"price"`). The serialized names are a contract. A tag keeps a Go rename from changing the wire name.

### Don't fire-and-forget goroutines

A goroutine costs a stack and scheduler time. Unbounded or immortal goroutines waste that, pin memory, and hold resources. Every production goroutine needs a known time to stop, or a signal that tells it to stop, and the starter must be able to wait until it has stopped. The guide recommends `go.uber.org/goleak` in packages that spawn goroutines. That is Uber's test helper. Do not add it as part of unrelated work in a repository that does not already use it.

The guide's bad sample is an infinite `flush` loop with no stop. The good sample uses a `stop` channel and a `done` channel closed with `defer`, a `time.Ticker` that is stopped, and `close(stop)` plus `<-done` from the owner.

For several goroutines, the guide uses `sync.WaitGroup`, with `wg.Go(...)` in the loop and `wg.Wait()`. For one goroutine, it uses a `chan struct{}` closed when the goroutine finishes.

`init` must not start a goroutine. Expose a constructor that starts the work and a `Close`, `Stop`, or `Shutdown` method that signals and waits. Use a `WaitGroup` if that object owns more than one goroutine.

## Performance

These rules apply only on a hot path.

Prefer `strconv` over `fmt` when converting between primitives and strings (`strconv.Itoa`, not `fmt.Sprint`). The guide's benchmark numbers are illustrative of that claim, not a threshold to re-measure against.

Do not convert a fixed string to `[]byte` on every iteration. Convert once and reuse the slice.

Give containers a capacity when you know it. `make(map[K]V, hint)` is a hint about buckets, not a promise that later inserts will not allocate. `make([]T, length, capacity)` does allocate the stated capacity, and `append` does not allocate again until length meets that capacity.

## Style

### Avoid overly long lines

Uber recommends a soft limit of 99 characters. Authors should try to wrap before that, and code may exceed it. It is not a hard limit in the guide.

This wiki does not enforce 99. The Google style guide says there is no fixed line length for Go, and that a line-length restriction is an invalid local style. Prefer a refactor when a line is longer than it needs to be. Do not split before an indentation change, and do not split a long string such as a URL just to satisfy a column. Do not make 99 a review gate. Do not rewrap a file to apply Uber.

### Be consistent

Some of the guide is objective and some is judgment. Consistency inside a codebase matters more than a local preference. The guide says to apply a chosen style at package scope or larger, because a partial application leaves two styles in one package.

Do not start a repository-wide rewrite to apply this guide. A drive-by restyle is out of scope. Where this guide conflicts with the Google style guide or with Google's style decisions, those win, including inside a file that already follows Uber.

### Group similar declarations

Group related `import`, `const`, `var`, and `type` declarations. Do not put an unrelated constant in an `iota` block. Grouping is allowed inside a function. Adjacent variable declarations inside a function are grouped even when the variables are unrelated. That exception is only for variables, not for unrelated constants.

### Import group ordering

Uber specifies two groups, which is the `goimports` default: the standard library, then everything else, with a blank line between them.

Google's style decisions are normative and list four groups, in order: standard library, other (project and vendored) packages, protocol-buffer imports, then side-effect imports. Where a file has those categories, Google's order wins. Uber's two-group rule is not a reason to collapse a protobuf group or a side-effect group.

### Package names

Uber's package-name rules: all lowercase, no capitals, no underscores, short because the name appears at every call, not something callers must rename at most call sites, not plural (`net/url`, not `net/urls`), and not `common`, `util`, `shared`, or `lib`. The guide points at the Go blog post on package names and at Rakyll's package-style article.

### Function names

MixedCaps, as in Effective Go. Test functions may contain underscores to group cases, for example `TestMyFunction_WhatIsBeingTested`. That matches the Google decision that `Test`, `Benchmark`, and `Example` names may contain underscores.

### Import aliasing

Alias an import when the package name is not the last element of the path (`client-go`, `trace/v2`). Otherwise do not alias unless two imports would use the same name. Do not alias `runtime/trace` just to distinguish it from a third-party `trace` if the standard name does not collide. Rename the import that conflicts.

### Function grouping and ordering

Rough call order. Group functions by receiver. In a file, exported functions come after the `struct`, `const`, and `var` blocks. `NewXYZ` or `newXYZ` may sit immediately after the type and before the other methods. Plain helpers go at the end of the file because they have no receiver group.

### Reduce nesting

Handle the error or the special case first and `return` or `continue`. Keep the normal path at the least indentation.

### Unnecessary else

If both branches only set the same variable, set the common value and override it in a single `if`. Do not use an `else` whose only job is the other assignment.

### Top-level variable declarations

Use `var` at package scope. Omit the type when it matches the expression. Write the type when it does not, such as assigning a concrete `myError` to an `error` variable.

### Prefix unexported globals with `_`

Uber's rule: prefix unexported package-level `var` and `const` names with `_` so a use is obviously global. The rationale is package scope. A generic name in one file is easy to shadow in another file, and deleting the local declaration silently reads the global.

Google's style decision wins: names in Go should in general not contain underscores. The stated exceptions are package names imported only by generated code, `Test` / `Benchmark` / `Example` names, and low-level OS or cgo identifiers. An underscore prefix on an ordinary global is not one of those exceptions. Do not apply the prefix in new code. The guide's own error-naming section already drops it for `err` sentinels. Narrow the scope of a constant instead of marking it global, which is also the guide's later advice.

### Embedding in structs

When you do embed, put the embedded fields first and leave a blank line before the ordinary fields. Embed only for a real benefit, with no bad effect on callers. See the earlier ban on embedding in public structs, and the ban on embedding a mutex even in an unexported struct.

Do not embed only for cosmetics or to avoid writing a method. Do not make the outer type harder to construct. Do not spoil a useful zero value (embedding a pointer interface that panics when nil is the guide's example; embedding `bytes.Buffer`, whose zero value works, is the contrasting example). Do not expose unrelated methods or fields, an unexported type, different copy semantics, a different API, or a non-canonical form of the inner type. Do not let callers observe or drive internals. Do not wrap an inner method in a way that surprises users.

The guide's test: would you add every exported inner method and field to the outer type directly? If the answer is "some" or "no", use a named field.

### Local variable declarations

Use `:=` when the variable is explicitly initialized. Use `var` when the zero value is the point, including an empty slice you will `append` to. The guide points at the Go wiki on declaring empty slices.

### nil is a valid slice

A nil slice has length 0. Return `nil`, not `[]T{}`, for an empty result. Test emptiness with `len(s) == 0`, not `s == nil`. A `var` slice is ready for `append` without `make`. A nil slice and a non-nil length-zero slice are not the same value. Serialization and other comparisons can tell them apart.

### Reduce scope of variables

Put `err :=` in the `if` when the error is the only result you need. Do not do that when you still need the other result after the check, and do not do it when it fights the reduce-nesting rule. A constant used by one function stays in that function, without an underscore prefix. Promote it only when several functions or files use it, or when it is part of the package's external contract.

### Avoid naked parameters

A call such as `printInfo("foo", true, true)` hides which bool is which. The guide's minimum fix is a C-style comment on the argument (`true /* isLocal */`). Better, replace the bool with a named type so the parameter can grow more than two states and the call site carries the type. The guide's `Region` example uses `iota` from zero for `UnknownRegion`, and its `Status` example uses `iota + 1`. Those follow the enum section: zero only when it is the real default.

### Use raw string literals to avoid escaping

Use a raw string when the value contains quotes or backslashes. Raw strings can span lines.

### Initializing structs

Almost always name the fields. `go vet` enforces this. The guide's exception is a test-table composite with three or fewer fields. Omit zero-value fields unless the name adds context. Test tables are the example where a zero `want` stays visible. When every field is zero, write `var user User`, not `user := User{}`. Initialize a pointer with `&T{Name: "bar"}`, not `new(T)` followed by field assignments, so the pointer form matches the value form.

### Initializing maps

Use `make` for an empty map and for a map filled in a loop, so the declaration is visually different from a nil map (a nil map panics on write) and so a capacity hint is easy to add. Use a composite literal when the set of elements is fixed at initialization. Literals are the rule for a fixed set. `make` plus assignments is the rule for a programmatic fill.

### Format strings outside Printf

A format string passed to a `Printf`-style function is a `const` if it is not written inline. `go vet` can check a constant format. It cannot check a non-constant string the same way.

### Naming Printf-style functions

Name a printf-style function so `go vet` recognizes it. Prefer a name in the predefined printf family. If you cannot, end the name in `f` (`Wrapf`, not `Wrap`) and pass it to `go vet -printfuncs=`. The guide points at the `cmd/vet` Printf family check.

## Patterns

### Test tables

Pointer only. The section is summarized at `wiki/tier3-working/golang-testing/uber-test-tables.md`. Do not copy the `testify`, `assert`, or `require` samples. The parallel-subtest discussion in this section is part of that page. On Go 1.22 and newer, do not add the loop-variable capture that page rejects.

### Functional options

Use this when a constructor or other public function has optional arguments it is likely to grow, especially once there are already three or more arguments. Declare an opaque `Option`, accept `...Option`, and apply the options to an unexported struct that holds the defaults.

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

Uber implements `Option` as an interface with an unexported `apply` method, not as a closure. The stated reasons are that options can be compared in tests and mocks, and that an option can implement other interfaces, including `fmt.Stringer`. The guide's struct field is `*zap.Logger`, and the default in the listing is `zap.NewNop()`. That is Uber's logger in the sample. The pattern does not require that type. The guide links Rob Pike's self-referential options note and Dave Cheney's functional-options article. It does not compare this pattern with a parameter struct. That comparison is an unfinished note.

## Linting

Lint the same way across the codebase. That matters more than which extra linters a team adds. Uber's minimum set is `errcheck`, `goimports`, `revive`, `go vet`, and `staticcheck`. `revive` is named as the successor to deprecated `golint`. The recommended runner is `golangci-lint`, because it is fast on large repos and can run many linters. The guide repo contains an example `.golangci.yml`. Teams may add linters. A linter config is not a reason to ignore the Google style guide or the losses recorded above.

## Library note

`go.uber.org/atomic` is an explicit recommendation in this guide. `go.uber.org/zap` is the logger type in the interface-compliance sample and in the functional-options sample. `go.uber.org/goleak` is the recommended leak checker for packages that start goroutines.

New code in this wiki uses the standard library for those jobs: `sync/atomic`, and `log/slog` (see `wiki/tier3-working/golang-production/slog.md`), unless the repository already uses Uber's library. Do not migrate an existing zap, uber-atomic, or goleak codebase as part of unrelated work. Do not introduce those modules in order to follow this guide.
