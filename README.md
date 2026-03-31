# tree-sitter-aster

Tree-sitter grammar for the [Aster](https://github.com/brianp/asterc) programming language.

## Features

- Full parser with external scanner for indentation-based syntax
- Highlight, indent, fold, and locals queries
- Parses all Aster syntax: classes, traits, enums, generics, async, pattern matching, error handling, string interpolation

## Usage

### Neovim

Use via [aster.nvim](https://github.com/brianp/aster.nvim) which handles compilation and setup automatically.

### VS Code

Use via [aster-vscode](https://github.com/brianp/aster-vscode).

### Building from source

```bash
npm install
npx tree-sitter generate
npx tree-sitter build
```

### Testing

```bash
npx tree-sitter parse /path/to/file.aster
```

## License

MIT License. See [LICENSE](LICENSE) for details.
