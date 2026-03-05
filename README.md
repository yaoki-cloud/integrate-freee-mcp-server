# Integrate Freee MCP Server

freee MCP Server を Claude Desktop に統合するためのセットアップ手順書です。

## 概要

freee MCP Server は、Claude から freee API を操作できるようにする MCP（Model Context Protocol）サーバーです。約270の操作をサポートしています：

- 会計（Accounting）
- 人事労務（HR Management）
- 請求書（Invoicing）
- 勤怠（Time Management）
- 販売（Sales）

## 前提条件

- Node.js（npm 付属）
- freee アカウント
- freee 開発者アプリの登録（OAuth 2.0 認証情報）

## セットアップ手順

### 1. freee 開発者アプリの作成

1. [freee アプリストア](https://app.secure.freee.co.jp/developers) にアクセス
2. 「アプリ管理」→「新規作成」でアプリを作成
3. 以下を設定：
   - **アプリ名**: 任意（例: `freee MCPサーバー`）
   - **コールバックURL**: `http://127.0.0.1:54321/callback`
4. 作成後、**Client ID** と **Client Secret** を控えておく

> **注意**: Client ID と Client Secret は秘密情報です。Git にコミットしたり他人に共有しないでください。

### 2. freee-mcp の設定ウィザードを実行

```bash
npx freee-mcp configure
```

ウィザードの流れ：
1. **OAuth認証情報の入力** - Client ID、Client Secret、コールバックポート（`54321`）を入力
2. **OAuth認証** - ブラウザが自動で開くので、freee アカウントで認証を完了
3. **デフォルト事業所の選択** - 使用する事業所を選択

設定完了後、以下のファイルが生成されます：
- `~/.config/freee-mcp/config.json` - 認証情報・事業所設定
- `~/.config/freee-mcp/tokens.json` - OAuth トークン

### 3. Claude Desktop の設定

ウィザードの最後に「Claude Desktop に freee-mcp を追加しますか?」と聞かれるので `yes` を選択します。

以下の内容が `claude_desktop_config.json` に追加されます：

```json
{
  "mcpServers": {
    "freee-mcp": {
      "command": "npx",
      "args": ["freee-mcp"]
    }
  }
}
```

### 4. Claude Desktop を再起動

タスクトレイのアイコンを右クリック→終了してから、再度起動してください。

「設定」→「ローカルMCPサーバー」に **freee-mcp** が **running** と表示されれば成功です。

## トラブルシューティング

### `callbackPort` が null でエラーになる

**症状:**
```
Error: Invalid config file: [
  {
    "code": "invalid_type",
    "expected": "number",
    "received": "null",
    "path": ["callbackPort"],
    "message": "Expected number, received null"
  }
]
```

**原因:** `~/.config/freee-mcp/config.json` の `callbackPort` が `null` になっている。

**解決法:**

設定ファイルを直接修正する：

```powershell
# Windows PowerShell
(Get-Content $env:USERPROFILE\.config\freee-mcp\config.json) -replace '"callbackPort": null', '"callbackPort": 54321' | Set-Content $env:USERPROFILE\.config\freee-mcp\config.json
```

```bash
# macOS / Linux
sed -i 's/"callbackPort": null/"callbackPort": 54321/' ~/.config/freee-mcp/config.json
```

修正後、再度 `npx freee-mcp configure` を実行してください。

### Microsoft Store 版 Claude Desktop で MCP サーバーが表示されない

**症状:** `npx freee-mcp configure` は成功したが、Claude Desktop に freee-mcp が表示されない。

**原因:** Microsoft Store 版の Claude Desktop は、通常版とは異なるパスに設定ファイルを保存します。

| バージョン | 設定ファイルのパス |
|---|---|
| 通常版（インストーラー） | `%APPDATA%\Claude\claude_desktop_config.json` |
| Microsoft Store 版 | `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude_desktop_config.json` |

`npx freee-mcp configure` は通常版のパスにのみ書き込むため、Store 版では手動コピーが必要です。

**解決法:**

```powershell
Copy-Item "$env:APPDATA\Claude\claude_desktop_config.json" "C:\Users\<ユーザー名>\AppData\Local\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude_desktop_config.json"
```

コピー後、Claude Desktop を完全に再起動してください。

> **Tip:** Store 版の設定フォルダは、Claude Desktop の「設定」→「ローカルMCPサーバー」→「設定を編集」を押すと確認できます。

### Skill（API リファレンス）のインストール（任意）

freee API のリファレンスを Claude で使えるようにするには：

**Claude Code の場合:**
```bash
npx add-skill freee/freee-mcp
```

**Claude Desktop の場合:**
1. [freee-mcp の最新リリース](https://github.com/freee/freee-mcp/releases/latest) から `freee-skill.zip` をダウンロード
2. Claude Desktop で Settings → Features → Skills →「Upload skill」から zip ファイルを選択

## 参考リンク

- [freee MCP Server（GitHub）](https://github.com/freee/freee-mcp)
- [freee 開発者ポータル](https://developer.freee.jp/)
- [freee アプリストア](https://app.secure.freee.co.jp/developers)
