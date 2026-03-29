# c-help

[English](README.md) | [日本語](README.ja.md)

[cmux](https://cmux.com/)（Ghosttyベースのターミナルマルチプレクサ）のキーボードショートカットとCLIコマンドをターミナルから素早く確認できるチートシートツール。

## インストール

### PATH に配置

```bash
cp c-help /usr/local/bin/
chmod +x /usr/local/bin/c-help
```

### シンボリックリンク

```bash
ln -s "$(pwd)/c-help" /usr/local/bin/c-help
```

### 旧名でも使いたい場合（オプション）

```bash
ln -s /usr/local/bin/c-help /usr/local/bin/cmux-cheatsheet
```

## 使い方

```bash
# 全件表示
c-help

# キーワードで検索（大文字小文字無視）
c-help <keyword>

# ヘルプ
c-help -h
```

### 検索例

```bash
c-help split        # ペイン分割関連
c-help browser      # ブラウザ関連（ショートカット + Automation API）
c-help notify       # 通知関連
c-help workspace    # ワークスペース関連
c-help コピー       # 日本語でも検索可能
```

## 収録カテゴリ

| カテゴリ | 内容 |
|---------|------|
| **Window** | ウィンドウ作成・設定・終了 |
| **Workspace** | ワークスペースの作成・切替・管理 |
| **Surface（タブ）** | タブの作成・切替・クローズ |
| **Split Pane** | ペイン分割・フォーカス移動 |
| **Browser** | ブラウザ操作ショートカット・検索 |
| **Terminal** | ターミナル操作（コピー・ペースト・ズーム） |
| **Notification** | 通知のショートカット・CLI・OSCシーケンス |
| **CLI: Workspace 管理** | `cmux` コマンドでのワークスペース操作 |
| **CLI: Split & Surface** | `cmux` コマンドでの分割・サーフェス操作 |
| **CLI: Input 送信** | テキスト・キーの送信 |
| **CLI: Sidebar メタデータ** | ステータス・プログレス・ログの管理 |
| **CLI: Utility** | `ping` / `capabilities` / `identify` |
| **CLI: Browser Automation** | ブラウザ自動操作（Navigation / DOM / 状態確認 / 高度な操作） |
| **環境変数** | ソケット・セッション・ターミナル・通知関連 |

## 出力例

```
   ██████╗███╗   ███╗██╗   ██╗██╗  ██╗
  ██╔════╝████╗ ████║██║   ██║╚██╗██╔╝
  ██║     ██╔████╔██║██║   ██║ ╚███╔╝
  ██║     ██║╚██╔╝██║██║   ██║ ██╔██╗
  ╚██████╗██║ ╚═╝ ██║╚██████╔╝██╔╝ ██╗
   ╚═════╝╚═╝     ╚═╝ ╚═════╝╚═╝  ╚═╝
  Ghostty-based terminal multiplexer cheatsheet

━━ Window ━━

  操作
  ⌘⇧N                 新しいウィンドウを作成
  ⌘,                   設定を開く
  ⌘Q                   アプリを終了

━━ Workspace ━━

  操作
  ⌘N                   新しいワークスペースを作成
  ⌘1-⌘8               ワークスペース 1〜8 に切替
  ...
```

## 参考

- [cmux 公式サイト](https://cmux.com/)
- [cmux API ドキュメント](https://cmux.com/docs/api)
- [cmux キーボードショートカット](https://cmux.com/docs/keyboard-shortcuts)
- [Web Cheatsheet - cmux](https://web-cheatsheet.com/cmux/)

## ライセンス

MIT
