# zaimzamzuri's Scoop bucket

[Scoop](https://scoop.sh) manifests for [zaimzamzuri](https://github.com/zaimzamzuri)'s free, open-source tools for Windows.

```powershell
scoop bucket add own https://github.com/zaimzamzuri/scoop-bucket
scoop install own/own-devkit
```

| App | What it is |
|---|---|
| [`own-devkit`](bucket/own-devkit.json) | [OWN DevKit](https://zaimzamzuri.github.io/own-devkit/): a free, portable local web development environment for Windows. The PHP, Node.js, Python, Ruby, Go, Java and database versions you want, side by side, from their makers' official builds. |

Each manifest points at the app's own GitHub release and is checked against the SHA-256 list published with it. Updates: `scoop update own-devkit`.

OWN DevKit keeps your tools, databases and settings in `%LOCALAPPDATA%\OWN DevKit`, so updating or uninstalling the Scoop package leaves them where they are.
