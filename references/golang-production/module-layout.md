# Organizing a Go module

> Captured: 2026-12-03 from https://go.dev/doc/modules/layout
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/module-layout.md` from this summary.

No author byline in the extract. The page is guidelines for files and folders, organized by project type. It assumes the reader already knows modules. Sample file and package names are arbitrary. It does not say there is one required tree. It never mentions a `src/` directory, a `pkg/` directory, or a universal GitHub layout, and it does not reject those by name. Do not add that rejection. `internal` and `cmd` appear only as recommendations for some project kinds.

A module path in `go.mod` is the repository path (`module github.com/someuser/modname`). Clients import that path. `go install` uses the same path plus `@latest`.

## Layouts the page shows

| Project | What the page shows |
| --- | --- |
| Basic package | All code in the root. One module, one package. The package name matches the last element of the module path. One Go file is enough. More files in that same directory are still `package modname`, with tests beside them. |
| Basic command | `package main`. The smallest program is one file that defines `func main`. Larger programs split across files, all `package main`. `main.go` is only a convention; the file may have any name. Install: `go install github.com/someuser/modname@latest`. |
| Supporting packages | For a larger package or command, put packages that other modules should not depend on under `internal/`. Other modules cannot import them, so their API can change. The root stays `package modname` or, for a command, `package main`. An internal package is imported as `github.com/someuser/modname/internal/auth`. |
| Multiple packages | Each importable package has its own directory and may nest (`auth/token`). The root package is imported as the module path; subpackages as `.../auth`, `.../auth/token`, `.../hash`. `internal/trace` cannot be imported from outside the module. The page recommends keeping packages in `internal` as much as possible. |
| Multiple commands | One directory per program, each `package main`, plus a top-level `internal` for packages shared by those commands. Install `.../prog1@latest` and `.../prog2@latest`. Putting every command under `cmd` is a common convention. It is not strictly necessary when the repository is only commands. It is very useful when the repository also has importable packages. |
| Packages and commands together | Importable packages in the root and in their own directories; programs under `cmd/<name>/` with `package main`. Users import the packages and install `.../cmd/prog1@latest`. |
| Server | Guidance covers only the Go parts. Servers usually export nothing; they are one binary or a group of binaries. Keep the packages that implement server logic in `internal`. Keep the Go commands together in `cmd`, because the repo will also hold non-Go directories. If a package later becomes useful to other projects, split it into its own module. |

`internal` is how the page hides packages the module does not want to support. `cmd` is how it groups programs when commands share a repo with libraries or with non-Go files. Neither is a requirement for a basic package or a basic command. The page does not describe a `pkg/` bucket.
