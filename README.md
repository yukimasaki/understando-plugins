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
| teams | herdr のタブで lead と作業役を動かし、作業役が止まったら lead に通知する。PR とレビューも支援する |
| resources | 並べて動くエージェントのメモリを見張り、重い起動の前に空きを確かめる。使用状況のパネルも出す（Linux・WSL） |
| inbox | Gmail・Google チャット・Slack の新着と PR の Ready を受信にため、lead に通知する |
| outbox | 判断依頼で承認した文面を Google チャットと Slack に送り、送った投稿の削除も扱う |
| agy | Antigravity（agy）の使用状況を本体に写し、新しい lead を agy で立てるエンジンになる。手引きと利用者のルールを agy の会話に渡す |
| claude-code | Claude Code の hook と会話の記録から、手番・承認待ち・裏の作業・上限での停止を本体に渡す |
| codex | Codex の使用状況を本体に写し、新しい lead を Codex で立てるエンジンになる |

各 Release に `SHA256SUMS` があります。今の版は [Releases](https://github.com/yukimasaki/understando-plugins/releases) で見られます。
