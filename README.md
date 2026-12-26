# tree-sitter-cpon

[![CI](https://github.com/grammar-grove/tree-sitter-cpon/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-cpon/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for CPON, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [tree-sitter-grammars/tree-sitter-cpon](https://github.com/tree-sitter-grammars/tree-sitter-cpon) at commit `594289ea`, without
its history, which holds a comment regular expression copied from Stack Overflow (CC BY-SA). Upstream changes are applied by hand, never merged; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Scope

CPON, the text form of ChainPack, as described in the
[libshv wiki](https://github.com/silicon-heaven/libshv/wiki/cpon): meta maps, maps, int maps, lists, integers,
decimals, date and time, strings, blobs and C-style comments. Commas are optional.

## Limitations

- A negative hexadecimal integer (`-0x1F`) does not parse.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
