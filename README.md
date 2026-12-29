# AFL VendoFi updates

Signed app updates for AFL VendoFi machines. This repository holds only release files
(`afl-vendofi` and `manifest.json`), never source code or keys.

## Update address

Paste this in the dashboard under **System → App updates**:

```
https://github.com/bibo143/afl-vendofi-updates/releases/latest/download/manifest.json
```

Each machine checks the signed `manifest.json` of the latest release. It only installs an
update when the signature matches the AFL Shop & Services key built into the machine and the
downloaded binary matches the signed SHA-256, so a changed or broken file is refused.

## SuperLite

`superlite/manifest.json` lists the newest AFL VendoFi SuperLite firmware, signed with the same key,
with one file per device in `superlite/<version>/`. SuperLite machines (1.10.0 and newer) read it from
the default branch, so **merging a change here publishes it to them**. Do not make a GitHub release for
SuperLite: the latest release is what the mini PC machines read.
