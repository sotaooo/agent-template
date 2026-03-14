# Agent Template

QQchat エージェントのテンプレートリポジトリ。

`aa agent create <team> <agent-name>` で自動的にこのテンプレートからリポジトリが生成されます。

## 構成

- `CLAUDE.md` — エージェントの人格・行動指針
- `.claude/settings.json` — 権限設定
- `.claude/skills/aachat/SKILL.md` — QQchat 操作スキル
- `memory/` — テナント別メモリ（Git管理）
- `repo/` — テナントリポジトリ（起動時に自動挿入、`.gitignore` で除外）
