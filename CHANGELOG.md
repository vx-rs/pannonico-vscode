# Changelog

## Unreleased

## 0.9.0

- Select Pannonico LSP 0.9.0.
- Build the extension with Vite 8.4.5 and run Extension Host tests with
  `@vscode/test-electron` 4.0.0. The minimum VS Code version remains 1.144.0.
- Adopt Sustainable Commercial License 1.0 for new VS Code packages and include the complete license in the VSIX.

## 0.8.0

- Select Pannonico LSP 0.8.0.
- Package the extension with VSCE 4.1.1. The extension still supports
  VS Code 1.x starting at 1.144.0.

## 0.7.2

- Select Pannonico LSP 0.7.1, which preserves saved compiler diagnostics after
  equivalent or delayed full-text synchronization.
- Retain VS Code 1.144.0 as the minimum and allow newer 1.x hosts.

## 0.7.1

- Permit newer VS Code 1.x minor and patch versions while retaining the
  1.144.0 minimum. The former 1.144.x range rejected VS Code 1.145.0.
- Keep Pannonico LSP 0.7.0 and the existing runtime dependencies unchanged.

## 0.7.0

- Selects Pannonico LSP 0.7.0 with the WASI stdin fix for idle sessions and
  document close/reopen.
- Requires the current VS Code 1.144.x generation and uses matching API types.
  Previously published VSIX files retain their original compatibility ranges.

## 0.6.0

- Selects Pannonico LSP 0.6.0 with completion and hover for project references,
  synchronized YAML and JSON inputs, and compiler diagnostics that remain
  available when a project cannot finish loading.
- Ignores Pannonico-like source inside Markdown code and
  `pannonico-verbatim` wrappers while retaining language features in live
  source.
- Preserves the reviewed README bytes in the packaged VSIX.

## 0.5.1

- Fixed native Windows project startup when workspace and marker URIs expose
  different drive-letter casing for the same directory.

## 0.5.0

- Restored the canonical `pannonico-lsp.wasm` runtime through the required WASM
  WASI Core extension and removed native editor-LSP selection.
- Added exact WASM acquisition, cache verification, and selected-root URI
  translation for local, Remote-WSL, Remote-SSH, and Dev Container workspaces.
- Added automated source and installed-VSIX acceptance for project lifecycle,
  language features, multi-project ownership, and clean shutdown.

## 0.4.0

- Aligned the extension with the independently released CLI and LSP 0.4.0
  tracks.
- Selected the exact Pannonico LSP 0.4.0 release while keeping the LSP module
  outside the VSIX.
- Retained the VS Code 1.100 minimum and the existing completion, hover,
  definition, and saved-workspace diagnostic contract.
- Replaced checked-in version-specific release-note files with GitHub-generated
  release descriptions while retaining this packaged changelog as the
  maintained extension history.

## 0.3.3

- Advanced directly from 0.2.0 to 0.3.3 to align the public version with the
  independently released CLI and LSP tracks.
- Selected the exact Pannonico LSP 0.3.3 release while keeping the LSP module
  outside the VSIX.
- Added completion, hover, unique-source definitions, and definite saved-file
  diagnostics for standalone partials reached through calls that forward the
  unchanged root context. Mixed, replaced, unknown, and unreachable contexts
  remain suppressed.
- Raised the current extension requirement to VS Code 1.100. The published
  0.2.0 VSIX retains its historical VS Code 1.91 minimum.

## 0.2.0

- Released the independently versioned VSIX with an exact pinned language-server
  dependency.
- Added signed-tag and GitHub Release provenance for the dedicated
  `pannonico-vscode` repository.
- Made Visual Studio Marketplace publication a manual upload of the exact
  verified GitHub VSIX, followed by credential-free public package auditing.

## 0.1.1

- Moved versioned VSIX release assets to the dedicated `pannonico-vscode`
  GitHub repository.
- Updated extension repository, support, and issue links to
  `vx-rs/pannonico-vscode` while retaining the shared private vulnerability
  reporting channel.

## 0.1.0

- First public release of Pannonico for VS Code.
- Added completion, hover, definitions, and conservative saved-workspace
  diagnostics for Pannonico projects.
- Added pinned, integrity-checked Pannonico language-server acquisition for
  trusted local and Remote-WSL workspaces.
