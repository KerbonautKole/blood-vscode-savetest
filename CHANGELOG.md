# Changelog

All notable changes to this extension are documented here.

## [0.3.1] - 2026-12-25

### Changed
- Renamed display name to **`Blood Lang (LSP & Tools)`** to avoid VS Code Marketplace similarity collision with `Flow Language Support`.

## [0.3.0] - 2026-12-25

### Added
- **CodeLens** (`Run test` / `Run main`) above `test "..."` and `pub fn main()` declarations (`blood.codeLens.enable`).
- **Task Provider & `$blood` Problem Matcher** for `check`, `test`, `run`, `build`, `lint`, and `lint --fix` (verified against Blood `v0.0.23` diagnostic output).
- **Commands:** `Blood: Lint (Fix)`, `Blood: Cache Prune`, `Blood: Show Version`, and `Blood: Open Install Guide`.
- **Automatic LSP restart** (debounced) when `package.blood` or `workspace.blood` changes.
- **Friendly install prompt** when `blood` is not found on `PATH` or default install paths.
- **Marketplace metadata & CI:** `galleryBanner`, `repository`, `homepage`, `bugs`, `qna`, `.gitignore`, and `.github/workflows/release.yml` for GitHub Releases, VS Code Marketplace, and Open VSX publishing.

### Changed
- Enabled `--minify` in `esbuild` production builds for a smaller `.vsix` bundle.
- Updated publisher ID to `dudumiranda` and README for public Marketplace/GitHub release.

## [0.2.1] - 2026-12-25
- Translated all UI strings, settings descriptions, snippets, and README to English.

## [0.2.0] - 2026-12-25
- Added official Blood `#dc1f3a` extension icon, language icon, and optional `Blood File Icons` theme.

## [0.1.0] - 2026-12-25
- Initial release with TextMate grammar, `blood lsp` stdio client, 22 snippets, and core CLI commands.
