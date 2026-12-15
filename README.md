# Rul Language Support for VS Code & GitHub Linguist (`vscode-rul`)

Official TextMate syntax highlighting grammar (`scopeName: source.rul`) and editor configuration for **Rul (`.rul`)** — the 128-bit schedule- and proof-carrying programming language for autonomous AI agents (`https://rul-lang.org`).

## File Extensions

- **`.rul`**: Rul UTF-8 symbolic source files (tracked in Git, syntax-highlighted in IDEs and GitHub).
- **`.rl`**: Rul 128-bit proof-carrying binary IR containers (`RL_MAGIC = b"RUL\x00..."`).

## Local Editor Installation (VS Code / Cursor / Antigravity)

Symlink or copy this directory into your editor's `extensions/` folder:

```bash
ln -s /path/to/vscode-rul ~/.vscode/extensions/rul-lang.vscode-rul-1.3.0
```

## GitHub Linguist Integration Reference

When submitting Rul to [`github-linguist/linguist`](https://github.com/github-linguist/linguist):

1. **`lib/linguist/languages.yml` entry**:
   ```yaml
   Rul:
     type: programming
     color: "#00D4FF"
     extensions:
     - ".rul"
     tm_scope: source.rul
     ace_mode: text
   ```
2. **Add grammar**:
   ```bash
   script/add-grammar https://github.com/rul-lang/vscode-rul
   ```
3. **Disambiguation heuristic in `lib/linguist/heuristics.yml`** (separating Rul `.rul` files from legacy InstallShield `Setup.rul` scripts):
   ```yaml
   - extensions: ['.rul']
     rules:
     - language: Rul
       pattern: '^\s*cap\s+(?:0x[0-9A-Fa-f]+|NONE|DIVERGE|FS_READ|FS_WRITE|NET|CLOCK|STDIO|TASK|FFI)\b'
   ```

## License

Dual-licensed under `MIT OR Apache-2.0` (`LICENSE-MIT` and `LICENSE-APACHE`), matching [`rul-lang/rul`](https://github.com/rul-lang/rul).
