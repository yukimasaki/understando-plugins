# understando-plugins

[understando](https://github.com/yukimasaki/understando) の公式のプラグインの配り物です。ソースは置かず、ビルド済みの tarball を Releases に置きます。

## 入れる

understando 0.3.0 以降（agy・claude-code・codex は 0.4.0 以降）で、Release の tarball の URL を渡します。

```sh
understando plugin add https://github.com/yukimasaki/understando-plugins/releases/download/<id>-v<版>/understando-<id>-<版>.tgz
understando plugin update <id> --from <新しい版の URL>
```

claude-code は、入れたあとに `understando claude-code hook install --yes` を流します。

| id | 中身 |
|---|---|
| teams | lead と作業役を herdr のタブで動かし、作業役が止まったら lead に知らせる |
| resources | メモリと使用状況を見張り、重い起動の前に確かめる |
| inbox | 受信（Gmail・Google チャット・GitHub）をまとめる |
| outbox | 承認した文面を Google チャットに送る |
| agy | Antigravity の使用量と、新しい lead のエンジン |
| claude-code | Claude Code の hook から状態と上限を本体に渡す |
| codex | Codex の使用枠を本体に写す |

各 Release に `SHA256SUMS` があります。
