# go fmt your code

> Captured: 2026-12-03 from https://go.dev/blog/gofmt
> © The Go Authors. BSD-3-Clause. Structured summary. Not a reproduction.

Read-only after ingest. Re-synthesize `wiki/tier3-working/golang-production/gofmt.md` from this summary.

Andrew Gerrand, Go Blog, 23 January 2013. Wiki ranking, not a sentence of the post: gofmt is mandatory, its output is the format, and there is no 99-column gate. The post does not require `goimports`. Later import tooling is `wiki/tier3-working/golang/toolchain.md`, and it must not undo gofmt. This page does not override SWEBOK KA 04.

## What the post claims

`gofmt` formats Go source. The post gives four reasons:

- Easier to write: minor formatting is not part of the edit.
- Easier to read: one look, so the reader does not translate someone else's style.
- Easier to maintain: a mechanical edit does not reshuffle unrelated formatting, so the diff is the real change.
- Uncontroversial: spacing and brace position are not a review debate.

A survey of Go packages in the wild found that about 70% already matched gofmt. The post says that was more than expected and that closing the gap would be good. The 70% figure is that observation. It is not a target.

## Commands the post gives

Format with the tool, or with the `go` command:

```
gofmt -w yourcode.go
go fmt path/to/your/package
```

The post does not mention `gofmt -d`. Do not add that flag from this source. It also does not mention `goimports`.

The 2013 post points at editor and VCS hooks so gofmt runs for you: the Vim plugin's `:Fmt`, emacs `go-mode.el` via `(add-hook 'before-save-hook #'gofmt-before-save)`, GoClipse, GoSublime, the Go repository's `misc/git/pre-commit`, and the Mercurial `hgstyle` plugin. Those are the hooks the post names. This wiki's pre-commit check is the separate `gofmt` / `goimports` item on `wiki/tier3-working/checklists/pre-commit.md`.

## Rewrites

Canonical formatting is what makes a mechanical rewrite reviewable: the diff does not contain formatting noise. The post says that matters most on a large tree, where hand edits are incomplete and easy to get wrong, and often impractical.

The flag the post gives for a simple rewrite is `-r`. The rule is `pattern -> replacement`. Both sides are valid Go expressions. In the pattern, a single-character lowercase identifier is a wildcard for any subexpression, and the same identifier in the replacement receives that subexpression.

The post's two invocations, which rewrote some `bytes.Compare` uses to `bytes.Equal`, are:

```
gofmt -r 'bytes.Compare(a, b) == 0 -> bytes.Equal(a, b)'
gofmt -r 'bytes.Compare(a, b) != 0 -> !bytes.Equal(a, b)'
```

The post does not show `-w` on those `-r` lines. Do not invent extra flags.

`gofmt` also enabled `gofix` for rewrites too large for a pattern. The post's case is the pre-Go 1 change from `os.Error` to the built-in `error` and the `errors` package. A gofix module rewrote the references. The standard format made that change, which touched almost all Go code then in existence, possible to prepare, run, and review. The post points at a separate article for gofix. It does not give a current gofix command line.
