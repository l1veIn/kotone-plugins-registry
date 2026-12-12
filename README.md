# @kotone-plugins/registry

Official plugin market catalog index for [Kotone](https://github.com/l1veIn/kotone) (Plugin Standard 0.2).

- Index file: `registry.json`
- Usage: `kotone-cli plugin market list`

## Compatibility

Kotone 0.2.4 and newer also read `officialPlugins`. This array contains the signed CS2 and Genshin packages previously shipped with the desktop application. Keep their IDs out of `plugins` so earlier clients continue to use their built-in versions. The index pins each npm version and its matching GitHub ZIP. Upload and verify both artifacts before updating the index.
