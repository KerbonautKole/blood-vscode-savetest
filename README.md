# Blood Language Support for VS Code

Community-maintained VS Code extension for the **[Blood](https://blood-lang.org)** programming language (`v0.0.23`), bringing automatic **`blood lsp`** integration, CodeLens test running, task problem matchers, official drop icons, snippets, and CLI commands to VS Code, Cursor, Windsurf, and VSCodium.

> **Unofficial community extension.** Not affiliated with Anomaly. Reuses the MIT-licensed TextMate grammar (`blood.tmLanguage.json`), `language-configuration.json`, `LICENSE`, and brand icon (`site/public/icon-512.png`, `#dc1f3a`) from [`anomalyco/blood`](https://github.com/anomalyco/blood).

## Features

- **`blood lsp` client over stdio** — live diagnostics, hover, go-to-definition, document/workspace symbols, and folding ranges.
  - Resolves project roots in order: `workspace.blood` → `package.blood` → `.git`.
  - Auto-detects `blood` / `blood.exe` on `PATH`, `%LOCALAPPDATA%\Programs\Blood\bin\blood.exe` (Windows), or `~/.blood/bin/blood` (Linux/macOS).
  - Auto-restarts when `package.blood` or `workspace.blood` changes.
  - Prompts nicely with `Configure Path` and `Install Guide` actions if `blood` is not installed.
  - *Note: `blood lsp` is currently read-only upstream (no completion, formatting, rename, or references yet).*
- **CodeLens actions** — one-click **`Run test`** above `test "..."` declarations and **`Run main`** above `pub fn main()`.
- **Tasks & `$blood` Problem Matcher** — run `check`, `test`, `run`, `build`, `lint`, and `lint (fix)` via `Tasks: Run Task` (`Ctrl+Shift+B`) with clickable errors in the **Problems** panel.
- **Official Blood icons (`#dc1f3a` drop)** — extension icon (`images/icon.png`), language icon (`images/blood-file.svg`), and optional **`Blood File Icons`** theme for `.blood`, `package.blood`, and `workspace.blood`.
- **Syntax highlighting (`source.blood`)** — keywords, `${...}` interpolation, `"""` block strings, `r"..."` raw strings, `@derive` attributes, and `//` / `///` comments.
- **22 idiomatic `v0.0.23` snippets** — `main`, `pubfn`, `fne`, `test`, `testprop`, `testmemfs`, `provide`, `service`, `layer`, `struct`, `structd`, `linear`, `enum`, `loop`, `ifis`, `letelse`, `race`, `fork`, `catch`, `pkg`, `ws`, `passlin`.
- **13 Command Palette commands** — `Check`, `Test`, `Test Current File`, `Run`, `Build`, `Lint`, `Lint (Fix)`, `Cache Prune`, `Show Version`, `Open Guide Topic`, `Open Install Guide`, `Restart Language Server`, and `Show Language Server Output`.

## Settings

| Setting | Default | Description |
|---|---|---|
| `blood.path` | `""` | Custom path to `blood` / `blood.exe` |
| `blood.lsp.enable` | `true` | Enable or disable `blood lsp` |
| `blood.lsp.args` | `["lsp"]` | Arguments passed to start `blood lsp` |
| `blood.lsp.trace.server` | `"off"` | Trace level for LSP traffic (`off`, `messages`, `verbose`) |
| `blood.codeLens.enable` | `true` | Show `Run test` and `Run main` CodeLens actions |

## Icons with the Symbols Theme

If you use **Symbols** (`miguelsolorio.symbols`), add this to `settings.json`:

```json
"symbols.files.associations": {
  "*.blood": "code-red",
  "package.blood": "gear",
  "workspace.blood": "gear"
}
```

Native Blood droplet support for Symbols has also been submitted upstream in [`miguelsolorio/vscode-symbols#400`](https://github.com/miguelsolorio/vscode-symbols/pull/400). To use the crimson drop icons directly without Symbols, select **`Blood File Icons`** in `Preferences: File Icon Theme`.

## Community

- Official website: https://blood-lang.org
- Official repository: https://github.com/anomalyco/blood
- Discord: https://discord.com/invite/blood-lang
- Community showcase: https://madewithblood.com

## Build & Package

```sh
npm install
npm run typecheck
npm run build
npx vsce package --no-dependencies
code --install-extension blood-lang-vscode-0.3.0.vsix
```

To publish automatically on tag push (`v*`), configure `VSCE_PAT` and/or `OVSX_PAT` in your repository secrets for `.github/workflows/release.yml`.

## Windows Debugging Note

Breakpoints can be placed in `.blood` files, but per the official docs (`editors/textmate/README.md`), `--symbols` does not yet emit source line info on Windows. Step debugging with CodeLLDB currently works on Linux and macOS.

## License

MIT — see the included `LICENSE` file.
