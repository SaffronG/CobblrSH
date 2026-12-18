# CobblrSH README

Adds fully featured syntax highlighting for my custom language [Cobblr](https://github.com/SaffronG/Cobblr)! It should be totally compatible with any VSCode editor and there are no co-dependencies.

## Features

Simple syntax highlighting that should be compatible with the custom color schemes. It follows the lexer of the Cobblr 1.0.0 compiler:

- Keywords, including `async`/`await`, `move`, `mod`, `pub` and `extern`
- The built-in types: `int`, `i32`, `i64`, `f32`, `f64`, `bool`, `char`, `String`, `BStr`, `Vec`, `Option`, `Result`, `Future` and `JoinHandle`
- `//` and `#` line comments, and the `#derive(...)` attribute
- `{}` placeholders in `print`, `println`, `eprint` and `eprintln`
- Unknown escapes, bad character literals and unsupported placeholders such as `{0}`, marked as invalid

> Note: LSP In Progess!

## Requirements

No external requirements. To check, build and run Cobblr programs, [install the compiler](https://github.com/SaffronG/Cobblr/blob/main/INSTALL.md).

<!-- ## Extension Settings

Include if your extension adds any VS Code settings through the `contributes.configuration` extension point.

For example:

This extension contributes the following settings:

* `myExtension.enable`: Enable/disable this extension.
* `myExtension.thing`: Set to `blah` to do something. -->

## Known Issues

There are likely some bugs as this is my first extension. If there are any, please open a discussion board on this repo.

## Release Notes

The Cobblr compiler is now working: it type-checks and borrow-checks programs, and compiles them through LLVM IR. See the [changelog](CHANGELOG.md) for what changed in this extension.

### 1.1.0

Highlighting updated to match the Cobblr 1.0.0 compiler

### 1.0.0

Initial release of CobblrSH

## Install CobblrSH

CobblrSH is not yet on the VS Code Marketplace, but you can install the latest release from a terminal. Run the same command again to update.

**Windows** (PowerShell):

```powershell
irm https://github.com/SaffronG/CobblrSH/releases/latest/download/CobblrSH.vsix -OutFile "$env:TEMP\CobblrSH.vsix"; code --install-extension "$env:TEMP\CobblrSH.vsix" --force
```

**Linux and macOS**:

```sh
curl -fL https://github.com/SaffronG/CobblrSH/releases/latest/download/CobblrSH.vsix -o /tmp/CobblrSH.vsix && code --install-extension /tmp/CobblrSH.vsix --force
```

For another editor based on VS Code, use its command in place of `code`, such as `codium`.

### Alternative: from inside VS Code

1. **Download** [CobblrSH.vsix](https://github.com/SaffronG/CobblrSH/releases/latest/download/CobblrSH.vsix), or a particular version from the [Releases](https://github.com/SaffronG/CobblrSH/releases) page.
2. Open the **Extensions** view (click the Extensions icon on the left or press `Ctrl+Shift+X`).
3. Click the **`...`** (More Actions) menu in the top-right corner of the Extensions pane.
4. Select **Install from VSIX...** and select the downloaded file.

## Publish a Release

Set `version` in `package.json`, add a section for it to `CHANGELOG.md`, and commit and push both. Then push a matching tag, and GitHub Actions packages and publishes the release:

```sh
git tag v1.1.0
git push origin v1.1.0
```
