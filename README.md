# Go syntax for TerminalCode

Syntax highlighting for Go (`.go`) as a [TerminalCode](https://github.com/Tim-kieboom/TerminalCode) plugin.

It is a language and nothing else: there is no code in it and no pane. The plugin is

- `go.wasm`, the tree-sitter grammar built for WebAssembly,
- `manifest.toml`, which says which files are Go (`[language]`: `extensions`, `comment`) and has the
  highlight query as text.

TerminalCode loads the grammar in its sandbox (plugin API 1.12, TerminalCode 0.11.0 or later) and colors the
files with the query, using the colors of your theme (`syntax.keyword`, `syntax.string`, ... in the theme file).

## Use

"Plugins: Manage", install **Go**, and turn it on. Go files are colored when they are opened, and `ctrl+/` comments a line with `//`.

## Where the grammar comes from

The grammar and the query are those of [tree-sitter/tree-sitter-go](https://github.com/tree-sitter/tree-sitter-go) at v0.25.0 (1547678)
(MIT, `LICENSE-GRAMMAR`). The module was built from that revision with the tree-sitter CLI:

```sh
git clone https://github.com/tree-sitter/tree-sitter-go && cd tree-sitter-go
git checkout v0.25.0
tree-sitter build --wasm -o go.wasm
```

A new version of the grammar needs a new `version` in `manifest.toml` and a release (the module is the file the
installer checks). The query is copied into the manifest in the order TerminalCode needs (it takes the first of two patterns on the same text; a grammar's file written for the last is reversed).
This plugin is made by `scripts/make_syntax_plugin.py` of [trcode-plugins](https://github.com/Tim-kieboom/trcode-plugins) from `syntax/go.toml`.

## Licence

The plugin is MIT or Apache-2.0, as the other plugins; the grammar is MIT (`LICENSE-GRAMMAR`).
