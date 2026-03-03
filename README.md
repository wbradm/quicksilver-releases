# Quicksilver Releases

Pre-built Quicksilver application with custom modifications.

## Changes from upstream

- Secure color transformer (`QSSecureUnarchiveColor`) replacing deprecated `NSUnarchiveFromDataTransformerName`
- Defensive coding in `QSResultController` for subclass outlet compatibility
- Appearance preference pane fix (color well for selection color)

## Installation

1. Download `Quicksilver.zip` from the latest [release](https://github.com/wbradm/quicksilver-releases/releases)
2. Unzip and move `Quicksilver.app` to `/Applications/`
3. If macOS blocks it, run: `xattr -cr /Applications/Quicksilver.app`
4. Install plugins from [quicksilver-plugin-releases](https://github.com/wbradm/quicksilver-plugin-releases)

## Source

Built from [wbradm/Quicksilver](https://github.com/wbradm/Quicksilver).
