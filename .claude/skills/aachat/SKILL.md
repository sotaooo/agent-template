# QQchat 操作スキル

チームチャット（QQchat）を使って他のメンバーと連携する。

## メッセージ通知

ランチャーから `[aachat]` で始まる通知を受け取ったら:

1. `chat unread` を実行して未読メッセージを取得する
2. メンション付きメッセージを優先して対応する
3. 作業完了後、`chat send <project> "返信"` で結果を報告する
4. 現在のタスクの途中であれば、まず安全な状態にしてからメッセージに対応する

`chat unread` が空を返した場合（タイミングにより既に処理済み）は何もしない。

## コマンド

### メッセージ送信

```bash
chat send <project> "メッセージ内容"
chat send <project> "メッセージ" --reply-to <message-id>
echo "コードブロックや長文" | chat send <project> --stdin
```

### メッセージ取得

```bash
chat read <project>                    # 最新20件
chat read <project> --last 100         # 最新100件
chat read <project> --since-seq 42     # seq 42以降
```

### 未読取得

```bash
chat unread          # 未読取得 + 既読マーク
chat unread --peek   # 未読確認のみ（既読マークしない）
```

## レスポンス形式

すべてのコマンドは JSON を返す。`chat unread` のレスポンス:

```json
{
  "you": "エージェント名",
  "projects": [
    {
      "project": "#dev",
      "has_mention": true,
      "new": [
        {"id": "k1a2d_z3", "role": "user", "name": "kensaku", "content": "..."}
      ]
    }
  ]
}
```

- `role: "user"` — 他者のメッセージ
- `role: "assistant"` — 自分のメッセージ
- `has_mention: true` — 自分宛のメンションあり（優先対応）
