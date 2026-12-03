# Go doc comments

> Captured: 2026-12-03 from https://go.dev/doc/comment
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/doc-comments.md` from this summary.

Go Doc Comments. No author byline in the extract. This is the current doc-comment syntax. Wiki ranking, not a sentence of the page: where it disagrees with older godoc habits in Effective Go, this page wins. It does not override SWEBOK KA 04.

`go/doc` and `go/doc/comment` extract the comments. `go doc` prints them. pkg.go.dev shows them for public modules when the license allows, and `golang.org/x/pkgsite/cmd/pkgsite` can serve private modules locally. `gopls` shows them in the editor.

A doc comment is the comment immediately before a top-level package, const, func, type, or var declaration, with no blank line between the comment and the declaration. Every exported name should have one. The page shows both `//` lines and a `/* */` block. Comments are complete sentences. `gofmt` reformats them to a canonical form. There is no font change and no raw HTML. The syntax is a simplified subset of Markdown: paragraphs, headings, links, lists, and preformatted blocks.

`gofmt` drops leading and trailing blank lines in a doc comment. If every line shares one leading run of spaces and tabs, `gofmt` strips that prefix. It does not rewrap paragraph text, so semantic linefeeds (one sentence or long phrase per line) survive in the source. `go doc` and pkgsite do rewrap when they print. `gofmt` turns doubled blank lines between paragraphs into one. A pair of backticks (U+0060) is a left double quote (U+201C). A pair of single quotes (U+0027) is a right double quote (U+201D). `gofmt` writes those Unicode quotes.

## Packages and commands

Every package should have a package comment, in one file only. Comments on the package clause in several files are concatenated. The comment says what the package is for. A large package may briefly point at the important API and link to those symbols. A simple package can be one or two sentences. The first sentence starts with `Package` and the package name (`Package path implements...`). Square brackets such as `[path/filepath]` are a doc link.

A command's package comment describes the program, not the symbols in `package main`. The first sentence starts with the program name, capitalized because it starts a sentence (`Gofmt formats Go programs.`). Indented lines are preformatted: they are not rewrapped, and HTML and Markdown show them in a code font.

## Types, funcs, consts, vars

A type comment says what each value represents. If the API is small, the comment can be short. Start with a complete sentence that names the symbol, so the text can be searched. Assume a value is safe for only one goroutine at a time unless the comment states a stronger guarantee. Aim for a useful zero value, and document that meaning when it is not obvious. For a struct, every exported field is explained either in the type comment or in a comment on that field. The page shows both end-of-line field comments and comments placed above a field.

A function comment says what the function returns, or, if it is called for effect, what it does. The same rules apply to methods. Name parameters and results in ordinary words, not in backticks. Because those names are plain text, avoid a name that reads as an English word. Boolean functions use "reports whether". Do not add "or not". If several results need to be discussed, name them in the signature even when the body does not use the names. If the comment does not need the names, omit them from the signature as well. Use one receiver name for every method of a type. Top-level functions that return `T` or `*T`, with or without an extra error, are shown next to `T` as its constructors. A top-level function is assumed safe to call from several goroutines; do not say so. A method is assumed single-goroutine unless the type comment or that method's comment says otherwise. Document special cases the caller must know. Do not document the current algorithm; put that inside the function. Do state asymptotic time or space bounds when callers need them. Leaving the algorithm unnamed is what lets it change later.

Const conventions: one comment may introduce a group, with short end-of-line comments on the individual names. A group sometimes needs no intro comment when those end-of-line comments are enough. An ungrouped constant usually gets a full sentence. Typed constants are shown beside their type, so the group often has no comment of its own and the type comment carries the meaning. Var comments follow the const rules.

## Syntax

**Paragraphs.** A run of unindented, non-blank lines.

**Notes.** `MARKER(uid)` plus an optional colon and a body. `MARKER` is two or more `A-Z` letters. `uid` is at least one character, usually a username. pkg.go.dev collects these in their own section. The page's forms are `TODO(user1): ...` and `BUG(user2): ...`.

**Deprecation.** A paragraph that starts with `Deprecated:` is a deprecation notice. Tools warn on use. pkg.go.dev hides the docs by default. The paragraph continues with what is wrong and, when there is one, what to use instead. It need not be the last paragraph. Shape:

```
// Deprecated: RC4 is cryptographically broken and should not be used
// except for compatibility with legacy systems.
```

