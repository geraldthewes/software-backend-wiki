# Organizing a Go Module (Tier 3)

> **Tier 3** | Source: Go documentation, "Organizing a Go module" | Authority: working

## Summary

The Go module layout page is a set of guidelines for files and folders, grouped by what the module is. It is not a required tree. A basic package or a basic command lives in the module root. `internal` and `cmd` show up only when the module has supporting packages, several programs, or a server. Sample names on the page are arbitrary. This page does not override SWEBOK KA 04.

The page never mentions a `src/` directory, a `pkg/` directory, or a universal GitHub layout, and it does not reject them by name. Do not invent that rejection, and do not invent a `/cmd` `/internal` `/pkg` mandate the page does not state.

## Key Concepts

The `go.mod` module line is the repository path (`module github.com/someuser/modname`). That path is what clients import. `go install` uses the same path with `@latest`.

| Project | Guideline on the page |
| --- | --- |
| Basic package | Root only. One module, one package. The package name is the last element of the module path. Extra files in that directory stay in the same package. |
| Basic command | Root only, `package main`. `func main` may live in any file. `main.go` is a convention, not a rule. Install the module path at `@latest`. |
| Supporting packages | Put packages other modules must not import under `internal/`. Their API can then change. The root is the library package, or `package main` for a command. |
| Multiple packages | One directory per package, nesting allowed. Users import the module path and `module/auth`, `module/auth/token`, and so on. Keep packages in `internal` as much as possible. `internal/trace` is not importable from outside. |
| Multiple commands | One directory per program, each `package main`, and a top-level `internal` for shared packages. Install `module/prog1@latest`. A `cmd` directory is a common convention. It is not required when the repo is only commands. It is very useful when the repo also exports packages. |
| Packages and commands | Libraries at the root and in package directories. Programs in `cmd/<name>/`. Install `module/cmd/prog1@latest`. |
| Server | The page's Go-only advice. A server is usually a binary or several binaries, not a library. Logic goes in `internal`. Commands go in `cmd`, next to whatever non-Go directories the repo has. If a package becomes worth sharing, move it to its own module. |

## Agent Guidance

### Do

- Pick the row that matches the module: one package, one command, hidden helpers, several packages, several commands, a mix, or a server.
- Leave a basic package or a basic command in the root. Do not wrap it in `cmd` or `internal` to match a template.
- Put packages this module does not promise to support under `internal`.
- In a mixed repository or a server, put each program in `cmd/<name>` as `package main`.
- Set the module path to the path users will import, and match each package name to the last element of its import path.
- Split a server package into another module when other projects should import it.

### Do Not

- Do not treat `internal` or `cmd` as required for every module. The page recommends `internal` for unexported support and for most packages, and it treats `cmd` as a convention that matters once commands share a repo with libraries or with non-Go files.
- Do not add a `pkg/` directory on the grounds that this page recommended one. It never describes `pkg/`.
- Do not add a `src/` directory, or copy a universal GitHub layout, on the grounds that this page recommended either. It never discusses them.
- Do not name the file that holds `main` as if only `main.go` were legal.

## Checklist

- [ ] The tree matches one project kind on this page, not a template the page does not show
- [ ] A single package or single command is rooted at the module directory
- [ ] Packages other modules must not import are under `internal`
- [ ] Programs in a mixed or server repo are under `cmd/<name>` and declare `package main`
- [ ] `go.mod` matches the import path users will write
- [ ] The package clause matches the last element of that import path
- [ ] A server does not export a package it does not intend to support

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/package-names.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/effective-go.md
- wiki/tier3-working/golang/idioms.md
- wiki/tier3-working/golang/toolchain.md

## Source

The Go Authors, "Organizing a Go module", https://go.dev/doc/modules/layout, captured 2026-12-03. No author byline in the extract. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-production/module-layout.md`.
