# gofmt (Tier 3)

> **Tier 3** | Source: Andrew Gerrand, "go fmt your code", Go Blog, 23 January 2013 | Authority: working

## Summary

`gofmt` is the format for Go source. The 2013 post's reasons are that formatted code is easier to write, easier to read, easier to maintain, and not worth a style argument. A survey at the time found that about 70% of Go packages in the wild already matched. That number is the post's observation, not a target. For this wiki, gofmt is mandatory: format every file. gofmt's output is the format. There is no 99-column gate. This page does not override SWEBOK KA 04.

The post does not mention `goimports`. Import rewriting lives on `wiki/tier3-working/golang/toolchain.md` and must not undo gofmt. The wiki's pre-commit check is `gofmt` / `goimports` on `wiki/tier3-working/checklists/pre-commit.md`.

## Key Concepts

The post gives two ways to format:

```
gofmt -w yourcode.go
go fmt path/to/your/package
```

Those are the formatting commands in the post. It does not mention `gofmt -d`, and it does not show any other formatting flag. Do not add flags from this source.

The post's point about editors and hooks is that gofmt should run without a separate decision. It names the Vim plugin command `:Fmt`, the emacs hook `(add-hook 'before-save-hook #'gofmt-before-save)` from `go-mode.el`, GoClipse, GoSublime, the Go repository script `misc/git/pre-commit`, and the Mercurial `hgstyle` plugin. Those names are from 2013. They are not a requirement to install those plugins now.

Machine-formatted code is what makes a wide rewrite reviewable. Unrelated spacing does not land in the diff. The post says hand edits of that kind are incomplete and error-prone, and at a large scale often impractical.

The rewrite flag the post gives is `-r`. The rule is `pattern -> replacement`. Both sides are valid Go expressions. A single-character lowercase identifier in the pattern matches any subexpression, and the same identifier in the replacement stands for that subexpression. The post's two commands are:

```
gofmt -r 'bytes.Compare(a, b) == 0 -> bytes.Equal(a, b)'
gofmt -r 'bytes.Compare(a, b) != 0 -> !bytes.Equal(a, b)'
```

The post does not put `-w` on those lines. The same canonical format is why `gofix` could rewrite `os.Error` to `error` and the `errors` package before Go 1. The post does not give a modern `gofix` invocation. It points at another article for that tool.

The post does not define brace position, indentation, or a line length. Those fall out of running gofmt. Do not add a column limit on top.

## Agent Guidance

### Do

- Format with `gofmt -w` on the file or `go fmt` on the package path before the change is reviewed.
- Treat a gofmt diff as authoritative. Keep the tool's output.
- Use `gofmt -r 'pattern -> replacement'` when a repetitive expression rewrite is exactly that form, with both sides valid Go.
- If `goimports` is applied later, confirm the result is still what gofmt would write.

### Do Not

- Do not ship Go that gofmt would change.
- Do not treat 70% as a compliance target or as permission to leave a file unformatted.
- Do not impose a 99-column limit. This post does not, and gofmt's output is the format.
- Do not attribute `goimports`, or `gofmt -d`, to this post. The post's flags here are `-w` and `-r` only.
- Do not add flags the post does not use, and do not attach `-w` to the `-r` examples the post shows without it.
- Do not let `goimports` undo gofmt.

## Checklist

- [ ] The change was formatted with `gofmt -w` or `go fmt`
- [ ] No formatting remains that gofmt would rewrite
- [ ] No column limit was applied on top of gofmt
- [ ] `goimports`, if run, did not undo gofmt
- [ ] Any `-r` rewrite uses `pattern -> replacement` and does not invent a flag this post omits

## See Also

- wiki/tier1-sources/swebok-v4/ka04-construction.md
- wiki/tier3-working/golang-production/overview.md
- wiki/tier3-working/golang/toolchain.md
- wiki/tier3-working/checklists/pre-commit.md
- wiki/tier3-working/golang-production/doc-comments.md
- wiki/tier3-working/golang-production/effective-go.md
- wiki/tier3-working/golang-production/google-style-guide.md
- wiki/tier3-working/golang-production/code-review-comments.md

## Source

Andrew Gerrand, "go fmt your code", The Go Blog, 23 January 2013, https://go.dev/blog/gofmt, captured 2026-12-03. © The Go Authors, BSD-3-Clause. Structured summary in `references/golang-production/gofmt.md`.
