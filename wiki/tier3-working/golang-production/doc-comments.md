# Go Doc Comments (Tier 3)

> **Tier 3** | Source: Go documentation, "Go Doc Comments" | Authority: working

## Summary

A doc comment is the comment placed immediately before a top-level package, const, func, type, or var declaration, with no blank line in between. Every exported name should have one. `go doc`, pkg.go.dev, pkgsite, and `gopls` read these comments. The syntax is paragraphs, headings, links, lists, and preformatted blocks. It is not full Markdown: no font changes and no raw HTML. `gofmt` rewrites comments into one canonical shape and does not rewrap paragraphs. This is the current syntax. Where it disagrees with older godoc habits in Effective Go, this page wins. It does not override SWEBOK KA 04.

## Key Concepts

Comments are complete sentences. A package comment lives in one source file. If several files comment the package clause, the texts are joined. The first sentence of a package comment starts with `Package` and the package name. A large package may add a short map of the important API, with doc links. A command comment describes the program, not the identifiers in `package main`, and its first sentence starts with the program name (`Gofmt formats Go programs.`). Indented lines in that comment are preformatted and are not rewrapped. Semantic linefeeds are allowed in source because `gofmt` keeps paragraph line breaks. `go doc` and pkgsite rewrap when they print.

`gofmt` also strips leading and trailing blank lines, strips one shared indent prefix, collapses doubled blank lines between paragraphs, and turns a pair of backticks into a left double quote and a pair of single quotes into a right double quote.

### Types, funcs, consts, vars

A type comment names the type and says what a value represents. Unless it says otherwise, a value is safe for one goroutine at a time. Document a useful zero value when that meaning is not obvious. Explain every exported struct field, either in the type comment or on the field.

A func or method comment says what it returns, or what effect it has. Use parameter and result names as plain words, not in backticks, and do not pick a name that is also an ordinary word. A boolean uses "reports whether", without "or not". Name results in the signature when the comment has to distinguish them, even if the body ignores the names; otherwise omit the names. One type uses one receiver name. Functions that return `T` or `*T`, plus an optional error, are that type's constructors and are listed with it. A top-level function is safe to call from many goroutines; do not restate that. A method is not, unless the type comment or the method comment says so. Document special cases. Do not document the algorithm. Do document asymptotic bounds when the caller needs them, and leave the algorithm unnamed so it can change.

A const or var group may share one intro comment, with short end-of-line comments on each name, or it may have only those end-of-line comments. An ungrouped constant usually needs a full sentence. Typed constants usually rely on the type's comment instead of a group comment. Variables follow the constant rules.

### Syntax

Notes look like `TODO(user1): ...` or `BUG(user2): ...`. The marker is two or more capital letters, the uid is at least one character and is usually a username, and the colon is optional. pkg.go.dev lists them in their own section.

A deprecation is a paragraph that starts with `Deprecated:`. It need not be the last paragraph. Tools warn. pkg.go.dev hides the symbol's docs by default. Say what is wrong and what to use instead when a replacement exists.

```
// Deprecated: RC4 is cryptographically broken and should not be used
// except for compatibility with legacy systems.
```

A heading is a single unindented line, `#` then a space then the text, set off by blank lines. Go 1.19 added this. It is not a heading when the space is missing, the text spans lines, the `#` is bare, the `#` sits mid-paragraph, or the line is indented. `gofmt` turns a pre-1.19 heading (a one-line paragraph with no final punctuation) into a `#` heading. End that line with a period or a colon, or split it, if it must stay a paragraph.

Link definitions are lines of the form `[Text]: URL`, scoped to one comment. `[Text]` elsewhere in that comment is the link. There is no title text. Brackets with no definition are literal, except doc links. `gofmt` moves definitions to the end: used targets, then unused ones. A URL in plain text is linked in HTML.

Doc links are `[Name]`, `[Name1.Name2]`, `[pkg]`, `[pkg.Name1]`, and `[pkg.Name1.Name2]`, with an optional leading star (`[*bytes.Buffer]`). `pkg` is a full import path or the name of an import this package already has: a renamed import's local name, otherwise the name `goimports` assumes. If two files bind different packages to one local name, the short form is unusable. A full path is recognized only when it begins with a domain or is in the standard library, so `[os.File]` and `[example.com/sys.File]` are doc links and `[os/sys.File]` is not. The link must sit between punctuation, whitespace, or a line edge, so `map[ast.Expr]TypeAndValue` is not a link.

