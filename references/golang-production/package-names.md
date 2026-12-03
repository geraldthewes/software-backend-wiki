# Package names

> Captured: 2026-12-03 from https://go.dev/blog/package-names
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/package-names.md` from this summary.

Sameer Ajmani, Go Blog, 4 February 2015. The post expands Effective Go's naming guidelines and surveys the standard library. Wiki ranking, not a sentence of the post: on package naming, this post wins over a company style guide when they disagree. It does not override SWEBOK KA 04.

## What a package name is

Go code is organized into packages. Inside a package, code may use any name defined there. Clients may use only exported names, and every such use is prefixed by the package name: `foo.Bar` is exported `Bar` in the package named `foo`. The name tells clients what the package is for and tells maintainers what does not belong.

A package has a name and a path. The name is the package clause. Client code uses that name as the qualifier. Client code uses the path in the import. By convention the last element of the path is the package name:

- `context` → package `context`
- `fmt` → package `fmt`
- `golang.org/x/time/rate` → package `rate`
- `os/exec` → package `exec`

The 2015 post says build tools map an import path onto a directory, and that the go tool used `GOPATH` to find `github.com/user/hello` in `$GOPATH/src/github.com/user/hello`. That is the post's description of how source was found then. It is not a module layout, and it is not a `src/` directory rule from the later organizing-a-module page.

Standard-library directories such as `crypto`, `container`, `encoding`, and `image` only group related protocols and algorithms. Packages in one of those directories have no special relationship. Any package may import any other package if the import does not form a cycle. The same package name may exist in different directories (`runtime/pprof` and `net/http/pprof`). The import path tells them apart. If one file must import both, it renames one or both locally. A local name follows the same rules as a package name: lower case, no underscores, no mixedCaps.

## Rules for the name

Good package names are short and clear. They are lower case, with no `under_scores` and no `mixedCaps`. They are often simple nouns: `time`, `list`, `http`.

Names that might suit another language do not fit Go. The post's examples are `computeServiceClient` and `priority_queue`.

Abbreviate only when the abbreviation is already familiar (`strconv`, `syscall`, `fmt`). If the short form is ambiguous or unclear, do not abbreviate.

Do not steal a name the caller wants for a variable. The buffered I/O package is `bufio`, not `buf`, because `buf` is a good name for a buffer.

## The name is the client's qualifier

Design from the call site. The package name and the names inside it are used together, so the contents should not repeat the package name. The HTTP server in package `http` is `Server`, not `HTTPServer`. Clients write `http.Server`.

Simplify function names the same way. When a function in package `pkg` returns `pkg.Pkg` or `*pkg.Pkg`, the function name can omit the type. `New` in package `pkg` returns `pkg.Pkg` and is the usual entry point (`list.New`). The post's other omissions are `time.Now`, `time.Parse`, `context.WithTimeout`, and `userip.FromContext`. When the function returns some other `pkg.T`, the name may include `T` so the call is clear: `time.ParseDuration`, `time.Since`, `time.NewTicker`, `time.NewTimer`.

The same type name may exist in many packages. The package name distinguishes `jpeg.Reader`, `bufio.Reader`, and `csv.Reader`. Each package name has to fit the contents. If no package name works as a meaningful prefix, the package boundary is probably wrong. Write the call site first and restructure if it reads poorly.

## Bad package names

Avoid meaningless names. `util`, `common`, and `misc` do not say what is inside. Clients cannot tell whether to use them, maintainers cannot keep them focused, they collect dependencies and slow builds, and the generic name collides so callers must rename the import.

Fix them by pulling out types and functions that share a name element. The post's case is a `util` string-set: `NewStringSet` and `SortStringSet` become package `stringset` with `New` and `Sort`, and then a `Set` type whose method is `Sort`. The client call becomes `stringset.New(...)` and `set.Sort()`. The package name is part of the design. Remove meaningless package names.

Do not put every interface the program exposes into one package named `api`, `types`, or `interfaces`. That has the same faults as `util` and `common`. Break it up. Directories may separate public packages from implementation.

Avoid needless collisions. Packages that are often imported together should have different names, so callers rarely rename them. For the same reason, do not reuse the name of a popular standard package such as `io` or `http`.