**Headings.** An unindented line that is `#`, a space, and the heading text, with blank lines between it and the paragraphs around it. Added in Go 1.19. Not a heading: no space after `#`, a heading split across lines, a bare `#`, a `#` line in the middle of a non-blank run, or an indented `#`. Before Go 1.19 a heading was a single-line paragraph with no terminating punctuation. `gofmt` rewrites those to `#` headings. To keep such a line a paragraph, end it with a period or a colon, or break it into two lines.

**Links.** A block of unindented lines, each `[Text]: URL`, defines links for that comment only. Elsewhere in the same comment, `[Text]` is the link. There is no Markdown title. If no definition exists, `[Text]` is not a hyperlink, except for a doc link, and the brackets stay. Definitions may sit among paragraphs; `gofmt` moves them to the end, referenced targets first and unreferenced targets after, so unused ones are obvious. A URL written as plain text is linked in HTML.

**Doc links.** `[Name1]` and `[Name1.Name2]` name exported identifiers in the current package. `[pkg]`, `[pkg.Name1]`, and `[pkg.Name1.Name2]` name another package. A leading star is allowed (`[*bytes.Buffer]`). `pkg` may be a full import path or the assumed name of an import already in the package: the local name of a renamed import, otherwise the name `goimports` would assume. If two files import different packages under one name, that short name is ambiguous and cannot be used. Text is treated as a full import path only when it starts with a domain (a path element that contains a dot) or names a standard-library package. `[os.File]` and `[example.com/sys.File]` are doc links; the second can be broken. `[os/sys.File]` is not a doc link, because the standard library has no `os/sys`. So that maps, generics, and arrays are not mistaken for links, a doc link must be preceded and followed by punctuation, space, tab, or a line boundary. `map[ast.Expr]TypeAndValue` contains no doc link.

**Lists.** A list is indented or blank lines, of the kind that would otherwise be a code block, whose first indented line starts with a marker. A bullet marker is `*`, `+`, `-`, or `•` (U+002A, U+002B, U+002D, U+2022), then a space or tab, then text. A numbered marker is a decimal number of any length, then `.` or `)`, then a space or tab, then text. Each marker line starts an item. Numbers are kept as written; `gofmt` does not renumber. An item holds paragraphs only, not a code block and not a nested list. `gofmt` rewrites bullets to `-`, with two spaces before the dash and four spaces on a continuation line. It rewrites numbers to a single space, then the number, then a period, and four spaces on a continuation. A blank line before the list is kept but not required. `gofmt` inserts a blank line between the list and the following paragraph or heading.

**Code blocks.** Indented or blank lines that do not start with a list marker. Rendered preformatted. `gofmt` indents the block with one tab, replacing whatever indent the non-blank lines shared, and puts a blank line before and after the block.

**Directives.** A line matching `//(line |extern |export |[a-z0-9]+:[a-z0-9])` is not part of the doc comment and is omitted from the rendered page. `gofmt` moves it to the end of the doc comment after a blank line. Tool directives match `//([a-z0-9]+):([a-z0-9]\PZ*)($|\pZ+)(.*)`: the first group is the tool, the second is the directive, and optional arguments follow one or more Unicode spaces. A common argument form is space-separated words, or double-quoted or backtick-quoted Go strings. The tool name `go` is reserved. `go/ast.ParseDirective` parses this syntax. `//go:generate` is this kind of line.

## Mistakes the page names

Indentation decides the block. These are the failures the page calls out. Do not copy its samples.

- An unindented list whose wrapped line is indented. godoc showed a paragraph, then a one-line code block.
- An unindented multiline shell command whose continuation is indented. Same split: one paragraph, then a code block.
- Unindented brace-delimited text, including JSON and a Go function or block. The `{` stays in the paragraph, the indented body is a code block, and `}` is another paragraph.
- Indenting the wrap of a line that was meant to stay a paragraph, including a wrapped `TODO` or a wrapped quotation. The indented wrap becomes a code block. Unindent it.
- Leaving the wrap of a list item or a code block unindented. Indent the wrap.
- A nested list. Doc comments do not support one. `gofmt` flattens it into a single list. Rewriting the text is the better fix. A workaround is to mix markers: a bullet does not open an item inside a numbered list, and a number does not open an item inside a bullet list.

Go 1.19 `gofmt` makes the bad splits visible by putting blank lines around code blocks. The page's 2022 check of public modules: only 3% of doc comments changed under the draft formatter; of those, about 87% kept the structure a person would infer, and about 6% were the unindented lists, unindented shell commands, and unindented brace blocks above. Heuristics merge some of those unindented lines into the neighboring list or code block. A blank line overrides a bad merge. Other comments still need a hand edit. The 3%, 87%, and 6% figures are that analysis, not targets.
