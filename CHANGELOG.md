## 3.7.0
- Updated to commit [76947939](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/76947939522a9f595f907b032e9afc0f9ccdd3d1)

## 3.6.0
- Updated to commit [a27d89fa](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/a27d89facce71bded980ccaf862329449095c7dd)

## 3.5.0
- Updated to commit [5783badb](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/5783badbcf8c662f26d30673d27831003d1db51f)

## 3.4.0
- Updated to commit [a96d03b7](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/a96d03b7a8c8af1c40339c8a5d6e9642ed607830)
- sort by dart identifier
- handle `uconv` not being installed on some systems
- fix image URL in dart comments
- clean repo directory before generating new files

## 3.3.0
- Updated to commit [a96d03b7](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/a96d03b7a8c8af1c40339c8a5d6e9642ed607830)

## 3.2.0
- improved sorting

## 3.1.0
- Updated to commit [efd3818a](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/efd3818af3baaee8c9faa8e867abfeea2e6a445c)

## 3.0.0
- **BREAKING**: Exclude Dart keywords from generated scheme identifiers
- **BREAKING**: Use ASCII-only Dart identifiers by transliterating theme names
- Updated to commit [efd3818a](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/efd3818af3baaee8c9faa8e867abfeea2e6a445c)

## 2.2.0
- Updated to commit [c7fd7a80](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/c7fd7a806e240e423b16b0ff8549b2bc680990cc)

## 2.1.0
- Updated to commit [1c3e1ef1](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/1c3e1ef1145b1ba4b867549c8c6852da9a1c8f0b)

## 2.0.1
- Fix export of `iterm2ColorSchemeValues`

## 2.0.0
- **BREAKING**: Renamed `cursorColor` to `cursor`
- **BREAKING**: Add `cursorText` and `selectionForeground` to `ITerm2ColorScheme` constructor.
- **BREAKING**: Removed `ITerm2ColorSchemes.values`. Import and use `iterm2ColorSchemeValues` instead (See README.md)
- Update generate script to be faster and use kitty's `.conf` files
- Updated README.md
- Add `ITerm2ColorScheme#hashCode`, `ITerm2ColorScheme#==`, `ITerm2ColorScheme#ansiColors`, `ITerm2ColorScheme#brightAnsiColors` and `ITerm2ColorScheme#standardAnsiColors`
- Add missing documentation for `ITerm2ColorScheme` fields

## 1.0.0
- Initial commit
- Updated to commit [0173c3cc](https://github.com/mbadolato/iTerm2-Color-Schemes/commit/0173c3cc154aab5d43b03241286d32372a87dec6)
