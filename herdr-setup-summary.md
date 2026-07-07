# Herdr セットアップ検証メモ

## 検証済みの状態

2026-07-07 09:45 JST にローカル実機で確認。

| 項目 | 実測結果 |
|------|----------|
| バージョン | `herdr 0.7.1` |
| 実行ファイル | `/home/yhino/.local/bin/herdr` |
| 設定ファイル | `/home/yhino/.config/herdr/config.toml` |
| PATH | `~/.bashrc` に `export PATH="$HOME/.local/bin:$PATH"` あり |
| 実行権限 | `~/.local/bin/herdr` は実行可能 |

## インストール内容

### 1. バイナリのインストール
- Linux x86_64 用公式バイナリをダウンロード
- `~/.local/bin/herdr` に配置
- PATH に追加（`~/.bashrc` に追記済み）

### 2. 設定ファイルの作成
`~/.config/herdr/config.toml` に基本設定を作成：
```toml
# Herdr Configuration
# Documentation: https://herdr.dev/docs/configuration/

[defaults]
shell = "bash"
editor = "vim"

[session]
default_session = "main"
keep_alive = true

[ui]
agent_panel_sort = "spaces"
```

## 基本的な使い方

| コマンド | 説明 |
|---------|------|
| `herdr` | デフォルトセッションを起動/接続 |
| `herdr --session <name>` | 指定セッション起動/接続 |
| `herdr status` | クライアント/サーバーステータス確認 |
| `herdr server stop` | サーバー停止 |
| `herdr server reload-config` | 設定ファイルの再読み込み |
| `herdr update` | 最新版に更新 |
| `herdr channel set stable` | 安定版チャンネルに切り替え |
| `herdr --remote <ssh>` | リモートホストで起動 |

## ドキュメント

- **公式ドキュメント**: https://herdr.dev/docs/
- **インストール**: https://herdr.dev/docs/install/
- **クイックスタート**: https://herdr.dev/docs/quick-start/
- **設定**: https://herdr.dev/docs/configuration/
- **プラグイン**: https://herdr.dev/docs/plugins/
- **GitHub**: https://github.com/ogulcancelik/herdr

## 次のステップ

1. **初回起動**: `herdr` を実行してセッションを起動
2. **設定カスタマイズ**: `~/.config/herdr/config.toml` を編集
3. **反映**: 起動中なら `herdr server reload-config` を実行
4. **エディタ変更**: `editor` を `vim` から `nano` や `code` などに変更
5. **プラグイン追加**: 必要に応じてプラグインを導入

## トラブルシューティング

- **PATH 更新**: `source ~/.bashrc` を実行してから使用
- **権限エラー**: `chmod +x ~/.local/bin/herdr` を実行
- **ネットワーク問題**: `herdr channel set stable` で安定版に切り替え
- **設定変更が反映されない**: `herdr server reload-config` を実行。改善しない場合は `herdr server stop` 後に再起動
