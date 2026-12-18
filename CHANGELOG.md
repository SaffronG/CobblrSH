# Change Log

All notable changes to the "CobblrSH" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [Unreleased]

## [1.1.0] - 2026-12-18

Updated to match the Cobblr 1.0.0 compiler.

### Added

- Keywords `move`, `mod`, `pub` and `extern`, and the path names `self`, `super` and `crate`
- Types `int`, `bool`, `char`, `BStr`, `Vec`, `Option`, `Result`, `Future` and `JoinHandle`
- `#` line comments and the `#derive(...)` attribute
- Character literals, and floats with exponents
- Operators `%`, `&`, `<<`, `?`, `..=`, `+=`, `-=`, `*=`, `/=` and `%=`
- Names of declared functions, types and modules, and built-in functions
- Invalid escapes, character literals and placeholders are marked

### Changed

- Only `{}` in the format string of a print function is a placeholder; other strings no longer highlight code between braces

### Fixed

- `|>`, `->`, `<-`, `=>`, `==`, `<=`, `>=` and `!=` are highlighted as one operator
- Strings end at the end of their line, as in the compiler

### Removed

- Block comments, the types `Bool`, `Char`, `u8`, `u32` and `u64`, and the keywords `some` and `none`, which Cobblr does not have

## [1.0.0]

- Initial release