A list is an indented span whose first indented line is a marker. Bullets are `*`, `+`, `-`, or `•`, then space or tab. Numbers are a decimal, then `.` or `)`, then space or tab. `gofmt` does not renumber. It canonicalizes bullets to `-` with two spaces of indent and four spaces of continuation, and numbers to one space, the number, a period, and four spaces of continuation. Items contain paragraphs only. A blank line before a list is optional. `gofmt` inserts one after the list when a paragraph or heading follows.

Anything else indented is a code block. `gofmt` indents it with one tab and surrounds it with blank lines.

A directive matches `//(line |extern |export |[a-z0-9]+:[a-z0-9])`. It is not rendered. `gofmt` moves it to the end of the doc comment after a blank line. Tool directives match `//([a-z0-9]+):([a-z0-9]\PZ*)($|\pZ+)(.*)`, with the tool and the directive in the first two groups. Arguments, when present, follow Unicode whitespace. The tool name `go` is reserved. `go/ast.ParseDirective` parses them. `//go:generate` is one of these lines.

### Mistakes

godoc treated indentation as a code block. The page names these failures:

- An unindented list, shell command, or `{...}` block (JSON or Go) whose wrapped or inner lines are indented. The unindented part stays a paragraph and the indented part becomes code. The closing `}` can become its own paragraph.
- An indented wrap of a paragraph that should have stayed flush, including a wrapped `TODO` or quotation.
- An unindented wrap of a list item or a code block.
- A nested list. Not supported. `gofmt` flattens it. Rewrite the text. Mixing markers is only a workaround: a bullet does not start an item inside a numbered list, and the reverse is also true.

Go 1.19 `gofmt` inserts blank lines around code blocks, so these mistakes show up. Heuristics may pull an unindented line into the neighboring list or block. Insert a blank line to stop a bad merge. The page's 2022 counts (3% of public doc comments reformatted, about 87% of those preserving the intended structure, about 6% tripped by the three unindented forms) are that study, not a quota.

## Agent Guidance

### Do

- Put a doc comment on every exported name, directly against the declaration.
- Start a package comment with `Package <name>` and a command comment with the program name. Keep the package comment in one file.
- State concurrency when it is not the default, and state a non-obvious zero value.
- Use `Deprecated:` at the start of a paragraph, with the replacement when one exists.
- Write headings, lists, links, and code blocks in the forms above, and let `gofmt` normalize them.
- Keep caller-facing bounds and special cases. Leave the algorithm in an ordinary comment inside the function.

### Do Not

- Do not leave a blank line between a doc comment and its declaration.
- Do not describe the current algorithm in the doc comment.
- Do not write "or not" after "reports whether", and do not put parameter names in backticks.
- Do not nest lists, indent a paragraph wrap, or leave a list or code wrap unindented.
- Do not follow an older godoc or Effective Go comment habit where this page disagrees.
- Do not treat the 2022 reformatting percentages as a target.

## Checklist

- [ ] Every exported name has a doc comment with no blank line before the declaration
- [ ] The package comment is in one file and starts with `Package <name>`
- [ ] A command comment starts with the program name and describes the program
- [ ] Exported struct fields, a non-obvious zero value, and non-default concurrency are documented
- [ ] Deprecation is a paragraph starting with `Deprecated:` and names a replacement when there is one
- [ ] Headings, lists, doc links, and code blocks match the syntax `gofmt` canonicalizes
- [ ] The comment does not document the algorithm and does not contain a nested list

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang-production/gofmt.md
- wiki/tier3-working/golang-production/package-names.md
- wiki/tier3-working/golang-production/effective-go.md
- wiki/tier3-working/golang-production/code-review-comments.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang/idioms.md

## Source

The Go Authors, "Go Doc Comments", https://go.dev/doc/comment, captured 2026-12-03. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-production/doc-comments.md`.
