# Package Names (Tier 3)

> **Tier 3** | Source: Sameer Ajmani, "Package names", Go Blog, 4 February 2015 | Authority: working

## Summary

A Go package name is the qualifier every client writes in front of an exported identifier. `foo.Bar` means exported `Bar` from the package named `foo`. Short, lower-case names that read well at the call site are the design. The post expands Effective Go and uses the standard library as the survey. Where this post and a company style guide disagree on package names, this post wins. It does not override SWEBOK KA 04.

The 2015 note that the go tool found `github.com/user/hello` under `$GOPATH/src/...` is how source was located then. It is not the module tree. Directory layout is `wiki/tier3-working/golang-production/module-layout.md`.

## Key Concepts

Good names are short, clear, and usually nouns: `time`, `list`, `http`. They are lower case. They contain no underscores and no mixedCaps. `computeServiceClient` and `priority_queue` are the post's examples of names that do not fit.

Abbreviate only when programmers already know the short form (`strconv`, `syscall`, `fmt`). If the abbreviation is unclear, spell it out. Do not take a name the caller wants for a variable: `bufio`, not `buf`.

The package name is already the prefix, so the contents do not repeat it. Package `http` exports `Server`, not `HTTPServer`, and clients write `http.Server`. A function that returns the package's own type can omit that type: `New` returns `pkg.Pkg` (`list.New`); `time.Now` and `time.Parse` return `time.Time`. When the result is some other type in the package, the function name may include it (`time.ParseDuration`, `time.NewTicker`). The same type name in several packages is fine. `jpeg.Reader`, `bufio.Reader`, and `csv.Reader` are distinguished by the qualifier. If no package name works as a prefix for the contents, the boundary is wrong. Write the call site and split or merge until it reads well.

The name and the path are different. The package clause is the qualifier. The import path is what the client imports. By convention the last path element is the package name (`os/exec` is package `exec`, `golang.org/x/time/rate` is package `rate`). A directory such as `crypto` or `encoding` only groups files. It does not relate the packages inside it, and any package may import any other package that does not create a cycle. Two directories may use the same package name. The import path separates them. A local rename uses the same shape as a package name: lower case, no underscores, no mixedCaps.

Names the post says not to use:

| Pattern | Why the post rejects it |
| --- | --- |
| `under_scores`, `mixedCaps` | Not Go package-name style |
| `util`, `common`, `misc` | Say nothing about the contents; grow without a boundary; collect dependencies; collide at the import |
| One package named `api`, `types`, or `interfaces` holding every exposed API | Same faults as `util` and `common` |
| A popular standard name such as `io` or `http` | Collides with packages clients already import |
| The same name on two packages that are often imported together | Forces a local rename |

The repair for a grab-bag is to move names that share a stem into their own package, then let a type and methods appear. The post's case is `util.NewStringSet` becoming `stringset.New` and, after that, `set.Sort()`.

## Agent Guidance

### Do

- Choose a short lower-case noun that still makes sense in front of every exported name.
- Drop the package stem from exported types and from functions that return the package's primary type.
- Include the result type in the function name when the result is not that primary type.
- Put the package name in the last element of the import path.
- Break up `util`, `common`, `misc`, and a single `api`, `types`, or `interfaces` package. Use directories to separate public packages from implementation.
- Rename an import locally only when two paths must be imported together, and keep that local name in package-name style.

### Do Not

- Do not use underscores, mixedCaps, or a name stolen from client variables (`buf` instead of `bufio`).
- Do not stutter: `http.HTTPServer`, `util.NewStringSet`.
- Do not name a package `util`, `common`, or `misc`.
- Do not park every interface in `api`, `types`, or `interfaces`.
- Do not reuse `io`, `http`, or another standard package name the caller will import beside this one.
- Do not follow a company guide where it conflicts with this post.
- Do not treat `$GOPATH/src/<import-path>` as the way to lay out a module.

## Checklist

- [ ] The package name is short, lower case, and has no underscore and no mixedCaps
- [ ] Exported names do not repeat the package name
- [ ] A call site reads clearly with the package name as the qualifier
- [ ] The last element of the import path is the package name
- [ ] The package is not `util`, `common`, or `misc`
- [ ] The package is not a grab-bag `api`, `types`, or `interfaces`
- [ ] The name does not collide with a standard package, or with another package this one is imported beside
- [ ] Any local import name follows the same rules

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/module-layout.md
- wiki/tier3-working/golang-production/doc-comments.md
- wiki/tier3-working/golang-production/effective-go.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang/idioms.md

## Source

Sameer Ajmani, "Package names", The Go Blog, 4 February 2015, https://go.dev/blog/package-names, captured 2026-12-03. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-production/package-names.md`.
